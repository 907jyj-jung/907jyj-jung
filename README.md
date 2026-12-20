![JYJ Jung — Systems, Binary Verification & Multi-Model Infrastructure](assets/header.svg)

<p align="left">
  <a href="https://907jyj-jung.github.io"><img src="https://img.shields.io/badge/web-907jyj--jung.github.io-0ea5e9?style=flat-square" alt="Website" /></a>
  <a href="https://907jyj-jung.github.io/llms.txt"><img src="https://img.shields.io/badge/agent-llms.txt-10b981?style=flat-square" alt="llms.txt" /></a>
  <a href="https://github.com/907jyj-jung?tab=repositories"><img src="https://img.shields.io/badge/license-MIT-52525b?style=flat-square" alt="MIT Open Source" /></a>
</p>

Independent engineer building **local-first compilers, binary equivalence provers, and multi-model agent protocols** across **xAI Grok**, **Anthropic Claude**, **OpenAI GPT**, and **Google Gemini**.

![Open-Source Systems Ecosystem](assets/ecosystem.svg)

---

### Flagship Systems

| Project | Version | Live Docs | What It Solves |
| :--- | :---: | :---: | :--- |
| [**binoracle**](https://github.com/907jyj-jung/binoracle) | [`v0.2.0`](https://github.com/907jyj-jung/binoracle/releases/tag/v0.2.0) | [Docs ↗](https://907jyj-jung.github.io/binoracle/) | Zero-dependency binary reverse engineering engine & **CEGIS differential equivalence prover** — 120+ opcode WASM 1.0 decoder/lifter (`i32`/`i64`/Linear Memory), CFG analyzer, BinDiff semantic differ, 1,000-vector V8 oracle + counterexample shrinker, Drag-Drop Workbench UI & 5-tool MCP. |
| [**patchsynth**](https://github.com/907jyj-jung/patchsynth) | [`v0.2.0`](https://github.com/907jyj-jung/patchsynth/releases/tag/v0.2.0) | [Docs ↗](https://907jyj-jung.github.io/patchsynth/) | **AST-level multi-branch semantic synthesizer** — decomposes competing Claude/Gemini/GPT/Grok branches via the TypeScript Compiler API and evolves a single Super-Patch beating every branch. |
| [**vm-intern**](https://github.com/907jyj-jung/vm-intern) | [`v0.2.0`](https://github.com/907jyj-jung/vm-intern/releases/tag/v0.2.0) | [Docs ↗](https://907jyj-jung.github.io/vm-intern/) | **Supervised isolated worker MCP server** — offloads edits & test-fix loops to local models (Ollama/vLLM) inside Git worktree or Docker (`--network none`) sandboxes with anti-cheat test gates. |
| [**wirefork**](https://github.com/907jyj-jung/wirefork) | [`v0.2.0`](https://github.com/907jyj-jung/wirefork/releases/tag/v0.2.0) | [Docs ↗](https://907jyj-jung.github.io/wirefork/) | Zero-dependency **4-way LLM wire-protocol translator**, redacted SSE session tape recorder, mid-session model fork & offline CI replay proxy. |
| [**repogeo**](https://github.com/907jyj-jung/repogeo) | [`v0.1.0`](https://github.com/907jyj-jung/repogeo/releases/tag/v0.1.0) | [Docs ↗](https://907jyj-jung.github.io/repogeo/) | **GitHub GEO auditor & Okapi BM25 RAG simulator** — compiles ground-truth TypeScript AST exports into `llms.txt`, `llms-full.txt`, `AGENTS.md`, and Schema.org JSON-LD docs. |
| [**with-grok-builder**](https://github.com/907jyj-jung/with-grok-builder) | — | — | **Grok Bot Studio** — Human-in-the-loop voice-to-bot agent studio powered by xAI Grok & Voice STT with a hard HTTP `403` approval gate. |

---

### Engineering Thesis

- **Execution Truth Over Heuristics** — Parse real bytecode and ASTs, run isolated differential oracles and test suites, and prove correctness rather than trusting probabilistic claims.
- **Deterministic Safety Boundaries** — Enforce file contracts, immutable test hashes, network-isolated sandboxes, and explicit approval gates in code.
- **Zero-Lock-In Interoperability** — Ship zero-dependency core engines, open wire schemas, stdio MCP servers, and machine-readable `llms.txt` / `AGENTS.md` specs.

---

<sub>Seoul, South Korea · <a href="https://907jyj-jung.github.io">907jyj-jung.github.io</a></sub>
