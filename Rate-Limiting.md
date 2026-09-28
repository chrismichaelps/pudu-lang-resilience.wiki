<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Rate Limiting

A rate limiter admits executions only while permits last. `RateLimiter.using` spends from any `Limiter`; `RateLimiter.concurrency` builds a private concurrency limiter of `permitLimit` permits and a queue of `queueLimit`; `RateLimiter.partitioned` picks the limiter from the execution's context. A rejected execution answers `RateLimited` with the wait before a retry when it is known:

```pudu
module Ex06Limits

import Std.Io as Io
import PuduLangResilience.Clock as Clock
import PuduLangResilience.Context as Context
import PuduLangResilience.Limiter.TokenBucket as TokenBucket
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.RateLimiter as RateLimiter
import PuduLangResilience as Resilience

export fn main() -> Int {
  let clock = Clock.manual(0)
  let bucket = match TokenBucket.create(&TokenBucket.Options{..TokenBucket.defaults(),
      tokenLimit: 3, tokensPerPeriod: 3, replenishmentPeriod: 1000, clock: Clock.ofManual(&clock)}) {
    case Ok(found) => found
    case Err(problems) => panic(problems.join("; "))
  }
  let pipeline = match Pipeline.build([RateLimiter.strategy(RateLimiter.using(bucket))]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let request = fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(1) }
  var admitted = 0
  for _call in [1, 2, 3, 4] {
    if Pipeline.execute(&pipeline, request) == Ok(1) { admitted = admitted + 1 }
  }
  Clock.advance(&clock, 1000)
  let refilled = Pipeline.execute(&pipeline, request)
  let line = "admitted=" + show(admitted) + " refilled=" + Resilience.summarize(&refilled)
  match Io.writeLine(line) {
    case Ok(_) => if admitted == 3 && refilled == Ok(1) { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
admitted=3 refilled=Ok(1)
```

Three tokens admit three executions; the fourth is rejected. Advancing the manual clock by the replenishment period refills the bucket and the next execution passes. Every lease answers `Granted`, `Denied` with an optional retry hint, or `Abandoned` when the token fired while waiting; `Limiter.release` hands a concurrency permit back.

Limiters stand on their own under `Limiter`: `Limiter.Concurrency`, `Limiter.TokenBucket`, `Limiter.FixedWindow`, `Limiter.SlidingWindow`, `Limiter.Partitioned`, and `Limiter.chain`. Each queues requests up to `queueLimit` permits, oldest or newest first, and `onRejected` hears the retry hint of every refusal.

## Related

- [Timeout And Fallback](Timeout-And-Fallback)
- [Hedging](Hedging)
- [Registry And Telemetry](Registry-And-Telemetry)
