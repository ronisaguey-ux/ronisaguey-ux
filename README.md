# Roni Saguey

<div align="center">

[![Projects](https://img.shields.io/badge/Projects-46-16181d?style=flat-square)](https://github.com/ronisaguey-ux?tab=repositories)
[![Focus](https://img.shields.io/badge/Focus-Security%20tooling%20%C2%B7%20Agent%20infrastructure-1a56db?style=flat-square)](https://github.com/ronisaguey-ux?tab=repositories)
[![Resume](https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-92400e?style=flat-square)](./Roni-Saguey-Resume.pdf)

</div>

Self-taught AI accelerated SWE in South Florida. I ship end to end: architecture, implementation, tests, deployment. Mostly
Python, Rust, TypeScript/Node and shell. I am allergic to slop.

## Flagship: [Shengcun](https://codeberg.org/ronisaguey/shengcun-showcase) - defensive OpSec engine

One standard-library Python engine that audits a codebase the way an attacker reads it, then probes a live target
in the authorised direction.

- **Static:** secret detection, AST and taint analysis source to sink, container/Kubernetes/CI manifests,
  supply-chain pins, model-weight deserialization, agent/MCP surfaces. 35 scanner domains, 150 test files, zero
  third-party runtime dependencies, native SARIF 2.1.0 and CycloneDX output, a pre-push gate.
- **Dynamic:** form enumeration, marker payloads, reflected/encoded XSS, error leakage, blind SQLi, EASM
  discovery, an authorised port scan. Every request is scope-checked, rate-limited and non-destructive.
- Measured at 8.3 s over 100 Python files against Bandit's 4.1 s and Semgrep's 44.6 s. A lite edition is being
  cut for release under AGPL-3.0; the full edition will launch as a proprietary SaaS.

`Python` `AST` `Taint` `SARIF` `CycloneDX` `OpSec`

## Flagship: [safety-condom](https://github.com/ronisaguey-ux/safety-condom) - agent guardrail stack

Local guardrail stack for OpenCode agents. A Llama Prompt Guard 2 22M→86M injection cascade screens model inputs,
a calibrated Merlin classifier scores every proposed tool call, and a stripped-payload LlamaFirewall AlignmentCheck
judge on DeepSeek V4.1 Flash reviews high-risk calls in tainted sessions. One shared Node daemon, its own OpenCode
plugin, zero token-condom code changes; every threshold, path, alert route and decision is configurable and logged.

`TypeScript` `ONNX` `LlamaFirewall` `MCP`

## Flagship: [rust-graph](https://github.com/ronisaguey-ux/rust-graph) - code knowledge graph

Rebuild of Tree-Sitter in Rust: one static binary with zero crates that lexes 43 languages and streams symbols,
calls, imports and per-function value flow. Byte-deterministic, memory-bounded, and honest by construction —
every edge is marked extracted or inferred, never guessed.

`Rust` `Static analysis` `Code graph`

## Selected projects

### My condom stack

The boundary layer every agent on this machine runs inside - each condom guards one boundary, and they compose.

- **[secret-condom](https://github.com/ronisaguey-ux/secret-condom)** - local agent vault: the agent holds a dummy key, a loopback proxy swaps in the real credential at egress. AES-GCM, Argon2id, per-host allowlist. `Python` `MCP`
- **[commit-condom](https://github.com/ronisaguey-ux/commit-condom)** - uses a dummy token with configurable gates: commit size, file count and secret patterns behind a credential-isolating proxy. `TypeScript`
- **[safety-condom](https://github.com/ronisaguey-ux/safety-condom)** - local guardrail stack for OpenCode agents: Llama Prompt Guard 2 22M→86M injection cascade, calibrated Merlin tool-call classifier, and stripped-payload LlamaFirewall AlignmentCheck judge on DeepSeek V4.1 Flash. One shared daemon, full decision logging, every threshold configurable. `TypeScript` `ONNX` `LlamaFirewall`
- **[memory-condom](https://github.com/ronisaguey-ux/memory-condom)** - append-only agentic persistent memory with a hard write-time token budget, rendered prefix-cache friendly. `TypeScript`
- **[tool-call-condom](https://github.com/ronisaguey-ux/tool-call-condom)** - lets agents search and retrieve tool schemas on demand: bloated JSON tool-call schemas become an index of summarized descriptions, with the full schema fetched only when a tool is called. 90%+ token cut, fewer hallucinations. `TypeScript` `MCP`
- **[token-condom](https://github.com/ronisaguey-ux/token-condom)** - write-time output filtration for junk before it wastes your agent's input tokens, full logs always saved. `TypeScript`
- **[spiral-condom](https://github.com/ronisaguey-ux/spiral-condom)** - catches a reasoning loop while it is generated and aborts the turn. `TypeScript`
- **[context-condom](https://github.com/ronisaguey-ux/context-condom)** - context-degradation telemetry so compaction fires at the right token. `Python` `DuckDB`
- **[wake-condom](https://github.com/ronisaguey-ux/wake-condom)** - the agent wake path: Telegram long-poll, watchers and the wake-budget MCP tool; no wake over 200 tokens, enforced at creation and fire. `TypeScript` `MCP`
- **[dependency-condom](https://github.com/ronisaguey-ux/dependency-condom)** - cached AST dependency graph over configs, units, scripts and web assets; blocks edits that would break a dependant. `Python` `AST`
- **[history-condom](https://github.com/ronisaguey-ux/history-condom)** - offline search vault over agent tool calls and Telegram history: SQLite FTS5 BM25 x recency, redacted, append-only. `Python` `SQLite FTS5` `MCP`

### Other projects

- **[AI-coding-orchestrator](https://github.com/ronisaguey-ux/AI-coding-orchestrator)** - multi-lane autonomous fix executor with failover and verification. `Python`
- **[Helpotron](https://github.com/ronisaguey-ux/Helpotron)** - Agentic SaaS for academic work shipped and used, parked before launch. `Python` `FastAPI` `React 19`
- **[T2B](https://github.com/ronisaguey-ux/T2B)** - permit-data lead qualification: municipal ETL, Twilio and Telegram loops, Stripe credits. `Python` `FastAPI` `PostgreSQL`
- **[oculus-lite](https://github.com/ronisaguey-ux/oculus-lite)** - the engineering half of a trading system: matching core, risk gating, backtester. `Rust` `Flutter`

## What I run daily

A persistent multi agent system working on whatever tasks I see fit, using a model
router with ranked failover, a tool-definition compactor, append-only memory, a credential proxy, and a one-key
control plane that kills in-flight work and interrupts every session. If an agent cannot be stopped reliably, it
is not ready to run unattended.

## Stack

Python, Rust, TypeScript/JavaScript, Bash, SQL. FastAPI, Express, React, PostgreSQL, SQLite (WAL), Docker, Linux,
systemd, Cloudflare tunnels, git. LLM infrastructure: routing and failover, MCP, agent memory, context
compression, evals. Security: AST and taint analysis, SARIF, secrets scanning, pre-push gates, sandbox auditing.
Computer vision: OpenCV, YOLO ONNX, OCR. Browser automation: Puppeteer, CDP.

46 public repositories.

## Contact

- Email: business@rs-systems-web.com
- Site: [rs-systems-web.com](https://rs-systems-web.com)
- Location: South Florida, United States (US Eastern)
- All repositories: https://github.com/ronisaguey-ux?tab=repositories
