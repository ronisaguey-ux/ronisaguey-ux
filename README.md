# Roni Saguey

**I build security tooling and the platforms AI agents run inside: an OpSec scanner, LLM routing, context
compression, agent memory, and the control plane that keeps autonomous agents observable and stoppable.**

<div align="center">

[![Projects](https://img.shields.io/badge/Projects-41-16181d?style=flat-square)](https://github.com/ronisaguey-ux?tab=repositories)
[![Focus](https://img.shields.io/badge/Focus-Security%20tooling%20%C2%B7%20Agent%20infrastructure-1a56db?style=flat-square)](#flagship-repositories)
[![Resume](https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-92400e?style=flat-square)](./Roni-Saguey-Resume.pdf)

</div>

Self-taught engineer. I ship end to end: architecture, implementation, tests, deployment. Mostly Python, Rust,
TypeScript/Node and shell. My work sits where model behaviour meets real systems — scanning a codebase the way
an attacker reads it, routing across providers, keeping agent context small, remembering what matters, and
making autonomous agents safe to leave running.

## Flagship: [Shengcun](https://github.com/Shengcun-Scanner/shengcun-showcase) — defensive OpSec engine

> The best thing I have built. One standard-library Python engine that audits code the way an attacker reads
> it, and then probes a live target in the other direction.

Static half: high-entropy secret detection, AST and taint analysis from source to sink, container and Kubernetes
manifests, CI workflows, supply-chain pins, model-weight deserialization and the new agent/MCP surfaces —
35 scanner domains, 150 test files, zero third-party runtime dependencies, native **SARIF 2.1.0** and
**CycloneDX** output, and a pre-push gate that blocks a commit before it leaves the machine.

Dynamic half: on a target you are authorised to test, it enumerates the forms a page publishes, replays them
with marker payloads and judges reflected XSS, encoded reflection, error leakage and potential blind SQLi, plus
EASM surface discovery and an authorised port scan with banners. Every outbound request is scope-checked,
rate-limited and non-destructive.

Measured at 8.3 s over 100 Python files against Bandit's 4.1 s and Semgrep's 44.6 s on the same corpus.
In development: the public showcase is [Shengcun-Scanner/shengcun-showcase](https://github.com/Shengcun-Scanner/shengcun-showcase),
a lite edition is being cut for release under **AGPL-3.0**, and the full edition will launch as a proprietary SaaS.
`Python` `AST` `Taint` `SARIF` `CycloneDX` `Git Hooks` `OpSec`

---

## By category

### 🛡️ Security & DevSecOps

**[secret-condom](https://github.com/ronisaguey-ux/secret-condom)** — the local agent vault. The agent never
touches a real key: it holds a dummy (`sc_FK_…`), sends it to a loopback proxy, and the proxy swaps in the real
credential on the way out. AES-GCM vault, Argon2id-derived key, per-request host allowlist. A leaked dummy is
worthless anywhere except this machine. `Python` `AES-GCM` `Proxy` `MCP`

**[commit-condom](https://github.com/ronisaguey-ux/commit-condom)** — the gate before the push. Commit size, file
count and secret patterns checked behind a credential-isolating proxy, so a runaway agent cannot publish a
4,000-file commit or a live key. Found and fixed a silent failure in the original where every default secret
pattern was skipped: a gate that inspected nothing and passed everything. `TypeScript` `git hooks`

### 🤖 Agent tooling

**[memory-condom](https://github.com/ronisaguey-ux/memory-condom)** — append-only agent memory injected into every
turn while protecting the provider's prefix cache. One terse fact per line, never rewritten in place, with a hard
token budget at write time and a renderer that is byte-stable across sessions. `TypeScript` `JSONL` `Prompt Caching`

**[tool-call-compactor](https://github.com/ronisaguey-ux/tool-call-compactor)** — thousands of MCP tool schemas
compressed into short, titled definitions behind a searchable index, with the full schema fetched only when a tool
is actually called. 90 %+ token reduction and fewer hallucinated tool calls. `TypeScript` `MCP`

**[token-condom](https://github.com/ronisaguey-ux/token-condom)** — deterministic write-time output compressor.
Collapses repetitive logs, diffs and JSON before they enter the window, so the cached prefix stays byte-exact and
cache-miss cost does not compound. `TypeScript` `Prompt Caching`

**[anti-spiral](https://github.com/ronisaguey-ux/anti-spiral)** — catches a genuine reasoning loop while it is
being generated and aborts the turn. One measured case ran 26,669 characters of the same two lines repeated 1,006
times; it cuts at a few hundred characters instead. `TypeScript` `opencode plugin`

**[wake-condom](https://github.com/ronisaguey-ux/wake-condom)** — everything that wakes an agent in one repo: the
Telegram wake path, the budget tool, the watchers. No wake may exceed 200 tokens, enforced at creation and
re-checked before firing, because every wake is a full-context turn. `Python` `systemd` `Telegram`

**[AI-coding-orchestrator](https://github.com/ronisaguey-ux/AI-coding-orchestrator)** — multi-lane autonomous fix
executor: audit plans into disjoint-file batches, parallel LLM lanes with failover, byte-exact edits, in-process
verification, three-tier escalation for stalled steps. `Python`

**[routine-mcp](https://github.com/ronisaguey-ux/routine-mcp)** — self-crystallising routine arsenal over MCP:
verified scripts become permanent typed tools, and a compaction publishes new titles without paying a mid-session
prefix-cache rebuild. Python and Go, stdlib only. `Python` `Go` `MCP`

**[webchat-to-api-harness](https://github.com/ronisaguey-ux/webchat-to-api-harness)** — OpenAI/Anthropic-compatible
HTTP API backed by a real webchat session, with full file and bash tool calling, so Aider, LiteLLM or Claude Code
can drive a session you own. `Node` `Puppeteer`

**[Laya-jev-mcp](https://github.com/ronisaguey-ux/Laya-jev-mcp)** — calibrated probabilities for an agent's own
decisions plus an `act`/`escalate` gate, so a 51/49 guess is refused instead of acted on. `Python` `MCP`

**[context-rot-detector](https://github.com/ronisaguey-ux/context-rot-detector)** — live context-degradation
telemetry: 15 behavioural signals and the mathematical compaction knee, so compaction fires at the right token
instead of the wrong one. `Python` `DuckDB`

**[DriftClean](https://github.com/ronisaguey-ux/DriftClean)** — intercepts a model's reasoning stream and scores it
for refusal, fake compliance and off-task drift before emitting an event. `Python`

### ⚙️ Systems & developer tooling

**[rust-graph](https://github.com/ronisaguey-ux/rust-graph)** — a code knowledge graph for **45 languages** in one
static binary, written against the Rust standard library alone: no parser library, no `serde`, no `regex` — the
SHA-256, the JSON writer and the lexer all live in the repo. Deterministic to the byte, memory bounded by spooling
facts to disk, every edge labelled `EXTRACTED` or `INFERRED`, ambiguity reported as `unresolved` instead of
guessed. Coverage is measured per file with each fallback logged against a reproduction.
`Rust` `Lexer` `Code Graph` `Zero Dependencies`

**[free-ai](https://github.com/ronisaguey-ux/free-ai)** — one local endpoint in front of 50+ models across 10
providers, ranked fallback, linear per-model cooldown, zero dependencies. `Node` `LLM Routing`

### 💼 SaaS & products

**[Helpotron](https://github.com/ronisaguey-ux/Helpotron)** — a multi-tenant AI study workspace I built and ran with
real users, then parked rather than launch: course material in, plans, questions and graded answers out, per
student isolation and metered usage. The honest version is shipped, used, not launched.
`Python` `FastAPI` `React 19` `SQLite WAL`

**[T2B](https://github.com/ronisaguey-ux/T2B)** — autonomous permit-data lead qualification for trade contractors:
municipal ETL, Twilio and Telegram conversational loops, a paywalled contractor portal with instant unlock and
Stripe credits. `Python` `FastAPI` `PostgreSQL` `Twilio`

**[ged-practice-exam-gui](https://github.com/ronisaguey-ux/ged-practice-exam-gui)** — a local GED practice exam and
tutor: a study agent that explains every answer and tracks what you keep missing. `Python`

**[lablens](https://github.com/ronisaguey-ux/lablens)** — photograph a lab report, get out-of-range values explained
in plain English and grounded in reference ranges. `Python` `OCR`

### 📈 Trading & fintech engineering

**[oculus-lite](https://github.com/ronisaguey-ux/oculus-lite)** — the engineering half of a trading system, published
on purpose and cut from the private engine: price/time matching core, strict order lifecycle with venue emulation
and reconciliation, risk gating (position, exposure, daily loss, order rate, kill switch), a backtester reporting
Sharpe, drawdown, win rate and expectancy, paper trading by default, and a live path that aborts without explicit
flags. Ships as a resume piece and is explicitly untested as a trading system.
`Rust` `Event-Driven` `Backtesting` `Risk` `Flutter`

**[crypto-experiment](https://github.com/ronisaguey-ux/crypto-experiment)** — testing whether aggregated
copy-trading signals from a public ledger can produce persistent edge. Paper-first, monitoring before capital.
`Python`

### 🧪 Hackathon builds & experiments

- [aml-hackathon](https://github.com/ronisaguey-ux/aml-hackathon): AxiomMem, a competition memory engine (FastAPI,
  SQLite WAL, embeddings) verified end to end against a live competition API.
- [opencv-agentic-inspector](https://github.com/ronisaguey-ux/opencv-agentic-inspector): YOLOv10 ONNX defect
  detection with a reasoning layer that weighs an isolated blemish against a repeated fault trend.
- [devpost-radar](https://github.com/ronisaguey-ux/devpost-radar): finds which open hackathons a given person is
  actually eligible to enter, by reading the rules page rather than the summary.

## What I run daily

A persistent multi-agent platform on Linux and systemd: autonomous agents (security scanning, research, sales, data
brokerage, content) on my own harness. Underneath: the API harness, a multi-provider LLM router with ranked failover
and per-model cooldowns, a tool-definition compactor, an append-only memory engine, a credential proxy, and a
one-key control plane that kills in-flight work and interrupts every session. If an agent cannot be stopped
reliably, it is not ready to run unattended.

## Stack

Python, Rust, TypeScript/JavaScript, Bash, SQL. FastAPI, Express, React, PostgreSQL, SQLite (WAL), Docker, Linux,
systemd, Cloudflare tunnels, git. LLM infrastructure: multi-provider routing and failover, MCP servers, agent memory,
prompt and context compression, evaluation harnesses. Security: AST and taint analysis, SARIF, secrets scanning,
pre-push policy gates, sandbox auditing. Computer vision: OpenCV, YOLO ONNX, OCR. Browser automation: Puppeteer, CDP.

41 repositories, all public. Everything here was designed, implemented, tested and deployed by hand.

## Contact

- Email: business@rs-systems-web.com
- Site: [rs-systems-web.com](https://rs-systems-web.com)
- Location: South Florida, United States (US Eastern)
- All repositories: https://github.com/ronisaguey-ux?tab=repositories
