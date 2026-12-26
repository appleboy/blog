---
title: "別讓請求等依賴：用 Go 實作背景刷新與 Last-Known-Good 快取"
date: 2026-12-26T10:00:00+08:00
draft: false
slug: go-background-refresh-last-known-good-cache-zh-tw
share_img: /images/2026-12-26/cover.png
categories:
  - Golang
  - Concurrency
---

![別讓請求等依賴：請求只讀記憶體快照，依賴故障時照樣立即回應](/images/2026-12-26/cover.png)

「快取過期了，就由下一個請求去重新抓。」這是最直覺的快取寫法，平常也運作得很好，直到背後的服務變慢或掛掉。這時候，一份幾 KB、幾個月才改一次的名單，就可能卡住整個 Pod 的請求。

這篇文章整理自一個 Go API Gateway 的實際修改：把「請求觸發更新」改成「背景定時更新」，並在依賴故障時沿用最後一次成功的資料。程式碼取自實際專案，為了閱讀方便做了刪減，名稱也改成通用的寫法。

<!--more-->

上一篇[從一次快取效能優化，看 8 個實用的 Go Concurrency Pattern](/2026/11/go-concurrency-patterns-cache-optimization-zh-tw/) 處理的是**很多 key** 的快取，用 singleflight 和 circuit breaker 降低 cache miss 的代價。這篇是另一種情況：**整份資料只有一個 key，而且很小**。這時有更簡單的做法，讓請求根本不會遇到 cache miss。

## 背景：每個請求都要查的豁免名單

Gateway 對某類請求有一道存取檢查，但少數專案可以豁免。豁免名單放在公司的目錄服務裡，由管理員維護。它有幾個特性：

- **每個請求都要查**，但內容很少變動
- **資料量很小**，整份放進記憶體也沒問題
- **和安全有關**：查不到名單時，必須當作「不豁免」

原本的實作是很常見的 `RWMutex` 加 TTL：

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
		return c.projects[project] // 等鎖的期間，別人已經更新了
	}

	projects, err := c.fetch(ctx) // 握著寫鎖做網路 I/O
	if err != nil {
		return false
	}
	c.projects = projects
	c.fetchedAt = time.Now()
	return c.projects[project]
}
```

這段程式碼有 double-checked locking，沒有 data race，單元測試也會過。問題都出在依賴不健康的時候：

1. **一個慢，全部慢。** 寫鎖握著的期間，所有請求都卡在 `RLock`。目錄服務花 3 秒回應，整個 Pod 上要查名單的請求就一起等 3 秒。
2. **故障時反而更慢。** 抓取失敗不會更新 `fetchedAt`，下一個拿到鎖的請求又會重抓一次。請求一個接一個排隊，每個都要等到失敗為止。
3. **一次失敗就丟掉可用的資料。** 60 秒前的名單明明還在手上，卻因為一次網路錯誤直接回 `false`，豁免的專案立刻被擋。
4. **用了請求的 ctx。** 剛好負責更新的那個使用者關掉瀏覽器，更新就跟著取消，被當成依賴故障。

### 用 singleflight 不行嗎？

singleflight 可以把 100 個重複的查詢合併成一次，但**那 100 個請求仍然要一起等結果**。它解決的是「重複查詢」，不是「等待」。

我們要的是更強的保證：**請求路徑上完全沒有網路 I/O。**

## 整體設計

把更新和讀取拆成兩條互不等待的路徑，中間只靠一個 atomic 指標連接：

![背景更新與請求路徑互不等待：背景得到回答才替換快照，連不上就沿用舊快照並重試；請求只讀快照，依年齡決定查 map 或回 false](/images/2026-12-26/01-refresh-lookup-paths.png)

以下拆成 5 個 pattern 說明。

## Pattern 1：不可變快照 + `atomic.Pointer`

```go
// snapshot 發布之後就不再修改。
type snapshot struct {
	projects  map[string]bool
	fetchedAt time.Time
}

// ErrListGone 表示來源明確回答「名單已停用或不存在」，而不是連不上。
var ErrListGone = errors.New("allowlist is gone")

