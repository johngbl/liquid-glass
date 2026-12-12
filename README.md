# Liquid Glass — Agent Skill

![License](https://img.shields.io/badge/license-MIT-green)

> **Self-contained `SKILL.md` for Apple-style Liquid Glass & Progressive Blur UIs across React (`@glasscn-app` + `shadcn` CLI), Svelte/Solid/Vue, and pure CSS / Tailwind v4.**

## What This Skill Solves

AI-generated "glassmorphism" typically fails in three ways: flat muddy gray cards with no ambient backdrop, unreadable text over bright imagery, or React-only registry imports injected blindly into Svelte/Solid/HTML apps.

`liquid-glass` equips coding agents to:
1. **Use verified source registries first in React (`@glasscn-app` default, 314 items)** via `npx`/`bunx`/`pnpm dlx shadcn@latest`, plus opt-in fallbacks (`@liquikit`, `@einui`, `@glasscn`, `@website-glass`, `bilalgursen/liquid-glass`, `21st.dev`).
2. **Support Svelte 5 (`shadcn-svelte`), SolidJS (`SolidUI`), Vue (`shadcn-vue`), and pure CSS / Tailwind v4** with portable `.glass-surface` / `.glass-liquid-control` OKLCH tokens, stepped progressive-blur edges, and cross-browser SVG `feDisplacementMap` refraction.
3. **Respect Light or Dark briefs**, the two-layer hierarchy (`material` content panes vs. `liquid` floating controls), GPU blur budgets, `@supports` / `prefers-reduced-transparency` / `prefers-reduced-motion`, and WCAG AA contrast.

## Installation

Once published, install globally across Antigravity, OpenCode, Claude Code, Cursor, Codex, and compatible `agentskills.io` harnesses:

```bash
npx skills add johngbl/liquid-glass -g -y
```

Or copy `skills/liquid-glass/SKILL.md` directly into `~/.agents/skills/liquid-glass/SKILL.md`.

## Repository Structure

```text
liquid-glass/
├── skills/
│   └── liquid-glass/
│       └── SKILL.md          <- Self-contained skill (no external dependencies)
├── README.md
├── LICENSE
├── .gitignore
├── .gitattributes
└── .github/
    └── workflows/
        └── evals.yml         <- Structural, agentskills.io, budget & invariant gate
```

## License

Distributed under the **MIT License**.
