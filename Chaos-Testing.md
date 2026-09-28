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

## Related

- [Retry](Retry)
- [Hedging](Hedging)
- [Registry And Telemetry](Registry-And-Telemetry)
