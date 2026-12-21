# Roni Saguey

**Security tooling and the platforms AI agents run inside: an OpSec scanner, LLM routing, context compression, agent memory, and a control plane that keeps autonomous agents observable and stoppable.**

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

## Selected projects

- **[secret-condom](https://github.com/ronisaguey-ux/secret-condom)** - local agent vault: the agent holds a dummy key, a loopback proxy swaps in the real credential at egress. AES-GCM, Argon2id, per-host allowlist. `Python` `MCP`
- **[commit-condom](https://github.com/ronisaguey-ux/commit-condom)** - Uses a dummy token with the following configurable gates: commit size, file count and secret patterns behind a credential-isolating proxy. `TypeScript`
- **[memory-condom](https://github.com/ronisaguey-ux/memory-condom)** - append-only agentic persistent memory with a hard write-time token budget, rendered prefix-cache friendly. `TypeScript`
- **[tool-call-compactor](https://github.com/ronisaguey-ux/tool-call-compactor)** - Compresses bloated json tool call schema into summarized descriptions lowering token overhead by 90%+ and lowering hallucinations. `TypeScript` `MCP`
- **[rust-graph](https://github.com/ronisaguey-ux/rust-graph)** - Rebuild of Tree-Sitter in rust, code knowledge graph for 43 languages: one static Rust binary, zero crates, byte-deterministic. `Rust`
- **[token-condom](https://github.com/ronisaguey-ux/token-condom)** - write time output filtration for junk before it wastes your agents input tokens, full logs always saved `TypeScript`
- **[anti-spiral](https://github.com/ronisaguey-ux/anti-spiral)** - catches a reasoning loop while it is generated and aborts the turn. `TypeScript`
- **[context-rot-detector](https://github.com/ronisaguey-ux/context-rot-detector)** - context-degradation telemetry so compaction fires at the right token. `Python` `DuckDB`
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
