---
name: liquid-glass
description: >-
  Build Apple-style Liquid Glass UIs using verified shadcn component registries
  (@glasscn-app, @liquikit, @einui, @glasscn, bilalgursen/liquid-glass) for React
  or native shadcn ports (shadcn-svelte, SolidUI, shadcn-vue) paired with
  Tailwind v4 CSS and SVG feDisplacementMap tokens. Use whenever the user asks for
  Liquid Glass, Apple Tahoe/iOS 26 glass, frosted/translucent glass cards,
  refractive docks, glassmorphism dashboards, or vidro liquido aesthetics — even
  if they do not name a registry. Skip for flat, brutalist, or solid opaque UIs.
license: MIT
---

# Liquid Glass UI Engineering

Build crisp, legible Apple-inspired Liquid Glass interfaces by pulling real source components from verified registries first and customizing layout, tokens, and optics to match the user's brief — never hand-rolling raw glass primitives when tested registry code fits, and never shipping flat gray boxes with `backdrop-blur` slapped on solid backgrounds.

## 1. Stack Routing (One Clear Default per Framework)

Detect the project framework (`package.json`, `components.json`) before writing UI:

- **React / Next.js / Vite + Tailwind v4 (Default: `@glasscn-app`):**
  - Use the project's runner (`npx`, `bunx`, or `pnpm dlx` with `shadcn@latest`) — no separate shadcn MCP server is required when the CLI works directly.
  - Register `"@glasscn-app": "https://glasscn.app/r/{name}.json"` in `components.json`, then install base + ground + requested components:
    ```bash
    npx shadcn@latest add https://glasscn.app/r/glass-style.json https://glasscn.app/r/glass-effects.json https://glasscn.app/r/theme-system.json
    npx shadcn@latest add @glasscn-app/aurora @glasscn-app/glass @glasscn-app/card @glasscn-app/button
    ```
  - Swap `theme-system` (adaptive Light/Dark) for `theme-graphite`, `theme-midnight`, `theme-dusk`, `theme-ocean`, `theme-mint`, `theme-sand`, `theme-rose`, `theme-sage`, `theme-amber`, `theme-lavender`, `theme-cherry`, or `theme-lagoon` to match the brief. Use `@glasscn-app/dashboard-01`, `analytics-01`, `settings-01`, `auth-01`, or `chat-01` as starting blocks when building full screens.
  - Defer shadcn component composition rules (`DialogTitle`, `AvatarFallback`, `gap-*`, semantic tokens) to the `shadcn` skill if installed.
- **Svelte 5 (`shadcn-svelte`), SolidJS (`SolidUI`), Vue (`shadcn-vue`), or Plain HTML + Tailwind v4:**
  - Install accessible primitives from the framework's native shadcn port (`shadcn-svelte`, `SolidUI`, or `shadcn-vue`) first — do **not** install React registry files into non-React projects.
  - Apply the Tailwind v4 CSS/OKLCH token & optional SVG refraction layer in Section 4 directly in global CSS (`app.css`) and pass material/liquid classes to native components.

## 2. Verified Fallback & Optical Refraction Catalog

When `@glasscn-app` lacks a specific variant or you need stronger optical edge refraction on **isolated hero controls** (docks, switches, floating pills, media players), pull from these verified sources:

| Source / Namespace | Stack & Registry URL | Best Used For |
| :--- | :--- | :--- |
| **`@liquikit`** | React + Base UI · `https://liquikit.dev/r/{name}.json` (38 items) | SVG `feDisplacementMap` physical refraction on Base UI controls |
| **`@einui`** | React + Radix · `https://ui.eindev.ir/r/{name}.json` (46 items) | Frosted/liquid admin blocks and alternate card compositions |
| **`@glasscn`** (`kostyniuk`) | React + Base UI · `https://glasscn-components.vercel.app/r/{name}.json` (65 items) | `clear` / `frosted` / `subtle` / `liquid` / `refract` prop variants |
| **`@website-glass`** | React · `https://websiteglass.com/r/{name}.json` (22 items) | Cross-browser SVG `feDisplacementMap` lens with WebGL fallback |
| **`bilalgursen/liquid-glass`** | React · `https://liquidglass.onemorethink.dev/r/liquid-glass.json` | WebGL refracting lens + spring physics for isolated hero controls |
| **Custom / Community** | `ObaidQatan/liquid-glass-component-library` · `rdev/liquid-glass-react` · `21st.dev/community/components/s/liquid-glass` | Framer Motion toggles, custom React hero lenses, isolated blocks |

Keep namespaces distinct in `components.json` (`@glasscn-app` vs `@glasscn`).

