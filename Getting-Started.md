<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Getting Started

Install Pudu 0.1.2 or later, then create a project and add the package:

```sh
pudu init my-app
cd my-app
pudu install @chrismichaelps/pudu-lang-resilience@0.1.0
```

## A first pipeline

A pipeline is a value built from strategies. Each strategy names one policy, and the first strategy is the outermost layer. The callback answers a plain `Result`; the pipeline answers an `Outcome`, which is `Result` with the error side fixed to `Failure`:

```pudu
module Ex01First

import Std.Io as Io
import Std.Sync as Sync
import PuduLangResilience.Context as Context
import PuduLangResilience.Fallback as Fallback
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience as Resilience
import PuduLangResilience.Retry as Retry
import PuduLangResilience.Timeout as Timeout

fn pricePipeline() -> Pipeline.Pipeline[Str, Str] {
  let built = Pipeline.build([
      Fallback.strategy(Fallback.withValue("cached price")),
      Retry.strategy(Retry.Options{..Retry.defaults(), maxRetryAttempts: 3, delay: 10, backoff: Retry.Exponential, useJitter: true}),
      Timeout.strategy(Timeout.after(500))
    ])
  match built {
    case Ok(pipeline) => pipeline
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
}

export fn main() -> Int {
  let pipeline = pricePipeline()
  let calls = Sync.counter(0)
  let price = Pipeline.run(&pipeline, fn(_context: Context.Context) -> Result[Str, Str] {
      let made = match Sync.increment(&calls, 1) { case Ok(n) => n case Err(_) => 0 }
      if made < 3 { Err("connection reset") } else { Ok("42.00") }
    })
  let line = "price: " + Resilience.summarize(&price)
  match Io.writeLine(line) {
    case Ok(_) => if price == Ok("42.00") { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Check it and run it:

```sh
pudu check src/Ex01First.pudu
pudu run src/Ex01First.pudu
```

Output:

```
price: Ok("42.00")
```

The lookup fails twice with `Raised("connection reset")`, succeeds on the third call, and the pipeline answers `Ok("42.00")`. `Pipeline.build` reports every invalid option at once through `Pipeline.explain`; `Resilience.summarize` renders any outcome in one line. An exported `main` returning `Int` sets the process exit status.

## Related

- [Pipelines And Strategies](Pipelines-And-Strategies)
- [Worked Programs](Worked-Programs)
