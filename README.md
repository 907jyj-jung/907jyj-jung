![JYJ Jung — AI Agent Security, Differential Verification & Binary Analysis](assets/header.svg)

<p align="left">
  <a href="https://907jyj-jung.github.io/vetagent/"><img src="https://img.shields.io/badge/Live%20App-VetAgent%20v2.1.1-0ea5e9?style=flat-square" alt="VetAgent Live App" /></a>
  <a href="https://907jyj-jung.github.io/binoracle/"><img src="https://img.shields.io/badge/Live%20Workbench-BinOracle%20v0.3-10b981?style=flat-square" alt="BinOracle Live WASM Workbench" /></a>
  <a href="https://907jyj-jung.github.io"><img src="https://img.shields.io/badge/web-907jyj--jung.github.io-6366f1?style=flat-square" alt="Website" /></a>
  <a href="https://github.com/907jyj-jung?tab=repositories"><img src="https://img.shields.io/badge/license-MIT-52525b?style=flat-square" alt="MIT Open Source" /></a>
</p>

Independent systems & security engineer in Seoul building **zero-dependency AI agent supply-chain security, differential verification, and binary analysis engines** for **xAI Grok Build**, **Claude Code**, **Codex**, **Cursor**, and **MCP**.

---

### Flagship Engineering Engines

| Project | Release | Live Browser App | Architecture & Capabilities |
| :--- | :---: | :---: | :--- |
| 🛡️ [**vetagent**](https://github.com/907jyj-jung/vetagent) | [`v2.1.1`](https://github.com/907jyj-jung/vetagent/releases/tag/v2.1.1) | [Live Scanner ↗](https://907jyj-jung.github.io/vetagent/) | **Zero-dependency AI coding-agent supply-chain security engine** (`"dependencies": {}`). Combines a **Shell AST Symbolic Evaluator (`VET-011`)**, **JS/TS/Python Dataflow Taint Analyzer (`VET-012`)**, **Emoji Variation-Selector (`U+FE00–FE0F` / `U+E0100–E01EF`) & Unicode Tag-Block (`U+E0000–E007F`) smuggling decoder**, **48-case adversarial evasion regression suite** (`28/28` tests), `.vetagentrc.json` / `vetagent-ignore`, **SARIF 2.1.0**, Stage-2 Grok 4.7 auditing, and a **zero-build Grok Build plugin** (`${GROK_PLUGIN_ROOT}/runtime/cli.js`). |
| 🔬 [**binoracle**](https://github.com/907jyj-jung/binoracle) | [`v0.3.0`](https://github.com/907jyj-jung/binoracle/releases/tag/v0.3.0) | [Live WASM Workbench ↗](https://907jyj-jung.github.io/binoracle/) | **Zero-dependency binary reverse engineering & CEGIS differential equivalence verification engine**. Features a **100% client-side Browser WASM Workbench**, multi-section WASM decoder/lifter (**~150+ decoded / ~85+ lifted opcodes**: `i32`, `i64` BigInt, `f32`/`f64`, Linear Memory, **globals**, **`.rodata` data segments**, **`0xfc` prefix ops**, **`br_table`**, aliasing-safe temp materialization), Basic-Block **CFG**, **BinDiff** semantic differ, **trap-equivalence checking**, hardened `node:vm` oracle (`codeGeneration: { strings: false }`) + Workbench CSRF Origin lock, and QuickCheck counterexample shrinking. |

---

### Quick Install (`vetagent` Zero-Build Grok Build Plugin)

```bash
grok plugin marketplace add 907jyj-jung/vetagent
grok plugin install vetagent --trust
```

---

### Engineering Principles

- **Deterministic Verification First:** Build real binary decoders, static AST/taint/Unicode analyzers, and differential execution oracles before trusting probabilistic model output.
- **Zero-Friction Open Tooling:** Ship zero-dependency TypeScript engines that compile cleanly to both Node.js and browser-native ESM with open standards (SARIF 2.1.0, MCP, Grok Build plugins) and candid threat models.

---

### Discussions & Security Contact

| Channel | Link |
| :--- | :--- |
| **Security Advisories (Private Disclosure)** | [`vetagent` Security Advisories](https://github.com/907jyj-jung/vetagent/security/advisories/new) · [`binoracle` Security Advisories](https://github.com/907jyj-jung/binoracle/security/advisories/new) |
| **Engineering Discussions & Issues** | [`vetagent` Issues & Discussions](https://github.com/907jyj-jung/vetagent/issues) · [`binoracle` Issues & Discussions](https://github.com/907jyj-jung/binoracle/issues) |

<sub>Seoul, South Korea · <a href="https://907jyj-jung.github.io">907jyj-jung.github.io</a></sub>
