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

## Related

- [Home](Home)
- [Worked Programs](Worked-Programs)
