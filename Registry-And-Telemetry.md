<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Registry And Telemetry

A registry holds one builder per dependency and answers the same named pipeline to every caller. `get` builds the pipeline on first use and shares it afterwards; `reload` builds it again, so state such as an open circuit starts afresh. Every execution reports telemetry through the pipeline's listeners:

```pudu
module Ex09Registry

import Std.Io as Io
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.Registry as Registry
import PuduLangResilience as Resilience
import PuduLangResilience.Retry as Retry
import PuduLangResilience.Strategy as Strategy
import PuduLangResilience.Telemetry as Telemetry
import PuduLangResilience.Telemetry.Log as Log
import PuduLangResilience.Telemetry.Meter as Meter
import PuduLangResilience.Timeout as Timeout

export fn main() -> Int {
  let meter = Meter.create()
  let settings = Pipeline.Options{..Pipeline.defaults(),
    listeners: [Meter.listener(&meter), Log.listener(Telemetry.Warning, fn(_line: Str) -> () { () })]}
  let registry: Registry.Registry[Int, Str] = Registry.createWith(Registry.Options{..Registry.defaults(), pipeline: settings})
  let builder = fn(_context: Registry.BuilderContext) -> Array[Strategy.Strategy[Int, Str]] {
    [Retry.strategy(Retry.Options{..Retry.defaults(), delay: 10}), Timeout.strategy(Timeout.after(2000))]
  }
  let _added = Registry.tryAddBuilder(&registry, "payments", builder)
  let outcome = match Registry.get(&registry, "payments") {
    case Ok(pipeline) => Pipeline.execute(&pipeline, fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(201) })
    case Err(problem) => panic(Registry.explain(&problem))
  }
  let _fresh = Registry.reload(&registry, "payments")
  let line = "payments answered " + Resilience.summarize(&outcome)
    + " through " + show(Registry.keys(&registry).length())
    + " key, executions " + show(Meter.count(&meter, "PipelineExecuted"))
  match Io.writeLine(line) {
    case Ok(_) => if outcome == Ok(201) { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
payments answered Ok(201) through 1 key, executions 1
```

The `payments` builder answers retry plus timeout; `get` builds it once, the execution answers `Ok(201)`, and the meter counts one `PipelineExecuted` event. `tryAddBuilder` answers `false` when the key already has a builder; `getOrAdd` registers first when the key has none; `tryGet` answers `None` instead of failing. `Registry.explain` renders `NotFound` and `Invalid` in one sentence.

`Telemetry.Meter` counts executions and durations by event name; `Telemetry.Log` writes one line per event at or above its severity. `Pipeline.Options.severityOf` overrides the severity of any event. A manual clock and a fixed or seeded randomizer reach every strategy through the pipeline's options, so timing tests move with `Clock.advance` and `Clock.sleeps` lists every wait a strategy asked for.

## Related

- [Circuit Breaking](Circuit-Breaking)
- [Rate Limiting](Rate-Limiting)
- [Reference Index](Reference-Index)
