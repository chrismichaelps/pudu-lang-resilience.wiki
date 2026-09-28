<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Pipelines And Strategies

Three functions build most pipelines. `Pipeline.build` composes strategies outermost first. `Pipeline.execute` runs a callback that already answers an `Outcome`; `Pipeline.run` runs one that answers a plain `Result` and lifts its error into `Raised`. `Pipeline.describe` names every layer of a built pipeline:

```pudu
module Ex02Pipelines

import Std.Io as Io
import PuduLangResilience.Context as Context
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.Predicate as Predicate
import PuduLangResilience as Resilience
import PuduLangResilience.Retry as Retry
import PuduLangResilience.Strategy as Strategy
import PuduLangResilience.Timeout as Timeout

fn innerPipeline() -> Pipeline.Pipeline[Str, Str] {
  match Pipeline.build([Timeout.strategy(Timeout.after(500))]) {
    case Ok(pipeline) => pipeline
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
}

export fn main() -> Int {
  let inner = innerPipeline()
  let built = Pipeline.build([
      Retry.strategy(Retry.Options{..Retry.defaults(), name: Some("retries"), maxRetryAttempts: 2, delay: 10}),
      Pipeline.asStrategy(&inner)
    ])
  let pipeline = match built {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let described = Pipeline.describe(&pipeline)
  let broken = Pipeline.build([Retry.strategy(Retry.Options{..Retry.defaults(), maxRetryAttempts: 0})])
  let problems = match broken {
    case Ok(_) => 0
    case Err(invalid) => invalid.problems.length()
  }
  let tenant = Context.textKey("tenant")
  let context = Context.keyed("order-7")
  Context.set(&context, &tenant, "acme")
  let outcome = Pipeline.runWith(&pipeline, context, fn(_context: Context.Context) -> Result[Str, Str] { Err("flaky") })
  let handled = Predicate.handles(&Predicate.failures[Str, Str](), &Predicate.arguments(outcome, Context.create(), 0))
  let line = "layers=" + show(described.strategies.length())
    + " problems=" + show(problems)
    + " handled=" + show(handled)
    + " tenant=" + show(Context.get(&context, &tenant))
    + " summary=" + Resilience.summarize(&outcome)
  match Io.writeLine(line) {
    case Ok(_) => if described.strategies.length() == 2 && problems == 1 && handled { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
layers=2 problems=1 handled=true tenant=Some("acme") summary=The operation failed: "flaky"
```

Four details matter here. `Pipeline.asStrategy` nests a whole pipeline as one layer, so shared policies are built once and reused. `Pipeline.build` refuses duplicate strategy names and collects every option problem; `Retry` with zero attempts contributes exactly one. `Predicate.failures` handles every failure except a cancellation; `Predicate.never` handles nothing, and `Predicate.anyOf` combines tests. `Context` carries the operation key, the cancellation token, and typed properties such as `tenant` from one layer to the next.

`Strategy.custom` builds a layer of your own from an `Execute` function; the pipeline lends it a `Runtime` with the pipeline's clock, randomizer, and telemetry. `Pipeline.empty` runs every callback once, as given.

## Related

- [Getting Started](Getting-Started)
- [Retry](Retry)
- [Timeout And Fallback](Timeout-And-Fallback)
