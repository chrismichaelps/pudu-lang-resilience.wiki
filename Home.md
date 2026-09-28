<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Pudu Resilience

pudu-lang-resilience is a resilience pipelines package for Pudu, written in Pudu. You wrap a callback in layers of policy — retry, circuit breaker, timeout, fallback, hedging, rate limiting, and chaos injection — and get back one `Outcome`: the callback's value, or a `Failure` saying why there is none. Nothing is thrown; every rejection a strategy makes is a value the caller can match on.

This wiki documents the 0.1.0 API. Every program in it was checked with `pudu check` and run with `pudu run` against `@chrismichaelps/pudu-lang-resilience@0.1.0`. The versioned design notes live in the repository [`wiki/`](https://github.com/chrismichaelps/pudu-lang-resilience/tree/main/wiki) directory.

## Reading the book

The chapters follow the order in which you meet the API. New readers should begin with [Getting Started](Getting-Started), then continue through Parts I–III. The [Reference Index](Reference-Index) lists every module on one page.

### Part I — First steps

1. [Getting Started](Getting-Started)
2. [Pipelines And Strategies](Pipelines-And-Strategies)
3. [Retry](Retry)

### Part II — Guarding

4. [Circuit Breaking](Circuit-Breaking)
5. [Timeout And Fallback](Timeout-And-Fallback)
6. [Rate Limiting](Rate-Limiting)

### Part III — Beyond one call

7. [Hedging](Hedging)
8. [Chaos Testing](Chaos-Testing)
9. [Registry And Telemetry](Registry-And-Telemetry)

The [Worked Programs](Worked-Programs) appendix collects the complete modules behind every chapter, ready to run.

## Repository

- [Source](https://github.com/chrismichaelps/pudu-lang-resilience)
- [Release 0.1.0](https://github.com/chrismichaelps/pudu-lang-resilience/releases/tag/v0.1.0)
- [Pudu language](https://github.com/chrismichaelps/pudu-lang)
