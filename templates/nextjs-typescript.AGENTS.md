# Next.js + TypeScript Production Agent Rules

## Architecture & App Router
- Default to React Server Components (RSC). Only add `"use client"` at the lowest interactive leaf component.
- Never fetch data in `useEffect` when a Server Component or Server Action can load it cleanly.
- Keep route handlers thin: validate inputs with Zod, delegate business logic to pure functions in `src/lib/`.

## TypeScript Discipline
- Strict mode enabled; zero `any`, zero `@ts-ignore`, zero unsafe double casts.
- Export explicit return types on public service functions and API response payloads.

## Security & Performance
- Never expose server-only secrets (`process.env.*` without `NEXT_PUBLIC_`) in client components.
- Check authentication & authorization inside every Server Action and Route Handler — never rely solely on middleware or UI hiding.
- Run `npm run typecheck && npm test && npm run build` before marking any feature complete.