type Checker struct {
	fetch        func(context.Context) (map[string]bool, error)
	interval     time.Duration // 正常的更新間隔
	retryBackoff time.Duration // 失敗後的重試間隔
	fetchTimeout time.Duration // 單次更新的上限
	maxStale     time.Duration // 舊資料最長可以用多久

	refreshMu sync.Mutex // 只用來避免同時更新，請求路徑不會碰到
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

更新時不修改原本的 map，而是**建立一份全新的，再把指標一次換過去**。讀取端拿到的不是完整的舊版，就是完整的新版，不會看到改到一半的資料。

為什麼安全？依照 [Go Memory Model](https://go.dev/ref/mem)，如果某次 `Load` 看到了 `Store` 寫入的指標，那麼 `Store` 之前的寫入（包括填好整個 map），對這個 goroutine 也都是可見的。舊的快照不需要手動釋放，沒有人引用之後由 GC 回收。

這種做法常稱為 copy-on-write，概念上接近 Linux kernel 的 RCU（Read-Copy-Update）。標準函式庫 `atomic.Value` 的 [ReadMostly 範例](https://pkg.go.dev/sync/atomic#example-Value-ReadMostly)就是同一個模式；Go 1.19 之後有了泛型的 `atomic.Pointer[T]`，連型別斷言都省了。

要注意 atomic 只保護**指標**，不保護指標指向的內容。只要有人在發布後執行 `state.Load().projects["x"] = true`，就是 data race。

> 原則：讀多寫少、可以整份替換的資料，用不可變快照發布。絕對不要握著請求會用到的鎖去做 I/O。

這句話其實是兩個獨立的原則，值得拆開來看。

### 原則一：什麼資料適合用不可變快照？

可以想成餐廳換菜單：不是在客人正在看的菜單上塗改，而是印好新的，之後進來的客人拿新版。正在看舊版的客人不受影響，看完就回收。

這個做法有兩個前提：

- **讀多寫少**：每次更新都要重建整份。每分鐘重建一次沒問題，每秒改幾千次就不划算。
- **可以整份替換**：新內容能一次做好。如果更新是「把目前的值加 1」，兩個寫入者可能互相覆蓋，就需要鎖或 `CompareAndSwap`。

讀取時也有一個細節：同一次操作只 `Load` 一次，之後都用同一份。`Load` 兩次，可能拿到兩個不同的版本。

### 原則二：為什麼不能握著鎖做 I/O？

鎖握多久，別人就要等多久。改記憶體通常不到一微秒，網路呼叫卻可能要幾秒，而且**時間長短由對方決定**。

`RWMutex` 也救不了：只要有人握著或正在等寫鎖，後來的 `RLock` 就全部要等。假設每秒有 1,000 個請求，卡住 3 秒就會堆積約 3,000 個。別人的服務變慢，就這樣變成你的服務變慢。

解法是把 I/O 移到鎖外，只在交換的瞬間上鎖：

```go
projects, err := c.fetch(ctx) // 慢的事在鎖外做
if err != nil {
	return err
}
c.mu.Lock()
c.projects = projects
c.mu.Unlock()
```

這個 `RWMutex` 版本就已經解決了最大的問題，所以**真正的關鍵是原則二**，不是「atomic 比 `RWMutex` 快幾奈秒」。`atomic.Pointer` 是更進一步：連交換時的鎖都省了，也讓人沒機會不小心把 I/O 寫進鎖裡。

細心的讀者會發現，下一節的 `Refresh` 還是握著 `refreshMu` 做網路 I/O。這沒有違反原則，因為重點是「**請求會用到的**」鎖。`refreshMu` 只有背景更新會用，請求完全碰不到，它握多久都不影響請求。

檢查自己的程式碼時，可以問：**這把鎖被握住時，誰會在外面等？** 如果答案包含使用者的請求，鎖裡就不該有網路、磁碟或資料庫呼叫。

## Pattern 2：Refresh-Ahead，由背景負責更新

```go
// Refresh 抓取一次並發布新快照，失敗時保留原本的快照。
// ctx 不可以是請求的 ctx。
func (c *Checker) Refresh(ctx context.Context) error {
	c.refreshMu.Lock()
	defer c.refreshMu.Unlock()

	fetchCtx, cancel := context.WithTimeout(ctx, c.fetchTimeout)
	defer cancel()

	projects, err := c.fetch(fetchCtx)
	if errors.Is(err, ErrListGone) {
		projects, err = nil, nil // 明確的回答：視為空名單，見 Pattern 3
	}
	if err != nil {
		return fmt.Errorf("refresh allowlist: %w", err)
	}
	c.state.Store(&snapshot{projects: projects, fetchedAt: time.Now()})
	return nil
}
```

這裡傳入的是**服務生命週期的 ctx**，再加上自己的 timeout。使用者斷線不會影響更新，服務關閉時則會取消。

timeout 要設多長，得先看底層 client 的行為。我們一開始設 5 秒，看起來很合理，code review 時才發現那個 client 單次讀取逾時 3 秒、最多嘗試 5 次，而且**不理會 ctx**。結果 5 秒的 timeout 擋不住慢的呼叫，只會在對方第 6 秒成功回覆時，因為 ctx 已過期而寫不進 Redis，把有效的答案當成失敗丟掉。後來改成 20 秒，大於 client 最壞的 15 秒。反正這是背景工作，等久一點不會影響任何請求。

它和一般 cache-aside 的差別，在於由誰承擔更新的成本：

| 做法 | 誰觸發更新 | 請求要等嗎 | 適合的資料 |
|---|---|---|---|
| Cache-aside | cache miss 的請求 | 要 | key 很多，無法預先載入 |
| Cache-aside + singleflight | 第一個 miss 的請求 | 要，但只查一次 | 同上，而且有熱門 key |
| Stale-while-revalidate | 讀到過期資料的請求，在背景更新 | 有舊資料就不用 | key 很多，可以接受稍舊的資料 |
| **Refresh-ahead（本文）** | 背景定時器 | 不用 | key 很少，可以整份載入 |

代價是即使沒有流量，也會固定更新。整份名單只有一個 key，這點成本可以忽略；如果是上百萬個使用者各自的資料，就不適合這樣做。

> 原則：能列舉、能整份載入的資料，就不要讓請求去觸發更新。

## Pattern 3：Last-Known-Good，但要有期限

更新失敗時該怎麼辦？直接清空太激進，永遠沿用又太危險。所以我們依照快照的年齡，分成三種狀態：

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
		return nil, statusUnavailable // 從來沒有成功過
	}
	switch age := time.Since(s.fetchedAt); {
	case age >= c.maxStale:
		return nil, statusUnavailable // 太舊，不再相信
	case age > 2*c.interval:
		return s, statusStale // 沿用最後一次成功的名單
	default:
		return s, statusFresh
	}
}

// Allowed 只讀記憶體：沒有鎖，也沒有網路 I/O。
func (c *Checker) Allowed(project string) bool {
	s, _ := c.lookup() // 實務上，status 會記到 metric
	if s == nil {
		return false // fail-closed
	}
	return s.projects[project]
}
```

- **`fresh`**：正常狀態。門檻設為 2 倍間隔，留一點餘裕，避免正常的時間誤差被誤判成過期。
- **`stale`**：更新已經失敗一陣子，但名單仍在可接受的年齡內，繼續使用。
- **`unavailable`**：從未成功，或已經超過 10 分鐘，一律回 `false`。

HTTP 快取也有同樣的概念：[RFC 5861](https://www.rfc-editor.org/rfc/rfc5861.html) 的 `stale-if-error`，允許來源伺服器出錯時，在限定時間內繼續使用過期的回應。

### 這是安全上的取捨，不只是效能優化

Fail-closed 的意思是「無法判斷時，選擇拒絕」。原本的寫法一失敗就拒絕，最嚴格；改成 last-known-good 之後，**依賴故障期間，剛被移出名單的專案最長還能豁免 10 分鐘**。

這個數字不是技術問題，要和負責安全的人一起決定。可以先問三個問題：

1. 名單撤銷之後，最慢多久必須生效？
2. 依賴服務過去的故障通常持續多久？
3. 有沒有不依賴這份名單的緊急撤銷手段？

### 不是每個 error 都代表故障

Last-known-good 只該用在「**不知道答案**」的時候。如果來源已經給了明確的答案，就要照著做：

| 來源的回應 | 意義 | 處理方式 |
|---|---|---|
| 成功，名單是空的 | 管理員清空了名單 | 發布空名單 |
| 名單已停用或不存在 | 管理員撤銷了整份名單 | 發布空名單 |
| 逾時、連不上、5xx | 不知道答案 | 沿用舊名單 |
| 看不懂的回應內容 | 不知道答案 | 沿用舊名單 |

第二列是我們自己踩到的坑。第一版把所有 error 都當成故障，於是管理員停用名單後，豁免反而還會再持續 10 分鐘，**比修改前更慢**。修法是讓底層回傳可以用 `errors.Is` 辨識的錯誤，也就是上面 `Refresh` 裡的 `ErrListGone`。

判斷「明確的答案」時也要嚴格。Proxy 回的 404 錯誤頁，或是狀態碼 200 的維護頁，都不是來源的回答。如果誤認成撤銷，一次維護就會讓所有豁免失效。

> 原則：舊資料可以用，但一定要有期限。超過期限的行為，由資料的性質決定：安全判定選 fail-closed，顯示用的資料則可以繼續 fail-open。

## Pattern 4：失敗後的 Backoff 與 Jitter

```go
// jittered 把 d 均勻分散到 [d - d/4, d + d/4)。
func jittered(d time.Duration) time.Duration {
	spread := d / 4
	if spread <= 0 {
		return d
	}
	return d - spread + rand.N(2*spread) // math/rand/v2
}
```

**Backoff**：成功後等 60 秒，失敗後改等 10 秒。失敗時等得比較短，是為了在依賴恢復後盡快拿到新名單；但也不能立刻重試，否則會持續打一個已經有問題的服務。

很多人會覺得「後面還有一層 Redis 快取，重試沒關係」。但許多 cache-aside 套件**不會快取錯誤**：查詢失敗時 Redis 裡什麼都沒有，下一次呼叫還是會直接打到來源。正是在故障的時候，那層快取擋不住任何流量。真正限制呼叫量的，是這裡的 backoff：每個 Pod 平均 10 秒最多一次，和請求量無關。

**Jitter**：同一次部署的 Pod 幾乎同時啟動，如果間隔固定，它們就會一直同時更新，故障時也一直同時重試。加上 ±25% 的隨機量，時間點很快就會散開。AWS 的 [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) 有完整的模擬。

那為什麼不全部用**指數** backoff？因為這裡每個 Pod 只有一個 goroutine 在重試，壓力上限本來就很低。固定 10 秒比較簡單，恢復時間也容易預期。Pod 數量很多，或來源服務很脆弱時，再考慮指數 backoff。

唯一的例外是**從來沒有成功載入過**的時候。這時沒有舊名單可以沿用，新 Pod 會擋掉所有豁免專案，每一秒都有影響，所以改由 1 秒起跳，每次加倍，直到 10 秒為止。

Jitter 也要和其他參數一起檢查：間隔最長是 60 × 1.25 = 75 秒，加上更新最久 20 秒，仍小於 `fresh` 的門檻 120 秒，所以正常情況下不會被誤判成 `stale`。

> 原則：失敗路徑也要限制速率，而且不能指望快取在故障時替你擋流量。

## Pattern 5：可取消的迴圈，只在狀態轉換時告警

```go
// Start 不會立刻更新，啟動時請先同步呼叫一次 Refresh。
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
		d := min(startupDelay, c.retryBackoff) // 從未載入過：1、2、4、8、10 秒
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
			return // 服務正在關閉，不算故障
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

- **用 `Timer`，不用 `Ticker`**：每一輪等待的時間都不同（成功或失敗，再加上 jitter），所以每次重新設定。`Reset` 是在更新**完成後**才呼叫，更新再慢也不會和下一輪重疊。
- **`select` 同時等 `ctx.Done()`**：服務關閉時 goroutine 會結束，不會洩漏。這個迴圈沒有需要寫完的資料，所以不必像上一篇的 worker 那樣，另外用 done channel 等它結束。
- **ERROR 只記一次**：每次失敗記 WARN；名單真正失效、開始影響使用者時才記一次 ERROR，恢復時記一次 INFO。啟動時的快速重試用完之前不記 ERROR，避免一次短暫的網路錯誤就叫醒人。告警只要綁定 ERROR 就好。

啟動時先同步更新一次，再啟動迴圈：

```go
checker := New(fetchFromDirectory)
if err := checker.Refresh(ctx); err != nil {
	// 不要 fatal：先以 fail-closed 啟動，背景會繼續重試
	slog.Warn("initial allowlist load failed", "err", err)
}
checker.Start(ctx)
```

同步更新，是為了讓第一個請求進來時就有名單可用。失敗時不讓程式結束，則是避免目錄服務一故障，Gateway 就無法部署或重啟，把一個小依賴的故障放大成整個服務的故障。

> 原則：有 goroutine 就要有停止的方法；log 要反映「使用者受到什麼影響」，而不只是「某次呼叫失敗」。

## 一次依賴故障的時間線

假設最後一次成功更新在 T+0，之後目錄服務就掛了：

| 時間 | 原本的寫法 | 新的寫法 |
|---|---|---|
| T+0 ~ 60 秒 | 正常 | 正常 |
| T+60 秒起 | 請求排隊等目錄服務失敗，豁免專案開始被擋 | 請求不受影響；背景更新失敗，改為約 10 秒重試一次 |
| T+2 分鐘 | 同上 | 進入 `stale`，metric 看得出異常，豁免照常 |
| T+10 分鐘 | 同上 | 進入 `unavailable`，記一次 ERROR，全部不豁免，但請求仍然不用等 |
| 目錄服務恢復 | 下一個請求抓取成功後恢復 | 下一次重試（約 10 秒內）成功後恢復 |

最重要的差別是：**不論依賴處於什麼狀態，請求的延遲都不變。** 故障只會影響「名單有多新」，不會影響「請求有多快」。

這和 AWS 所說的 [static stability](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/) 是同一個想法：依賴故障時，系統不需要做任何額外的事，靠手上既有的狀態就能繼續運作。

## 監控：背景更新失敗是安靜的

請求不再受依賴影響，副作用是**壞了也不會有人馬上發現**。所以 metric 是這個設計的一部分，不是附加功能：

| Metric | 用途 |
|---|---|
| `lookup_total{state}` | 請求用到的是 fresh、stale 還是 unavailable 的名單 |
| `refresh_total{result}` | 背景更新成功與失敗的次數 |
| `list_age_seconds` | 距離上次成功更新多久 |

`list_age_seconds` 要用 `GaugeFunc` 在 **scrape 的當下計算**，不要在每次更新後才 `Set`。如果更新卡住不動，後者的數值會停在最後一次的結果，圖表看起來一切正常；前者則會持續上升。

## 測試：用 `testing/synctest` 快轉時間

這類程式碼最難測的是時間。Go 1.25 正式加入的 [`testing/synctest`](https://go.dev/blog/synctest) 會在隔離的環境裡使用假時鐘，等待 10 分鐘的測試瞬間就能跑完：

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
			t.Error("故障 9 分鐘：應該沿用舊名單")
		}

		time.Sleep(2 * time.Minute)
		if c.Allowed("PROJ_A") {
			t.Error("故障 11 分鐘：應該 fail-closed")
		}

		down.Store(false)
		time.Sleep(15 * time.Second)
		if !c.Allowed("PROJ_A") {
			t.Error("恢復後：應該在一次重試內拿到新名單")
		}
	})
}
```

撤銷也要有測試，確保它不會被當成故障：

```go
func TestGoneListRevokesImmediately(t *testing.T) {
	var err error
	c := New(func(context.Context) (map[string]bool, error) {
		return map[string]bool{"PROJ_A": true}, err
	})
	if e := c.Refresh(t.Context()); e != nil || !c.Allowed("PROJ_A") {
		t.Fatal("一開始應該在名單內", e)
	}

	err = fmt.Errorf("directory: %w", ErrListGone)
	if e := c.Refresh(t.Context()); e != nil {
		t.Fatal(e)
	}
	if c.Allowed("PROJ_A") {
		t.Error("名單停用後不應該沿用舊名單")
	}
}
```

另一個一定要有的測試，是證明「更新卡住時，請求不會被擋」：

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
		<-release // 模擬卡住的目錄服務
		return map[string]bool{"PROJ_B": true}, nil
	})
	if err := c.Refresh(t.Context()); err != nil {
		t.Fatal(err)
	}

	done := make(chan error, 1)
	go func() { done <- c.Refresh(context.Background()) }()
	<-entered

	// 更新還卡著，這裡必須立刻返回舊名單；如果會等鎖，測試就會卡死
	if !c.Allowed("PROJ_A") {
		t.Error("更新期間應該看到舊名單")
	}

	close(release)
	if err := <-done; err != nil {
		t.Fatal(err)
	}
	if !c.Allowed("PROJ_B") {
		t.Error("更新完成後應該看到新名單")
	}
}
```

