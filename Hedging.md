<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Hedging

Hedging races extra attempts against a slow one. The first attempt starts at once; each further attempt starts after `delay` milliseconds, until `maxHedgedAttempts` attempts are running. The first unhandled outcome wins; without one, the last outcome to arrive is answered. Losing attempts are cancelled and joined, so no thread outlives the call:

```pudu
module Ex07Hedging

import Std.Io as Io
import Std.Sync as Sync
import PuduLangResilience.Context as Context
import PuduLangResilience.Hedging as Hedging
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience as Resilience

export fn main() -> Int {
  let pipeline = match Pipeline.build([Hedging.strategy(Hedging.Options{..Hedging.defaults(),
      maxHedgedAttempts: 2, delay: 50})]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let replicas = Sync.counter(0)
  let answer = Pipeline.execute(&pipeline, fn(context: Context.Context) -> Resilience.Outcome[Str, Str] {
      let replica = match Sync.increment(&replicas, 1) { case Ok(n) => n case Err(_) => 0 }
      if replica == 1 { Context.pause(&context, 5000) ? }
      Ok("replica " + show(replica))
    })
  let line = "answered by " + Resilience.summarize(&answer)
  match Io.writeLine(line) {
    case Ok(_) => if answer == Ok("replica 2") { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
answered by Ok("replica 2")
```

The first replica pauses for five seconds, so after 50 ms the hedge starts the second replica, which answers at once and wins. The loser is cancelled through its context and waited for before the pipeline answers. A delay of 0 starts every attempt together; `Hedging.WAIT_FOR_OUTCOME` starts the next attempt only after a handled outcome arrives.

`actionGenerator` builds each hedged attempt's callback from its attempt number, `delayGenerator` chooses each wait, and `onHedging` hears every attempt that starts. The default predicate hedges handled failures; narrow it with `Predicate.timeouts` to hedge only slow calls.

## Related

- [Timeout And Fallback](Timeout-And-Fallback)
- [Chaos Testing](Chaos-Testing)
- [Registry And Telemetry](Registry-And-Telemetry)
