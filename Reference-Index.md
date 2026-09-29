<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Reference Index

Every module in `@chrismichaelps/pudu-lang-resilience@0.1.0`, with its chapter.

| Module | Purpose | Chapter |
| --- | --- | --- |
| `PuduLangResilience` | Outcome, failure, summarize | [Getting Started](Getting-Started) |
| `PuduLangResilience.Pipeline` | Compose, run, nest, describe pipelines | [Pipelines And Strategies](Pipelines-And-Strategies) |
| `PuduLangResilience.Strategy` | One layer, custom layers, runtime | [Pipelines And Strategies](Pipelines-And-Strategies) |
| `PuduLangResilience.Context` | Operation key, token, typed properties | [Pipelines And Strategies](Pipelines-And-Strategies) |
| `PuduLangResilience.Predicate` | Which outcomes a strategy handles | [Pipelines And Strategies](Pipelines-And-Strategies) |
| `PuduLangResilience.Retry` | Retry with backoff, jitter, generated delays | [Retry](Retry) |
| `PuduLangResilience.CircuitBreaker` | Rolling health windows, probe, isolation | [Circuit Breaking](Circuit-Breaking) |
| `PuduLangResilience.Timeout` | Cancel slow executions | [Timeout And Fallback](Timeout-And-Fallback) |
| `PuduLangResilience.Fallback` | Substitute outcomes for handled ones | [Timeout And Fallback](Timeout-And-Fallback) |
| `PuduLangResilience.RateLimiter` | Admit executions while permits last | [Rate Limiting](Rate-Limiting) |
| `PuduLangResilience.Limiter` | Leases, grants, chains | [Rate Limiting](Rate-Limiting) |
| `PuduLangResilience.Limiter.Concurrency` | Concurrency permits and queues | [Rate Limiting](Rate-Limiting) |
| `PuduLangResilience.Limiter.TokenBucket` | Token buckets and refills | [Rate Limiting](Rate-Limiting) |
| `PuduLangResilience.Limiter.FixedWindow` | Fixed-window permits | [Rate Limiting](Rate-Limiting) |
| `PuduLangResilience.Limiter.SlidingWindow` | Sliding-window permits | [Rate Limiting](Rate-Limiting) |
| `PuduLangResilience.Limiter.Partitioned` | Per-partition limiters | [Rate Limiting](Rate-Limiting) |
| `PuduLangResilience.Hedging` | Race extra attempts against slow ones | [Hedging](Hedging) |
| `PuduLangResilience.Chaos` | Injection rates and switches | [Chaos Testing](Chaos-Testing) |
| `PuduLangResilience.Chaos.Fault` | Inject failures | [Chaos Testing](Chaos-Testing) |
| `PuduLangResilience.Chaos.Outcome` | Inject outcomes | [Chaos Testing](Chaos-Testing) |
| `PuduLangResilience.Chaos.Latency` | Inject delays | [Chaos Testing](Chaos-Testing) |
| `PuduLangResilience.Chaos.Behavior` | Inject actions | [Chaos Testing](Chaos-Testing) |
| `PuduLangResilience.Chaos.Weighted` | Weighted fault and outcome choice | [Chaos Testing](Chaos-Testing) |
| `PuduLangResilience.Registry` | Named pipelines with reload | [Registry And Telemetry](Registry-And-Telemetry) |
| `PuduLangResilience.Telemetry` | Events, listeners, severities | [Registry And Telemetry](Registry-And-Telemetry) |
| `PuduLangResilience.Telemetry.Meter` | Counters and durations | [Registry And Telemetry](Registry-And-Telemetry) |
| `PuduLangResilience.Telemetry.Log` | One-line logs | [Registry And Telemetry](Registry-And-Telemetry) |
| `PuduLangResilience.Clock` | System and manual clocks | [Registry And Telemetry](Registry-And-Telemetry) |
| `PuduLangResilience.Randomizer` | System, seeded, and fixed chance | [Registry And Telemetry](Registry-And-Telemetry) |

Full function signatures carry `///` documentation for the language server; hover any name in an editor to read it. The per-module design notes live in the repository `wiki/src` mirrors.