## 3. Visual Architecture & Material Discipline

- **Living ground is mandatory:** Glass only looks like glass when light, imagery, or subtle motion passes behind it. Always place `<Aurora />`, `<Backdrop />`, photography/media with a scrim, or layered ambient radial gradients beneath glass surfaces — avoid flat featureless canvases.
- **Two-layer hierarchy (Content vs. Controls):**
  - *Content layer (`glass`, `glass-subtle`, `glass-strong`):* Cards, tiles, data panes in page flow.
  - *Floating control layer (`glass-liquid`, `glass-liquid-clear`):* Docks, floating toolbars, segmented controls, popovers, dialogs, media controls. Inside `liquid` containers use crisp solid/tinted fills (`fill`, `fill-strong`) — avoid stacking nested glass inside glass, which muddies contrast and spikes GPU blur cost.
- **Brief-driven theme (Light or Dark):** Match the requested mood instead of defaulting blindly to dark mode. Keep Light mode clean with soft tinted whites and subtle edge shadows; keep Dark mode legible with smoked obsidian/graphite surfaces (`--glass-opacity-strong` when busy gradients sit behind text).
- **Polish & pair with `frontend-design`:** Use concentric radii (`surface radius > nested control radius`), hairline `1px` borders with a subtle top inner specular highlight, `tracking-tight` headings, and `tabular-nums` on metrics while honoring the brief's distinct typography and domain identity.

## 4. Non-React Tailwind v4 & CSS/SVG Refraction Recipe

Use this portable Tailwind v4 CSS foundation for Svelte, Solid, Vue, or plain HTML (adapting Light/Dark tokens via `.dark` or `prefers-color-scheme`):

```css
:root {
  --glass-bg: oklch(0.98 0.004 260 / 58%);
  --glass-liquid-bg: oklch(0.99 0.004 260 / 68%);
  --glass-border: oklch(1 0 0 / 55%);
  --glass-highlight: oklch(1 0 0 / 70%);
  --glass-shadow: oklch(0.2 0.02 260 / 12%);
}
.dark {
  --glass-bg: oklch(0.22 0.008 265 / 48%);
  --glass-liquid-bg: oklch(0.26 0.01 265 / 58%);
  --glass-border: oklch(1 0 0 / 14%);
  --glass-highlight: oklch(1 0 0 / 22%);
  --glass-shadow: oklch(0 0 0 / 42%);
}
@utility glass-surface {
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  box-shadow: 0 10px 30px var(--glass-shadow), inset 0 1px 0 var(--glass-highlight);
  -webkit-backdrop-filter: blur(22px) saturate(180%);
  backdrop-filter: blur(22px) saturate(180%);
}
@utility glass-liquid-control {
  background: var(--glass-liquid-bg);
  border: 1px solid var(--glass-border);
  box-shadow: 0 14px 36px var(--glass-shadow), inset 0 1px 0 var(--glass-highlight);
  -webkit-backdrop-filter: blur(18px) saturate(160%);
  backdrop-filter: blur(18px) saturate(160%);
}
@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass-surface, .glass-liquid-control { background: var(--background, #14161c); }
}
@media (prefers-reduced-transparency: reduce) {
  .glass-surface, .glass-liquid-control { backdrop-filter: none; -webkit-backdrop-filter: none; background: var(--card, #181b22); }
}
```

For optional **Chromium SVG edge refraction**, define a single inline `<filter id="liquid-glass-lens">` using a smooth radial/bevel displacement map (not noisy `<feTurbulence>` across text) + `<feDisplacementMap scale="16" xChannelSelector="R" yChannelSelector="G" />` and apply `[backdrop-filter:url(#liquid-glass-lens)_blur(10px)_saturate(170%)]` behind `@supports (backdrop-filter: url(#x))` so Safari and Firefox automatically retain the smooth CSS blur above without breaking.

## 5. Performance, Accessibility & Verification

- **GPU budget:** Keep active `backdrop-filter`, WebGL, or SVG displacement lenses to roughly 3–5 primary surfaces per viewport; never put refractive WebGL or per-row `backdrop-blur` inside long lists or data-table rows.
- **Accessibility floor:** Verify WCAG AA text contrast over bright/animated backdrops (use scrims or higher fill opacity over photos/video) and pause ambient `<Aurora />` / backdrop animations under `prefers-reduced-motion: reduce`.
- **Verify before claiming done:** Run typecheck/build (`exit 0`) and visually inspect the rendered app in a real browser (desktop + mobile, active Light/Dark modes) so refraction, contrast, and controls are confirmed live.
