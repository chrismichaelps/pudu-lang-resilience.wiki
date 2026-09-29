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

## Registry options and meter readings

`Registry.createWith` takes full options: shared pipeline settings plus how keys become builder and
instance names. `tryAddBuilder` answers `false` when the key already has one, `getOrAdd` registers
first when it has none, and `tryGet` answers `None` instead of failing. `Meter.series` counts every
event series — one execution reports starting, one attempt, and finishing — while `durations`
keeps each finished execution's time. `Randomizer.fixed` replays one draw, so `chance` answers
from it deterministically:

```pudu
module Ex16Observe

import Std.Io as Io
import Std.List as List
import Std.Sync as Sync
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.Randomizer as Randomizer
import PuduLangResilience.Registry as Registry
import PuduLangResilience as Resilience
import PuduLangResilience.Retry as Retry
import PuduLangResilience.Strategy as Strategy
import PuduLangResilience.Telemetry as Telemetry
import PuduLangResilience.Telemetry.Log as Log
import PuduLangResilience.Telemetry.Meter as Meter

export fn main() -> Int {
  let meter = Meter.create()
  let heard: Sync.Cell[Array[Telemetry.Event]] = Sync.cell([])
  let settings = Pipeline.Options{..Pipeline.defaults(),
    name: Some("shop"), listeners: [Meter.listener(&meter), fn(event: Telemetry.Event) -> () {
      let held = match Sync.get(&heard) { case Ok(list) => list case Err(_) => [] }
      let _kept = Sync.set(&heard, held.push(event))
    }]}
  let registry: Registry.Registry[Int, Str] =
    Registry.createWith(Registry.Options{..Registry.defaults(), pipeline: settings})
  let builder = fn(context: Registry.BuilderContext) -> Array[Strategy.Strategy[Int, Str]] {
    let delay = if context.key == "shop" { 10 } else { 20 }
    [Retry.strategy(Retry.Options{..Retry.defaults(), delay: delay})]
  }
  let added = Registry.tryAddBuilder(&registry, "shop", builder)
  let duplicate = Registry.tryAddBuilder(&registry, "shop", builder)
  let extra = Registry.getOrAdd(&registry, "extra", builder)
  let missing = Registry.tryGet(&registry, "nope")
  let pipeline = match Registry.get(&registry, "shop") {
    case Ok(found) => found
    case Err(problem) => panic(Registry.explain(&problem))
  }
  let outcome = Pipeline.execute(&pipeline, fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(7) })
  let described = Pipeline.describe(&pipeline)
  let catalogued = Registry.keys(&registry)
  let lost = match Registry.get(&registry, "nope") {
    case Ok(_) => "?"
    case Err(problem) => Registry.explain(&problem)
  }
  let extraPipeline = match extra {
    case Ok(found) => found
    case Err(problem) => panic(Registry.explain(&problem))
  }
  let extraDescribed = Pipeline.describe(&extraPipeline)
  let lucky = Randomizer.chance(&Randomizer.fixed(0.0d), 0.5d)
  let unlucky = Randomizer.chance(&Randomizer.fixed(1.0d), 0.5d)
  let half = Randomizer.fixed(0.5d)
  let tagged = Meter.enriched(fn(_event: Telemetry.Event) -> Array[(Str, Str)] { [("tenant", "vip")] })
  let taggedPipe = match Pipeline.buildWith(
      &Pipeline.Options{..Pipeline.defaults(), listeners: [Meter.listener(&tagged)]}, [
        Retry.strategy(Retry.Options{..Retry.defaults(), delay: 10})
      ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let _taggedCall = Pipeline.execute(&taggedPipe, fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(1) })
  let taggedSeries = Meter.series(&tagged)
  let taggedOnce = List.any(&taggedSeries, |entry: (Str, Int)| entry[0].contains("tenant=vip"))
  let source = Telemetry.Source{pipelineName: Some("shop"), pipelineInstance: None, strategyName: None}
  let events = match Sync.get(&heard) { case Ok(list) => list case Err(_) => [] }
  let logged = match List.find(&events, |event: Telemetry.Event| event.name == "PipelineExecuted") {
    case Some(event) => Log.format(&event)
    case None => "?"
  }
  let drawn = Randomizer.fraction(&half)
  let scaled = Randomizer.unit(&half)
  let line = "added=" + show(added) + " duplicate=" + show(duplicate)
    + " extra=" + show(match extra { case Ok(_) => true case Err(_) => false })
    + " missing=" + show(missing == None)
    + " named=" + show(described.name)
    + " series=" + show(Meter.series(&meter).length())
    + " durations=" + show(Meter.durations(&meter, "PipelineExecuted").length())
    + " chance=" + show(lucky) + "/" + show(unlucky)
    + " outcome=" + Resilience.summarize(&outcome)
    + " keyed=" + show(described.strategies[0].summary != extraDescribed.strategies[0].summary)
    + " tagged=" + show(taggedOnce)
    + " drawn=" + show(drawn == Randomizer.SCALE / 2) + "/" + show(scaled > 0.49 && scaled < 0.51)
    + " names=" + show(Telemetry.severityName(&Telemetry.Warning) == "Warning")
    + "/" + show(Telemetry.rank(&Telemetry.Error) == 4)
    + "/" + show(Telemetry.sourceName(&source) == "shop")
    + " logged=" + show(logged.contains("PipelineExecuted"))
    + " catalogued=" + show(catalogued.length()) + " lost=" + lost
  match Io.writeLine(line) {
    case Ok(_) => if added && !duplicate && missing == None && described.name == Some("shop")
      && Meter.series(&meter).length() == 3 && Meter.durations(&meter, "PipelineExecuted").length() == 1
      && lucky && !unlucky && outcome == Ok(7)
      && described.strategies[0].summary != extraDescribed.strategies[0].summary
      && taggedOnce && drawn == Randomizer.SCALE / 2 && scaled > 0.49 && scaled < 0.51
      && Telemetry.severityName(&Telemetry.Warning) == "Warning"
      && Telemetry.rank(&Telemetry.Error) == 4 && Telemetry.sourceName(&source) == "shop"
      && logged.contains("PipelineExecuted") && catalogued.length() == 2
      && lost == "No pipeline builder is registered for 'nope'." { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
added=true duplicate=false extra=true missing=true named=Some("shop") series=3 durations=1 chance=true/false outcome=Ok(7) keyed=true tagged=true drawn=true/true names=true/true/true logged=true catalogued=2 lost=No pipeline builder is registered for 'nope'.
```

