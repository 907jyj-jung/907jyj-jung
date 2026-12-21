![JYJ Jung — AI Agent Security, Differential Verification & Binary Analysis](assets/header.svg)

<p align="left">
  <a href="https://907jyj-jung.github.io/vetagent/"><img src="https://img.shields.io/badge/Live%20App-VetAgent%20v3.0.0-0ea5e9?style=flat-square" alt="VetAgent Live App" /></a>
  <a href="https://907jyj-jung.github.io/binoracle/"><img src="https://img.shields.io/badge/Live%20Workbench-BinOracle%20v0.3-10b981?style=flat-square" alt="BinOracle Live WASM Workbench" /></a>
  <a href="https://907jyj-jung.github.io"><img src="https://img.shields.io/badge/web-907jyj--jung.github.io-6366f1?style=flat-square" alt="Website" /></a>
</p>

Hi, I'm JYJ Jung — an independent systems & security engineer in Seoul.

I build tools for one question: **how do you trust code an AI agent wants to run on your machine?** My answer so far is deterministic verification — real parsers, AST/taint analysis, and differential execution oracles — instead of asking another model whether it looks safe. Everything I ship is zero-dependency TypeScript that runs the same in Node and in the browser, so you can try it without installing anything.

### What I'm building

🛡️ **[vetagent](https://github.com/907jyj-jung/vetagent)** ([v3.0.0](https://github.com/907jyj-jung/vetagent/releases/tag/v3.0.0) · [live scanner](https://907jyj-jung.github.io/vetagent/))
Vet any AI coding-agent repo before you run `--trust`. Shell AST symbolic evaluation, JS/TS/Python taint tracking, and Unicode/emoji-smuggling decoding for Grok Build, Claude Code, Codex, Cursor, and MCP. Ships a 54-case adversarial regression suite (30/30 tests, CI-verified), SARIF output, and a zero-build Grok Build plugin. In December 2026 I used it to audit all 37 plugins in the official `xai-org/plugin-marketplace` catalog and 22 live public agent repos — results and honest limitations are in the README.

🔬 **[binoracle](https://github.com/907jyj-jung/binoracle)** ([v0.3.0](https://github.com/907jyj-jung/binoracle/releases/tag/v0.3.0) · [live workbench](https://907jyj-jung.github.io/binoracle/))
A binary reverse-engineering engine that doesn't just decompile — it proves. It lifts WebAssembly (~150+ decoded / ~85+ symbolically lifted opcodes), builds CFGs, diffs binaries semantically, and checks decompiled candidates against the original binary across 1,000+ adversarial fuzz vectors, shrinking any counterexample it finds. Bounded differential verification, not a formal proof — the threat model says exactly where the line is.

### Try vetagent in 10 seconds

```bash
grok plugin marketplace add 907jyj-jung/vetagent
grok plugin install vetagent --trust
```

### How I work

- **Verify, don't vibes-check.** If a claim can't be reproduced by a parser, an oracle, or a test, it doesn't go in the README.
- **Zero dependencies, zero upload.** Tools run client-side or locally; your code never leaves your machine.
- **Honest scope.** Every repo documents what it does *not* guarantee, in the threat model, up front.

### Contact

- Security disclosures: [vetagent advisories](https://github.com/907jyj-jung/vetagent/security/advisories/new) · [binoracle advisories](https://github.com/907jyj-jung/binoracle/security/advisories/new)
- Questions & ideas: [vetagent discussions](https://github.com/907jyj-jung/vetagent/discussions) · [binoracle discussions](https://github.com/907jyj-jung/binoracle/discussions)
- Web: [907jyj-jung.github.io](https://907jyj-jung.github.io)

<sub>Seoul, South Korea · building in public, one verified claim at a time</sub>
