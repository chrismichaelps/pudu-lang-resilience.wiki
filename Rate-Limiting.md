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

## Limiter options and the direct API

`RateLimiter.concurrency` builds a private concurrency limiter inline, `RateLimiter.partitioned`
gives each context key its own limiter, and `onRejected` hears every refusal with its retry hint.
Limiters also stand alone: `acquire` waits as the limiter allows, `attempt` never waits,
`isGranted` reads a lease, `release` hands permits back, and `chain` requires every limiter to
admit. `replenish` adds one period's permits to a hand-filled limiter, and `statistics` reports
its counts:

```pudu
module Ex13Limits

import Std.Concurrent.Cancel as Cancel
import Std.Io as Io
import Std.Sync as Sync
import PuduLangResilience.Clock as Clock
import PuduLangResilience.Context as Context
import PuduLangResilience.Limiter as Limiter
import PuduLangResilience.Limiter.Concurrency as Concurrency
import PuduLangResilience.Limiter.FixedWindow as FixedWindow
import PuduLangResilience.Limiter.Partitioned as Partitioned
import PuduLangResilience.Limiter.SlidingWindow as SlidingWindow
import PuduLangResilience.Limiter.TokenBucket as TokenBucket
import PuduLangResilience.Pipeline as Pipeline
import PuduLangResilience.RateLimiter as RateLimiter
import PuduLangResilience as Resilience

fn isRejection[T, E](outcome: &Resilience.Outcome[T, E]) -> Bool {
  match outcome {
    case Ok(_) => false
    case Err(failure) => Resilience.isRejection(&failure)
  }
}

fn limiter(options: &Concurrency.Options) -> Limiter.Limiter {
  match Concurrency.create(options) {
    case Ok(found) => found
    case Err(problems) => panic(problems.join("; "))
  }
}

export fn main() -> Int {
  let clock = Clock.manual(0)
  let token = Cancel.token()
  let fixed = match FixedWindow.create(&FixedWindow.Options{..FixedWindow.defaults(),
      permitLimit: 2, window: 1000, clock: Clock.ofManual(&clock)}) {
    case Ok(found) => found
    case Err(problems) => panic(problems.join("; "))
  }
  let first = Limiter.acquire(&fixed, 1, &token)
  let second = Limiter.attempt(&fixed, 1)
  let third = Limiter.attempt(&fixed, 1)
  let chained = Limiter.chain([fixed])
  let chainedLease = Limiter.attempt(&chained, 1)
  Limiter.release(&first)
  Limiter.release(&second)
  Limiter.release(&chainedLease)
  let sliding = match SlidingWindow.create(&SlidingWindow.Options{..SlidingWindow.defaults(),
      permitLimit: 2, window: 1000, segmentsPerWindow: 2, clock: Clock.ofManual(&clock)}) {
    case Ok(found) => found
    case Err(problems) => panic(problems.join("; "))
  }
  let slideOne = Limiter.attempt(&sliding, 1)
  let slideTwo = Limiter.attempt(&sliding, 1)
  let slideThree = Limiter.attempt(&sliding, 1)
  Limiter.release(&slideOne)
  Limiter.release(&slideTwo)
  let still = match TokenBucket.create(&TokenBucket.Options{..TokenBucket.defaults(),
      tokenLimit: 1, tokensPerPeriod: 1, replenishmentPeriod: 1000,
      autoReplenishment: false, clock: Clock.ofManual(&clock)}) {
    case Ok(found) => found
    case Err(problems) => panic(problems.join("; "))
  }
  let spent = Limiter.acquire(&still, 1, &token)
  let dry = Limiter.attempt(&still, 1)
  let refilled = Limiter.replenish(&still)
  let again = Limiter.attempt(&still, 1)
  let counts = Limiter.statistics(&still)
  Limiter.release(&spent)
  Limiter.release(&again)
  let bucket = match TokenBucket.create(&TokenBucket.Options{..TokenBucket.defaults(),
      tokenLimit: 1, tokensPerPeriod: 1, replenishmentPeriod: 1000, clock: Clock.ofManual(&clock)}) {
    case Ok(found) => found
    case Err(problems) => panic(problems.join("; "))
  }
  let held = Limiter.acquire(&bucket, 1, &token)
  let rejected = Sync.counter(0)
  let hint: Sync.Cell[Option[Int]] = Sync.cell(None)
  let guarding = match Pipeline.build([RateLimiter.strategy(RateLimiter.Options{
      ..RateLimiter.using(bucket),
      onRejected: Some(fn(refused: RateLimiter.Rejected) -> () {
        let _n = Sync.increment(&rejected, 1)
        let _kept = Sync.set(&hint, refused.retryAfter)
      })})]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let request = fn(_context: Context.Context) -> Resilience.Outcome[Int, Str] { Ok(1) }
  let denied = Pipeline.execute(&guarding, request)
  let heard = match Sync.increment(&rejected, 0) { case Ok(n) => n case Err(_) => 0 }
  let hinted = match Sync.get(&hint) { case Ok(hint) => hint case Err(_) => None }
  Limiter.release(&held)
  Clock.advance(&clock, 1000)
  let admitted = Pipeline.execute(&guarding, request)
  let roomy = match Pipeline.build([RateLimiter.strategy(RateLimiter.concurrency(2, 0))]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let roomyCall = Pipeline.execute(&roomy, request)
  let tenant = Context.textKey("tenant")
  let partitions = Partitioned.create(fn(context: Context.Context) -> Partitioned.Partition {
    Partitioned.Partition{key: Context.getOr(&context, &tenant, "rest"), create: fn() -> Limiter.Limiter {
      limiter(&Concurrency.Options{..Concurrency.defaults(), permitLimit: 1, queueLimit: 0})
    }}
  })
  let shared = match Pipeline.build([RateLimiter.strategy(RateLimiter.partitioned(partitions))]) {
    case Ok(found) => found
    case Err(invalid) => panic(Pipeline.explain(&invalid))
  }
  let vip = Context.keyed("vip")
  Context.set(&vip, &tenant, "vip")
  let vipCall = Pipeline.executeWith(&shared, vip, request)
  let plainCall = Pipeline.execute(&shared, request)
  let invalid = Concurrency.validate(&Concurrency.Options{..Concurrency.defaults(), permitLimit: 0})
  let bare = Limiter.refused(Limiter.Denied(None))
  let handedBack = Sync.counter(0)
  let gifted = Limiter.granted(fn() -> () {
    let _n = Sync.increment(&handedBack, 1)
  })
  Limiter.release(&gifted)
  Limiter.release(&gifted)
  let returned = match Sync.increment(&handedBack, 0) { case Ok(n) => n case Err(_) => 0 }
  let line = "grants=" + show(Limiter.isGranted(&first)) + "/" + show(Limiter.isGranted(&second))
    + "/" + show(Limiter.isGranted(&third)) + "/" + show(Limiter.isGranted(&chainedLease))
    + " sliding=" + show(Limiter.isGranted(&slideOne)) + "/" + show(Limiter.isGranted(&slideTwo))
    + "/" + show(Limiter.isGranted(&slideThree))
    + " refill=" + show(refilled) + "/" + show(Limiter.isGranted(&again))
    + " counts=" + show(counts.succeeded) + "/" + show(counts.failed)
    + " denied=" + show(isRejection(&denied)) + " heard=" + show(heard) + " hint=" + show(hinted)
    + " admitted=" + Resilience.summarize(&admitted) + " roomy=" + Resilience.summarize(&roomyCall)
    + " partitions=" + show(vipCall == Ok(1)) + "/" + show(plainCall == Ok(1))
    + "/" + show(Partitioned.statistics(&partitions, "vip") != None)
    + " invalidOpts=" + show(invalid.length())
    + " refused=" + show(Limiter.isGranted(&bare)) + " gifted=" + show(Limiter.isGranted(&gifted))
    + " once=" + show(returned)
  match Io.writeLine(line) {
    case Ok(_) => if Limiter.isGranted(&first) && Limiter.isGranted(&second)
      && !Limiter.isGranted(&third) && !Limiter.isGranted(&chainedLease)
      && Limiter.isGranted(&slideOne) && Limiter.isGranted(&slideTwo) && !Limiter.isGranted(&slideThree)
      && refilled && Limiter.isGranted(&again) && counts.succeeded == 2 && counts.failed == 1
      && isRejection(&denied) && heard == 1 && hinted == Some(1000) && admitted == Ok(1) && roomyCall == Ok(1)
      && vipCall == Ok(1) && plainCall == Ok(1) && invalid.length() == 1
      && !Limiter.isGranted(&bare) && Limiter.isGranted(&gifted) && returned == 1 { 0 } else { 2 }
    case Err(_) => 1
  }
}
```

Output:

```
grants=true/true/false/false sliding=true/true/false refill=true/true counts=2/1 denied=true heard=1 hint=Some(1000) admitted=Ok(1) roomy=Ok(1) partitions=true/true/true invalidOpts=1 refused=false gifted=true once=1
```

Two permits admit twice and refuse the third, including through the chain. The hand-filled bucket
refills on request and reports two successes against one failure. Holding the shared bucket's only
permit rejects the pipeline's execution and fires `onRejected` with a 1000 ms hint; advancing the
clock refills it.
Each tenant gets its own limiter with its own counts. Every limiter constructor validates too:
zero permits is one problem, reported before anything runs. `Limiter.refused` builds a lease that
holds nothing while `Limiter.granted` builds one that runs its handoff exactly once, however often
it is released.

Two details matter here. Releasing a token-bucket lease does not mint a token: permits return on
a time schedule, so the refill above comes from the advanced clock, not the release. And a
`Partitioned` limiter builds each partition's limiter on first use from the `create` function the
partition names.

## Related

- [Timeout And Fallback](Timeout-And-Fallback)
- [Hedging](Hedging)
- [Registry And Telemetry](Registry-And-Telemetry)
