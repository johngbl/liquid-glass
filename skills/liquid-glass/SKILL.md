---
name: liquid-glass
description: >-
  Build Apple-style Liquid Glass UIs using verified shadcn component registries
  (@glasscn-app, @liquikit, @einui, @glasscn, bilalgursen/liquid-glass) for React,
  native shadcn ports (shadcn-svelte, SolidUI, shadcn-vue), or pure CSS/Tailwind v4
  with SVG feDisplacementMap tokens. Use whenever the user asks for Liquid Glass,
  Apple Tahoe/iOS 26 glass, progressive blur headers/docks, frosted cards,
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
    npx shadcn@latest add @glasscn-app/aurora @glasscn-app/glass @glasscn-app/scroll-edge @glasscn-app/card @glasscn-app/button
    ```
  - Swap `theme-system` (adaptive Light/Dark) for `theme-graphite`, `theme-midnight`, `theme-dusk`, `theme-ocean`, `theme-mint`, `theme-sand`, `theme-rose`, `theme-sage`, `theme-amber`, `theme-lavender`, `theme-cherry`, or `theme-lagoon` to match the brief. Place `<ScrollEdge edge="top" />` / `<ScrollEdge edge="bottom" />` inside scrolling regions under floating bars (`dock`, `toolbar`, `navigation-bar`) for automatic Apple progressive blur. Use `@glasscn-app/dashboard-01`, `analytics-01`, `settings-01`, `auth-01`, or `chat-01` as full-screen starting blocks.
  - Defer shadcn component composition rules (`DialogTitle`, `AvatarFallback`, `gap-*`, semantic tokens) to the `shadcn` skill if installed.
- **Svelte 5 (`shadcn-svelte`), SolidJS (`SolidUI`), Vue (`shadcn-vue`), or Pure CSS / Plain HTML:**
  - In framework projects, install accessible primitives from the native port (`shadcn-svelte`, `SolidUI`, or `shadcn-vue`) first — never copy React registry TSX into non-React apps.
  - In **all** non-React stacks (including zero-dependency HTML + pure CSS without Tailwind), use the portable `.glass-surface` / `.glass-liquid-control` CSS variables, progressive-blur stack, and optional SVG filter in Section 4 directly inside global CSS (`style.css` or `app.css`).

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

- **Living ground is mandatory:** Glass only looks like glass when light, imagery, or subtle motion passes behind it. Always place `<Aurora />`, `<Backdrop />`, photography/media with a subtle scrim, or layered ambient radial gradients beneath glass surfaces — avoid flat featureless canvases.
- **Two-layer Apple HIG rule (Controls vs. Content):**
  - *Floating navigation & control layer (`glass-liquid`, `glass-liquid-clear`, capsules):* Reserve true Liquid Glass for floating chrome — docks, tab bars, toolbars, segmented controls, popovers, sheets, dialogs, media controls. Keep `regular` vs `clear` consistent per tier, dim bright backgrounds under `clear` controls, and inside `liquid` containers use crisp fills (`fill`, `fill-strong`) — never stack glass inside glass controls.
  - *Content layer (`glass`, `glass-subtle`, solid fills):* Keep large cards/panes subtle and keep scrollable list items, table rows, and long-form reading surfaces crisp and non-glass so legibility stays sharp.
- **Progressive Scroll-Edge Blur:** Where scrollable content slides beneath sticky headers or floating docks, dissolve edges with progressive blur (`<ScrollEdge />` in React, or stepped CSS blur strips below) and reserve bottom/top scroll padding (`--dock-inset` or safe clearance) so docks never cover final items.
- **Brief-driven theme (Light or Dark):** Match the requested mood instead of defaulting blindly to dark mode. Keep Light mode airy with tinted whites, soft edge shadows, and readable dark ink; keep Dark mode legible with smoked obsidian/graphite surfaces (`--glass-opacity-strong` over busy gradients).
- **Concentricity, morphing & `frontend-design`:** Plan palette/type before coding (respecting `frontend-design`), keep nested corner radii concentric (`innerRadius = outerRadius - padding`, or pill capsules), add `1px` hairline borders with top inner specular highlights, gentle spring lift/morph (`prefers-reduced-motion` safe), `tracking-tight` headings, and `tabular-nums` metrics.

## 4. Portable CSS (Pure CSS & Tailwind v4), Progressive Blur & SVG Refraction

Works out of the box in **pure CSS** (zero Tailwind required) and inside Tailwind v4 projects alike (toggle Dark mode with `.dark` or `@media (prefers-color-scheme: dark)`):

```css
:root {
  --glass-bg: oklch(0.98 0.004 260 / 60%);
  --glass-liquid-bg: oklch(0.99 0.004 260 / 72%);
  --glass-solid-fallback: #f4f6fb;
  --glass-border: oklch(1 0 0 / 58%);
  --glass-highlight: oklch(1 0 0 / 74%);
  --glass-shadow: oklch(0.2 0.02 260 / 12%);
}
.dark {
  --glass-bg: oklch(0.22 0.008 265 / 50%);
  --glass-liquid-bg: oklch(0.26 0.01 265 / 60%);
  --glass-solid-fallback: #161920;
  --glass-border: oklch(1 0 0 / 14%);
  --glass-highlight: oklch(1 0 0 / 22%);
  --glass-shadow: oklch(0 0 0 / 42%);
}
.glass-surface, .glass-liquid-control {
  border: 1px solid var(--glass-border);
  box-shadow: 0 10px 30px var(--glass-shadow), inset 0 1px 0 var(--glass-highlight);
}
.glass-surface {
  background: var(--glass-bg);
  -webkit-backdrop-filter: blur(22px) saturate(180%);
  backdrop-filter: blur(22px) saturate(180%);
}
.glass-liquid-control {
  background: var(--glass-liquid-bg);
  box-shadow: 0 14px 36px var(--glass-shadow), inset 0 1px 0 var(--glass-highlight);
  -webkit-backdrop-filter: blur(18px) saturate(160%);
  backdrop-filter: blur(18px) saturate(160%);
}
@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass-surface, .glass-liquid-control { background: var(--background, var(--glass-solid-fallback)); }
}
@media (prefers-reduced-transparency: reduce), (prefers-contrast: more) {
  .glass-surface, .glass-liquid-control { backdrop-filter: none; -webkit-backdrop-filter: none; background: var(--card, var(--glass-solid-fallback)); }
}
```

- **Progressive Blur (pure CSS / non-React):** A single masked `backdrop-filter: blur(20px)` causes text ghosting. Instead, place a `pointer-events: none` sticky edge container (`height: 64px–88px`) holding **4–6 `position: absolute; inset: 0` child strips** stepping blur upward (`1px`, `2px`, `4px`, `8px`, `16px`, `32px`), each with a shifted `-webkit-mask-image` / `mask-image: linear-gradient(...)` window fading cleanly toward the scrolling content (plus optional subtle fade scrim).
- **Chromium SVG edge refraction (optional):** Define one inline `<filter id="liquid-glass-lens">` using a smooth radial/bevel displacement map (never noisy `<feTurbulence>` across text) + `<feDisplacementMap scale="16" xChannelSelector="R" yChannelSelector="G" />` and apply `backdrop-filter: url(#liquid-glass-lens) blur(10px) saturate(170%)` (or `[backdrop-filter:...]` in Tailwind) only on Chromium when `CSS.supports("backdrop-filter", "url(#x)")` renders cleanly, preserving smooth CSS blur on Safari and Firefox.

## 5. Performance, Accessibility & Verification

- **GPU budget:** Keep active `backdrop-filter`, WebGL, or SVG displacement lenses to roughly 3–5 primary surfaces per viewport (and <= 4–6 strips per progressive-blur edge); never put refractive WebGL or per-row `backdrop-blur` inside long lists or table rows.
- **Accessibility floor:** Ensure `pointer-events: none` on progressive-blur overlays so clicks pass through, check WCAG AA contrast over bright media (scrim or `glass-strong`), and honor `prefers-reduced-motion`, `prefers-reduced-transparency`, `prefers-contrast: more`, and `forced-colors`.
- **Visual self-critique before done:** Run build/typecheck (`exit 0`), then render and inspect the live UI across desktop + mobile viewports and active Light/Dark modes (using a browser screenshot tool when available). Explicitly check and fix: legible ink over bright blobs, visible ambient ground behind glass, safe dock clearance, non-muddy controls, and crisp responsive spacing.
