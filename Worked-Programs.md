<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Worked Programs

Every chapter's program in one place. Each module below is complete: save it as `src/<Name>.pudu` in a project with `@chrismichaelps/pudu-lang-resilience@0.1.0` installed, then `pudu check` and `pudu run` it. All seventeen were verified against 0.1.0.

| Program | Chapter | What it shows |
| --- | --- | --- |
| `Ex01First` | [Getting Started](Getting-Started) | First pipeline, outcome shape |
| `Ex02Pipelines` | [Pipelines And Strategies](Pipelines-And-Strategies) | Composition, validation, predicates, context |
| `Ex03Retry` | [Retry](Retry) | Backoff, generated delays, retry hooks |
| `Ex04Circuit` | [Circuit Breaking](Circuit-Breaking) | Open circuit, half-open probe, recovery |
| `Ex05Timeout` | [Timeout And Fallback](Timeout-And-Fallback) | Cooperative timeout, cached fallback |
| `Ex06Limits` | [Rate Limiting](Rate-Limiting) | Token bucket, rejection, refill |
| `Ex07Hedging` | [Hedging](Hedging) | Hedged replica beating a slow one |
| `Ex08Chaos` | [Chaos Testing](Chaos-Testing) | Injected faults absorbed by a retry |
| `Ex09Registry` | [Registry And Telemetry](Registry-And-Telemetry) | Named pipelines, meter, reload |
| `Ex10Predicates` | [Pipelines And Strategies](Pipelines-And-Strategies) | Predicate family, outcome helpers, computed fallback |
| `Ex11Context` | [Pipelines And Strategies](Pipelines-And-Strategies) | Custom layers, typed keys, fork, cancellation |
| `Ex12Breaker` | [Circuit Breaking](Circuit-Breaking) | Manual isolation, generated breaks, transition hooks |
| `Ex13Limits` | [Rate Limiting](Rate-Limiting) | Limiter options, direct leases, partitions, refill |
| `Ex14Hedging` | [Hedging](Hedging) | Generated attempts, generated waits, outcome waits |
| `Ex15Chaos` | [Chaos Testing](Chaos-Testing) | Every injection shape and weighted choice |
| `Ex16Observe` | [Registry And Telemetry](Registry-And-Telemetry) | Registry options, meter series, fixed chance |
| `Ex17Guards` | [Timeout And Fallback](Timeout-And-Fallback) | Generated allowances, unlimited retries |

Run one:

```sh
pudu check src/Ex04Circuit.pudu
pudu run src/Ex04Circuit.pudu
```

```
while open: The circuit is open; it may be tried again in 1000 ms.
after the break: Ok(200), state Some(Closed)
```

## Related

- [Home](Home)
- [Reference Index](Reference-Index)
