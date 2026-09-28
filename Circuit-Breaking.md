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

## Related

- [Retry](Retry)
- [Timeout And Fallback](Timeout-And-Fallback)
- [Registry And Telemetry](Registry-And-Telemetry)
