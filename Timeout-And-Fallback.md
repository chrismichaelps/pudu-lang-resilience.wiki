<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Timeout And Fallback

Timeout cancels a callback that outlives its allowance; fallback substitutes an outcome for a handled one. Cancellation is cooperative: the callback waits with `Context.pause` and checkpoints with `Context.check`, and a timeout only reports `TimedOut` when the callback actually stopped for the timeout's own token:

```pudu
module Ex05Timeout

import Std.Io as Io
import PuduLangResilience.Context as Context
import PuduLangResilience.Fallback as Fallback
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience as Resilience
import PuduLangResilience.Timeout as Timeout

export fn main() -> Int {
  let pipeline = match Pipeline.build([
      Fallback.strategy(Fallback.withValue("cached")),
      Timeout.strategy(Timeout.after(50))
    ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let slow = fn(context: Context.Context) -> Resilience.Outcome[Str, Str] {
    Context.pause(&context, 5000) ?
    Ok("live")
  }
  let timedOut = Pipeline.execute(&pipeline, slow)
  let quick = Pipeline.execute(&pipeline, fn(_context: Context.Context) -> Resilience.Outcome[Str, Str] { Ok("live") })
  let line = "slow=" + Resilience.summarize(&timedOut) + " quick=" + Resilience.summarize(&quick)
  match Io.writeLine(line) {
    case Ok(_) => if timedOut == Ok("cached") && quick == Ok("live") { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
slow=Ok("cached") quick=Ok("live")
```

The slow callback pauses for five seconds, so the 50 ms timeout stops it and the pipeline answers `TimedOut(50)`; the outer fallback handles every failure except a cancellation and substitutes `Ok("cached")`. The quick callback answers before its allowance and passes through untouched. A callback that ignores its token keeps its value even past the timeout.

`Timeout.after` fixes the allowance; `generator` chooses it per execution and `onTimeout` hears the elapsed value. `Fallback.withValue` substitutes one value; an explicit `action` computes the substitute from the handled outcome, and `shouldHandle` narrows which outcomes it replaces.

## Generated allowances and unlimited retries

`Timeout.generator` chooses the allowance per execution and `onTimeout` hears every attempt the
timeout cancels — once per attempt, retries included. `Fallback.onFallback` hears every
substitution. `Retry.UNLIMITED` never runs out of attempts; pair it with a callback that can
succeed, never with one that can only time out:

```pudu
module Ex17Guards

import Std.Concurrent.Cancel as Cancel
import Std.Io as Io
import Std.Sync as Sync
import PuduLangResilience.Context as Context
import PuduLangResilience.Fallback as Fallback
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.Predicate as Predicate
import PuduLangResilience as Resilience
import PuduLangResilience.Retry as Retry
import PuduLangResilience.Timeout as Timeout

export fn main() -> Int {
  let timeouts = Sync.counter(0)
  let fallbacks = Sync.counter(0)
  let allowed: Sync.Cell[Int] = Sync.cell(0)
  let pipeline = match Pipeline.build([
      Fallback.strategy(Fallback.Options{..Fallback.defaults(),
        action: Some(fn(_given: Predicate.Arguments[Str, Str]) -> Resilience.Outcome[Str, Str] {
          Ok("cached")
        }),
        onFallback: Some(fn(_given: Predicate.Arguments[Str, Str]) -> () {
          let _n = Sync.increment(&fallbacks, 1)
        })}),
      Retry.strategy(Retry.Options{..Retry.defaults(), delay: 5}),
      Timeout.strategy(Timeout.Options{..Timeout.defaults(),
        generator: Some(fn(_context: Context.Context) -> Int { 50 }),
        onTimeout: Some(fn(elapsed: Timeout.Elapsed) -> () {
          let _n = Sync.increment(&timeouts, 1)
          let _kept = Sync.set(&allowed, elapsed.timeout)
        })})
    ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let slow = fn(context: Context.Context) -> Resilience.Outcome[Str, Str] {
    Context.pause(&context, 5000) ?
    Ok("live")
  }
  let cached = Pipeline.execute(&pipeline, slow)
  let patient = match Pipeline.build([
      Retry.strategy(Retry.Options{..Retry.defaults(),
        maxRetryAttempts: Retry.UNLIMITED, delay: 5})
    ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let calls = Sync.counter(0)
  let flaky = Pipeline.run(&patient, fn(_context: Context.Context) -> Result[Str, Str] {
      let made = match Sync.increment(&calls, 1) { case Ok(n) => n case Err(_) => 0 }
      if made < 3 { Err("reset") } else { Ok("ready") }
    })
  let heardTimeouts = match Sync.increment(&timeouts, 0) { case Ok(n) => n case Err(_) => 0 }
  let heardFallbacks = match Sync.increment(&fallbacks, 0) { case Ok(n) => n case Err(_) => 0 }
  let allowance = match Sync.get(&allowed) { case Ok(ms) => ms case Err(_) => 0 }
  let made = match Sync.increment(&calls, 0) { case Ok(n) => n case Err(_) => 0 }
  let halted = match Pipeline.build([Timeout.strategy(Timeout.after(2000))]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let outer = Context.cancellable(Cancel.token())
  Context.cancel(&outer, "stop")
  let cancelled = Pipeline.executeWith(&halted, outer, slow)
  let wasCancelled = match cancelled {
    case Err(failure) => Resilience.isCancellation(&failure)
    case Ok(_) => false
  }
  let tenant = Context.intKey("tenant")
  let keyed = Context.keyed("op-1")
  Context.set(&keyed, &tenant, 7)
  let swapped = Context.withToken(&keyed, Cancel.token())
  let line = "cached=" + Resilience.summarize(&cached) + " timeouts=" + show(heardTimeouts)
    + " fallbacks=" + show(heardFallbacks) + " ready=" + Resilience.summarize(&flaky)
    + " tries=" + show(made)
    + " cancelled=" + show(wasCancelled)
    + " swapped=" + show(Context.getOr(&swapped, &tenant, 0)) + "/" + show(Context.stopped(&swapped))
    + " allowance=" + show(allowance)
  match Io.writeLine(line) {
    case Ok(_) => if cached == Ok("cached") && heardTimeouts == 4 && heardFallbacks == 1
      && flaky == Ok("ready") && made == 3 && wasCancelled && allowance == 50
      && Context.getOr(&swapped, &tenant, 0) == 7 && !Context.stopped(&swapped) { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
cached=Ok("cached") timeouts=4 fallbacks=1 ready=Ok("ready") tries=3 cancelled=true swapped=7/false allowance=50
```

The slow callback times out on all four attempts (one plus three retries) before the fallback
substitutes once. The flaky callback needs three tries, which only an unlimited retry survives.
A context cancelled before the run stays cancelled: the timeout reports it as-is because only its
own token produces `TimedOut`. The elapsed report names the generated 50 ms allowance. Swapping a context's token with `withToken` keeps its properties
under a fresh token.

## Related

- [Pipelines And Strategies](Pipelines-And-Strategies)
- [Rate Limiting](Rate-Limiting)
- [Hedging](Hedging)