## Key functions by chapter

| Function | Chapter |
| --- | --- |
| `Pipeline.build`, `Pipeline.execute`, `Pipeline.run`, `Resilience.summarize` | [Getting Started](Getting-Started) |
| `Pipeline.buildWith`, `Pipeline.executeWith`, `Pipeline.runWith`, `Pipeline.asStrategy`, `Pipeline.describe`, `Pipeline.explain`, `Pipeline.empty` | [Pipelines And Strategies](Pipelines-And-Strategies) |
| `Predicate.failures`, `Predicate.never`, `Predicate.anyOf`, `Predicate.handles`, `Predicate.raised`, `Predicate.anyRaised`, `Predicate.results`, `Predicate.result`, `Predicate.timeouts`, `Predicate.brokenCircuits`, `Predicate.rateLimited` | [Pipelines And Strategies](Pipelines-And-Strategies) |
| `Resilience.succeed`, `Resilience.raise`, `Resilience.lift`, `Resilience.raised`, `Resilience.isCancellation`, `Resilience.isRejection`, `Resilience.describe` | [Pipelines And Strategies](Pipelines-And-Strategies) |
| `Strategy.custom`, `Strategy.standalone`, `Context.create`, `Context.keyed`, `Context.cancellable`, `Context.withToken`, `Context.key`, `Context.textKey`, `Context.intKey`, `Context.boolKey`, `Context.set`, `Context.get`, `Context.getOr`, `Context.has`, `Context.remove`, `Context.names`, `Context.fork`, `Context.adopt`, `Context.cancel`, `Context.stopped`, `Context.check`, `Context.pause` | [Pipelines And Strategies](Pipelines-And-Strategies) |
| `Retry.strategy`, `Retry.defaults`, `Retry.validate`, `Retry.UNLIMITED` | [Retry](Retry) |
| `CircuitBreaker.strategy`, `CircuitBreaker.stateProvider`, `CircuitBreaker.state` | [Circuit Breaking](Circuit-Breaking) |
| `CircuitBreaker.manualControl`, `CircuitBreaker.isolate`, `CircuitBreaker.close`, `CircuitBreaker.isIsolated`, `CircuitBreaker.lastHandled`, `CircuitBreaker.breakDurationGenerator`, `CircuitBreaker.onOpened`, `CircuitBreaker.onClosed`, `CircuitBreaker.onHalfOpened` | [Circuit Breaking](Circuit-Breaking) |
| `Timeout.strategy`, `Timeout.after`, `Timeout.generator`, `Timeout.onTimeout`, `Fallback.strategy`, `Fallback.withValue`, `Fallback.action`, `Fallback.onFallback` | [Timeout And Fallback](Timeout-And-Fallback) |
| `RateLimiter.strategy`, `RateLimiter.using`, `RateLimiter.concurrency`, `RateLimiter.partitioned`, `Limiter.acquire`, `Limiter.attempt`, `Limiter.isGranted`, `Limiter.release`, `Limiter.chain`, `Limiter.replenish`, `Limiter.statistics`, `Limiter.refused`, `Limiter.granted` | [Rate Limiting](Rate-Limiting) |
| `Hedging.strategy`, `Hedging.WAIT_FOR_OUTCOME`, `Hedging.actionGenerator`, `Hedging.delayGenerator`, `Hedging.onHedging`, `Hedging.Action`, `Hedging.DelayArguments`, `Hedging.Hedged` | [Hedging](Hedging) |
| `Chaos.atRate`, `Chaos.always`, `Chaos.shouldInject`, `Chaos.Fault.injecting`, `Chaos.Outcome.injecting`, `Chaos.Latency.injecting`, `Chaos.Behavior.injecting`, `Chaos.Weighted.choose`, `Clock.sleeps` | [Chaos Testing](Chaos-Testing) |
| `Registry.create`, `Registry.tryAddBuilder`, `Registry.get`, `Registry.reload`, `Registry.keys`, `Registry.explain` | [Registry And Telemetry](Registry-And-Telemetry) |
| `Registry.createWith`, `Registry.getOrAdd`, `Registry.tryGet`, `Meter.create`, `Meter.enriched`, `Meter.listener`, `Meter.count`, `Meter.series`, `Meter.durations`, `Log.listener`, `Log.format`, `Randomizer.fixed`, `Randomizer.fraction`, `Randomizer.unit`, `Randomizer.chance`, `Telemetry.severityName`, `Telemetry.rank`, `Telemetry.sourceName` | [Registry And Telemetry](Registry-And-Telemetry) |

