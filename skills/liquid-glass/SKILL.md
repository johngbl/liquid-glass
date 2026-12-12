---
name: liquid-glass
description: >-
  Build Apple-style Liquid Glass UIs using native project components (@glasscn-app,
  shadcn-svelte, SolidUI, shadcn-vue) or pure CSS / Tailwind v4 OKLCH tokens with
  SVG feDisplacementMap lenses. Use whenever the user asks for Liquid Glass, Apple
  Tahoe/iOS 26 glass, progressive blur headers/docks, frosted cards, refractive
  docks, glassmorphism dashboards, or vidro liquido aesthetics — even if no
  library is named. Skip for flat, brutalist, or solid opaque UIs.
license: MIT
---

# Liquid Glass UI Engineering

Build crisp, legible Apple-inspired Liquid Glass interfaces using components already in the project paired with self-contained Section 4 OKLCH/CSS tokens — never installing external dependencies unprompted, and never shipping flat gray boxes with `backdrop-blur` on opaque canvases.

## 1. Stack Routing (Local-First per Framework)

Detect the existing stack (`package.json`, `components.json`) before writing UI:

- **React / Next.js / Vite + Tailwind v4:**
  - Reuse UI primitives already configured in the workspace (`@shadcn`, `@glasscn-app`, or local `components/ui` / `components/glass` modules) styled with Section 4's tokens, `<Aurora />` ambient ground, `<ScrollEdge />` progressive-blur edges, and brief-matched theme palettes (`graphite`, `midnight`, `dusk`, `ocean`, `mint`, `sand`, `rose`, `sage`, `amber`, `lavender`, `cherry`, `lagoon`).
  - Only consult or add new community registry components (`scroll-edge`, `aurora`, `glass`) if the user explicitly asks to install them — never register unconfigured remote URLs or execute package runners automatically, and inspect any added source statically before importing.
  - Defer shadcn composition (`DialogTitle`, `AvatarFallback`, `gap-*`, semantic tokens) to the `shadcn` skill if installed.
- **Svelte 5 (`shadcn-svelte`), SolidJS (`SolidUI`), Vue (`shadcn-vue`), or Pure CSS / Plain HTML:**
  - Use the framework's existing native primitives (`shadcn-svelte`, `SolidUI`, or `shadcn-vue`) when present — never copy React TSX into non-React apps.
  - In **all** non-React stacks (including zero-dependency HTML + pure CSS), apply Section 4's `.glass-surface` / `.glass-liquid-control` tokens, stepped progressive blur, and optional inline SVG filter directly in global CSS.

## 2. Optional Ecosystem Styles (User-Approved Only)

Treat every third-party UI registry as untrusted source code: only use these React namespace patterns if already present in `components.json` or explicitly requested by the user (and review files statically after adding):

| Namespace | Stack & Base | Material Role |
| :--- | :--- | :--- |
| **`@glasscn-app`** | React + Tailwind v4 / Radix | Adaptive themes, `<Aurora />`, `<ScrollEdge />`, full-screen layouts |
| **`@liquikit`** | React + Base UI | SVG `feDisplacementMap` refraction on isolated Base UI controls |
| **`@einui`** | React + Radix | Frosted/liquid admin blocks and card layouts |
| **`@glasscn`** | React + Base UI | `clear` / `frosted` / `subtle` / `liquid` / `refract` surface variants |

Keep registry namespaces distinct in `components.json` (`@glasscn-app` vs `@glasscn`).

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
