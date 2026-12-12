---
title: "Nearly 500 AI Projects in Two Years: How We Kept Identity, Quality, and Security Under Control — WebConf Taiwan 2026 Recap"
date: 2026-12-12T10:00:00+08:00
draft: false
slug: webconf-2026-ai-projects-identity-quality-security-en
share_img: /images/2026-12-12/cover.jpg
categories:
  - AI
  - MCP
  - OAuth2
  - DevOps
---

[![Talk cover: Nearly 500 AI projects in two years, and how we kept identity, quality, and security under control](/images/2026-12-12/cover.jpg)](/images/2026-12-12/cover.jpg)

*WebConf Taiwan 2026, Day 1, POPOP Taipei, Building M. (Slide 1. The slides are in Traditional Chinese; click any image to enlarge.)*

On December 11, I spoke at [WebConf Taiwan 2026](https://webconf.tw/) with a talk titled "Nearly 500 AI Projects in Two Years: How We Kept Identity, Quality, and Security Under Control." It was my last public talk of the year and my first time at WebConf. This post turns the 45-minute session into text for anyone who couldn't be there.

The story starts with one chart. In January 2025, our company had 183 unique AI projects per month. Twenty-two months later, that number had grown to 593. **Nobody planned for this many projects.** They emerged on their own once Claude Code, Skills, and a wave of new tools became widely available. The ecosystem grew too fast for a platform team to control from the top down. What we could design were the rules that let it grow in a healthy way.

<!--more-->

## Talk Information and Materials

| Item | Details |
| --- | --- |
| Event | [WebConf Taiwan 2026](https://webconf.tw/) |
| Date | December 11, 2026 (Day 1), 15:20 – 16:05 |
| Venue | POPOP Taipei, Building M |
| Speaker | Bo-Yi Wu (appleboy) |
| Length | 45 minutes, 41 slides |
| Topics | AI Agent, Backend, DevOps, Security |

- Slides with speaker notes (Traditional Chinese): [appleboy.github.io/slides/2026/1211-webconf-talk][slides-source]
- Speaker Deck: [Nearly 500 AI projects in two years][speakerdeck]

All screenshots in this post come from the slides above.

## 22 Months, 183 → 593 Projects

[![Project count grew 3.2x in 22 months, from 183 to 593](/images/2026-12-12/project-growth.jpg)](/images/2026-12-12/project-growth.jpg)

*Unique projects per month. Growth sped up sharply in the last two months: 457 (+24%) and 593 (+30%). (Slide 3)*

Three forces drove this curve:

1. **Claude Code arrived**: agents moved into the terminal and into everyday development.
2. **Skills appeared**: team workflows could be packaged as reusable capabilities.
3. **Vendors kept shipping new tools**: AI development tools and EDA vendor tools kept coming in.

These projects take many shapes: web services, CLIs, MCP servers, bots, and scripts. The number itself isn't the problem. The problem is that **risk grows with it**. When every project handles its own login, stores its own API keys, and sets its own quality bar, the platform team quickly loses the big picture.

WebConf 2026's theme was "Emergence," with the tagline **AGENT・CONNECTIONS・CODE**. Each word maps neatly to one of the three questions this talk set out to answer:

| Tagline | Question | Our rule |
| --- | --- | --- |
| AGENT | Who can use it? | Every agent has a revocable identity. CLIs use Device Flow, and tokens are visible and revocable |
| CONNECTIONS | What can it connect to? | Every capability plugs in through Skill + MCP. The MCP Gateway guards the entrance, and boundaries are explicit |
| CODE | Can we trust what it writes? | Every line of code goes through AI review and CI scanning. Humans step in only at the start and the end |

The first half of the talk covered **quality**: humans set the gates, AI does the work. The second half covered **security**: once MCP servers and agents multiply beyond what anyone can track, authentication has to converge on a single entry point.

## 1. How Development Changed: Skills as Team Standards

[![Make Skills the team's development standard: a command map from plan to merge](/images/2026-12-12/skill-workflow.jpg)](/images/2026-12-12/skill-workflow.jpg)

*Each Skill is one step in the workflow. AI iterates in the middle; humans gate the beginning and the end. (Slide 5)*

We split the development workflow into seven steps, each backed by a Skill:

1. **Plan (human)**: `/plan-feature` produces `plan.md`, and a human approves it before AI takes over.
2. **Develop (AI)**: implement according to `plan.md`.
3. **Quality checks (AI)**: `/simplify`, `/security-review`, `/code-review`.
4. **Commit (AI)**: `/commit-message` writes a Conventional Commit.
5. **Open a PR (AI)**: `/pr-prepare` writes the PR description.
6. **Review loop (AI)**: `/loop` with `/copilot-review` — check, fix, review again.
7. **Merge (human)**: once CI is green, a human makes the final call.

The commands themselves aren't the point. The point is that **the team explicitly agrees on which steps AI runs on its own and which always need a human**. These Skills live in [appleboy/skills](https://github.com/appleboy/skills) and are shared by the whole team and all CI pipelines.

The step I value most in `/plan-feature` is "sketch the design as a diagram." Before any code is written, the scope of the change is drawn in Mermaid, with new and existing parts marked and the diagram kept to 15–20 nodes. When a human reviews the plan, a diagram makes a wrong boundary or a missing call much easier to spot than a wall of text.

### The Last Gate: PR Preview

[![PR Preview: Mermaid architecture diagram, reproducible verification steps, and evidence](/images/2026-12-12/pr-preview.jpg)](/images/2026-12-12/pr-preview.jpg)

*Evidence is what reviewers care about most. (Slide 7)*

The PR description generated by `/pr-prepare` contains three things:

- **A Mermaid diagram redrawn from the actual diff**: what gets built may differ from what was planned, and reviewers can only spot the drift by comparing the two diagrams.
- **Reproducible verification steps**: so QA can follow them and confirm the result is as expected.
- **Evidence**: before/after screenshots for UI changes (desktop at 1280×800, plus mobile at 390×844 for responsive work), and median, p95, and variance for base vs. head on performance-related changes.

One rule matters a lot here: **if you didn't run it, mark it "Not run" with a reason — never make up numbers.** Pure backend, docs, or CI changes are marked N/A. AI is very good at "helpfully" filling in plausible-looking data, and this rule exists to stop exactly that.

### Maintaining AGENTS.md / CLAUDE.md

[![Maintaining AGENTS.md / CLAUDE.md: working rules only, behavior details in docs/](/images/2026-12-12/agents-md.jpg)](/images/2026-12-12/agents-md.jpg)

*Make sure the agent reads the team's rules every time it starts work. (Slide 8)*

CLAUDE.md holds working rules only. Product behavior details live in `docs/`, indexed by a lookup table. The single most important item in it is **wrapping every check CI runs into commands** (`make generate`, `build`, `test`, `lint`) and requiring the AI to run them before opening a PR. That eliminates most of the back-and-forth on PRs.

Maintaining it is simple: when an agent drifts or ignores a convention, that's the signal to add a rule. Write the rule clearly, point it at the relevant doc, and review it in a PR like any other change. Once it's merged, every agent on the team reads it.

I also recommend JetBrains' [Modern Go Guidelines](https://github.com/JetBrains/go-modern-guidelines). Coding agents tend to write outdated Go for two reasons: their training data lags behind, and older idioms appear far more often in that data (`for i := 0; i < n; i++` vastly outnumbers `for i := range n`). This Skill reads the Go version from `go.mod` and steers the agent toward modern code such as `slices.Contains`, `cmp.Or`, `max`, and even Go 1.26's `errors.AsType[T]`.

### AI Writes Faster, So CI Must Gate Harder

[![AI writes faster, so CI gating must be more complete: Coverity and Trivy are release gates](/images/2026-12-12/ci-gate.jpg)](/images/2026-12-12/ci-gate.jpg)

*Without passing Coverity and Trivy, nothing gets merged or released. (Slide 10)*

AI greatly increases the volume of code. Human reviewers can't keep up, and newly added dependencies may carry known vulnerabilities. So our release gate is: **all software code must pass Coverity and Trivy scans.**

- **Coverity** scans source code for defects and security weaknesses such as null pointers, resource leaks, and injection.
- **Trivy** scans dependencies, container images, and IaC for known CVEs, misconfigurations, and leaked secrets.

Machines handle the high-volume, repetitive gating. Humans own the final gate.

## 2. Managing Team Progress: Watch Workflow State, Don't Ask for Updates

[![CI wired into Jira makes the board reflect real progress](/images/2026-12-12/jira-ci.jpg)](/images/2026-12-12/jira-ci.jpg)

*The PM creates the ticket and signs off at the end; AI and CI move it through the middle. (Slide 12, demo data.)*

With AI producing more PRs, faster, progress tracking has to change too: from asking people for updates to watching workflow state. We split the workflow into five stages — requirements, planning, development, review, and merge — each with a clear signal: issue status, `plan.md` approved, PR opened, review passed, merged.

Three principles:

1. Put the issue key in the branch name and PR description so everything stays traceable.
2. Use the state of issues, PRs, CI, and reviews as the progress report, not verbal updates.
3. Watch for bottlenecks — how long PRs wait for review, CI failures, how often work is sent back — not hours worked.

Skills alone aren't enough. **Every ticket runs through the same CI pipeline**: automatic tests, automatic status transitions, automatic reporting. Without a shared CI, the board is just a spreadsheet people fill in by hand. With it, every cell is real progress reported automatically.

### Connecting Gitea and Jira: MCP First

For an agent to run this whole workflow, it has to connect to our internal Gitea, Jira, or other third-party systems. There are two ways to do that: have every developer install a Gitea CLI and a Jira CLI, or deploy MCP servers centrally.

We have more than 5,000 software developers. If each of them installs their own CLIs, versions, configuration, and login methods all diverge, and the management cost becomes enormous. So **MCP is our first choice**: deploy it centrally, update it once for everyone, and manage authentication and permissions in one place.

## 3. Adopting MCP: The Biggest Problem Is Hard-Coded API Keys

[![The biggest problem with adopting MCP: hard-coded plaintext API keys](/images/2026-12-12/api-key-problem.jpg)](/images/2026-12-12/api-key-problem.jpg)

*API keys scattered across config files, Git, and shell history. (Slide 15)*

This talk covered remote (HTTP) MCP only, not stdio. The most common way to set up a remote MCP server is to put `Authorization: Bearer sk-...` in plaintext in `settings.json`, which then gets committed to Git. Passing it through a CLI `--header` flag is just as plaintext, and leaves another copy in shell history. **Once an API key leaks, anyone can impersonate you.**

The fix is the OAuth authorization flow defined in the MCP spec. It isn't hard, but you need to understand the four roles first:

| Role | Example | Responsibility |
| --- | --- | --- |
| Client | Claude Code, Codex CLI | Signs in on the user's behalf, holds the token, and sends it with every MCP call |
| Browser (user) | You | Signs in, reviews the requested scopes, and clicks Allow |
| Authorization Server | AuthGate | Verifies identity, obtains consent, issues tokens, publishes JWKS |
| Resource Server | MCP Server | Owns the tools and data, validates tokens, and decides whether to let requests through |

A CLI is a public client with no client secret, so PKCE is what protects its login flow. The client ID is a public identifier, not a password.

[![An MCP server must handle auth, not just provide tools](/images/2026-12-12/mcp-auth-burden.jpg)](/images/2026-12-12/mcp-auth-burden.jpg)

*Tools are just the starting point; auth is the biggest hurdle for MCP owners. (Slide 18)*

The catch is that MCP owners only wanted to provide tools and data. Now they also have to return 401 with a pointer via `resource_metadata` (RFC 9728), validate JWT signatures and scopes, and bind the audience (RFC 8707). If they also run their own authorization server, the work multiplies. For most service owners, that's a steep barrier.

### Entry Validation at the Gateway, Business Permissions in the Service

[![Entry validation goes to the MCP Gateway, business permissions stay in the service](/images/2026-12-12/mcp-gateway.jpg)](/images/2026-12-12/mcp-gateway.jpg)

*The authorization server issues tokens, the gateway guards the entrance, and the backend owns tools and data. (Slide 19)*

So we put an **MCP Gateway** in the middle (Kong with the `mcp-oauth2` plugin). The responsibilities split three ways:

- **Authorization Server**: user login and consent, token issuance, JWKS publication.
- **MCP Gateway**: returns the 401 challenge, serves Protected Resource Metadata (PRM), validates JWT signature, `iss`, `aud`, and `exp` offline, and checks entry-level scope.
- **MCP Backend**: verifies the gateway's shared credential and identity headers, still enforces business permissions itself, and isolates data by subject.

Two points deserve emphasis. First, **the gateway does not log in on the user's behalf**; the client still logs in with the authorization server. Second, **the trust boundary**: the backend exposes no public port and only accepts requests from the gateway over a private network, so sending an `X-MCP-Subject: admin` header from outside won't fool it.

[![Passing the entrance doesn't mean you can use every tool](/images/2026-12-12/scope-check.jpg)](/images/2026-12-12/scope-check.jpg)

*A token with only `issues:read` calls `create_issue`: the gateway lets it through, but the backend returns 403. (Slide 21)*

Getting through the entrance doesn't mean you can use every tool. A token with only `issues:read` can call `whoami` successfully. When the same token calls `create_issue`, the gateway still lets it through, but the backend checks and returns `403` because `issues:write` is missing. **Entry validation is centralized at the gateway; tool-level permissions are still enforced by the service.**

The gateway has a tradeoff, of course: it's one more service to operate. If you only have a single MCP server, validating tokens yourself is still a reasonable choice. For implementation details, see the [kong-mcp-oauth2](https://github.com/appleboy/kong-mcp-oauth2) project and my earlier post on [integrating Kong and Signet for MCP OAuth2](/2026/06/kong-signet-mcp-oauth-en/).

## 4. Managing Agents: Coding CLIs Account for Over 70% of Usage

The largest share of AI usage inside the company comes from **coding CLI agents** — more than 70% — including Claude Code, OpenAI Codex, OpenCode, and EDA tools. Managing them means handling three things: installation and updates, API keys, and login.

Our answer is **CCH (Coding CLI Helper)** as the single entry point:

1. Users don't install tools themselves.
2. IT configures API keys centrally; nobody has to request one.
3. Credentials are obtained and refreshed automatically through OAuth 2.0.

[![CCH login status and Device Code login flow](/images/2026-12-12/cch-device-login.jpg)](/images/2026-12-12/cch-device-login.jpg)

*`cch auth status` shows every tool in one line, and `cch auth login --device` lets environments without a browser log in. (Slide 25)*

I want to stress that **the Device Code flow is essential**. Many of our environments are reached through jump hosts, which are usually headless Linux machines without a GUI or browser, so the usual browser-redirect login doesn't work. Device Code lets users open a link on their own computer, enter a code, and complete the authorization there.

[![Summary: we need a unified authentication entry point](/images/2026-12-12/unified-auth.jpg)](/images/2026-12-12/unified-auth.jpg)

*Explosive growth, siloed implementations, and unclear identity: three reasons we needed a unified auth entry point. (Slide 26)*

By this point, everything mentioned so far — Skills, Jira, CI, Gitea, MCP, and the various CLIs — needs authentication. With nearly 500 projects and new applications and agents appearing every day, there's no way each of them can build its own login. We needed one shared entry point, and that's **AuthGate**.

## 5. AuthGate: Unified Identity and Authentication

AuthGate addresses three problems:

1. **Everyone reinventing authentication**: each service connects to LDAP on its own, bind credentials are scattered everywhere, every LDAP change means updating all of them, and there's no unified login record.
2. **Nobody manages tokens**: who holds a valid token, when it expires, whether it can be revoked — no one can answer, and there's no fast way to revoke access when something goes wrong.
3. **No visibility into who's using what**: who has access and which scopes were approved can only be pieced together from scattered logs.

[![Device Flow + PKCE: no hard-coded keys for CLIs and MCP](/images/2026-12-12/device-flow-pkce.jpg)](/images/2026-12-12/device-flow-pkce.jpg)

*No hard-coded keys anywhere in the flow; tokens are stored in the OS keyring. (Slide 29)*

Here's how CLIs and MCP clients log in:

1. The CLI requests a device code and user code from AuthGate, including a PKCE `code_challenge`.
2. The CLI displays the verification URL and user code.
3. The user signs in through company SSO in a browser and approves. **Credentials appear only in this step.**
4. The CLI polls in the background until authorization completes.
5. AuthGate verifies PKCE with the `code_verifier` and issues an access token and a refresh token.
6. The tokens are stored in the operating system's keyring, never written to a config file.

### Everyone Can See and Control Their Own Access

AuthGate isn't just an audit tool for IT. Every employee eventually needs to know: when and from where did I log in? Which tokens do I hold? When do they expire? Can I revoke them right now if I need to?

[![Token self-service: visible and revocable](/images/2026-12-12/token-self-service.jpg)](/images/2026-12-12/token-self-service.jpg)

*Issuer, scope, and expiry for every token at a glance. If a leak is suspected, users can revoke immediately themselves. (Slide 32)*

- **Connected applications**: lists every token in the user's name, including type (short-lived access tokens, longer-lived refresh tokens), scope, and expiry. Users can revoke one token or all of them without waiting for IT.
- **Authorized applications**: lists which applications the user has authorized, the scopes granted, and the resource URLs they can reach. Authorization isn't permanent: revoke it when you stop using an app, and authorize again when you need it.
- **Audit logs**: every token event is recorded, answering "who did what, to which resource, when, and from where."

One caveat: revoking stops a refresh token from issuing new tokens, but when an already-issued JWT access token starts being rejected depends on how the resource server validates it. My [HWDC 2026 talk recap](/2026/10/ai-identity-auth-governance-zh-tw/) (in Chinese) covers this in more depth.

[![Temporary or project API keys: bound to an application, with mandatory expiry](/images/2026-12-12/project-api-key.jpg)](/images/2026-12-12/project-api-key.jpg)

*Services that don't use OAuth can still get an API key that's bound to an application and expires. (Slide 35)*

Some services don't need the full OAuth flow, so employees can request **temporary or project API keys** on their own:

- The key is bound to an OAuth application and inherits its access scope. Only app clients the owner has authorized can be selected.
- Expiry options are 4 hours, 1 day, 7 days, 30 days, or custom, **up to 90 days**. Pick the shortest period that meets your needs.
- Keys start with `agk_`, the system stores only their SHA-256 hash, and each key is shown only once at creation.

## 6. Rolling It Out Company-Wide in Two Months

The last part covered the question I get asked most: how do you actually get people to adopt this? We split the rollout into eight weeks and four milestones:

| Weeks | Milestone | Main work |
| --- | --- | --- |
| 1–2 | Lay the foundation | Launch AuthGate and the MCP Gateway; inventory existing MCP servers, Skills, bots, and CLIs |
| 3–4 | CLI first | Release CCH as the single entry point; Device Flow supports headless Linux jump hosts; pilot teams go first |
| 5–6 | Migrate MCP | Put existing MCP servers behind the gateway so owners only write tool logic; non-OAuth services switch to API keys |
| 7–8 | Consolidate and audit | Disable old hard-coded keys; launch audit logs and token self-service; follow up on every project that hasn't migrated |

The principles: **run old and new side by side, add no burden for MCP owners, and track adoption rate every week.**

### CLI First: Claude Code as the Case Study

[![CLI first: Claude Code usage over the last 30 days](/images/2026-12-12/claude-code-rollout.jpg)](/images/2026-12-12/claude-code-rollout.jpg)

*183,769 access tokens issued in the last 30 days; 94% were automatic refresh-token renewals. (Slide 37; chart values are approximate.)*

Using Claude Code as the example, here are the numbers from the last 30 days:

- **183,769** access tokens issued, of which **173,279 (94%) were automatic refresh-token renewals**. Only 10,490 came from new user authorizations.
- 10,760 credential validations, an average of 359 per day; the peak was 8,294 access tokens issued in a single day.
- **0** new personal API keys registered.

In other words, after the rollout people almost never have to log in again. The experience didn't get worse, and nobody needs to request long-lived keys anymore. The one thing to tell everyone: the first time you use a tool, you'll see a consent page. Check the application and scopes, then click Allow.

### Replace the Confusing Form with a Guided Flow

[![If the form is confusing, replace it with a guided flow](/images/2026-12-12/guided-onboarding.jpg)](/images/2026-12-12/guided-onboarding.jpg)

*Users only answer "what are you trying to do?" and the system decides the OAuth settings. (Slide 39)*

Registering an OAuth application used to mean filling in client type (public or confidential), grant types (RFC 8628, RFC 6749), access policy (Entra groups), and OIDC scopes (`openid`, `offline_access`). Every field is jargon, and almost nobody in the company understood it.

**Complexity can't be pushed onto every developer.** So we replaced the form with a guided flow that starts with one question: what are you trying to do? There are only two options — "use an existing tool or service" or "integrate with something I'm building" — and the system works out the OAuth settings. Advanced users can still fill in the full configuration directly.

### Build Another MCP to Fix Service Owners' Code

[![An MCP that makes OAuth compliance effortless for service owners](/images/2026-12-12/oauth-onboarding-mcp.jpg)](/images/2026-12-12/oauth-onboarding-mcp.jpg)

*Scan, fix, verify: a service owner only needs to say one sentence. (Slide 40; tool names are illustrative.)*

With the form solved, the next problem was the code. We built an OAuth onboarding MCP with tools to scan a project, explain the requirements, register a client, generate and apply patches, verify the flow, and check the gateway configuration. A service owner just tells the AI, "**make this service OAuth-compliant**." The MCP finds where authentication is missing, generates the changes for 401, PRM, and JWT validation, and finally runs the whole flow to confirm that login and calls both work.

Using AI to solve the problems of adopting AI has probably been the most satisfying part of these two years.

## Summary: Three Things Hold It Together

[![Summary: protecting identity, quality, and security](/images/2026-12-12/summary.jpg)](/images/2026-12-12/summary.jpg)

*The checklist to take home from the talk. (Slide 41)*

| Area | Approach |
| --- | --- |
| **Identity** | Unified login via AuthGate, Device Flow for CLIs, tokens that are visible and revocable |
| **Quality** | Plan first, PR review, automatic CI gates — humans set the gates, AI does the work |
| **Security** | MCP Gateway as the single entrance, OAuth instead of hard-coded keys, traceable authorization and audit logs |

Looking back on these two years, my biggest takeaway is this: **an ecosystem will always emerge faster than any approval process can keep up with.** Instead of asking every project to police itself, make the right path the easiest path: use Skills to make the workflow the default, CI to make quality a gate, AuthGate and the MCP Gateway to make authentication a shared capability, and then CCH, guided flows, and MCP to absorb the complexity.

The numbers will keep growing, and the rules will need to keep evolving with them. If your team is going through similar growth, start with your most-used path — a single CLI or a single MCP service — and take it all the way through login, authorization, quality gates, and auditing. Then turn it into the template for the next project.

Thanks to the WebConf organizers for the invitation, and to everyone in the audience for the questions and conversations. For more detail, see the [full slides][slides-source] and [Speaker Deck][speakerdeck].

[slides-source]: https://appleboy.github.io/slides/2026/1211-webconf-talk/
[speakerdeck]: https://speakerdeck.com/appleboy/liang-nian-chang-chu-jin-500-ge-ai-zhuan-an