The duplicate registration changes nothing, the missing key answers `None`, and the shared
pipeline carries its name into every description. The builder reads its key from
`BuilderContext`, so each pipeline's retry delay — and its description — differs by tenant.
`Registry.keys` lists every registered key, and a miss explains itself through `Registry.explain`.
`Meter.enriched` tags every series it counts, `fraction` and `unit` read a randomizer in whole
and fractional parts against `SCALE`, and `severityName`, `rank`, and `sourceName` render the
pieces `Log.format` joins into one line per event.

## Events a listener hears

`Constants.Events` names every event the package reports. A meter series starts with one of these
names, so this is also the vocabulary for reading `series` and `durations`:

| When | Event |
| --- | --- |
| An execution starts, an attempt runs, an execution finishes | `PipelineExecuting`, `ExecutionAttempt`, `PipelineExecuted` |
| A retry waits | `OnRetry` |
| A circuit opens, closes, admits its probe | `OnCircuitOpened`, `OnCircuitClosed`, `OnCircuitHalfOpened` |
| A fallback substitutes, a hedge starts, a timeout cancels, a limiter refuses | `OnFallback`, `OnHedging`, `OnTimeout`, `OnRateLimiterRejected` |
| Chaos injects | `Chaos.OnFault`, `Chaos.OnOutcome`, `Chaos.OnLatency`, `Chaos.OnBehavior` | Three series count the one execution because
the retry strategy reports its attempt alongside the pipeline's start and finish.

## Related

- [Circuit Breaking](Circuit-Breaking)
- [Rate Limiting](Rate-Limiting)
- [Reference Index](Reference-Index)
