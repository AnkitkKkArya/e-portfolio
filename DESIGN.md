# Design System — e-portfolio (Dark Dev / Cyberhacker Editorial)

## 1. Visual Philosophy
Precision terminal meets executive strategy brief: deep obsidian surfaces, razor-thin structural borders, monospace technical metadata, and restrained phosphor/cyan accents. High readability and instant scannability come first—no glowing walls of text, no cheesy Matrix rain, no cluttered animations.

## 2. Color Palette (Tailwind v4 `@theme` tokens)
- `--color-bg-base`: `#07090D` (obsidian black canvas)
- `--color-bg-surface`: `#0D1117` (cards, panels, nav bar)
- `--color-bg-elevated`: `#131922` (hover states, code blocks, active tabs)
- `--color-border-subtle`: `#1E2736` (hairline 1px structural grid lines)
- `--color-border-accent`: `#00E5FF33` (subtle active/hover glow border)
- `--color-text-primary`: `#E6EDF3` (high-contrast body/headings, >12:1 on base)
- `--color-text-secondary`: `#94A3B8` (descriptions, subtitles)
- `--color-text-muted`: `#64748B` (timestamps, decorative indices only)
- `--color-accent-primary`: `#00E5FF` (cyber cyan — active states, links, primary highlights)
- `--color-accent-signal`: `#22C55E` (terminal phosphor green — status dots, live indicators, passing test badges)
- `--color-accent-warn`: `#F59E0B` (amber — known limitations / status flags)

## 3. Typography
- **Display & UI Headings:** `Space Grotesk` (or `Inter` fallback) — tight tracking (`-0.02em`), clean geometric authority.
- **Body Text:** `Inter` — 16px base, `1.65` line-height, max line width `68ch`.
- **Technical / Metadata / CLI Accents:** `JetBrains Mono` — used for nav indices (`01_experience`), tags, metrics (`65 tests passing`, `14 markets`), section labels, and terminal prompt strips.

## 4. Layout & Surface Rules
- Max container width: `1200px` centered with responsive padding (`px-4 sm:px-6 lg:px-8`).
- Grid style: Crisp 1px bordered bento/modular cards (`border border-[var(--color-border-subtle)] bg-[var(--color-bg-surface)]`).
- Subtle background texture: faint CSS dot-grid or hairline graph pattern (`opacity <= 0.04`) — zero heavy canvas scripts.
- Corner radius: sharp/technical (`rounded-sm` / `rounded-md`, `4px–6px`).
- Depth via borders and background shifts rather than heavy drop shadows.

## 5. Signature Cyber/Dev Details (Restrained)
- **Hero terminal strip:** Subtle mono breadcrumb (`ankit@iimr:~$ whoami --role=ops-ai-hybrid`) and compact status badges (`status: online`, `base: raipur_in`, `focus: ops × ai`).
- **Metric chips:** Monospace stat pills on cards (e.g., `5_PHASES`, `65_TESTS`, `14_MARKETS`).
- **Case study structure:** Numbered sections (`01 // PROBLEM`, `02 // ARCHITECTURE`, `03 // OUTCOMES`, `04 // EVIDENCE`).
- **Motion:** Subtle 150–200ms border/color transitions only; respect `prefers-reduced-motion`. No autoplay animations or heavy parallax.

## 6. Accessibility Guardrails
- Minimum WCAG AA contrast (`>= 4.5:1`) for all body and interactive text.
- Visible cyan focus rings (`focus-visible:outline-2 focus-visible:outline-[#00E5FF]`) for keyboard navigation.
- Responsive checks mandatory at ~375px, ~768px, and ~1440px.