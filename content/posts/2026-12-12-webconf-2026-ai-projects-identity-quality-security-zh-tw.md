---
title: "兩年長出近 500 個 AI 專案，我們如何守住身分、品質與資安——WebConf Taiwan 2026 演講回顧"
date: 2026-12-12T10:00:00+08:00
draft: false
slug: webconf-2026-ai-projects-identity-quality-security-zh-tw
share_img: /images/2026-12-12/cover.jpg
categories:
  - AI
  - MCP
  - OAuth2
  - DevOps
---

[![演講封面：兩年長出近 500 個 AI 專案，我們如何守住身分、品質與資安](/images/2026-12-12/cover.jpg)](/images/2026-12-12/cover.jpg)

*WebConf Taiwan 2026 Day 1，瓶蓋工廠台北製造所 M 棟。（原投影片第 1 頁，可點圖放大。）*

12 月 11 日在 [WebConf Taiwan 2026](https://webconf.tw/) 分享了「兩年長出近 500 個 AI 專案，我們如何守住身分、品質與資安」，這是我今年最後一場公開演講，也是第一次參加 WebConf。這篇文章把 45 分鐘的內容整理成文字，方便沒到現場的朋友快速掌握重點。

故事從一張圖開始：2025 年 1 月，公司內部每月不重複的 AI 專案是 183 個；22 個月後，這個數字成長到 593 個。**沒有人規劃要長出這麼多專案**，它們是 Claude Code、Skill 與各家新工具普及之後自然冒出來的。生態系長得太快，平台團隊沒辦法由上而下控制每一個專案，真正能設計的，是讓它健康生長的規則。

<!--more-->

## 演講資訊與資料

| 項目 | 內容 |
| --- | --- |
| 活動 | [WebConf Taiwan 2026](https://webconf.tw/) |
| 日期 | 2026 年 12 月 11 日（Day 1）15:20 – 16:05 |
| 地點 | 瓶蓋工廠台北製造所 M 棟 |
| 講者 | 吳柏毅（Bo-Yi Wu / appleboy） |
| 長度 | 45 分鐘，共 41 頁投影片 |
| 主題 | AI Agent、Backend、DevOps、Security |

- 投影片（附講者備註）：[appleboy.github.io/slides/2026/1211-webconf-talk][slides-source]
- Speaker Deck：[兩年長出近 500 個 AI 專案][speakerdeck]

本文截圖皆取自上述投影片，可點擊圖片查看大圖。

## 22 個月，183 → 593 個專案

[![Project 數量 22 個月成長 3.2 倍，從 183 到 593](/images/2026-12-12/project-growth.jpg)](/images/2026-12-12/project-growth.jpg)

*每月不重複 Project 數，最後兩個月明顯加速：457（+24%）、593（+30%）。（原投影片第 3 頁）*

推動這條曲線的有三股力量：

1. **Claude Code 問世**：Agent 走進終端機與日常開發。
2. **Skill 出現**：團隊流程可以被封裝成可重用的能力。
3. **廠商新工具陸續推出**：各家 AI 開發工具與 EDA 廠商工具持續導入。

這些專案的形式五花八門，有 Web Service、CLI、MCP Server，也有各種 Bot 與腳本。數量變多本身不是問題，問題是**風險也跟著被放大**：每個專案各自處理登入、各自保存 API Key、各自決定品質標準，平台團隊很快就會失去全貌。

WebConf 2026 的年度主題是「湧現」，Tagline 是 **AGENT・CONNECTIONS・CODE**，剛好可以對應這場演講要回答的三個問題：

| Tagline | 要回答的問題 | 我們訂的規則 |
| --- | --- | --- |
| AGENT | 誰能用？ | 每個 Agent 都有可撤銷的身分，CLI 走 Device Flow，Token 看得到、撤得掉 |
| CONNECTIONS | 能接什麼？ | 每個能力都以 Skill + MCP 接入，MCP Gateway 守入口，邊界明確 |
| CODE | 寫出來的東西能不能信？ | 每一行 code 都經過 AI 審查與 CI 掃描，人只在頭尾介入 |

整場演講的前半段談**品質**：人為把關、AI 主導；後半段談**資安**：當 MCP 與 Agent 多到管不過來，認證要收斂到同一個入口。

## 一、軟體開發流程變化：讓 Skill 成為團隊規範

[![讓 Skill 成為團隊的開發規範：從 plan 到 merge 的指令地圖](/images/2026-12-12/skill-workflow.jpg)](/images/2026-12-12/skill-workflow.jpg)

*每個 Skill 就是流程裡的一步，中間由 AI 自動迭代，人只在頭尾把關。（原投影片第 5 頁）*

我們把開發流程拆成七個步驟，每一步都對應一個 Skill：

1. **規劃（人）**：`/plan-feature` 產出 `plan.md`，人確認後才交給 AI。
2. **開發（AI）**：依 `plan.md` 實作。
3. **品質把關（AI）**：`/simplify`、`/security-review`、`/code-review`。
4. **提交（AI）**：`/commit-message` 產生 Conventional Commit。
5. **開 PR（AI）**：`/pr-prepare` 產生 PR 描述。
6. **審查迴圈（AI）**：`/loop` 搭配 `/copilot-review`，查 → 修 → 再審。
7. **合併（人）**：CI 綠燈後由人做最終把關。

重點不是指令本身，而是**團隊明確約定哪些步驟交給 AI 自己跑、哪些一定要人把關**。這些 Skill 放在 [appleboy/skills](https://github.com/appleboy/skills)，全團隊與全 CI 共用。

`/plan-feature` 裡我最重視的是「先畫設計圖」這一步：在寫任何程式碼之前，先用 Mermaid 把要動到的範圍畫出來，標出新增與既有的部分，節點控制在 15–20 個以內。人在核准階段看圖，比看一大段文字更容易發現錯誤的邊界或漏掉的呼叫。

### 最後一層把關：PR Preview

[![PR Preview：Mermaid 架構圖、可重現的驗證步驟與 Evidence](/images/2026-12-12/pr-preview.jpg)](/images/2026-12-12/pr-preview.jpg)

*Reviewer 最重視的是證據。（原投影片第 7 頁）*

`/pr-prepare` 開出來的 PR 描述包含三樣東西：

- **依實際 diff 重畫的 Mermaid 架構圖**：最後做出來的可能跟當初規劃的不同，Reviewer 對照兩張圖才看得出偏離。
- **可重現的驗證步驟**：讓 QA 同仁照著做，確認結果是否如預期。
- **Evidence**：UI 變更附 before / after 截圖（桌機 1280×800，響應式再加手機 390×844）；效能相關變更附 base 與 head 的中位數、p95 與變異。

其中有一條規則很重要：**沒做就標 Not run 並寫原因，不能編數字**。純後端、文件或 CI 的變更則標 N/A。AI 很容易「好心」補上看起來合理的數據，這條規則就是用來防這件事的。

### 維護 AGENTS.md / CLAUDE.md

[![維護 AGENTS.md / CLAUDE.md：只放工作規則，行為細節放 docs/](/images/2026-12-12/agents-md.jpg)](/images/2026-12-12/agents-md.jpg)

*讓 Agent 每次開工都讀得到團隊規則。（原投影片第 8 頁）*

CLAUDE.md 只放工作規則，產品行為細節放到 `docs/`，再用對照表索引。裡面最重要的一項，是**把 CI 會檢查的項目全部包成指令**（`make generate`、`build`、`test`、`lint`），要求 AI 開 PR 前自己先跑過，PR 就不用來回修正。

維護方式也很簡單：Agent 走偏或不照慣例，就是補規則的訊號；把規則寫清楚、指向對應文件，跟著 PR 一起審查，合併後全團隊的 Agent 都讀得到。

另外也推薦 JetBrains 的 [Modern Go Guidelines](https://github.com/JetBrains/go-modern-guidelines)。Coding Agent 常寫出過時的 Go，一是訓練資料落後，二是舊寫法在訓練資料中出現得更頻繁（`for i := 0; i < n; i++` 遠多於 `for i := range n`）。這份 Skill 會依 `go.mod` 的版本，引導 Agent 使用 `slices.Contains`、`cmp.Or`、`max`，甚至 Go 1.26 的 `errors.AsType[T]` 等現代寫法。

### AI 寫得更快，CI 要把得更嚴

[![AI 寫得更快，CI 把關要更完整：Coverity 與 Trivy 是上線門檻](/images/2026-12-12/ci-gate.jpg)](/images/2026-12-12/ci-gate.jpg)

*沒有通過 Coverity + Trivy，就不能 merge、不能上線。（原投影片第 10 頁）*

AI 讓程式碼產出量變大，人工 review 一定看不完，新引入的相依套件也可能帶有已知弱點。所以我們的上線門檻是：**所有軟體開發程式碼都要通過 Coverity 與 Trivy 掃描**。

- **Coverity** 掃原始碼，找出空指標、資源洩漏、注入等程式缺陷與安全弱點。
- **Trivy** 掃相依套件、容器映像與 IaC，找出已知 CVE、設定錯誤與外洩的 secrets。

機器負責大量、重複的把關，人負責最後一關。

## 二、管理團隊進度：看流程狀態，而不是問進度

[![CI 串起 Jira，看板就是真實進度](/images/2026-12-12/jira-ci.jpg)](/images/2026-12-12/jira-ci.jpg)

*PM 建立工單與最後驗收，中間由 AI 與 CI 自動推進。（原投影片第 12 頁，畫面為示範資料。）*

AI 讓 PR 變多變快，進度管理的方式也要跟著改變：從「問進度」改成「看流程狀態」。我們把流程拆成需求、規劃、開發、審查、合併五個階段，每個階段都有明確的訊號：Issue 狀態、`plan.md` 已確認、PR 開出、Review 通過、已合併。

三個原則：

1. Issue key 寫進 branch 名稱與 PR 描述，全程對得起來。
2. 用 Issue、PR、CI、Review 的狀態當作進度，不靠口頭回報。
3. 關注卡點，例如 PR 等待審查的時間、CI 失敗、被退回的次數，而不是工時。

光有 Skill 不夠，**每張工單都要跑同一條 CI**：自動測試、自動流轉狀態、自動回報。沒有統一的 CI，看板只是手動填的表；有了 CI，每一格都是自動回報的真實進度。

### 串接 Gitea、Jira：MCP 是首選

要讓 Agent 跑完上面整套流程，就必須接上公司內部的 Gitea、Jira 或其他第三方系統。做法有兩種：讓每位開發者安裝 Gitea CLI、Jira CLI，或是集中部署 MCP。

公司的軟體開發者超過 5,000 人，如果每個人自己裝 CLI，版本、設定與登入方式都會各自為政，管理成本難以想像。因此我們以 **MCP 為首選**：集中部署，更新一次全員生效，認證與權限也能集中管理。

## 三、導入 MCP：最大的問題是寫死的 API Key

[![導入 MCP 最大的問題：API Key 明碼寫死](/images/2026-12-12/api-key-problem.jpg)](/images/2026-12-12/api-key-problem.jpg)

*API Key 散落在設定檔、Git 與 shell history。（原投影片第 15 頁）*

這場只談遠端 MCP（HTTP），不談 Stdio。導入遠端 MCP 最常見的做法，是把 `Authorization: Bearer sk-...` 明碼寫在 `settings.json`，結果被 commit 進 Git；改用 CLI 的 `--header` 參數也一樣是明碼，還多留了一份在 shell history。**API Key 一旦外洩，任何人都能冒用你的身分。**

解法是 MCP 規範中的 OAuth 授權流程。它不難，但要先了解四個角色：

| 角色 | 範例 | 負責 |
| --- | --- | --- |
| Client | Claude Code、Codex CLI | 代表使用者登入、保管 Token，呼叫 MCP 時帶上 |
| 瀏覽器（使用者） | 你 | 登入帳號、確認授權範圍、按下允許 |
| Authorization Server | AuthGate | 驗證身分、徵得同意、簽發 Token、公開 JWKS |
| Resource Server | MCP Server | 持有工具與資料，驗證 Token 決定放不放行 |

CLI 屬於 public client，沒有 client secret，所以要靠 PKCE 保護登入流程。Client ID 是公開識別，不是密碼。

[![MCP Server 不只提供工具，還要做 Auth](/images/2026-12-12/mcp-auth-burden.jpg)](/images/2026-12-12/mcp-auth-burden.jpg)

*工具只是起點，Auth 才是 MCP Owner 最大的門檻。（原投影片第 18 頁）*

問題在於，MCP Owner 原本只想提供工具與資料，現在卻還要回 401 並透過 `resource_metadata` 指路（RFC 9728）、驗證 JWT 的簽章與 scope、綁定 Audience（RFC 8707）。如果還要自己當授權伺服器，工作更多。這對大部分 Service Owner 來說是很高的門檻。

### 入口驗證交給 Gateway，業務權限留在服務

[![入口驗證交給 MCP Gateway，業務權限留在服務](/images/2026-12-12/mcp-gateway.jpg)](/images/2026-12-12/mcp-gateway.jpg)

*授權伺服器發 Token，Gateway 守入口，Backend 管工具與資料。（原投影片第 19 頁）*

所以我們在中間加了一層 **MCP Gateway**（Kong + `mcp-oauth2` 外掛），三者分工如下：

- **Authorization Server**：使用者登入與同意授權、簽發 Token、公開 JWKS。
- **MCP Gateway**：回 401 challenge、提供 Protected Resource Metadata（PRM）、離線驗證 JWT 的簽章、`iss`、`aud`、`exp`，並檢查入口 scope。
- **MCP Backend**：驗證 Gateway 的共享憑證與身分 headers，業務權限仍自己檢查，並依 subject 隔離資料。

要特別說明兩件事。第一，**Gateway 不代替使用者登入**，登入仍由 Client 向 Authorization Server 完成。第二，**信任邊界**：Backend 不對外開 port，只在私有網路接收 Gateway 的請求，外部直接送一個 `X-MCP-Subject: admin` header 是騙不過它的。

[![入口通過，不代表能用所有工具](/images/2026-12-12/scope-check.jpg)](/images/2026-12-12/scope-check.jpg)

*只有 `issues:read` 的 Token 呼叫 `create_issue`，入口放行，但 Backend 回 403。（原投影片第 21 頁）*

入口通過不代表能用所有工具。同一顆只有 `issues:read` 的 Token 呼叫 `whoami` 可以成功，改呼叫 `create_issue` 時，Gateway 一樣放行，但 Backend 檢查後回 `403`，因為缺少 `issues:write`。**入口驗證集中到 Gateway，工具層級的權限仍由服務自己把關。**

當然 Gateway 也有取捨：它是多一個要維運的服務，如果只有一台 MCP Server，自行驗證仍然適用。實作細節可以參考 [kong-mcp-oauth2](https://github.com/appleboy/kong-mcp-oauth2) 專案，以及先前整理的 [Kong + Signet MCP OAuth2 整合文章](/2026/06/kong-signet-mcp-oauth-zh-tw/)。

## 四、如何管理 Agent：Coding CLI 佔七成以上用量

公司內部 AI 用量最大宗的是 **Coding CLI Agent**，佔全公司 70% 以上，包含 Claude Code、OpenAI Codex、OpenCode 與 EDA Tool。管理這些工具要處理三件事：安裝與更新、API Key、登入認證。

我們的做法是用 **CCH（Coding CLI Helper）** 作為統一入口：

1. 使用者不需要自行安裝工具。
2. API Key 由 IT 統一配置，不需自行申請。
3. 透過 OAuth 2.0 自動申請及更新憑證。

[![CCH 查看登入狀態與 Device Code 登入流程](/images/2026-12-12/cch-device-login.jpg)](/images/2026-12-12/cch-device-login.jpg)

*`cch auth status` 一行看全部工具，`cch auth login --device` 讓沒有瀏覽器的環境也能登入。（原投影片第 25 頁）*

這裡要特別強調 **Device Code 流程非常重要**。公司很多環境都要經過跳板機，跳板機多半是純 Linux、沒有圖形介面與瀏覽器，無法走一般的瀏覽器跳轉。Device Code 讓使用者在自己的電腦開啟連結、輸入驗證碼，就能完成授權。

[![總結：需要統一認證接口](/images/2026-12-12/unified-auth.jpg)](/images/2026-12-12/unified-auth.jpg)

*數量爆炸、各自為政、身分不明，三個原因讓我們需要統一認證接口。（原投影片第 26 頁）*

講到這裡，前面的 Skill、Jira、CI、Gitea、MCP 與各種 CLI，全部都需要認證。近 500 個專案、每天還在新增的 Application 與 Agent，不可能每一個都自己做登入。所以需要一個統一入口，這就是 **AuthGate**。

## 五、AuthGate：統一身分認證

AuthGate 要解決的是三個問題：

1. **認證各自造輪子**：每個服務自己接 LDAP，bind 帳密散落各處，LDAP 異動時全部一起改，也沒有統一的登入紀錄。
2. **Token 沒人管**：誰有有效 Token、何時過期、能不能撤銷，都答不出來，出事時沒有快速撤銷的路。
3. **看不到誰在用**：誰有權限、核准了哪些 scope，稽核報表得翻散落的日誌。

[![Device Flow + PKCE：讓 CLI / MCP 不寫死金鑰](/images/2026-12-12/device-flow-pkce.jpg)](/images/2026-12-12/device-flow-pkce.jpg)

*整個流程沒有寫死的金鑰，Token 存進 OS keyring。（原投影片第 29 頁）*

CLI 與 MCP 的登入流程如下：

1. CLI 向 AuthGate 要 device code 與 user code，並帶上 PKCE `code_challenge`。
2. CLI 顯示驗證網址與 user code。
3. 使用者在瀏覽器透過公司 SSO 登入並授權，**帳密只出現在這一步**。
4. CLI 在背景 polling，等待授權完成。
5. AuthGate 以 `code_verifier` 驗證 PKCE，簽發 access token 與 refresh token。
6. Token 存進作業系統 keyring，不落地到設定檔。

### 讓每位同仁查得到、管得住

AuthGate 不只是給 IT 稽核用的，每位同仁都會需要知道：我什麼時候、從哪裡登入過？手上有哪些 Token？什麼時候到期？需要時能不能馬上撤銷？

[![Token 自助管理：看得到、撤得掉](/images/2026-12-12/token-self-service.jpg)](/images/2026-12-12/token-self-service.jpg)

*每個 Token 的簽發者、範圍與到期時間一覽無遺，懷疑外洩可以自己馬上撤銷。（原投影片第 32 頁）*

- **已連結的應用程式**：列出名下所有 Token，包含類型（存取權杖短效、重新整理權杖較長效）、scope 與到期時間，可以單筆撤銷或全部撤銷，不用等 IT。
- **授權過的應用程式**：列出授權過哪些應用程式、授權範圍與存取的資源網址。授權不是永久的，不用就自己收回，需要時再重新授權。
- **稽核日誌**：每個 Token 事件都有紀錄，回答「誰、何時、從哪裡、對哪個資源做了什麼」。

這裡要補充一點：撤銷按鈕能停止 refresh token 繼續換發，但已發出的 JWT access token 在資源端何時開始被拒絕，取決於資源端的驗證方式。這部分在 [HWDC 2026 的演講回顧](/2026/10/ai-identity-auth-governance-zh-tw/)中有更完整的說明。

[![臨時或專案 API Key：綁定應用程式、強制到期](/images/2026-12-12/project-api-key.jpg)](/images/2026-12-12/project-api-key.jpg)

*不走 OAuth 的服務，也能申請一把綁定應用程式、會到期的 API Key。（原投影片第 35 頁）*

有些 Service 不需要串完整的 OAuth 流程，同仁可以自助申請**臨時或專案 API Key**：

- 金鑰會綁定 OAuth 應用程式並繼承其存取範圍，只能選 Owner 已授權的 App Client。
- 到期時間可選 4 小時、1 天、7 天、30 天或自訂，**最長 90 天**，建議選足以滿足需求的最短期限。
- 金鑰以 `agk_` 開頭，系統只儲存 SHA-256 雜湊值，建立後只顯示一次。

## 六、如何在兩個月內導入全公司

最後一段是大家最常問的：這套東西怎麼推得動？我們把導入拆成八週、四個里程碑：

| 週次 | 里程碑 | 主要工作 |
| --- | --- | --- |
| 第 1–2 週 | 打好地基 | AuthGate 與 MCP Gateway 上線，盤點現有的 MCP、Skill、Bot 與 CLI |
| 第 3–4 週 | CLI 先行 | 發布 CCH 統一入口，Device Flow 支援純 Linux 跳板機，試點團隊先導入 |
| 第 5–6 週 | MCP 遷移 | 既有 MCP 掛上 Gateway，Owner 只寫 Tool 邏輯；不走 OAuth 的服務改申請 API Key |
| 第 7–8 週 | 收斂與稽核 | 停用寫死的舊金鑰，稽核與 Token 自助管理上線，未導入的專案逐一追蹤 |

原則是**新舊並行、不增加 MCP Owner 的負擔、每週用導入率追蹤進度**。

### CLI 先行：以 Claude Code 為例

[![先導入 CLI：以 Claude Code 為案例的近 30 天使用量](/images/2026-12-12/claude-code-rollout.jpg)](/images/2026-12-12/claude-code-rollout.jpg)

*近 30 天簽發 183,769 個 Access Token，94% 是 refresh token 自動換發。（原投影片第 37 頁，圖表數值為約略值。）*

以 Claude Code 為例，近 30 天的數據：

- 簽發 **183,769** 個 Access Token，其中 **173,279 個（94%）是 refresh token 自動換發**，使用者新授權只有 10,490 個。
- 憑證驗證 10,760 次，平均每天 359 次；單日最高簽發 8,294 個 Access Token。
- 新註冊的個人 API 金鑰為 **0**。

這代表導入之後，同仁幾乎不需要重新登入，體驗沒有變差，也不再需要自己申請長期金鑰。唯一要提醒大家的是：第一次使用時會看到 Consent 授權同意頁，確認應用程式與範圍後再按同意。

### 看不懂的表單，換成引導流程

[![表單看不懂沒關係，改用引導流程取代](/images/2026-12-12/guided-onboarding.jpg)](/images/2026-12-12/guided-onboarding.jpg)

*使用者只回答「想做什麼」，OAuth 設定由系統決定。（原投影片第 39 頁）*

原本註冊 OAuth 應用程式要填用戶端類型（公開或機密）、授權類型（RFC 8628、RFC 6749）、存取原則（Entra 群組）、OIDC scope（`openid`、`offline_access`）……每個欄位都是專有名詞，公司內部幾乎沒有人看得懂。

**複雜度不能丟給每個開發者。** 所以我們把表單換成引導流程，先問一個情境問題：你現在想做什麼？選項只有兩個，「使用現成工具或服務」或「串接自己開發的程式」，OAuth 設定交給系統決定。進階使用者仍然可以直接填寫完整設定。

### 再做一個 MCP，幫 Service Owner 改程式

[![做一個 MCP 讓 Service Owner 無腦符合 OAuth](/images/2026-12-12/oauth-onboarding-mcp.jpg)](/images/2026-12-12/oauth-onboarding-mcp.jpg)

*掃描、修正、驗證三步驟，Service Owner 只要說一句話。（原投影片第 40 頁，工具名稱為示意。）*

表單解決了，接下來是程式碼。我們做了一個 OAuth onboarding MCP，提供掃描專案、說明需求、註冊用戶端、產生與套用修正、驗證流程、檢查 Gateway 設定等工具。Service Owner 只要對 AI 說一句「**幫我讓這個服務符合 OAuth**」，MCP 就會掃描出還沒做認證的位置，產生 401、PRM、JWT 驗證的修改，最後自動跑一遍流程確認可以登入、可以呼叫。

用 AI 的方式解決 AI 導入的問題，這大概是這兩年最有感的地方。

## 總結：靠三件事守住

[![總結：守住身分、品質、資安](/images/2026-12-12/summary.jpg)](/images/2026-12-12/summary.jpg)

*演講最後帶回去的檢查清單。（原投影片第 41 頁）*

| 面向 | 做法 |
| --- | --- |
| **身分 Identity** | AuthGate 統一登入、Device Flow 支援 CLI、Token 看得到撤得掉 |
| **品質 Quality** | Plan 先行、PR Review、CI Gate 自動把關，人為把關、AI 主導 |
| **資安 Security** | MCP Gateway 統一入口、OAuth 驗證不再寫死金鑰、授權與稽核可追蹤 |

回頭看這兩年，我最大的體會是：**生態系湧現的速度，一定比任何審核流程快**。與其要求每個專案自律，不如把正確的路鋪成最好走的路：用 Skill 把流程變成預設、用 CI 把品質變成門檻、用 AuthGate 與 MCP Gateway 把認證變成共用能力，再用 CCH、引導流程和 MCP 把複雜度吸收掉。

專案數字還會繼續長，規則也要跟著調整。如果你的團隊也正在經歷類似的成長，可以先挑一條最常用的路徑，例如一個 CLI 或一個 MCP 服務，完整走過登入、授權、品質把關與稽核，再把它變成下一個專案的範本。

感謝 WebConf 主辦單位的邀請，也謝謝現場聽眾的提問與交流。更多細節歡迎參考[完整投影片][slides-source]與 [Speaker Deck][speakerdeck]。

[slides-source]: https://appleboy.github.io/slides/2026/1211-webconf-talk/
[speakerdeck]: https://speakerdeck.com/appleboy/liang-nian-chang-chu-jin-500-ge-ai-zhuan-an