## Core types

| Type | Shape |
| --- | --- |
| `Failure` | `Raised(E)`, `TimedOut(Int)`, `BrokenCircuit(Int)`, `IsolatedCircuit`, `RateLimited(Option[Int])`, `Cancelled(Str)`, `Crashed(Str)` |
| `Outcome[T, E]` | `Result[T, Failure[E]]` |
| `Pipeline` | `name`, `instance`, `strategies`, `clock`, `telemetry`, `run` |
| `Strategy` | `name`, `kind`, `summary`, `problems`, `attach`, `execute` |
| `Runtime` | `clock`, `randomizer`, `telemetry` |
| `Context` | `operationKey`, `token`, typed `properties` |
| `Context.Key[T]` | `name`, `encode`, `decode` |
| `Predicate` | `fn(Arguments[T, E]) -> Bool` over `outcome`, `context`, `attempt` |
| `Registry` | `options`, shared `entries` |
| `RegistryError` | `NotFound(Str)`, `Invalid(Str, Pipeline.Invalid)` |
| `Registry.BuilderContext` | `key`, `builderName`, `instanceName` |
| `Limiter.Limiter` | `acquire`, `attempt`, `statistics`, `replenish` |
| `Limiter.Lease` | `grant`, `release` |
| `Limiter.Grant` | `Granted`, `Denied(Option[Int])`, `Abandoned(Str)` |
| `Limiter.Statistics` | `available`, `queued`, `failed`, `succeeded` |
| `Limiter.QueueOrder` | `OldestFirst`, `NewestFirst` |
| `Limiter.Partitioned.Partition` | `key`, `create` |
| `Chaos.Injection` | `rate`, `rateGenerator`, `enabled`, `enabledGenerator` |
| `Clock.Clock` | `now`, `sleep` through system or manual time |
| `Clock.Manual` | shared `time` and recorded `sleeps` |
| `Randomizer` | `draw` over system, seeded, or fixed chance |
| `Telemetry.Severity` | `Silent`, `Debug`, `Information`, `Warning`, `Error`, `Critical` |
| `Telemetry.Event` | `name`, `severity`, `source`, operation, outcome, detail |
| `Telemetry.Listener` | `fn(Event) -> ()` |
| `Telemetry.Reporter` | `source`, `emit` |
| `Telemetry.Meter` | shared `counts`, `durations`, `enrich` |
| `Retry.Retrying` | `outcome`, `context`, `attempt`, `delay`, `duration` |
| `CircuitBreaker.Closing` | `context`, `outcome`, `manual` |
| `Pipeline.Invalid` | `problems` |
| `Pipeline.Descriptor` | `name`, `instance`, `strategies` |
| `Pipeline.Described` | `name`, `kind`, `summary` |
| `Strategy.Callback` | `fn(Context) -> Outcome` |
| `Strategy.Execute` | `fn(Runtime, Context, Callback) -> Outcome` |
| `CircuitBreaker.Opening` | `context`, `outcome`, `breakDuration`, `manual` |
| `Hedging.Hedged` | `primaryContext`, `actionContext`, `attempt` |
| `Timeout.Elapsed` | `context`, `timeout` |
| `RateLimiter.Rejected` | `context`, `retryAfter` |

`Domain`, `Utils`, `Constants`, `Limiter.Engine`, and `Hedging.Attempts` are implementation layers:
pure algorithms and shared machinery with no effects of their own. Strategies reach time, chance,
and telemetry only through the `Strategy.Runtime` the pipeline lends them.

## Related

- [Home](Home)
- [Worked Programs](Worked-Programs)
