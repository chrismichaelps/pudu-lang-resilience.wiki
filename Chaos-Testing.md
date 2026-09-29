<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Chaos Testing

Chaos strategies inject trouble into a share of executions so the rest of the pipeline can be tested against it. Each takes a `Chaos.Injection`: a rate from 0 to 1 (0.001 by default), an optional rate generator, and whether it is enabled, optionally per execution. A seeded randomizer makes the injection deterministic:

```pudu
module Ex08Chaos

import Std.Io as Io
import PuduLangResilience.Chaos as Chaos
import PuduLangResilience.Chaos.Fault as Fault
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.Randomizer as Randomizer
import PuduLangResilience as Resilience
import PuduLangResilience.Retry as Retry

export fn main() -> Int {
  let settings = Pipeline.Options{..Pipeline.defaults(), name: Some("chaos-demo"), randomizer: Randomizer.seeded(7)}
  let built = Pipeline.buildWith(&settings, [
      Retry.strategy(Retry.Options{..Retry.defaults(), maxRetryAttempts: 10, delay: 10}),
      Fault.strategy(Fault.injecting(Resilience.Raised("injected fault"), Chaos.atRate(0.5d)))
    ])
  let pipeline = match built {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let outcome = Pipeline.execute(&pipeline, fn(_context: Context.Context) -> Resilience.Outcome[Str, Str] { Ok("done") })
  let line = "outcome: " + Resilience.summarize(&outcome)
  match Io.writeLine(line) {
    case Ok(_) => if outcome == Ok("done") { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
outcome: Ok("done")
```

Half of all calls raise the injected fault before the callback runs, and the outer retry absorbs each one until an execution gets through and answers `Ok("done")`. `Chaos.atRate` fixes the share; `Chaos.always` injects every time. `Randomizer.seeded` replays the same draws on every run, while `Randomizer.fixed` injects at an exact cadence.

| Strategy | Module | Injects |
| --- | --- | --- |
| Fault | `Chaos.Fault` | a `Failure` instead of running the callback |
| Outcome | `Chaos.Outcome` | an `Outcome` instead of running the callback |
| Latency | `Chaos.Latency` | a delay before the callback runs (30 s by default) |
| Behavior | `Chaos.Behavior` | an action before the callback; its failure is answered instead |

`Chaos.Weighted.choose` picks among several faults or outcomes by weight. Each strategy reports its injections through telemetry and `onInjected`.

## Every injection shape

`Chaos.Outcome` answers an outcome without running the callback, `Chaos.Latency` waits first, and
`Chaos.Behavior` runs an action whose failure is answered instead. `Chaos.always` injects every
time; `Chaos.Weighted.choose` picks among several faults or outcomes by weight against the
pipeline's randomizer. Each strategy reports its injections through telemetry and `onInjected`,
which fires when the injection runs its course:

```pudu
module Ex15Chaos

import Std.Io as Io
import Std.Sync as Sync
import PuduLangResilience.Chaos as Chaos
import PuduLangResilience.Chaos.Behavior as Behavior
import PuduLangResilience.Chaos.Fault as Fault
import PuduLangResilience.Chaos.Latency as Latency
import PuduLangResilience.Chaos.Outcome as Outcome
import PuduLangResilience.Chaos.Weighted as Weighted
import PuduLangResilience.Clock as Clock
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.Randomizer as Randomizer
import PuduLangResilience as Resilience

export fn main() -> Int {
  let calls = Sync.counter(0)
  let quiet = fn(_context: Context.Context) -> Resilience.Outcome[Str, Str] {
    let _n = Sync.increment(&calls, 1)
    Ok("real")
  }
  let staged = match Pipeline.build([
      Outcome.strategy(Outcome.injecting(Ok("staged"), Chaos.always()))
    ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let outcome = Pipeline.execute(&staged, quiet)
  let unrun = match Sync.increment(&calls, 0) { case Ok(n) => n case Err(_) => 0 }
  let clock = Clock.manual(0)
  let delayed = match Pipeline.buildWith(
      &Pipeline.Options{..Pipeline.defaults(), clock: Clock.ofManual(&clock)}, [
        Latency.strategy(Latency.injecting(50, Chaos.always()))
      ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let slowed = Pipeline.execute(&delayed, quiet)
  let heard = Sync.counter(0)
  let acted = match Pipeline.build([
      Behavior.strategy(Behavior.Options{..Behavior.defaults(),
        injection: Chaos.always(),
        behavior: Some(fn(_args: Chaos.Arguments) -> Result[(), Resilience.Failure[Str]] {
          Ok(())
        }),
        onInjected: Some(fn(_context: Context.Context) -> () {
          let _n = Sync.increment(&heard, 1)
        })})
    ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let behavior = Pipeline.execute(&acted, quiet)
  let noticed = match Sync.increment(&heard, 0) { case Ok(n) => n case Err(_) => 0 }
  let faults = [(1, Resilience.Raised("light")), (1, Resilience.Raised("heavy"))]
  let picky = match Pipeline.buildWith(
      &Pipeline.Options{..Pipeline.defaults(), randomizer: Randomizer.fixed(0.0d)}, [
        Fault.strategy(Fault.Options{..Fault.defaults(),
          injection: Chaos.always(),
          generator: Some(Weighted.choose(&faults))})
      ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let weighted = Pipeline.execute(&picky, quiet)
  let probeRandomizer = Randomizer.fixed(0.0d)
  let probeContext = Context.create()
  let alwaysIn = Chaos.shouldInject(&Chaos.always(), &probeContext, &probeRandomizer)
  let off = Chaos.Injection{..Chaos.always(), enabled: false}
  let switchedOff = Chaos.shouldInject(&off, &probeContext, &probeRandomizer)
  let line = "outcome=" + Resilience.summarize(&outcome) + " unrun=" + show(unrun)
    + " slowed=" + Resilience.summarize(&slowed) + " sleeps=" + show(Clock.sleeps(&clock))
    + " behavior=" + Resilience.summarize(&behavior) + " heard=" + show(noticed)
    + " weighted=" + Resilience.summarize(&weighted)
    + " injects=" + show(alwaysIn) + "/" + show(switchedOff)
  match Io.writeLine(line) {
    case Ok(_) => if outcome == Ok("staged") && unrun == 0 && slowed == Ok("real")
      && Clock.sleeps(&clock) == [50] && behavior == Ok("real")
      && noticed == 1 && weighted == Err(Resilience.Raised("light"))
      && alwaysIn && !switchedOff { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
outcome=Ok("staged") unrun=0 slowed=Ok("real") sleeps=[50] behavior=Ok("real") heard=1 weighted=The operation failed: "light" injects=true/false
```

The staged outcome answers without running the callback once. The latency waits 50 ms on the
manual clock, which records the sleep, then the callback answers. The behavior succeeds, so its
hook fires and the callback answers; had it failed, the `?` would propagate the failure before
the hook. The fixed randomizer draws the first weighted fault every time. `Chaos.shouldInject` answers the
same question strategies ask: an `always` injection injects, a switched-off one never does.

## Related

- [Retry](Retry)
- [Hedging](Hedging)
- [Registry And Telemetry](Registry-And-Telemetry)
