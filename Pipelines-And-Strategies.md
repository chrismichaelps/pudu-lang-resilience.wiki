<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Pipelines And Strategies

Three functions build most pipelines. `Pipeline.build` composes strategies outermost first. `Pipeline.execute` runs a callback that already answers an `Outcome`; `Pipeline.run` runs one that answers a plain `Result` and lifts its error into `Raised`. `Pipeline.describe` names every layer of a built pipeline:

```pudu
module Ex02Pipelines

import Std.Io as Io
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.Predicate as Predicate
import PuduLangResilience as Resilience
import PuduLangResilience.Retry as Retry
import PuduLangResilience.Strategy as Strategy
import PuduLangResilience.Timeout as Timeout

fn innerPipeline() -> Pipeline.Pipeline[Str, Str] {
  match Pipeline.build([Timeout.strategy(Timeout.after(500))]) {
    case Ok(pipeline) => pipeline
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
}

export fn main() -> Int {
  let inner = innerPipeline()
  let built = Pipeline.build([
      Retry.strategy(Retry.Options{..Retry.defaults(), name: Some("retries"), maxRetryAttempts: 2, delay: 10}),
      Pipeline.asStrategy(&inner)
    ])
  let pipeline = match built {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let described = Pipeline.describe(&pipeline)
  let broken = Pipeline.build([Retry.strategy(Retry.Options{..Retry.defaults(), maxRetryAttempts: 0})])
  let problems = match broken {
    case Ok(_) => 0
    case Err(invalid) => invalid.problems.length()
  }
  let tenant = Context.textKey("tenant")
  let context = Context.keyed("order-7")
  Context.set(&context, &tenant, "acme")
  let outcome = Pipeline.runWith(&pipeline, context, fn(_context: Context.Context) -> Result[Str, Str] { Err("flaky") })
  let handled = Predicate.handles(&Predicate.failures[Str, Str](), &Predicate.arguments(outcome, Context.create(), 0))
  let line = "layers=" + show(described.strategies.length())
    + " problems=" + show(problems)
    + " handled=" + show(handled)
    + " tenant=" + show(Context.get(&context, &tenant))
    + " summary=" + Resilience.summarize(&outcome)
  match Io.writeLine(line) {
    case Ok(_) => if described.strategies.length() == 2 && problems == 1 && handled { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
layers=2 problems=1 handled=true tenant=Some("acme") summary=The operation failed: "flaky"
```

Four details matter here. `Pipeline.asStrategy` nests a whole pipeline as one layer, so shared policies are built once and reused. `Pipeline.build` refuses duplicate strategy names and collects every option problem; `Retry` with zero attempts contributes exactly one. `Predicate.failures` handles every failure except a cancellation; `Predicate.never` handles nothing, and `Predicate.anyOf` combines tests. `Context` carries the operation key, the cancellation token, and typed properties such as `tenant` from one layer to the next.

`Strategy.custom` builds a layer of your own from an `Execute` function; the pipeline lends it a `Runtime` with the pipeline's clock, randomizer, and telemetry. `Pipeline.empty` runs every callback once, as given.

## Predicates, outcomes, and custom layers

Reactive strategies ask a `Predicate` whether an outcome is handled. The family covers raised
errors (`raised`, `anyRaised`), values (`results`, `result`), rejections (`timeouts`,
`brokenCircuits`, `rateLimited`), combinations (`anyOf`), and nothing (`never`). `Pipeline.empty`
runs every callback once with no layers, and a fallback `action` computes its substitute from the
handled outcome:

```pudu
module Ex10Predicates

import Std.Io as Io
import PuduLangResilience.Context as Context
import PuduLangResilience.Fallback as Fallback
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.Predicate as Predicate
import PuduLangResilience as Resilience
import PuduLangResilience.Timeout as Timeout

fn handlesDemo() -> Bool {
  let context = Context.create()
  let raised: Resilience.Outcome[Int, Str] = Resilience.raise("boom")
  let timed: Resilience.Outcome[Int, Str] = Err(Resilience.TimedOut(50))
  let valued: Resilience.Outcome[Int, Str] = Ok(42)
  let givenRaised = Predicate.arguments(raised, context, 0)
  let givenTimed = Predicate.arguments(timed, context, 0)
  let givenValued = Predicate.arguments(valued, context, 0)
  let either = [Predicate.never[Int, Str](), Predicate.failures[Int, Str]()]
  Predicate.handles(&Predicate.raised(fn(problem: Str) -> Bool { problem == "boom" }), &givenRaised)
    && Predicate.handles(&Predicate.anyRaised[Int, Str](), &givenRaised)
    && Predicate.handles(&Predicate.timeouts[Int, Str](), &givenTimed)
    && Predicate.handles(&Predicate.results(fn(value: Int) -> Bool { value == 42 }), &givenValued)
    && Predicate.handles(&Predicate.result(42), &givenValued)
    && Predicate.handles(&Predicate.anyOf(&either), &givenRaised)
    && !Predicate.handles(&Predicate.brokenCircuits[Int, Str](), &givenTimed)
    && !Predicate.handles(&Predicate.rateLimited[Int, Str](), &givenTimed)
}

fn outcomeDemo() -> Str {
  let own: Resilience.Failure[Str] = Resilience.Raised("boom")
  let gone: Resilience.Failure[Str] = Resilience.Cancelled("gone")
  let limited: Resilience.Failure[Str] = Resilience.RateLimited(None)
  let broken: Resilience.Failure[Str] = Resilience.BrokenCircuit(1000)
  let parts = [
    show(Resilience.raised(&own) == Some("boom")),
    show(Resilience.isCancellation(&gone)),
    show(Resilience.isRejection(&limited)),
    Resilience.describe(&broken),
    Resilience.summarize(&Resilience.succeed(7))]
  parts.join(" ")
}

fn timedOutcome() -> Resilience.Outcome[Int, Str] { Err(Resilience.TimedOut(50)) }

export fn main() -> Int {
  let empty = Pipeline.empty[Int, Str]()
  let bare = Pipeline.execute(&empty, fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(1) })
  let pipeline = match Pipeline.build([
      Fallback.strategy(Fallback.Options{..Fallback.defaults(),
        shouldHandle: Predicate.timeouts[Int, Str](),
        action: Some(fn(_given: Predicate.Arguments[Int, Str]) -> Resilience.Outcome[Int, Str] { Ok(0) })}),
      Timeout.strategy(Timeout.after(50))
    ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let slow = fn(context: Context.Context) -> Resilience.Outcome[Int, Str] {
    Context.pause(&context, 5000) ?
    Ok(1)
  }
  let saved = Pipeline.execute(&pipeline, slow)
  let lifted: Resilience.Outcome[Int, Str] = Resilience.lift(Ok(1))
  let dropped: Resilience.Outcome[Int, Str] = Resilience.lift(Err("gone"))
  let onlyTimed = Predicate.failure(fn(failure: Resilience.Failure[Str]) -> Bool {
    match failure {
      case Resilience.TimedOut(_) => true
      case _ => false
    }
  })
  let defaultsProblem = match Pipeline.build([Fallback.strategy(Fallback.defaults[Int, Str]())]) {
    case Ok(_) => 0
    case Err(invalid) => invalid.problems.length()
  }
  let line = "predicates=" + show(handlesDemo()) + " bare=" + Resilience.summarize(&bare)
    + " saved=" + Resilience.summarize(&saved) + " outcomes=" + outcomeDemo()
    + " lifted=" + show(lifted == Ok(1)) + "/" + show(dropped == Err(Resilience.Raised("gone")))
    + " timedOnly=" + show(Predicate.handles(&onlyTimed, &Predicate.arguments(timedOutcome(), Context.create(), 0)))
    + " defaultsProblems=" + show(defaultsProblem)
  match Io.writeLine(line) {
    case Ok(_) => if handlesDemo() && bare == Ok(1) && saved == Ok(0)
      && lifted == Ok(1) && defaultsProblem == 1 { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
predicates=true bare=Ok(1) saved=Ok(0) outcomes=true true true The circuit is open; it may be tried again in 1000 ms. Ok(7) lifted=true/true timedOnly=true defaultsProblems=1
```

Every predicate answers as named, including the negative cases. The empty pipeline passes its
callback through untouched. The slow callback times out after 50 ms and the fallback substitutes
`Ok("cached")` — but only because its predicate handles timeouts. On the `Outcome` side,
`raised` unwraps the callback's own error, `isCancellation` and `isRejection` sort failures, and
`describe` and `summarize` render them in one line. `lift` turns a plain `Result` into an
`Outcome`, a custom failure predicate handles one failure shape, and building with a defaulted
fallback reports its missing action as a build problem.

## Context keys and cancellation

`Context` keys are typed: `textKey`, `intKey`, `boolKey`, or a custom `key` with its own encoding.
`getOr` answers a fallback, `has` and `remove` track presence, and `fork` snapshots a context
under a new token while `adopt` merges one context's properties into another. A custom `key`
round-trips its own encoding — `true` writes `"yes"` and reads back — and a manual clock starts
at zero. `cancel` fires a
context's token and `stopped` reports it. `Strategy.custom` builds a layer from an `Execute`
function, which the pipeline runs with its own clock, randomizer, and telemetry — or with
`Strategy.standalone` when a layer runs on its own:

