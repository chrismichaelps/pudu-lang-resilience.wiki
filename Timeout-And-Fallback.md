<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Timeout And Fallback

Timeout cancels a callback that outlives its allowance; fallback substitutes an outcome for a handled one. Cancellation is cooperative: the callback waits with `Context.pause` and checkpoints with `Context.check`, and a timeout only reports `TimedOut` when the callback actually stopped for the timeout's own token:

```pudu
module Ex05Timeout

import Std.Io as Io
import PuduLangResilience.Context as Context
import PuduLangResilience.Fallback as Fallback
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience as Resilience
import PuduLangResilience.Timeout as Timeout

export fn main() -> Int {
  let pipeline = match Pipeline.build([
      Fallback.strategy(Fallback.withValue("cached")),
      Timeout.strategy(Timeout.after(50))
    ]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let slow = fn(context: Context.Context) -> Resilience.Outcome[Str, Str] {
    Context.pause(&context, 5000) ?
    Ok("live")
  }
  let timedOut = Pipeline.execute(&pipeline, slow)
  let quick = Pipeline.execute(&pipeline, fn(_context: Context.Context) -> Resilience.Outcome[Str, Str] { Ok("live") })
  let line = "slow=" + Resilience.summarize(&timedOut) + " quick=" + Resilience.summarize(&quick)
  match Io.writeLine(line) {
    case Ok(_) => if timedOut == Ok("cached") && quick == Ok("live") { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
slow=Ok("cached") quick=Ok("live")
```

The slow callback pauses for five seconds, so the 50 ms timeout stops it and the pipeline answers `TimedOut(50)`; the outer fallback handles every failure except a cancellation and substitutes `Ok("cached")`. The quick callback answers before its allowance and passes through untouched. A callback that ignores its token keeps its value even past the timeout.

`Timeout.after` fixes the allowance; `generator` chooses it per execution and `onTimeout` hears the elapsed value. `Fallback.withValue` substitutes one value; an explicit `action` computes the substitute from the handled outcome, and `shouldHandle` narrows which outcomes it replaces.

## Related

- [Pipelines And Strategies](Pipelines-And-Strategies)
- [Rate Limiting](Rate-Limiting)
- [Hedging](Hedging)
