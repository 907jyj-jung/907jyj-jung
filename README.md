### Hi, I'm JYJ Jung (`@907jyj-jung`)

**Indie Builder** focused on **AI Agent Infrastructure**, **Multi-Model Protocol Engineering**, and **Human-in-the-Loop Verification Systems**.

I build zero-bloat, local-first developer tools that bridge **xAI Grok**, **Anthropic Claude**, **OpenAI GPT**, and **Google Gemini** — emphasizing strict safety boundaries, sandboxed execution, and protocol interoperability.

---

### Featured Repositories

| Repository | What It Solves | Highlights |
| :--- | :--- | :--- |
| [**vm-intern**](https://github.com/907jyj-jung/vm-intern) | **Supervised Isolated Worker MCP Server** — lets subscribed frontier AIs (Claude Code, Gemini CLI, Codex, Grok Build, Cursor) offload file edits & test-fix loops to local/small models (Ollama/vLLM) inside isolated Git worktree or Docker sandboxes. | `MCP Server` · `allowedFiles` contract · Error-signature Circuit Breaker · Explicit Approval Gate · Zero runtime deps |
| [**wirefork**](https://github.com/907jyj-jung/wirefork) | **4-Way LLM Wire-Protocol Translator & Session Fork Proxy** — translates requests, tool calls, and responses bidirectionally across Anthropic Claude ↔ Google Gemini ↔ OpenAI GPT ↔ xAI Grok, records redacted `.tape.jsonl`, and replays offline in CI for `$0`. | 4-way Canonical IR · Tool-call translation · Secret redaction · Mid-session Turn Fork · Zero runtime deps |
| [**with-grok-builder**](https://github.com/907jyj-jung/with-grok-builder) | **Grok Bot Studio** — Human-in-the-loop voice-to-bot agent studio powered by xAI Grok & Voice STT (`grok-voice-transcribe-2.0`). | `Express` · `Zod` · `Vitest` · Hard HTTP `403` approval gate before disk generation |

---

### Engineering Principles

- **Deterministic Gates First:** Enforce file boundaries, approval states, and unit tests in code before trusting probabilistic outputs.
- **Protocol-Native Interoperability:** Build against open wire schemas and MCP rather than locking into a single vendor or brittle UI wrapper.
- **Local-First Cost Efficiency:** Push repetitive compile/test retries and offline CI replays onto local compute so frontier model budgets go strictly toward high-leverage reasoning.

---

### Core Stack

![TypeScript](https://img.shields.io/badge/TypeScript-18181B?style=flat-square&logo=typescript&logoColor=3178C6)
![Node.js](https://img.shields.io/badge/Node.js-18181B?style=flat-square&logo=nodedotjs&logoColor=339933)
![Python](https://img.shields.io/badge/Python-18181B?style=flat-square&logo=python&logoColor=3776AB)
![Docker](https://img.shields.io/badge/Docker-18181B?style=flat-square&logo=docker&logoColor=2496ED)
![Git](https://img.shields.io/badge/Git-18181B?style=flat-square&logo=git&logoColor=F05032)
![MCP](https://img.shields.io/badge/MCP-18181B?style=flat-square&logoColor=FFFFFF)

`xAI Grok` · `Anthropic Claude` · `OpenAI GPT` · `Google Gemini` · `Ollama` · `Vitest`

---

<sub>Seoul, South Korea · Building open-source AI developer infrastructure.</sub>
