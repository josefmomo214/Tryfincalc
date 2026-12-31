# TryFinCalc

A public mortgage and loan calculator library and financial resource built with Next.js Pages Router.

## Getting Started

1. Install dependencies (using `package-lock.json` as the source of truth):
   ```bash
   npm ci
   ```
2. Run the development server:
   ```bash
   npm run dev
   ```
3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Commands & Checks

- Run tests: `npm test`
- Run lint: `npm run lint`
- Type check: `npx tsc --noEmit`
- Production build: `npm run build`

## Architecture & Deployment

- **Framework**: Next.js Pages Router, React 19, TypeScript, Tailwind CSS v4.
- **CI**: GitHub Actions workflow (`ci.yml`) runs tests, linting, type checking, and production build checks.
- **Deployment**: AI Studio -> GitHub main -> Coolify webhook with Railpack.
