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

Build crisp, legible Apple-inspired Liquid Glass interfaces from verified registries first, customizing layout, tokens, and optics to fit the brief — never hand-rolling raw glass primitives when registry code fits, and never shipping flat gray boxes with `backdrop-blur` on opaque canvases.

## 1. Stack Routing (One Clear Default per Framework)

Detect the project framework (`package.json`, `components.json`) before writing UI:

- **React / Next.js / Vite + Tailwind v4 (Default: `@glasscn-app`):**
  - Use the project's runner (`npx`, `bunx`, or `pnpm dlx` with `shadcn@latest`) — no separate shadcn MCP server is required when the CLI works directly.
  - Register `"@glasscn-app": "https://glasscn.app/r/{name}.json"` in `components.json`, then install base + ground + requested components:
    ```bash
    npx shadcn@latest add https://glasscn.app/r/glass-style.json https://glasscn.app/r/glass-effects.json https://glasscn.app/r/theme-system.json
    npx shadcn@latest add @glasscn-app/aurora @glasscn-app/glass @glasscn-app/scroll-edge @glasscn-app/card @glasscn-app/button
    ```
  - Swap `theme-system` for `theme-graphite`, `theme-midnight`, `theme-dusk`, `theme-ocean`, `theme-mint`, `theme-sand`, `theme-rose`, `theme-sage`, `theme-amber`, `theme-lavender`, `theme-cherry`, or `theme-lagoon`. Place `<ScrollEdge edge="top" />` / `<ScrollEdge edge="bottom" />` under floating bars for automatic progressive blur; start full screens from `@glasscn-app/dashboard-01`, `analytics-01`, `settings-01`, `auth-01`, or `chat-01`.
  - Defer shadcn composition (`DialogTitle`, `AvatarFallback`, `gap-*`, semantic tokens) to the `shadcn` skill if installed.
- **Svelte 5 (`shadcn-svelte`), SolidJS (`SolidUI`), Vue (`shadcn-vue`), or Pure CSS / Plain HTML:**
  - In framework projects, install primitives from the native port (`shadcn-svelte`, `SolidUI`, or `shadcn-vue`) first — never copy React TSX into non-React apps.
  - In **all** non-React stacks (including zero-dependency HTML + pure CSS), use Section 4's `.glass-surface` / `.glass-liquid-control` CSS tokens, progressive blur, and optional SVG filter in global CSS.

## 2. Verified Fallback & Optical Refraction Catalog

When `@glasscn-app` lacks a variant or **isolated hero controls** (docks, switches, pills, players) need stronger edge refraction, use these verified sources:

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

- **Living ground (with neutral-canvas exception):** Glass needs light, imagery, or tonal contrast behind it (`<Aurora />`, `<Backdrop />`, media scrims, or ambient radial gradients). For photo/color-grading editors, keep the evaluation stage neutral so color casts never skew judging, place ambient light outside the neutral stage, and make dark-mode ground outside neutral stages bright enough that floating chrome does not collapse into flat dark gray.
- **Two-layer Apple HIG rule (Controls vs. Content):**
  - *Floating navigation, docks & accessories:* Reserve `glass-liquid`/`glass-liquid-clear` capsules for floating chrome (docks, toolbars, segmented controls, popovers, sheets, media controls). Stacking one compact accessory above a dock (like Apple's `tabViewBottomAccessory`) is valid when both share concentric radii and glass language with zero content sliver leaking between accessory, dock, or viewport edge. Keep `regular` vs `clear` consistent per tier, dim bright media under `clear`, and never stack glass inside glass.
  - *Content & sidebar layer (`glass`, `glass-subtle`, solid fills):* Keep large panes subtle, keep scrollable rows and long-form text crisp and non-glass, and separate groups inside sidebars or inspectors with borderless subtle fills or hairline dividers — never full bordered sub-cards inside a bordered sheet.
- **Progressive Edge Blur (scroll, pan & zoom):** Wherever scrolled content or panned/zoomed media moves beneath sticky headers, floating toolbars, or stacked docks, dissolve edges with progressive blur (`<ScrollEdge />` in React or stepped CSS blur strips below) and reserve edge clearance (`--dock-inset`) so chrome never clips items or leaks raw cropped media edges.
- **Brief-driven theme:** Match the requested mood instead of forcing dark mode — Light uses tinted whites, soft shadows, dark ink; Dark uses smoked obsidian (`--glass-opacity-strong` over busy gradients).
- **Concentricity, morphing & `frontend-design`:** Align palette/type with `frontend-design`, keep radii concentric (`innerRadius = outerRadius - padding`, or pills), pair `1px` borders with top specular highlights, add `prefers-reduced-motion`-safe spring motion, `tracking-tight` headings, and `tabular-nums` metrics.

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

- **Progressive Blur (pure CSS / non-React):** A single masked `backdrop-filter: blur(20px)` causes ghosting. Mount a `pointer-events: none` sticky edge (`64px–88px`) with **4–6 `position: absolute; inset: 0` strips** stepping blur (`1px`, `2px`, `4px`, `8px`, `16px`, `32px`), each clipped with a shifted `-webkit-mask-image` / `mask-image: linear-gradient(...)` fading toward moving content.
- **Chromium SVG edge refraction (optional):** Define `<filter id="liquid-glass-lens">` with a smooth radial/bevel map (never noisy `<feTurbulence>` over text) + `<feDisplacementMap scale="16" xChannelSelector="R" yChannelSelector="G" />`; apply `backdrop-filter: url(#liquid-glass-lens) blur(10px) saturate(170%)` only when `CSS.supports("backdrop-filter", "url(#x)")` renders cleanly on Chromium, leaving Safari/Firefox blur smooth.

## 5. Performance, Accessibility & Verification

- **GPU budget:** Cap active `backdrop-filter`, WebGL, or SVG lenses at ~3–5 primary surfaces per viewport (`<= 4–6` strips per progressive-blur edge); never put per-row blur or WebGL inside long lists or tables.
- **Accessibility floor:** Keep `pointer-events: none` on progressive-blur overlays, check WCAG AA contrast over bright media (scrim or `glass-strong`), and honor `prefers-reduced-motion`, `prefers-reduced-transparency`, `prefers-contrast: more`, and `forced-colors`.
- **Visual self-critique before done:** Run build/typecheck (`exit 0`), then inspect desktop + mobile viewports in active Light/Dark modes (via browser screenshot when available). Verify legible ink over bright media, visible ground behind glass (or clean specular rim over neutral grading stages), borderless sidebar groups, progressive blur under pan/zoom/scroll bars, and zero leaking slivers under docks.