```pudu
module Ex11Context

import Std.Concurrent.Cancel as Cancel
import Std.Io as Io
import Std.List as List
import Std.Sync as Sync
import PuduLangResilience.Clock as Clock
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience as Resilience
import PuduLangResilience.Strategy as Strategy
import PuduLangResilience.Telemetry as Telemetry

export fn main() -> Int {
  let calls = Sync.counter(0)
  let heard: Sync.Cell[Array[Telemetry.Event]] = Sync.cell([])
  let layer = Strategy.custom[Int, Str](Some("counting"), "Counting",
    fn(runtime: Strategy.Runtime, context: Context.Context, callback: Strategy.Callback[Int, Str]) -> Resilience.Outcome[Int, Str] {
      let _slept = Clock.sleep(&runtime.clock, 25, &context.token)
      Telemetry.report(&runtime.telemetry, &context, "CountedCall", Telemetry.Information, None, Telemetry.Executing)
      let _n = Sync.increment(&calls, 1)
      callback(context)
    })
  let manual = Clock.manual(0)
  let freshClock = Clock.ofManual(&manual)
  let started = Clock.now(&freshClock)
  let pipeline = match Pipeline.buildWith(
      &Pipeline.Options{..Pipeline.defaults(), clock: Clock.ofManual(&manual),
        listeners: [fn(event: Telemetry.Event) -> () {
          let held = match Sync.get(&heard) { case Ok(list) => list case Err(_) => [] }
          let _kept = Sync.set(&heard, held.push(event))
        }]}, [layer]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let tenant = Context.intKey("tenant")
  let flag = Context.boolKey("flag")
  let loud = Context.key("loud", fn(loud: Bool) -> Str { if loud { "yes" } else { "no" } },
    fn(text: Str) -> Option[Bool] {
      if text == "yes" { Some(true) } else if text == "no" { Some(false) } else { None }
    })
  let context = Context.keyed("order-9")
  Context.set(&context, &tenant, 7)
  Context.set(&context, &flag, true)
  Context.set(&context, &loud, true)
  let outcome = Pipeline.runWith(&pipeline, context, fn(_context: Context.Context) -> Result[Int, Str] { Ok(1) })
  let direct = (layer.execute)(Strategy.standalone(), Context.create(),
    fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(2) })
  let counted = match Sync.increment(&calls, 0) { case Ok(n) => n case Err(_) => 0 }
  let events = match Sync.get(&heard) { case Ok(list) => list case Err(_) => [] }
  let reported = match List.find(&events, |event: Telemetry.Event| event.name == "CountedCall") {
    case Some(event) => event.name + "/" + match event.source.strategyName {
        case Some(name) => name
        case None => "?"
      }
    case None => "?"
  }
  Context.remove(&context, &flag)
  let forked = Context.fork(&context, Cancel.token())
  let fresh = Context.create()
  Context.adopt(&fresh, &context)
  let cancellable = Context.cancellable(Cancel.token())
  let calm = Context.stopped(&cancellable)
  Context.cancel(&cancellable, "done")
  let line = "counted=" + show(counted) + " tenant=" + show(Context.getOr(&context, &tenant, 0))
    + " flagGone=" + show(!Context.has(&context, &flag))
    + " forked=" + show(Context.getOr(&forked, &tenant, 0))
    + " adopted=" + show(Context.getOr(&fresh, &tenant, 0))
    + " stopped=" + show(calm) + "/" + show(Context.stopped(&cancellable))
    + " outcome=" + Resilience.summarize(&outcome) + " direct=" + Resilience.summarize(&direct)
    + " sleeps=" + show(Clock.sleeps(&manual)) + " reported=" + reported
    + " codec=" + show(Context.get(&context, &loud)) + " now=" + show(started)
  match Io.writeLine(line) {
    case Ok(_) => if counted == 2 && outcome == Ok(1) && direct == Ok(2) && !calm
      && Clock.sleeps(&manual) == [25] && reported == "CountedCall/counting"
      && Context.get(&context, &loud) == Some(true) && started == 0 { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
counted=2 tenant=7 flagGone=true forked=7 adopted=7 stopped=false/true outcome=Ok(1) direct=Ok(2) sleeps=[25] reported=CountedCall/counting codec=Some(true) now=0
```

The counting layer runs once through the pipeline and once standalone. The tenant survives the
fork and the adoption, the removed flag is gone, and the fresh token starts calm before its
cancellation stops it. The layer waits through the runtime clock the pipeline lends it, so the
manual clock records the sleep. It also reports through the runtime telemetry, and the pipeline
names the report's source after the layer — the `forStrategy` wiring `buildWith` performs, which a
capturing listener observes. Effect-free layers skip all of this with `Strategy.detached`.

## Related

- [Getting Started](Getting-Started)
- [Retry](Retry)
- [Timeout And Fallback](Timeout-And-Fallback)