這個測試不需要量測時間：只要 `Allowed` 會等更新，測試就會卡死，不會時好時壞。

## 有多個 Pod 時怎麼辦？一定要靠 Redis 嗎？

不一定。每個 Pod 各自在背景更新自己的快照，就能正確運作。多個 Pod 只會多出兩個問題，而 Redis 只解決其中一個。

### 問題一：來源的負擔會乘上 Pod 數

以 50 個 Pod、每 60 秒更新一次為例：

| 做法 | 正常時打到來源的次數 |
|---|---|
| 沒有共用快取 | 每分鐘約 50 次 |
| 有 Redis 共用快取（TTL 120 秒） | 約每 2 分鐘 1 次，與 Pod 數無關 |

每分鐘 50 次，對多數服務不算多，加上 jitter 錯開時間，不用 Redis 通常也撐得住。Pod 很多、來源很脆弱，或查詢很貴時，共用快取才有明顯價值。

我們的專案剛好已經有這一層，所以變成兩層各司其職：

- **Pod 記憶體快照**：讓請求不用等。
- **Redis**：讓來源不會被每個 Pod 各打一次。快取過期時，用 Redis 鎖選出一個 Pod 去查，其他 Pod 等它的結果。這時在等的是背景 goroutine，不是請求。

「讓一個 Pod 去查」不能只靠 TTL，要有跨 Pod 的鎖，否則過期的瞬間大家還是會一起打到來源。我們用的是 [rueidisaside](https://github.com/redis/rueidis/tree/main/rueidisaside)，它已經處理好這件事。

### 問題二：各 Pod 會短暫不一致

一個 Pod 已經拿到新名單，另一個可能還要幾十秒才更新。這段時間裡，同一個專案打到不同 Pod，結果可能不同。**加了 Redis 也不會消除這個問題**，因為每個 Pod 仍然是各自定時去讀。能不能接受，要看資料的性質。

### Redis 也掛了呢？

它就是另一個會故障的依賴，處理方式完全一樣：更新失敗，各 Pod 沿用手上的舊名單，直到超過期限。請求從頭到尾都不受影響。

### 怎麼選？

| 做法 | 適合的情況 |
|---|---|
| 各 Pod 自己更新 + jitter | Pod 不多、來源撐得住，最簡單 |
| 加一層共用快取（本文的專案） | Pod 多，或已經有 Redis |
| 由單一 Pod 或 CronJob 更新，寫到共用儲存 | 查詢很貴，或來源有嚴格的次數限制 |
| Pub/Sub 或 Kubernetes watch 主動通知 | 變更要在幾秒內生效；仍要保留定時更新，以防漏掉通知 |
| 掛載 ConfigMap | 名單可以跟著設定檔管理 |

建議從第一種開始，來源真的撐不住，再加共用快取。

> 原則：記憶體快照保護的是請求，共用快取保護的是來源。先分清楚要保護誰，再決定需不需要 Redis。

## 更新間隔要設多長？

名單幾個月才改一次，為什麼要每 60 秒更新？因為間隔決定的不是「資料多久變一次」，而是**「資料變了之後，多久會生效」**。

估算生效時間時，要把每一層快取加起來。以 60 秒間隔（最長 75 秒）、後面再加一層 120 秒的 Redis 快取為例，最慢約 3 分鐘生效。把間隔拉長到 10 分鐘，就會變成約 15 分鐘，省下的卻只是每個 Pod 每分鐘一次的 Redis 讀取。

同時要注意 `maxStale` 和間隔的關係。程式裡用 `max(10*time.Minute, 3*interval)`，確保間隔調長之後，名單不會在下一次更新之前就過期。但這也表示，**調長間隔會連帶放寬舊資料的使用期限**。

## 什麼時候不適合用

- **key 很多或無法列舉**：例如每個使用者的權限。用 cache-aside 加 singleflight 比較合適。
- **撤銷必須立刻生效**：定時更新一定有延遲。需要事件推送（例如 Pub/Sub 通知失效），或每次都查來源。
- **各個 Pod 必須看到一致的結果**：每個 Pod 各自更新，短時間內可能看到不同版本。
- **資料很大**：每次更新都要整份重建，新舊兩份也會短暫同時存在記憶體裡。

## 總結

| Pattern | 解決的問題 |
|---|---|
| 1. 不可變快照 + `atomic.Pointer` | 讀取端被更新的鎖擋住 |
| 2. Refresh-ahead | 由請求承擔更新成本；使用者斷線取消更新 |
| 3. 有期限的 last-known-good | 依賴一故障，立刻失去可用的資料；撤銷被誤當成故障 |
| 4. Backoff + jitter | 故障時重試過度；所有 Pod 同時重試 |
| 5. 可取消的迴圈 + 狀態轉換告警 | goroutine 洩漏；故障時 log 洪水 |

這些 pattern 都不新，也不需要第三方套件。下次看到「握著鎖去呼叫外部服務」的程式碼時，可以先問一個問題：**這個請求真的需要等嗎？** 如果資料很小、可以整份載入，也能接受短暫的延遲，答案通常是不需要。
