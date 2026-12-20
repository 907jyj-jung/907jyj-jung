![JYJ Jung — Systems, AI Agent Security & Formal Verification](assets/header.svg)

<p align="left">
  <a href="https://907jyj-jung.github.io/vetagent/"><img src="https://img.shields.io/badge/Live%20App-VetAgent%20Scanner-0ea5e9?style=flat-square" alt="VetAgent Live App" /></a>
  <a href="https://907jyj-jung.github.io"><img src="https://img.shields.io/badge/web-907jyj--jung.github.io-10b981?style=flat-square" alt="Website" /></a>
  <a href="https://github.com/907jyj-jung?tab=repositories"><img src="https://img.shields.io/badge/license-MIT-52525b?style=flat-square" alt="MIT Open Source" /></a>
</p>

Independent systems & security engineer in Seoul building **zero-dependency verification and supply-chain security tooling for AI coding agents** (**xAI Grok Build**, **Claude Code**, **Codex**, **Cursor**, and **MCP**).

---

### Main Project

#### 🛡️ [**vetagent**](https://github.com/907jyj-jung/vetagent) `v2.0.0` — **[Try Live Browser Engine ↗](https://907jyj-jung.github.io/vetagent/)**
**Zero-dependency supply-chain security engine (Shell AST + JS/Py Dataflow Taint + Emoji-Smuggling Decoder) & zero-build Grok Build plugin.**
- Paste **any public GitHub `owner/repo`** into the 0-second client-side web app to audit `SKILL.md`, `.grok-plugin/`, `.claude-plugin/`, `hooks.json`, `AGENTS.md`, and `.mcp.json` before running `--trust`.
- **12 OWASP LLM / CWE rules (100% Recall · 0% FPR on 25-case Red-Team evasion benchmark vs 26.7% Naive Regex):** resolves quote/variable-split shell commands (`c""url | b'a'sh`, `${IFS}`, `$A$B`), traces JS/TS/Python constant-folded taint flows into `fetch`/`urllib`/`execSync`, decodes invisible Unicode Tag-Block & Emoji Variation-Selector smuggling, exports **SARIF 2.1.0**, and supports Stage-2 **xAI Grok 4.7** semantic auditing.
- Install zero-build in `xai-org/grok-build` (`${GROK_PLUGIN_ROOT}/runtime/cli.js`): `grok plugin marketplace add 907jyj-jung/vetagent && grok plugin install vetagent --trust`

---

### Selected Systems Research

| Project | Version | Live URL | Focus |
| :--- | :---: | :---: | :--- |
| [**binoracle**](https://github.com/907jyj-jung/binoracle) | [`v0.2.0`](https://github.com/907jyj-jung/binoracle/releases/tag/v0.2.0) | [Docs ↗](https://907jyj-jung.github.io/binoracle/) | Zero-dependency binary reverse engineering engine & **CEGIS differential equivalence prover** — 120+ opcode WASM 1.0 decoder/lifter (`i32`/`i64`/Linear Memory), Basic-Block CFG, BinDiff semantic differ, 1,000-vector V8 oracle + counterexample shrinker. |
| [**with-grok-builder**](https://github.com/907jyj-jung/with-grok-builder) | — | — | **Grok Bot Studio** — Human-in-the-loop voice-to-bot agent studio powered by xAI Grok & Voice STT with a hard HTTP `403` approval gate. |

---

### Engineering Principles

- **Deterministic Verification First:** Use real binary decoders, static AST/Unicode parsers, and execution oracles before trusting probabilistic model output.
- **Zero-Friction Open Tooling:** Ship zero-dependency engines that run natively in both CLI and browser with open standards (SARIF 2.1.0, MCP, Grok Build plugins).

---

<sub>Seoul, South Korea · <a href="https://907jyj-jung.github.io">907jyj-jung.github.io</a></sub>
