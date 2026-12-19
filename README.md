### Hi, I'm JYJ Jung (`@907jyj-jung`)

**Indie Builder** focused on **AI Agent Infrastructure**, **Compiler-Level Multi-Model Synthesis**, and **Human-in-the-Loop Verification Systems**.

I build local-first systems and protocol engines bridging **xAI Grok**, **Anthropic Claude**, **OpenAI GPT**, and **Google Gemini** — emphasizing AST-level semantic correctness, sandboxed execution, and deterministic safety gates.

---

### Featured Repositories

| Repository | What It Solves | Core Engineering |
| :--- | :--- | :--- |
| [**patchsynth**](https://github.com/907jyj-jung/patchsynth) `v0.2` | **AST-Level Multi-Branch Semantic Synthesizer & 4-Model Racer** — spawns or parses competing Claude, Gemini, GPT, and Grok branches at the class-method/symbol AST level, detects cross-branch arity & missing-export conflicts, and synthesizes a single Super-Patch beating every individual branch. | TypeScript Compiler API · Cross-file export & arity graph · Structural import/class splicing · Coordinate ascent + coupled pairwise crossover · Fast `--typecheck` pruning · MCP server |
| [**vm-intern**](https://github.com/907jyj-jung/vm-intern) `v0.2` | **Supervised Isolated Worker MCP Server** — lets subscribed frontier AIs (Claude Code, Gemini CLI, Codex, Grok Build, Cursor) offload file edits & test-fix loops to local/small models (Ollama/vLLM) inside isolated Git worktree or Docker (`--network none`) sandboxes. | 7-tool MCP lifecycle · `allowedFiles` + `readOnlyFiles` · Anti-cheat Test Integrity Gate w/ auto-rollback · Error-signature Circuit Breaker · Persistent USD/token savings ledger |
| [**wirefork**](https://github.com/907jyj-jung/wirefork) `v0.2` | **4-Way LLM Wire-Protocol Translator, SSE Recorder & Session Fork Proxy** — translates requests, tool calls, and live SSE streams bidirectionally across Anthropic Claude ↔ Google Gemini ↔ OpenAI GPT ↔ xAI Grok, supports live mid-session `--execute` forking, and replays JSON/SSE offline at zero cost. | 4-way Canonical IR · Live SSE streaming tee & native SSE replay · Secret redaction · Live Turn Fork · Interactive Trace Inspector UI · Zero runtime deps |
| [**with-grok-builder**](https://github.com/907jyj-jung/with-grok-builder) | **Grok Bot Studio** — Human-in-the-loop voice-to-bot agent studio powered by xAI Grok & Voice STT (`grok-voice-transcribe-2.0`). | `Express` · `Zod` · `Vitest` · Hard HTTP `403` approval gate before disk generation |

---

### Engineering Principles

- **Compiler & Execution Truth Over Heuristics:** Parse real ASTs, verify cross-branch arity/export graphs, and validate syntheses against live test suites rather than guessing with regexes or text debate.
- **Deterministic Gates First:** Enforce file boundaries, immutable test integrity, approval states, and circuit breakers in code before trusting probabilistic outputs.
- **Protocol-Native Interoperability:** Build against open wire schemas (JSON + SSE) and MCP across Grok, Claude, GPT, and Gemini rather than locking into a single vendor.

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

<sub>Seoul, South Korea · Building open-source AI developer infrastructure & compiler tooling.</sub>
