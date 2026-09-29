<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Circuit Breaking

A circuit breaker stops calling a dependency that keeps failing. It watches a rolling window — `failureRatio` of at least `minimumThroughput` executions inside `samplingDuration` — and opens for `breakDuration`. One probe is admitted after the break; success closes the circuit, failure opens it again:

```pudu
module Ex04Circuit

import Std.Io as Io
import PuduLangResilience.CircuitBreaker as CircuitBreaker
import PuduLangResilience.Clock as Clock
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience as Resilience

export fn main() -> Int {
  let clock = Clock.manual(0)
  let provider = CircuitBreaker.stateProvider()
  let options = CircuitBreaker.Options{..CircuitBreaker.defaults(),
    failureRatio: 0.5d, minimumThroughput: 2, samplingDuration: 10000,
    breakDuration: 1000, stateProvider: Some(provider)}
  let settings = Pipeline.Options{..Pipeline.defaults(), clock: Clock.ofManual(&clock)}
  let pipeline = match Pipeline.buildWith(&settings, [CircuitBreaker.strategy(options)]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let failing = fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Resilience.raise("service unavailable") }
  let _first = Pipeline.execute(&pipeline, failing)
  let _second = Pipeline.execute(&pipeline, failing)
  let rejected = Pipeline.execute(&pipeline, failing)
  let _open = Io.writeLine("while open: " + Resilience.summarize(&rejected))
  Clock.advance(&clock, 1000)
  let probe = Pipeline.execute(&pipeline, fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(200) })
  let line = "after the break: " + Resilience.summarize(&probe) + ", state " + show(CircuitBreaker.state(&provider))
  match Io.writeLine(line) {
    case Ok(_) => if CircuitBreaker.state(&provider) == Some(CircuitBreaker.Closed) { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
while open: The circuit is open; it may be tried again in 1000 ms.
after the break: Ok(200), state Some(Closed)
```

Two failures at a ratio of 1.0 open the circuit, so the third call is rejected with `BrokenCircuit(1000)` without running the callback. Advancing the manual clock by the break duration admits the probe, and its success closes the circuit. `CircuitBreaker.state` reads `Closed`, `Open`, `HalfOpen`, or `Isolated` through the provider; `lastHandled` names the last outcome the circuit counted.

`breakDurationGenerator` chooses the break from the measured failure rate, `manualControl` isolates and closes the circuit by hand with `isolate` and `close`, and `onOpened`, `onClosed`, and `onHalfOpened` hear about each transition.

## Manual control and transition hooks

`CircuitBreaker.manualControl` isolates a circuit by hand: `isolate` admits nothing until `close`
releases it, and `isIsolated` reports the switch. `breakDurationGenerator` chooses each break from
the measured failure rate, and `onOpened`, `onClosed`, and `onHalfOpened` hear about every
transition. `state` reads the circuit through its provider and `lastHandled` names the outcome
that opened it:

```pudu
module Ex12Breaker

import Std.Io as Io
import Std.Sync as Sync
import PuduLangResilience.CircuitBreaker as CircuitBreaker
import PuduLangResilience.Clock as Clock
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience as Resilience

export fn main() -> Int {
  let clock = Clock.manual(0)
  let control = CircuitBreaker.manualControl()
  let provider = CircuitBreaker.stateProvider()
  let events = Sync.counter(0)
  let closed = Sync.counter(0)
  let probed = Sync.counter(0)
  let breakMs: Sync.Cell[Int] = Sync.cell(0)
  let note = fn(info: CircuitBreaker.Opening[Int, Str]) -> () {
    let _n = Sync.increment(&events, 1)
    let _kept = Sync.set(&breakMs, info.breakDuration)
  }
  let options = CircuitBreaker.Options{..CircuitBreaker.defaults(),
    failureRatio: 0.5d, minimumThroughput: 2, samplingDuration: 10000, breakDuration: 1000,
    breakDurationGenerator: Some(fn(_given: CircuitBreaker.BreakArguments) -> Int { 1000 }),
    manualControl: Some(control), stateProvider: Some(provider),
    onOpened: Some(note),
    onClosed: Some(fn(_info: CircuitBreaker.Closing[Int, Str]) -> () {
      let _n = Sync.increment(&closed, 1)
    }),
    onHalfOpened: Some(fn(_context: Context.Context) -> () {
      let _n = Sync.increment(&probed, 1)
    })}
  let settings = Pipeline.Options{..Pipeline.defaults(), clock: Clock.ofManual(&clock)}
  let pipeline = match Pipeline.buildWith(&settings, [CircuitBreaker.strategy(options)]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  CircuitBreaker.isolate(&control)
  let held = Pipeline.execute(&pipeline, fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(1) })
  let manually = CircuitBreaker.isIsolated(&control)
  CircuitBreaker.close(&control)
  let failing = fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Resilience.raise("down") }
  let _first = Pipeline.execute(&pipeline, failing)
  let _second = Pipeline.execute(&pipeline, failing)
  let opened = CircuitBreaker.state(&provider)
  let last = CircuitBreaker.lastHandled(&provider)
  Clock.advance(&clock, 1000)
  let probe = Pipeline.execute(&pipeline, fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(200) })
  let openedMs = match Sync.get(&breakMs) { case Ok(ms) => ms case Err(_) => 0 }
  let shut = match Sync.increment(&closed, 0) { case Ok(n) => n case Err(_) => 0 }
  let half = match Sync.increment(&probed, 0) { case Ok(n) => n case Err(_) => 0 }
  let line = "isolated=" + Resilience.summarize(&held) + "/" + show(manually)
    + " state=" + show(opened) + " last=" + show(last)
    + " recovered=" + Resilience.summarize(&probe) + "/" + show(CircuitBreaker.state(&provider))
    + " hooks=" + show(openedMs) + "/" + show(half) + "/" + show(shut)
  match Io.writeLine(line) {
    case Ok(_) => if held == Err(Resilience.IsolatedCircuit) && manually
      && opened == Some(CircuitBreaker.Open) && probe == Ok(200)
      && CircuitBreaker.state(&provider) == Some(CircuitBreaker.Closed)
      && openedMs == 1000 && half == 1 && shut == 2 { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
isolated=The circuit is isolated and admits no execution./true state=Some(Open) last=Some("The operation failed: \"down\"") recovered=Ok(200)/Some(Closed) hooks=1000/1/2
```

Isolation rejects without running the callback. After release, two failures at a ratio of 1.0 open
the circuit for the generated 1000 ms, and the provider names the handled outcome. Advancing past
the break admits the probe: the half-open hook fires once and the probe's success closes the
circuit. Closing by hand fires the close hook too, so it counts twice here — once for the manual
release and once for the recovery.

## Related

- [Retry](Retry)
- [Timeout And Fallback](Timeout-And-Fallback)
- [Registry And Telemetry](Registry-And-Telemetry)
