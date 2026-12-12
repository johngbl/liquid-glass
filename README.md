# Liquid Glass — Apple HIG & Progressive Blur Agent Skill

![Version](https://img.shields.io/github/v/release/johngbl/liquid-glass?label=version&color=blue) ![License](https://img.shields.io/badge/license-MIT-green) [![Integrity Gate](https://github.com/johngbl/liquid-glass/actions/workflows/evals.yml/badge.svg)](https://github.com/johngbl/liquid-glass/actions/workflows/evals.yml) [![skills.sh](https://img.shields.io/badge/skills.sh-johngbl%2Fliquid--glass-black)](https://skills.sh/johngbl/liquid-glass)

> **Self-contained `SKILL.md` (`111` lines) for Apple-style Liquid Glass & Progressive Blur UIs across React (`@glasscn-app` + verified registries), Svelte 5 / SolidJS / Vue ports, and pure CSS / Tailwind v4.**
> Works with Antigravity, OpenCode, Claude Code, Codex, Cursor, and any `agentskills.io`-compatible harness via [skills.sh](https://skills.sh).

---

## Why This Skill Exists

AI-generated "glassmorphism" typically fails in predictable ways: flat muddy gray cards with no ambient contrast, a single masked `backdrop-blur` that ghosts scrolling text, nested card borders inside sidebars, raw cropped media edges leaking beneath floating docks, or React-only registry imports dropped into Svelte, Solid, Vue, or plain HTML apps.

`liquid-glass` prevents those failures with five tight, verifiable sections:

1. **Pulls verified registry primitives first in React (`@glasscn-app` default):** installs real components via `npx` / `bunx` / `pnpm dlx shadcn@latest`, with opt-in optical-refraction fallbacks (`@liquikit`, `@einui`, `@glasscn`, `@website-glass`, `bilalgursen/liquid-glass`, `ObaidQatan`, `rdev`, `21st.dev`).
2. **Routes cleanly to non-React stacks & zero-dependency HTML/CSS:** uses native shadcn ports (`shadcn-svelte`, `SolidUI`, `shadcn-vue`) in framework projects and ships drop-in OKLCH CSS tokens (`.glass-surface` / `.glass-liquid-control`) usable in pure CSS or Tailwind v4 alike.
3. **Enforces two-layer Apple HIG & neutral-stage discipline:** separates translucent floating chrome (`dock`, `toolbar`, `tabViewBottomAccessory`-style stacked controls) from crisp non-glass content lists and borderless sidebar groups, while preserving neutral color-grading stages in photo/media editors.
4. **Solves Progressive Blur & SVG edge refraction properly:** replaces ghost-prone single masks with 4–6 stepped blur strips (`pointer-events: none`) across scrolled lists **and** panned/zoomed media viewports, paired with smooth radial/bevel SVG `feDisplacementMap` lenses (Chromium-only, never noisy `<feTurbulence>`).
5. **Protects performance, accessibility & visual fidelity:** caps active blur/lens surfaces (`3–5` primary surfaces/viewport), enforces WCAG AA contrast over bright media, includes `@supports not` + `prefers-reduced-transparency` / `prefers-contrast: more` / `prefers-reduced-motion` / `forced-colors` fallbacks, and requires desktop + mobile Light/Dark visual verification.

---

## Repository Architecture

```text
liquid-glass/
├── skills/
│   └── liquid-glass/
│       └── SKILL.md          <- Complete self-contained skill (~10 KB, 111 lines)
├── README.md
├── LICENSE
├── .gitignore
├── .gitattributes            <- LF normalization
└── .github/
    └── workflows/
        └── evals.yml         <- CI Integrity Gate: agentskills.io, byte/line budget & invariants
```

**Design Principle:** `SKILL.md` is a single self-contained file placed under `skills/liquid-glass/SKILL.md` per the `agentskills.io` / `skills.sh` standard so `npx skills add` installs only the skill folder without repo metadata.

---

## Stack Support Matrix

| Stack | Default Path | Optical / Progressive Blur Support |
| :--- | :--- | :--- |
| **React / Next.js / Vite** | `@glasscn-app` (`shadcn@latest`) + fallbacks (`@liquikit`, `@einui`, `@glasscn`, `@website-glass`, `bilalgursen/liquid-glass`) | `<ScrollEdge />` + registry themes (`theme-system`, `graphite`, `midnight`, etc.) |
| **Svelte 5 / SolidJS / Vue** | Native primitives (`shadcn-svelte`, `SolidUI`, `shadcn-vue`) + Section 4 CSS | Portable `.glass-surface` / `.glass-liquid-control` + stepped CSS blur strips |
| **Pure CSS / HTML / SSR / WebView** | Copyable OKLCH CSS variables + classes (zero Tailwind/Node required) | 4–6 strip masked Progressive Blur + Chromium-gated bevel `<feDisplacementMap>` |

---

## Installation & Updates

### Global Install (All Agents)
```bash
npx skills add johngbl/liquid-glass -g -y
```

### Update
```bash
npx skills update liquid-glass -g -y
```

### Verify Installation
```bash
npx skills ls -g
```

Or copy [`skills/liquid-glass/SKILL.md`](skills/liquid-glass/SKILL.md) directly to `~/.agents/skills/liquid-glass/SKILL.md`.

> Browse on [skills.sh/johngbl/liquid-glass](https://skills.sh/johngbl/liquid-glass)

---

## Example Prompts

- **React Dashboard:** *"Build a financial analytics dashboard in Apple Light Liquid Glass using frosted summary cards, an Aurora backdrop, and a floating glass bottom navigation dock with scroll-edge blur."*
- **Photo / Media Editor (Pure CSS or WebView):** *"Style our dark-mode image upscaler with a neutral color-accurate canvas, progressive blur under pan/zoom toolbars, a stacked thumbnail accessory above the dock, and a borderless glass inspector sidebar."*
- **Svelte / Vue / Plain HTML:** *"Create a macOS Tahoe-style media player card and floating control pill in pure HTML/CSS with full reduced-transparency and contrast fallbacks."*

---

## License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for details.
