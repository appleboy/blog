---
title: "Don't Make Requests Wait on a Dependency: Background Refresh and Last-Known-Good Caching in Go"
date: 2026-12-26T11:00:00+08:00
draft: false
slug: go-background-refresh-last-known-good-cache-en
share_img: /images/2026-12-26/cover-en.png
categories:
  - Golang
  - Concurrency
---

![Don't make requests wait: requests read only the in-memory snapshot, so they still get an immediate response when the dependency is down](/images/2026-12-26/cover-en.png)

"When the cache expires, let the next request fetch it again." It is the most intuitive way to write a cache, and it works well until the service behind it slows down or goes down. At that point, a list of a few KB that changes once every few months can stall every request in the pod.

This article comes from a real change to an API gateway written in Go. We replaced "a request triggers the refresh" with "a background timer triggers the refresh", and kept using the last successful copy while the dependency was down. The code comes from a real project; I trimmed it for readability and renamed things to be generic.

<!--more-->

My previous post, [8 Practical Go Concurrency Patterns from a Cache Performance Optimization](/2026/11/go-concurrency-patterns-cache-optimization-en/), dealt with a cache that has **many keys**, using singleflight and a circuit breaker to lower the cost of a cache miss. This post covers a different case: **the whole data set is a single key, and it is small**. That allows something simpler, where requests never see a cache miss at all.

## Background: An Exemption List Every Request Must Check

The gateway applies an access check to a certain class of requests, but a few projects are exempt. The exemption list lives in the company's directory service and is maintained by administrators. It has a few notable properties:

- **Every request checks it**, but its content rarely changes
- **It is small**, so holding all of it in memory is not a problem
- **It is security-related**: when the list is unavailable, the answer must be "not exempt"

The original implementation was the common `RWMutex` plus TTL:

```go
func (c *Checker) Allowed(ctx context.Context, project string) bool {
	c.mu.RLock()
	if c.projects != nil && time.Since(c.fetchedAt) < c.ttl {
		ok := c.projects[project]
		c.mu.RUnlock()
		return ok
	}
	c.mu.RUnlock()

	c.mu.Lock()
	defer c.mu.Unlock()
	if c.projects != nil && time.Since(c.fetchedAt) < c.ttl {
		return c.projects[project] // someone refreshed it while we waited for the lock
	}

	projects, err := c.fetch(ctx) // network I/O while holding the write lock
	if err != nil {
		return false
	}
	c.projects = projects
	c.fetchedAt = time.Now()
	return c.projects[project]
}
```

This code uses double-checked locking, has no data race, and passes its unit tests. All of its problems appear when the dependency is unhealthy:

1. **One slow call slows everyone.** While the write lock is held, every request is stuck at `RLock`. If the directory service takes 3 seconds to respond, every request in the pod that needs the list waits those 3 seconds too.
2. **An outage makes it even slower.** A failed fetch does not update `fetchedAt`, so the next request to get the lock fetches again. Requests line up one behind another, each waiting for its own failure.
3. **One failure throws away usable data.** The list from 60 seconds ago is still in memory, yet a single network error returns `false` and exempt projects are blocked immediately.
4. **It uses the request's ctx.** If the user whose request happens to be doing the refresh closes the browser, the refresh is canceled with it and looks like a dependency failure.

### Wouldn't singleflight Fix This?

singleflight can merge 100 duplicate queries into one, but **those 100 requests still wait for the result together**. It solves duplicate queries, not waiting.

We wanted a stronger guarantee: **no network I/O on the request path at all.**

## The Overall Design

Split refreshing and reading into two paths that never wait for each other, connected only by an atomic pointer:

![Background refresh and the request path never wait for each other: the background replaces the snapshot only when it gets an answer, and keeps the old one and retries when the source is unreachable; requests read only the snapshot and, based on its age, either look up the map or return false](/images/2026-12-26/01-refresh-lookup-paths-en.png)

The rest of this post breaks it down into 5 patterns.

## Pattern 1: Immutable Snapshot + `atomic.Pointer`

```go
// snapshot is never modified after it is published.
type snapshot struct {
	projects  map[string]bool
	fetchedAt time.Time
}

// ErrListGone means the source clearly answered that the list is disabled or
// does not exist, as opposed to being unreachable.
var ErrListGone = errors.New("allowlist is gone")

type Checker struct {
	fetch        func(context.Context) (map[string]bool, error)
	interval     time.Duration // normal refresh interval
	retryBackoff time.Duration // delay before retrying after a failure
	fetchTimeout time.Duration // upper bound for one refresh
	maxStale     time.Duration // how long old data may be used

	refreshMu sync.Mutex // only prevents concurrent refreshes; requests never touch it
	state     atomic.Pointer[snapshot]
}

func New(fetch func(context.Context) (map[string]bool, error)) *Checker {
	const interval = 60 * time.Second
	return &Checker{
		fetch:        fetch,
		interval:     interval,
		retryBackoff: 10 * time.Second,
		fetchTimeout: 20 * time.Second,
		maxStale:     max(10*time.Minute, 3*interval),
	}
}
```

A refresh does not modify the existing map. It **builds a completely new one, then swaps the pointer in a single step**. A reader gets either the complete old version or the complete new version, never a half-updated one.

Why is this safe? Under the [Go Memory Model](https://go.dev/ref/mem), if a `Load` observes the pointer written by a `Store`, then everything written before that `Store`, including filling in the whole map, is also visible to that goroutine. Old snapshots need no manual cleanup; the GC reclaims them once nothing references them.

This is often called copy-on-write, and it is close in spirit to RCU (Read-Copy-Update) in the Linux kernel. The [ReadMostly example](https://pkg.go.dev/sync/atomic#example-Value-ReadMostly) for `atomic.Value` in the standard library is the same pattern. Since Go 1.19, the generic `atomic.Pointer[T]` also saves you the type assertion.

Note that the atomic protects only the **pointer**, not what it points to. If anyone runs `state.Load().projects["x"] = true` after publishing, that is a data race.

> Principle: publish read-mostly data that can be replaced as a whole as an immutable snapshot. Never do I/O while holding a lock that requests need.

That is really two separate principles, and each deserves a closer look.

### Principle 1: What Data Suits an Immutable Snapshot?

Think of a restaurant changing its menu. You don't scribble on the menu a guest is reading; you print new ones and hand them to the guests who arrive next. Anyone reading the old version is undisturbed, and it is collected when they are done.

Two conditions must hold:

- **Read-mostly**: every update rebuilds the whole thing. Once a minute is fine; thousands of updates per second is not worth it.
- **Replaceable as a whole**: the new content can be produced in one go. If an update means "add 1 to the current value", two writers can overwrite each other, and you need a lock or `CompareAndSwap`.

There is one detail on the read side too: call `Load` once per operation and use that copy throughout. Calling `Load` twice may give you two different versions.

### Principle 2: Why Not Do I/O While Holding a Lock?

However long you hold a lock is how long everyone else waits. Changing memory usually takes less than a microsecond, while a network call can take seconds, and **the other side decides how long**.

`RWMutex` doesn't save you: as long as someone holds the write lock, or is waiting for it, every later `RLock` has to wait. At 1,000 requests per second, a 3-second stall piles up about 3,000 requests. That is how someone else's slow service becomes your slow service.

The fix is to move the I/O outside the lock and hold the lock only for the swap:

```go
projects, err := c.fetch(ctx) // do the slow part outside the lock
if err != nil {
	return err
}
c.mu.Lock()
c.projects = projects
c.mu.Unlock()
```

This `RWMutex` version already solves the biggest problem, so **the principle that really matters is the second one**, not "an atomic is a few nanoseconds faster than an `RWMutex`". `atomic.Pointer` goes one step further: it removes even the lock around the swap, and leaves no lock for someone to accidentally put I/O inside.

Careful readers will notice that `Refresh` in the next section still does network I/O while holding `refreshMu`. That doesn't break the rule, because the rule is about locks **that requests need**. Only the background refresh uses `refreshMu`. Requests never touch it, so it can be held for any length of time without affecting them.

When you review your own code, ask: **who is waiting outside while this lock is held?** If the answer includes user requests, there should be no network, disk, or database calls inside it.

## Pattern 2: Refresh-Ahead, Handled in the Background

```go
// Refresh fetches once and publishes a new snapshot. On failure it keeps the
// existing one. ctx must not be a request's ctx.
func (c *Checker) Refresh(ctx context.Context) error {
	c.refreshMu.Lock()
	defer c.refreshMu.Unlock()

	fetchCtx, cancel := context.WithTimeout(ctx, c.fetchTimeout)
	defer cancel()

	projects, err := c.fetch(fetchCtx)
	if errors.Is(err, ErrListGone) {
		projects, err = nil, nil // a clear answer: treat it as an empty list, see Pattern 3
	}
	if err != nil {
		return fmt.Errorf("refresh allowlist: %w", err)
	}
	c.state.Store(&snapshot{projects: projects, fetchedAt: time.Now()})
	return nil
}
```

The ctx passed in here is **the one tied to the service's lifetime**, with its own timeout on top. A user disconnecting has no effect on the refresh, while shutting down the service cancels it.

To choose the timeout, first look at how the underlying client behaves. We started with 5 seconds, which looked reasonable. Only in code review did we discover that the client had a 3-second read timeout, made up to 5 attempts, and **ignored ctx**. So the 5-second timeout did not stop slow calls. If the source answered successfully at second 6, the expired ctx made the write to Redis fail, and a valid answer was thrown away as an error. We raised it to 20 seconds, above the client's worst case of 15. This is background work, so waiting longer doesn't affect any request.

What sets this apart from ordinary cache-aside is who pays for the refresh:

| Approach | Who triggers the refresh | Do requests wait? | Suitable data |
|---|---|---|---|
| Cache-aside | The request that misses | Yes | Many keys, cannot be preloaded |
| Cache-aside + singleflight | The first request that misses | Yes, but only one query runs | Same, with hot keys |
| Stale-while-revalidate | A request that reads expired data, refreshed in the background | Not if old data exists | Many keys, slightly old data is acceptable |
| **Refresh-ahead (this post)** | A background timer | No | Few keys, can be loaded as a whole |

The cost is that it refreshes on schedule even with no traffic. With a single key for the whole list, that is negligible. For per-user data across millions of users, this approach doesn't fit.

> Principle: if the data can be enumerated and loaded as a whole, don't make requests trigger the refresh.

## Pattern 3: Last-Known-Good, but with a Limit

What should happen when a refresh fails? Clearing the list right away is too aggressive, and using the old one forever is too dangerous. So we divide the snapshot's age into three states:

```go
type status string

const (
	statusFresh       status = "fresh"
	statusStale       status = "stale"
	statusUnavailable status = "unavailable"
)

func (c *Checker) lookup() (*snapshot, status) {
	s := c.state.Load()
	if s == nil {
		return nil, statusUnavailable // never loaded successfully
	}
	switch age := time.Since(s.fetchedAt); {
	case age >= c.maxStale:
		return nil, statusUnavailable // too old to trust
	case age > 2*c.interval:
		return s, statusStale // keep using the last successful list
	default:
		return s, statusFresh
	}
}

// Allowed only reads memory: no locks, no network I/O.
func (c *Checker) Allowed(project string) bool {
	s, _ := c.lookup() // in practice, record the status as a metric
	if s == nil {
		return false // fail closed
	}
	return s.projects[project]
}
```

- **`fresh`**: the normal state. The threshold is twice the interval, which leaves some slack so ordinary timing variation isn't mistaken for expiry.
- **`stale`**: refreshes have been failing for a while, but the list is still within its acceptable age, so we keep using it.
- **`unavailable`**: it never loaded, or it is more than 10 minutes old. Always return `false`.

HTTP caching has the same idea: `stale-if-error` in [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861.html) allows an expired response to be used for a limited time when the origin server returns an error.

### This Is a Security Trade-off, Not Just an Optimization

Failing closed means "when you can't decide, refuse". The original code refused on any failure, which is the strictest option. With last-known-good, **a project just removed from the list can stay exempt for up to 10 minutes while the dependency is down**.

That number is not a technical question. Decide it together with the people responsible for security, starting with three questions:

1. After a revocation, what is the longest it may take to have effect?
2. How long do outages of this dependency usually last?
3. Is there an emergency way to revoke access that doesn't depend on this list?

### Not Every Error Means an Outage

Last-known-good is only for when you **don't know the answer**. If the source has given a clear answer, follow it:

| Response from the source | What it means | What to do |
|---|---|---|
| Success, empty list | An administrator cleared the list | Publish an empty list |
| The list is disabled or doesn't exist | An administrator revoked the whole list | Publish an empty list |
| Timeout, unreachable, 5xx | The answer is unknown | Keep the old list |
| A response you can't interpret | The answer is unknown | Keep the old list |

The second row is a mistake we made ourselves. Our first version treated every error as an outage, so after an administrator disabled the list, exemptions lasted another 10 minutes, **slower than before the change**. The fix was to have the lower layer return an error that `errors.Is` can recognize, which is the `ErrListGone` in `Refresh` above.

Be strict about what counts as a clear answer. A 404 page from a proxy, or a maintenance page with status 200, is not an answer from the source. Mistake one for a revocation, and a single maintenance window removes every exemption.

> Principle: old data can be used, but only up to a limit. What happens past the limit depends on the data: fail closed for security decisions, while display-only data can keep failing open.

## Pattern 4: Backoff and Jitter After a Failure

```go
// jittered spreads d uniformly over [d - d/4, d + d/4).
func jittered(d time.Duration) time.Duration {
	spread := d / 4
	if spread <= 0 {
		return d
	}
	return d - spread + rand.N(2*spread) // math/rand/v2
}
```

**Backoff**: wait 60 seconds after a success, but 10 seconds after a failure. The shorter wait gets a new list soon after the dependency recovers. Retrying immediately is not an option either, because it would keep hammering a service that is already in trouble.

It is tempting to think "there's a Redis cache behind this, so retries are harmless". But many cache-aside libraries **don't cache errors**: when a query fails, nothing is stored in Redis, and the next call goes straight to the source again. During an outage, exactly when you need it, that cache absorbs no traffic. What actually limits the call rate is this backoff: on average at most one call per pod every 10 seconds, regardless of request volume.

**Jitter**: pods from the same deployment start at almost the same time. With a fixed interval they would keep refreshing together, and keep retrying together during an outage. A random ±25% spreads them out quickly. AWS's [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) has a full simulation.

Why not use **exponential** backoff everywhere? Because each pod has only one goroutine retrying, the maximum load is already low. A fixed 10 seconds is simpler and makes recovery time easy to predict. Consider exponential backoff when you have a large number of pods or a fragile source.

The one exception is when the list **has never loaded successfully**. There is no old list to fall back on, so a new pod blocks every exempt project and every second counts. In that case we start at 1 second and double each time, up to 10 seconds.

Check the jitter against your other parameters as well. The longest interval is 60 × 1.25 = 75 seconds. Even with a refresh that takes the full 20 seconds, that stays below the 120-second `fresh` threshold, so normal operation is never misreported as `stale`.

> Principle: rate-limit the failure path too, and don't count on a cache to absorb traffic during an outage.

## Pattern 5: A Cancelable Loop That Alerts Only on State Changes

```go
// Start does not refresh immediately; call Refresh synchronously once at startup.
func (c *Checker) Start(ctx context.Context) {
	go c.loop(ctx)
}

func (c *Checker) loop(ctx context.Context) {
	expired := false
	startupDelay := time.Second
	retryDelay := func() time.Duration {
		if c.state.Load() != nil {
			return c.retryBackoff
		}
		d := min(startupDelay, c.retryBackoff) // never loaded: 1, 2, 4, 8, 10 seconds
		startupDelay = 2 * d
		return d
	}

	delay := c.interval
	if c.state.Load() == nil {
		delay = retryDelay()
	}
	timer := time.NewTimer(jittered(delay))
	defer timer.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case <-timer.C:
		}

		err := c.Refresh(ctx)
		if ctx.Err() != nil {
			return // the service is shutting down; not a failure
		}
		if err != nil {
			slog.Warn("allowlist refresh failed", "err", err)
			delay = retryDelay()
			_, st := c.lookup()
			if st == statusUnavailable && !expired && delay == c.retryBackoff {
				expired = true
				slog.Error("allowlist unavailable, failing closed")
			}
			timer.Reset(jittered(delay))
			continue
		}
		if expired {
			expired = false
			slog.Info("allowlist recovered")
		}
		timer.Reset(jittered(c.interval))
	}
}
```

- **`Timer`, not `Ticker`**: the wait differs every round (success or failure, plus jitter), so we reset it each time. `Reset` is called only **after** the refresh finishes, so even a slow refresh never overlaps with the next one.
- **`select` also waits on `ctx.Done()`**: the goroutine exits when the service shuts down, so it doesn't leak. This loop has no pending data to write, so unlike the worker in my previous post, it doesn't need a done channel to wait for it.
- **ERROR is logged once**: every failure logs a WARN. A single ERROR is logged when the list actually becomes unavailable and starts affecting users, and a single INFO when it recovers. At startup, no ERROR is logged until the quick retries are used up, so one brief network error doesn't wake anyone up. Your alert only needs to watch for the ERROR.

At startup, refresh once synchronously, then start the loop:

```go
checker := New(fetchFromDirectory)
if err := checker.Refresh(ctx); err != nil {
	// don't exit: start failing closed, and let the background loop keep retrying
	slog.Warn("initial allowlist load failed", "err", err)
}
checker.Start(ctx)
```

The synchronous refresh means the list is ready when the first request arrives. We don't exit when it fails, because otherwise an outage of the directory service would prevent the gateway from being deployed or restarted, turning the failure of a small dependency into a failure of the whole service.

> Principle: every goroutine needs a way to stop. Logs should reflect how users are affected, not just that some call failed.

## Timeline of a Dependency Outage

Suppose the last successful refresh was at T+0, and the directory service went down right after:

| Time | Original code | New code |
|---|---|---|
| T+0 to 60 s | Normal | Normal |
| From T+60 s | Requests queue up waiting for the directory service to fail; exempt projects start being blocked | Requests are unaffected; background refreshes fail and retry about every 10 seconds |
| T+2 min | Same | Becomes `stale`; metrics show the problem, exemptions still work |
| T+10 min | Same | Becomes `unavailable`; one ERROR is logged and nothing is exempt, but requests still don't wait |
| Directory service recovers | Recovers when the next request fetches successfully | Recovers on the next retry (within about 10 seconds) |

The most important difference: **request latency stays the same no matter what state the dependency is in.** An outage affects only how fresh the list is, not how fast requests are.

This is the same idea AWS calls [static stability](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/): when a dependency fails, the system doesn't need to do anything extra and keeps working with the state it already has.

## Monitoring: Background Failures Are Silent

A side effect of shielding requests from the dependency is that **nobody notices right away when it breaks**. That makes metrics part of the design, not an add-on:

| Metric | Purpose |
|---|---|
| `lookup_total{state}` | Whether requests used a fresh, stale, or unavailable list |
| `refresh_total{result}` | How many background refreshes succeeded or failed |
| `list_age_seconds` | Time since the last successful refresh |

Compute `list_age_seconds` **at scrape time** with a `GaugeFunc`, rather than calling `Set` after each refresh. If a refresh hangs, a gauge that was `Set` stays frozen at its last value and the graph looks perfectly healthy, while the computed one keeps climbing.

## Testing: Fast-Forward Time with `testing/synctest`

The hardest part of testing this kind of code is time. [`testing/synctest`](https://go.dev/blog/synctest), which became generally available in Go 1.25, runs a test in an isolated environment with a fake clock, so a test that waits 10 minutes finishes instantly:

```go
func TestLastKnownGoodThenFailClosed(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		var down atomic.Bool
		c := New(func(context.Context) (map[string]bool, error) {
			if down.Load() {
				return nil, errors.New("directory down")
			}
			return map[string]bool{"PROJ_A": true}, nil
		})
		if err := c.Refresh(t.Context()); err != nil {
			t.Fatal(err)
		}
		c.Start(t.Context())

		down.Store(true)
		time.Sleep(9 * time.Minute)
		if !c.Allowed("PROJ_A") {
			t.Error("9 minutes into the outage: should keep using the old list")
		}

		time.Sleep(2 * time.Minute)
		if c.Allowed("PROJ_A") {
			t.Error("11 minutes into the outage: should fail closed")
		}

		down.Store(false)
		time.Sleep(15 * time.Second)
		if !c.Allowed("PROJ_A") {
			t.Error("after recovery: should have a new list within one retry")
		}
	})
}
```

Test revocation as well, to make sure it isn't treated as an outage:

```go
func TestGoneListRevokesImmediately(t *testing.T) {
	var err error
	c := New(func(context.Context) (map[string]bool, error) {
		return map[string]bool{"PROJ_A": true}, err
	})
	if e := c.Refresh(t.Context()); e != nil || !c.Allowed("PROJ_A") {
		t.Fatal("should be on the list at first", e)
	}

	err = fmt.Errorf("directory: %w", ErrListGone)
	if e := c.Refresh(t.Context()); e != nil {
		t.Fatal(e)
	}
	if c.Allowed("PROJ_A") {
		t.Error("must not keep the old list after it is disabled")
	}
}
```

The other test you must have proves that a stuck refresh doesn't block requests:

```go
func TestSlowRefreshDoesNotBlockLookups(t *testing.T) {
	entered, release := make(chan struct{}), make(chan struct{})
	first := true
	c := New(func(context.Context) (map[string]bool, error) {
		if first {
			first = false
			return map[string]bool{"PROJ_A": true}, nil
		}
		close(entered)
		<-release // simulate a directory service that hangs
		return map[string]bool{"PROJ_B": true}, nil
	})
	if err := c.Refresh(t.Context()); err != nil {
		t.Fatal(err)
	}

	done := make(chan error, 1)
	go func() { done <- c.Refresh(context.Background()) }()
	<-entered

	// The refresh is still stuck, so this must return the old list right away.
	// If it waited for a lock, the test would hang.
	if !c.Allowed("PROJ_A") {
		t.Error("should see the old list during a refresh")
	}

	close(release)
	if err := <-done; err != nil {
		t.Fatal(err)
	}
	if !c.Allowed("PROJ_B") {
		t.Error("should see the new list after the refresh")
	}
}
```

This test doesn't need to measure time. If `Allowed` ever waits for the refresh, the test hangs every time instead of failing intermittently.

## What About Multiple Pods? Do You Need Redis?

Not necessarily. It works correctly when each pod refreshes its own snapshot in the background. Running multiple pods adds just two problems, and Redis solves only one of them.

### Problem 1: Load on the Source Multiplies by the Number of Pods

Take 50 pods, each refreshing every 60 seconds:

| Setup | Calls to the source in normal operation |
|---|---|
| No shared cache | About 50 per minute |
| Shared Redis cache (120-second TTL) | About 1 every 2 minutes, regardless of pod count |

For most services, 50 calls per minute isn't much, and with jitter spreading them out you can usually do without Redis. A shared cache clearly pays off when you have many pods, a fragile source, or expensive queries.

Our project already had this layer, so we ended up with two layers, each with its own job:

- **The in-memory snapshot in each pod**: keeps requests from waiting.
- **Redis**: keeps every pod from calling the source separately. When the cache expires, a Redis lock picks one pod to run the query while the others wait for its result. What waits here is a background goroutine, not a request.

A TTL alone is not enough to have just one pod run the query. You need a lock across pods, or they will all hit the source together the moment the cache expires. We use [rueidisaside](https://github.com/redis/rueidis/tree/main/rueidisaside), which already handles this.

### Problem 2: Pods Briefly Disagree

One pod may already have the new list while another needs a few dozen more seconds. During that window, the same project can get different results from different pods. **Adding Redis doesn't remove this problem**, because each pod still reads on its own schedule. Whether that is acceptable depends on the data.

### What If Redis Goes Down Too?

It is just another dependency that can fail, and it is handled the same way: refreshes fail, and each pod keeps using its old list until the limit. Requests never wait at any point.

### Which One Should You Choose?

| Approach | When it fits |
|---|---|
| Each pod refreshes itself + jitter | Few pods and a source that can take it; the simplest |
| Add a shared cache (the project in this post) | Many pods, or you already have Redis |
| One pod or a CronJob refreshes and writes to shared storage | Expensive queries, or a source with strict rate limits |
| Push notifications through Pub/Sub or a Kubernetes watch | Changes must apply within seconds; keep the periodic refresh in case a notification is missed |
| Mount a ConfigMap | The list can be managed along with your configuration |

Start with the first one, and add a shared cache only when the source really can't keep up.

> Principle: the in-memory snapshot protects requests; the shared cache protects the source. Work out which one you need to protect before deciding whether you need Redis.

## How Long Should the Refresh Interval Be?

If the list changes only once every few months, why refresh every 60 seconds? Because the interval doesn't reflect how often the data changes. It determines **how soon a change takes effect**.

To estimate that delay, add up every cache layer. With a 60-second interval (75 at most) and a 120-second Redis cache behind it, a change takes effect in about 3 minutes at worst. Stretch the interval to 10 minutes and that becomes about 15 minutes, while all you save is one Redis read per pod per minute.

Also watch how `maxStale` relates to the interval. The code uses `max(10*time.Minute, 3*interval)` so that with a longer interval, the list doesn't expire before the next refresh. But it also means that **a longer interval extends how long old data may be used**.

## When Not to Use This

- **Many keys, or keys you can't enumerate**: per-user permissions, for example. Cache-aside with singleflight fits better.
- **Revocation must be immediate**: periodic refresh always has a delay. You need pushed events (such as Pub/Sub invalidation), or a query to the source every time.
- **All pods must see the same result**: each pod refreshes on its own, so they may briefly see different versions.
- **The data is large**: every refresh rebuilds all of it, and the old and new copies are briefly in memory at the same time.

## Summary

| Pattern | Problem it solves |
|---|---|
| 1. Immutable snapshot + `atomic.Pointer` | Readers blocked by the refresh lock |
| 2. Refresh-ahead | Requests paying for the refresh; a user disconnecting cancels it |
| 3. Last-known-good with a limit | Losing usable data the moment a dependency fails; a revocation mistaken for an outage |
| 4. Backoff + jitter | Excessive retries during an outage; all pods retrying at once |
| 5. Cancelable loop + alerts on state changes | Goroutine leaks; log floods during an outage |

None of these patterns is new, and none needs a third-party library. The next time you see code that calls an external service while holding a lock, start with one question: **does this request really need to wait?** If the data is small, can be loaded as a whole, and can tolerate a short delay, the answer is usually no.
