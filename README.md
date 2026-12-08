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

## Flagship repositories

### [Shengcun](https://github.com/Shengcun-Scanner/shengcun-showcase) — defensive OpSec engine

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

### [rust-graph](https://github.com/ronisaguey-ux/rust-graph) — code knowledge graph, zero crates

A knowledge graph for **45 languages** in one static binary, written against the Rust standard library alone:
no parser library, no `serde`, no `regex` — the SHA-256, the JSON writer and the lexer all live in the repo.
Deterministic to the byte, memory bounded by spooling facts to disk, every edge labelled `EXTRACTED` or
`INFERRED`, and ambiguity reported as `unresolved` instead of guessed. Coverage is measured per file rather than
claimed, with each remaining fallback logged against a reproduction.
`Rust` `Lexer` `Code Graph` `Zero Dependencies`

### [memory-condom](https://github.com/ronisaguey-ux/memory-condom) — agent memory without cache misses

Append-only memory store injected into every agent turn while protecting the provider's prefix cache. One terse
fact per line, never rewritten in place, with a hard token budget enforced at write time and a renderer that is
byte-stable across sessions. Editing a heading or re-ordering a section costs a full prefix rebuild; this does
not do that.
`TypeScript` `JSONL` `Prompt Caching` `MCP`

### [secret-condom](https://github.com/ronisaguey-ux/secret-condom) — the local agent vault

The agent never touches a real key. It holds a dummy (`sc_FK_…`), sends it to a loopback proxy, and the proxy
swaps it for the real credential on the way out — per-request host allowlist, AES-GCM vault, Argon2id-derived
key. A leaked dummy is worthless anywhere except this machine.
`Python` `AES-GCM` `Argon2id` `Proxy` `MCP`

### [tool-call-compactor](https://github.com/ronisaguey-ux/tool-call-compactor) — 1,300 tools, one index

Cuts prompt cost for tool-heavy agents: thousands of MCP tool schemas are compressed into short, titled
functional definitions behind a searchable index, and the full schema is fetched only when a tool is actually
called. Measured at 90 %+ token reduction with fewer hallucinated tool calls.
`TypeScript` `MCP` `Prompt Caching`

### [commit-condom](https://github.com/ronisaguey-ux/commit-condom) — the gate before the push

Pre-push policy gate for coding agents: commit size, file count and secret patterns checked behind a
credential-isolating proxy, so a runaway agent cannot publish a 4,000-file commit or a live key. Found and fixed
a silent failure in the original where every default secret pattern was skipped — a gate that inspected nothing
and passed everything.
`TypeScript` `git hooks` `Security`

### [anti-spiral](https://github.com/ronisaguey-ux/anti-spiral) — kill reasoning loops mid-stream

Catches a genuine reasoning loop while it is being generated and aborts the turn: the same line restated instead
of progress, cut at a few hundred characters instead of tens of thousands. One measured case ran 26,669
characters of the same two lines repeated 1,006 times. Ordinary prose, code, logs and tables are left alone.
`TypeScript` `opencode plugin`

### [wake-condom](https://github.com/ronisaguey-ux/wake-condom) — every agent wake, one budget

Everything that wakes an OpenCode agent — the Telegram wake path, the budget tool, the watchers — in one repo.
No wake message may exceed 200 tokens, enforced at creation and re-checked before firing, because every wake is
a full-context turn paid for in uncached input.
`Python` `systemd` `Telegram`

### [AI-coding-orchestrator](https://github.com/ronisaguey-ux/AI-coding-orchestrator) — parallel fix lanes

Multi-lane autonomous fix-executor: parses audit plans into disjoint-file batches, drives parallel LLM lanes
with failover, applies byte-exact edits, verifies in-process, and escalates stalled steps through a three-tier
solver.
`Python`

### [oculus-lite](https://github.com/ronisaguey-ux/oculus-lite) — the engineering half of a trading system

Published on purpose, cut from the private engine: price/time matching core, strict order lifecycle with venue
emulation and reconciliation, risk gating (position, exposure, daily loss, order rate, kill switch), a
bar-by-bar backtester reporting Sharpe, drawdown, win rate and expectancy, a paper trader by default and a live
path that aborts without explicit flags and credentials, and a Flutter dashboard over the ledger. It ships as a
resume piece and is explicitly untested as a trading system.
`Rust` `Event-Driven` `Backtesting` `Risk` `Flutter`

## Also public

- [token-condom](https://github.com/ronisaguey-ux/token-condom): deterministic write-time tool-output compressor that
  collapses repetitive logs, diffs and JSON before they enter the window, so the cached prefix stays byte-exact.
- [context-rot-detector](https://github.com/ronisaguey-ux/context-rot-detector): live context-degradation telemetry —
  15 behavioural signals and the mathematical compaction knee, so compaction fires at the right token.
- [webchat-to-api-harness](https://github.com/ronisaguey-ux/webchat-to-api-harness): OpenAI/Anthropic-compatible API
  backed by a real webchat session, with full file and bash tool calling, so Aider, LiteLLM or Claude Code can drive a
  session you own.
- [routine-mcp](https://github.com/ronisaguey-ux/routine-mcp): self-crystallising routine arsenal over MCP — verified
  scripts become permanent typed tools without paying a mid-session cache rebuild. Python and Go, stdlib only.
- [free-ai](https://github.com/ronisaguey-ux/free-ai): one local endpoint in front of 50+ models across 10 providers,
  ranked fallback, linear per-model cooldown, zero dependencies.
- [Laya-jev-mcp](https://github.com/ronisaguey-ux/Laya-jev-mcp): calibrated probabilities for an agent's own decisions,
  with an `act`/`escalate` gate, so a 51/49 guess is refused instead of acted on.
- [DriftClean](https://github.com/ronisaguey-ux/DriftClean): intercepts a model's reasoning stream and scores it for
  refusal, fake compliance and off-task drift before emitting an event.
- [Helpotron](https://github.com/ronisaguey-ux/Helpotron): a multi-tenant AI study workspace I built, ran with real
  users, and parked rather than launch — shipped, used, not launched.
- [T2B](https://github.com/ronisaguey-ux/T2B): autonomous permit-data lead qualification for trade contractors —
  ETL, Twilio/Telegram conversational loops, paywalled portal, Stripe credits.
- [opencv-agentic-inspector](https://github.com/ronisaguey-ux/opencv-agentic-inspector): YOLOv10 ONNX defect detection
  with a reasoning layer that weighs an isolated blemish against a repeated fault trend.
- [lablens](https://github.com/ronisaguey-ux/lablens): photograph a lab report, get out-of-range values explained in
  plain English and grounded in reference ranges.
- [devpost-radar](https://github.com/ronisaguey-ux/devpost-radar): finds which open hackathons a given person is
  actually eligible to enter, by reading the rules page instead of the eligibility summary.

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
