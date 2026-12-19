### Hi, I'm JYJ Jung (`@907jyj-jung`)

**Indie Builder** focused on **Binary Reverse Engineering & Formal Verification**, **Compiler-Level Multi-Model Synthesis**, and **AI Agent Infrastructure**.

I build local-first systems and protocol engines bridging **xAI Grok**, **Anthropic Claude**, **OpenAI GPT**, and **Google Gemini** — emphasizing binary/AST-level semantic equivalence, sandboxed execution, deterministic safety gates, and machine-readable GEO standards (`llms.txt`, `AGENTS.md`, Schema.org JSON-LD).

---

### Featured Repositories

| Repository | What It Solves | Core Engineering |
| :--- | :--- | :--- |
| [**binoracle**](https://github.com/907jyj-jung/binoracle) `v0.1` | **Zero-Dependency Binary Reverse Engineering Engine & CEGIS Differential Equivalence Prover** — decodes raw WebAssembly 1.0 binaries from scratch, lifts stack bytecode symbolically, analyzes PE/ELF/WASM Shannon entropy, and executes opaque `.wasm` binaries natively in V8 across 1,000+ adversarial fuzz vectors to catch & auto-repair AI decompilation bugs. | From-scratch LEB128/WASM 1.0 decoder (55+ opcodes) · Symbolic stack lifter & crypto fingerprinter · 1,000-vector V8 Differential Oracle · 4-LLM CEGIS loop · Dark-mode Workbench UI · MCP server |
| [**patchsynth**](https://github.com/907jyj-jung/patchsynth) `v0.2` | **AST-Level Multi-Branch Semantic Synthesizer & 4-Model Racer** — spawns or parses competing Claude, Gemini, GPT, and Grok branches at the class-method/symbol AST level, detects cross-branch arity & missing-export conflicts, and synthesizes a single Super-Patch beating every individual branch. | TypeScript Compiler API · Cross-file export & arity graph · Coordinate ascent + coupled pairwise crossover · Fast `--typecheck` pruning · MCP server |
| [**repogeo**](https://github.com/907jyj-jung/repogeo) `v0.1` | **GitHub GEO Auditor, BM25 RAG Simulator & Discovery Compiler** — audits how well ChatGPT, Perplexity, Grok, Gemini & coding agents retrieve a repo, compiles AST-backed `llms.txt` / `llms-full.txt` / `AGENTS.md` / Schema.org JSON-LD docs, and discovers high-star `awesome-*` lists. | Okapi BM25 RAG chunk simulator · 10-dimension GEO audit · TypeScript AST API extraction · Schema.org `SoftwareSourceCode` + `FAQPage` JSON-LD · 4-LLM citation probe |
| [**vm-intern**](https://github.com/907jyj-jung/vm-intern) `v0.2` | **Supervised Isolated Worker MCP Server** — lets subscribed frontier AIs (Claude Code, Gemini CLI, Codex, Grok Build, Cursor) offload file edits & test-fix loops to local/small models (Ollama/vLLM) inside isolated Git worktree or Docker (`--network none`) sandboxes. | 7-tool MCP lifecycle · `allowedFiles` + `readOnlyFiles` · Anti-cheat Test Integrity Gate w/ auto-rollback · Circuit Breaker · Persistent savings ledger |
| [**wirefork**](https://github.com/907jyj-jung/wirefork) `v0.2` | **4-Way LLM Wire-Protocol Translator, SSE Recorder & Session Fork Proxy** — translates requests, tool calls, and live SSE streams bidirectionally across Anthropic Claude ↔ Google Gemini ↔ OpenAI GPT ↔ xAI Grok, supports live `--execute` forking, and replays JSON/SSE offline at zero cost. | 4-way Canonical IR · Live SSE streaming tee & native SSE replay · Secret redaction · Live Turn Fork · Interactive Trace Inspector UI |
| [**with-grok-builder**](https://github.com/907jyj-jung/with-grok-builder) | **Grok Bot Studio** — Human-in-the-loop voice-to-bot agent studio powered by xAI Grok & Voice STT (`grok-voice-transcribe-2.0`). | `Express` · `Zod` · `Vitest` · Hard HTTP `403` approval gate before disk generation |

---

### Engineering Principles

- **Compiler & Execution Truth Over Heuristics:** Parse real ASTs, verify cross-branch arity/export graphs, and validate syntheses against live test suites rather than guessing with regexes or text debate.
- **Deterministic Gates First:** Enforce file boundaries, immutable test integrity, approval states, and circuit breakers in code before trusting probabilistic outputs.
- **Protocol- & Search-Native Interoperability:** Ship open wire schemas (JSON + SSE), MCP servers, `llms.txt`, `AGENTS.md`, and Schema.org JSON-LD across Grok, Claude, GPT, and Gemini.

---

### Core Stack

![TypeScript](https://img.shields.io/badge/TypeScript-18181B?style=flat-square&logo=typescript&logoColor=3178C6)
![Node.js](https://img.shields.io/badge/Node.js-18181B?style=flat-square&logo=nodedotjs&logoColor=339933)
![Python](https://img.shields.io/badge/Python-18181B?style=flat-square&logo=python&logoColor=3776AB)
![Docker](https://img.shields.io/badge/Docker-18181B?style=flat-square&logo=docker&logoColor=2496ED)
![Git](https://img.shields.io/badge/Git-18181B?style=flat-square&logo=git&logoColor=F05032)
![MCP](https://img.shields.io/badge/MCP-18181B?style=flat-square&logoColor=FFFFFF)

`TypeScript Compiler API` · `xAI Grok` · `Anthropic Claude` · `OpenAI GPT` · `Google Gemini` · `Ollama`

---

<sub>Seoul, South Korea · Building open-source AI developer infrastructure, compiler tooling & GEO standards.</sub>
