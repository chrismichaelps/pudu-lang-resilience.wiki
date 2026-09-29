<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Retry

Retry runs the callback again after a handled outcome. The delay grows with the attempt: `Constant` waits the same `delay` every time, `Linear` multiplies it by the attempt, and `Exponential` doubles it. `maxDelay` caps the wait, `useJitter` spreads it, and `delayGenerator` chooses it per attempt. `Retry.UNLIMITED` retries without counting:

```pudu
module Ex03Retry

import Std.Io as Io
import Std.Sync as Sync
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.Predicate as Predicate
import PuduLangResilience as Resilience
import PuduLangResilience.Retry as Retry

export fn main() -> Int {
  let attempts = Sync.counter(0)
  let retries = Sync.counter(0)
  let waitsCell: Sync.Cell[Array[Int]] = Sync.cell([])
  let options = Retry.Options{..Retry.defaults(),
    maxRetryAttempts: 3,
    backoff: Retry.Exponential,
    delay: 10,
    maxDelay: Some(50),
    useJitter: false,
    delayGenerator: Some(fn(_given: Predicate.Arguments[Str, Str]) -> Option[Int] { Some(5) }),
    onRetry: Some(fn(retrying: Retry.Retrying[Str, Str]) -> () {
      let _n = Sync.increment(&retries, 1)
      let held = match Sync.get(&waitsCell) { case Ok(list) => list case Err(_) => [] }
      let _kept = Sync.set(&waitsCell, held.push(retrying.delay))
    })}
  let pipeline = match Pipeline.build([Retry.strategy(options)]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let outcome = Pipeline.run(&pipeline, fn(_context: Context.Context) -> Result[Str, Str] {
      let made = match Sync.increment(&attempts, 1) { case Ok(n) => n case Err(_) => 0 }
      if made < 3 { Err("reset") } else { Ok("ready") }
    })
  let made = match Sync.increment(&attempts, 0) { case Ok(n) => n case Err(_) => 0 }
  let heard = match Sync.increment(&retries, 0) { case Ok(n) => n case Err(_) => 0 }
  let waits = match Sync.get(&waitsCell) { case Ok(list) => list case Err(_) => [] }
  let line = "attempts=" + show(made) + " retries=" + show(heard) + " waits=" + show(waits)
    + " outcome=" + Resilience.summarize(&outcome)
  match Io.writeLine(line) {
    case Ok(_) => if outcome == Ok("ready") && made == 3 && heard == 2 && waits == [5, 5] { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
attempts=3 retries=2 waits=[5, 5] outcome=Ok("ready")
```

The callback runs three times: two failures, then `Ok("ready")`. `onRetry` hears about the two waits with the failed outcome, the attempt number, and the chosen delay — the `Retrying` record carries all five, and here both waits are the generated 5 ms. A `delayGenerator` that answers `Some(5)` fixes every wait at 5 ms; one that answers `None` falls back to the backoff formula. The default predicate handles every failure except a cancellation, so pass `Predicate.timeouts` or `Predicate.rateLimited` to retry only those.

## Related

- [Pipelines And Strategies](Pipelines-And-Strategies)
- [Circuit Breaking](Circuit-Breaking)
- [Chaos Testing](Chaos-Testing)
