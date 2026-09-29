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

## Generated attempts and waits

`actionGenerator` builds each hedged attempt's callback from its attempt number, `delayGenerator`
chooses each wait from the attempt, and `onHedging` hears every attempt that starts.
`Hedging.WAIT_FOR_OUTCOME` starts the next attempt only after a handled outcome arrives instead of
after a delay:

```pudu
module Ex14Hedging

import Std.Io as Io
import Std.Sync as Sync
import PuduLangResilience.Context as Context
import PuduLangResilience.Hedging as Hedging
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience as Resilience
import PuduLangResilience.Strategy as Strategy

export fn main() -> Int {
  let heard = Sync.counter(0)
  let started: Sync.Cell[Int] = Sync.cell(0)
  let raced = match Pipeline.build([Hedging.strategy(Hedging.Options{..Hedging.defaults(),
      maxHedgedAttempts: 1,
      delayGenerator: Some(fn(_args: Hedging.DelayArguments) -> Int { 10 }),
      actionGenerator: Some(fn(action: Hedging.Action[Str, Str]) -> Option[Strategy.Callback[Str, Str]] {
        if action.attempt >= 1 {
          Some(fn(_context: Context.Context) -> Resilience.Outcome[Str, Str] { Ok("hedged") })
        } else {
          None
        }
      }),
      onHedging: Some(fn(hedged: Hedging.Hedged) -> () {
        let _n = Sync.increment(&heard, 1)
        let _kept = Sync.set(&started, hedged.attempt)
      })})]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let winner = Pipeline.execute(&raced, fn(context: Context.Context) -> Resilience.Outcome[Str, Str] {
      Context.pause(&context, 5000) ?
      Ok("primary")
    })
  let heardHedges = match Sync.increment(&heard, 0) { case Ok(n) => n case Err(_) => 0 }
  let firstHedge = match Sync.get(&started) { case Ok(n) => n case Err(_) => 0 }
  let tries = Sync.counter(0)
  let patient = match Pipeline.build([Hedging.strategy(Hedging.Options{..Hedging.defaults(),
      maxHedgedAttempts: 1, delay: Hedging.WAIT_FOR_OUTCOME})]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let waited = Pipeline.execute(&patient, fn(_context: Context.Context) -> Resilience.Outcome[Str, Str] {
      let made = match Sync.increment(&tries, 1) { case Ok(n) => n case Err(_) => 0 }
      if made < 2 { Resilience.raise("flaky") } else { Ok("second") }
    })
  let made = match Sync.increment(&tries, 0) { case Ok(n) => n case Err(_) => 0 }
  let line = "winner=" + Resilience.summarize(&winner) + " heard=" + show(heardHedges)
    + " hedgeAt=" + show(firstHedge)
    + " waited=" + Resilience.summarize(&waited) + " tries=" + show(made)
  match Io.writeLine(line) {
    case Ok(_) => if winner == Ok("hedged") && heardHedges == 1 && firstHedge == 1
      && waited == Ok("second") && made == 2 { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
winner=Ok("hedged") heard=1 hedgeAt=1 waited=Ok("second") tries=2
```

The generated second attempt answers while the slow primary is still waiting, and the hook hears
exactly one hedge — attempt number one, the first after the primary. With `WAIT_FOR_OUTCOME`, the first attempt's handled failure starts the second
attempt, which succeeds: two tries, one winner.

## Related

- [Timeout And Fallback](Timeout-And-Fallback)
- [Chaos Testing](Chaos-Testing)
- [Registry And Telemetry](Registry-And-Telemetry)
