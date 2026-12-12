# AGENTS.md — Next.js + TypeScript Preset

> Copy this file to your project root as `AGENTS.md` alongside the `.docs/` folder.

## 1. Core Principle
Read relevant specs in `.docs/` before coding. Implement only the requested slice and update `.docs/11-progress.md` when done.

## 2. Tech Stack & Conventions
- **Framework:** Next.js (App Router), React Server Components by default
- **Language:** TypeScript (`strict: true`, avoid `any`)
- **Styling:** Tailwind CSS (semantic tokens, no arbitrary inline styles unless required)
- **Data & Mutations:** Server Components for reads; Server Actions / Route Handlers for mutations with Zod validation

## 3. Coding Rules
- Keep `'use client'` boundaries as small and leaf-level as possible.
- Never expose secrets or server-only tokens to Client Components.
- Validate all external inputs (forms, query params, webhooks) at the boundary.
- Check `.docs/03-roles.md` and `.docs/09-security.md` before modifying auth or protected routes.

## 4. Verification Commands
- `npm run lint`
- `npx tsc --noEmit`
- `npm run build`
