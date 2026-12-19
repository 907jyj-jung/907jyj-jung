### Hi, I'm JYJ Jung (`@907jyj-jung`)

**Indie Builder** focused on **AI Agent Infrastructure**, **Compiler-Level Multi-Model Synthesis**, and **Human-in-the-Loop Verification Systems**.

I build local-first systems and protocol engines bridging **xAI Grok**, **Anthropic Claude**, **OpenAI GPT**, and **Google Gemini** — emphasizing AST-level semantic correctness, sandboxed execution, and deterministic safety gates.

---

### Featured Repositories

| Repository | What It Solves | Core Engineering |
| :--- | :--- | :--- |
| [**patchsynth**](https://github.com/907jyj-jung/patchsynth) | **AST-Level Multi-Branch Semantic Synthesizer & Evolutionary Code Merger** — decomposes competing Claude, Gemini, GPT, and Grok branches at the individual class-method/symbol AST level, catches cross-branch arity conflicts `git merge` misses, unions tests, and synthesizes a single Super-Patch that beats every individual branch. | TypeScript Compiler API · Cross-branch arity graph · Structural import/class splicing · Coordinate ascent + coupled pairwise crossover · McCabe CC tie-breaker |
| [**vm-intern**](https://github.com/907jyj-jung/vm-intern) | **Supervised Isolated Worker MCP Server** — lets subscribed frontier AIs (Claude Code, Gemini CLI, Codex, Grok Build, Cursor) offload file edits & test-fix loops to local/small models (Ollama/vLLM) inside isolated Git worktree or Docker sandboxes. | MCP Server · `allowedFiles` contract · Error-signature Circuit Breaker · Explicit Approval Gate · Zero runtime deps |
| [**wirefork**](https://github.com/907jyj-jung/wirefork) | **4-Way LLM Wire-Protocol Translator & Session Fork Proxy** — translates requests, tool calls, and responses bidirectionally across Anthropic Claude ↔ Google Gemini ↔ OpenAI GPT ↔ xAI Grok, records redacted `.tape.jsonl`, and replays offline in CI at zero cost. | 4-way Canonical IR · Tool-call translation · Secret redaction · Mid-session Turn Fork · Zero runtime deps |
| [**with-grok-builder**](https://github.com/907jyj-jung/with-grok-builder) | **Grok Bot Studio** — Human-in-the-loop voice-to-bot agent studio powered by xAI Grok & Voice STT (`grok-voice-transcribe-2.0`). | `Express` · `Zod` · `Vitest` · Hard HTTP `403` approval gate before disk generation |

---

### Engineering Principles

- **Compiler & Execution Truth Over Heuristics:** Parse real ASTs, verify cross-branch arity graphs, and validate syntheses against live test suites rather than guessing with regexes or text debate.
- **Deterministic Gates First:** Enforce file boundaries, approval states, and unit tests in code before trusting probabilistic outputs.
- **Protocol-Native Interoperability:** Build against open wire schemas and MCP across Grok, Claude, GPT, and Gemini rather than locking into a single vendor.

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
