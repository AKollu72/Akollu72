# Amrutha Kollu

Product engineer for AI systems. I build AI products end to end: the interfaces, the infrastructure under them, and the verification that makes their output safe to ship.

Currently the sole frontend engineer at an AI financial-modeling startup, where I own the product surface across two stacks (Next.js and an Eclipse Theia/Electron workspace), the contract between the AI engine and the interface, and our Auth0 identity architecture end to end.

**My thesis: generation is solved but verification isn't. That's the layer I work in.**

### 🔧 Fixel — [repo](https://github.com/AKollu72/fixel) · [npm](https://www.npmjs.com/package/fixel)

If you generate React from Figma with AI, Fixel locks the exact design values and fails CI when they drift. Deterministic token resolution before generation, prohibited-pattern enforcement, spec-locked CI verification, Figma canvas annotation plus an MCP server so coding agents can verify their own output (tested end-to-end with Claude Code).

```sh
npx fixel scan ./src   # no config, no API key, 10 seconds
```

### Elsewhere

- Contributions: LangSmith, DeepEval
- Writing: [dev.to/amruthakollu](https://dev.to/akollu72) — AI verification, design-system enforcement, production stories
- Stack: TypeScript · React/Next.js · Node · Electron · Auth0/OAuth · PostgreSQL/GraphQL · AWS · Claude API · MCP
- Talk: "Stop paying AI to guess: cutting the correction loop in design-to-code" (Nov 2026) (https://luma.com/kr63pqbs)
- Agent UI: Errand PR #12, keeps an agent's tool trace visible after runs (https://github.com/runta-dev/errand/pull/12)

📫 kolluamrutha@gmail.com · [LinkedIn](https://www.linkedin.com/in/amrutha-kollu/)
