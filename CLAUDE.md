# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm run dev      # Start dev server at localhost:3000
npm test         # Run unit tests
npm run build    # Production build
npm run lint     # ESLint check
npx tsc --noEmit # Type check
```

`package-lock.json` is the install source of truth (`npm ci`).

## Architecture

This is a **Next.js 16 Pages Router** app. React 19, TypeScript, Tailwind CSS v4. Site name / brand: **TryFinCalc** (domain: tryfincalc.com). Path alias `@/` resolves to `src/`.

**Routing & Pages** (`src/pages/`): Each calculator gets its own page file. Programmatic SEO pages live at `pages/calculator/[slug].tsx` — statically generated from `src/lib/pseo-data.ts`. Blog posts live at `pages/blog/[slug].tsx`, sourced from `src/data/articles.ts`.

**Calculator logic**: Pure functions in `src/lib/finance.ts`.

**SEO**: Every page uses `<SEOHandler>` (`src/components/seo/SEOHandler.tsx`). Global Organization JSON-LD and the GA4 tag live in `_document.tsx`.

**Theming**: Dark/light mode via `ThemeContext` (`src/lib/context/ThemeContext.tsx`). CSS custom properties in `src/styles/globals.css`.

**Layout pattern**: Calculator pages use `CalculatorContainer` from `src/components/calculator/CalculatorContainer.tsx`. Wrap all pages in `MainLayout` (`src/components/layout/MainLayout.tsx`).

**CI & Deployment**: CI workflow (`.github/workflows/ci.yml`) runs tests, linting, typecheck, and build checks only. Production deployment flows from AI Studio -> GitHub main -> Coolify webhook with Railpack.
