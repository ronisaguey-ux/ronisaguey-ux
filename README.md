# Roni Saguey

**I build security tooling and the platforms AI agents run inside: an OpSec scanner, LLM routing, context
compression, agent memory, and the control plane that keeps autonomous agents observable and stoppable.**

<div align="center">

[![Projects](https://img.shields.io/badge/Projects-41-16181d?style=flat-square)](https://github.com/ronisaguey-ux?tab=repositories)
[![Focus](https://img.shields.io/badge/Focus-Security%20tooling%20%C2%B7%20Agent%20infrastructure-1a56db?style=flat-square)](#by-category)
[![Resume](https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-92400e?style=flat-square)](./Roni-Saguey-Resume.pdf)

</div>

Self-taught engineer. I ship end to end: architecture, implementation, tests, deployment. Mostly Python, Rust,
TypeScript/Node and shell. My work sits where model behaviour meets real systems — scanning a codebase the way
an attacker reads it, routing across providers, keeping agent context small, remembering what matters, and
making autonomous agents safe to leave running.

## Flagship: [Shengcun](https://codeberg.org/ronisaguey/shengcun-showcase) — defensive OpSec engine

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
In development: the public showcase is [ronisaguey/shengcun-showcase](https://codeberg.org/ronisaguey/shengcun-showcase),
a lite edition is being cut for release under **AGPL-3.0**, and the full edition will launch as a proprietary SaaS.
`Python` `AST` `Taint` `SARIF` `CycloneDX` `Git Hooks` `OpSec`

---

## By category

### Security & DevSecOps

**[secret-condom](https://github.com/ronisaguey-ux/secret-condom)** — the local agent vault. The agent never
touches a real key: it holds a dummy (`sc_FK_…`), sends it to a loopback proxy, and the proxy swaps in the real
credential on the way out. AES-GCM vault, Argon2id-derived key, per-request host allowlist. A leaked dummy is
worthless anywhere except this machine. `Python` `AES-GCM` `Proxy` `MCP`

**[commit-condom](https://github.com/ronisaguey-ux/commit-condom)** — the gate before the push. Commit size, file
count and secret patterns checked behind a credential-isolating proxy, so a runaway agent cannot publish a
4,000-file commit or a live key. Found and fixed a silent failure in the original where every default secret
pattern was skipped: a gate that inspected nothing and passed everything. `TypeScript` `git hooks`

### Agent tooling

**[memory-condom](https://github.com/ronisaguey-ux/memory-condom)** — append-only agent memory injected into every
turn while protecting the provider's prefix cache. One terse fact per line, never rewritten in place, with a hard
token budget at write time and a renderer that is byte-stable across sessions. `TypeScript` `JSONL` `Prompt Caching`

**[tool-call-compactor](https://github.com/ronisaguey-ux/tool-call-compactor)** — thousands of MCP tool schemas
compressed into short, titled definitions behind a searchable index, with the full schema fetched only when a tool
is actually called. 90 %+ token reduction and fewer hallucinated tool calls. `TypeScript` `MCP`


[lines 65-106 of 172 cut (3 KB); full output saved to /home/roni-saguey/.local/share/opencode/shell/ee30a8f12991239a66e56c46a0901a64cc127fef/sh_2716b7b1d001tMCoQJ6MDZXRek.out]


**[AI-coding-orchestrator](https://github.com/ronisaguey-ux/AI-coding-orchestrator)** — multi-lane autonomous fix executor: audit plans split into disjoint batches, parallel LLM lanes with failover, byte-exact edits, every change verified. `TypeScript` `Orchestration`

**[anti-spiral](https://github.com/ronisaguey-ux/anti-spiral)** — aborts LLM reasoning loops mid-stream: it catches the repeated line in a few hundred characters instead of tens of thousands. `TypeScript` `OpenCode Plugin`

**[context-rot-detector](https://github.com/ronisaguey-ux/context-rot-detector)** — live context-degradation telemetry for long agent sessions: 15 behavioural signals plus the mathematical compaction knee. `TypeScript` `Telemetry`

**[routine-mcp](https://github.com/ronisaguey-ux/routine-mcp)** — a self-crystallising routine arsenal over MCP: verified scripts become typed tools without paying a prefix-cache rebuild. `TypeScript` `MCP`

**[rust-graph](https://github.com/ronisaguey-ux/rust-graph)** — the code knowledge graph under this stack: 43 languages in one static Rust binary, zero crates, byte-deterministic output, every edge labelled extracted or inferred. `Rust` `Static Analysis`

### SaaS & products

**[Helpotron](https://github.com/ronisaguey-ux/Helpotron)** — a multi-tenant AI study workspace I built and ran with
real users, then parked rather than launch: course material in, plans, questions and graded answers out, per
student isolation and metered usage. The honest version is shipped, used, not launched.
`Python` `FastAPI` `React 19` `SQLite WAL`

**[T2B](https://github.com/ronisaguey-ux/T2B)** — autonomous permit-data lead qualification for trade contractors:
municipal ETL, Twilio and Telegram conversational loops, a paywalled contractor portal with instant unlock and
Stripe credits. `Python` `FastAPI` `PostgreSQL` `Twilio`

### Trading & fintech engineering

**[oculus-lite](https://github.com/ronisaguey-ux/oculus-lite)** — the engineering half of a trading system, published
on purpose and cut from the private engine: price/time matching core, strict order lifecycle with venue emulation
and reconciliation, risk gating (position, exposure, daily loss, order rate, kill switch), a backtester reporting
Sharpe, drawdown, win rate and expectancy, paper trading by default, and a live path that aborts without explicit
flags. Ships as a resume piece and is explicitly untested as a trading system.
`Rust` `Event-Driven` `Backtesting` `Risk` `Flutter`

**[crypto-experiment](https://github.com/ronisaguey-ux/crypto-experiment)** — testing whether aggregated
copy-trading signals from a public ledger can produce persistent edge. Paper-first, monitoring before capital.
`Python`

### Hackathon builds & experiments

- [aml-hackathon](https://github.com/ronisaguey-ux/aml-hackathon): AxiomMem, a competition memory engine (FastAPI,
  SQLite WAL, embeddings) verified end to end against a live competition API.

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

## Our stack

Built inside our own agent stack and recommended alongside it:

- [tool-call-compactor](https://github.com/ronisaguey-ux/tool-call-compactor) — one MCP entry point for an agent: grouped tools, budgeted results, a single config line.
- [wake-condom](https://github.com/ronisaguey-ux/wake-condom) — delivers a wake into a pinned agent session, budget-checked and quiet-hours aware.
- [commit-condom](https://github.com/ronisaguey-ux/commit-condom) — the pre-push gate these commits go through: file and line caps, conventional subjects, secret scan.
- [token-condom](https://github.com/ronisaguey-ux/token-condom) — trims tool output (JSON, logs, tables) before it reaches the model.
- [memory-condom](https://github.com/ronisaguey-ux/memory-condom) — append-only agent memory rendered into AGENTS.md, artifacts for the long text.
- [secret-condom](https://github.com/ronisaguey-ux/secret-condom) — keeps credentials out of the tree and out of every diff.

This project still runs standalone, but outside that stack you re-wire delivery, model fallback and
the commit gate yourself.
## Contact

- Email: business@rs-systems-web.com
- Site: [rs-systems-web.com](https://rs-systems-web.com)
- Location: South Florida, United States (US Eastern)
- All repositories: https://github.com/ronisaguey-ux?tab=repositories