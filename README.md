# OVERPASS

OVERPASS / 01 is an editorial campaign website for a concept night-running shoe, The 01 Night Runner (bone and gold). Built as a scroll-driven portfolio piece rather than a conventional store, it pairs oversized condensed display typography with CSS-generated directional studio lighting, smooth scrolling, parallax imagery, and an interactive reservation form.

## Tech Stack

- **Framework**: React 19, TypeScript, TanStack Start, TanStack Router, TanStack Query
- **Build & Server**: Vite 8, Nitro (`node-server` preset)
- **Styling**: Tailwind CSS 4, `tw-animate-css`, `clsx`, `tailwind-merge`
- **Motion & Scroll**: Framer Motion, Lenis
- **UI & Forms**: Radix UI Dialog, React Hook Form, Zod (`@hookform/resolvers`)
- **Tooling**: ESLint, Prettier

## Features

- **Hero**: Full-viewport composition with oversized typography, a floating sneaker cutout lit with CSS radial gradients and contact shadows, cursor-follow key light, and scroll-linked parallax.
- **01 — The Idea**: Editorial manifesto introducing the brand philosophy with staggered reveal animations.
- **02 — The 01**: Dark studio product showcase with rim lighting, release pricing, and technical specifications.
- **03 — Craft**: Macro material and stitching view with conceptual zone callouts and slow parallax.
- **04 — The City**: Full-width greyscale architectural break with outlined display typography.
- **05 — After Dark**: Night campaign section framed with CSS vignette gradients for typographic legibility.
- **06 — In Motion**: Asymmetrical editorial layout with overlapping typography and road-test statistics.
- **07 — Lookbook**: Magazine-style grid with hover interactions and an accessible Radix Dialog lightbox viewer.
- **08 — Order**: Validated reservation form (name, email, UK size, quantity) with live total calculation and demo submission handler (`src/lib/order.ts`).
- **Navigation & Footer**: Adaptive fixed navigation bar with slide-over menu drawer, smooth anchor scrolling via Lenis, continuous ticker, and time-aware footer greeting.

## Getting Started

```bash
npm install
npm run dev
```

Build and preview a production bundle:

```bash
npm run build
npm run preview
```

Additional checks:

```bash
npm run typecheck
npm run lint
```

## Project Structure

```text
public/
  assets/          Campaign photography and sneaker cutout
  favicon.svg      Brand monogram favicon
  robots.txt       Crawler directives
src/
  components/
    vector/        Section components, navigation, footer, scroll engine, copy & asset maps
  lib/             Order schema/submission, class helper, SSR error utilities
  routes/          TanStack Start root layout and index route
  router.tsx       Router setup
  server.ts        Server entry with SSR error normalization
  start.ts         Start instance middleware configuration
  styles.css       Tailwind theme tokens, editorial utilities, and lighting styles
```

## Credits

- **Webfonts**: [Anton](https://fonts.google.com/specimen/Anton) and [Archivo](https://fonts.google.com/specimen/Archivo) via Google Fonts.
- **Photography & Product Assets**: Stored locally in `public/assets/` (`ASSET 1.png`–`ASSET 5.jpg`).

Designed and built by Alyan Hassan
