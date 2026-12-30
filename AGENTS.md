# Decisio — Agent Guide

ADR (Architecture Decision Record) management app. Tagline: *Engineering decisions, documented.*
Personal, open-source study project in frontend architecture and software engineering.
Engineering quality matters more than feature count. Read [README.md](README.md) for the product overview and planned features.

## Philosophy (read first)

- Requirements drive architecture. No speculative abstractions, layers or patterns "for later".
- Every significant choice needs clear reasoning and stated trade-offs. Prefer simple over clever.
- Add a dependency or pattern only when a real problem needs it, and say which problem.
- Scope is deliberately small. Do not add features the user didn't ask for.
- Significant decisions become ADRs. Significant means hard to reverse, or affecting several features. Store them in `docs/adr/` until Decisio can hold them itself. When one comes up, propose an ADR draft: context, drivers, options, decision, consequences.
- The project owner writes architecture and business logic by hand, to learn. For these, agents only advise and review: explain options and trade-offs, point out problems, show short illustrative snippets in chat. Do not write them into project files.
- Initial UI was designed in Lovable. Treat its output as visual reference, not code to copy.

## Stack

| Area      | Choice                                                             |
| --------- | ------------------------------------------------------------------ |
| Framework | Next.js 16.5 (App Router, `cacheComponents`, `partialPrefetching`) |
| UI        | React 19.3, TypeScript 5 (strict)                                  |
| Styling   | Tailwind CSS 4 via `@tailwindcss/turbopack`                        |
| Data      | Prisma ORM 7 + PostgreSQL                                          |
| Auth      | Undecided                                                          |
| DB host   | Undecided                                                          |
| Tests     | None yet. Choosing a strategy is itself an engineering goal.       |

Next.js 16 differs from older versions: read `node_modules/next/dist/docs/` before writing Next code (see block below).

## Commands

```bash
docker compose up -d --wait # start local PostgreSQL (docker-compose.yml)
npm run dev                 # dev server (Turbopack)
npm run build               # production build
npm run lint                # eslint
npx prisma validate         # check schema
npx prisma generate         # generate client; run after every schema change
npx prisma migrate dev      # create/apply migration (needs DATABASE_URL)
```

## Layout

```
src/app/                  App Router: layout.tsx (fonts), page.tsx, globals.css (design tokens)
src/app/generated/prisma  generated Prisma client (gitignored, never edit)
src/lib/prisma.ts         shared Prisma client (pg driver adapter)
prisma/schema.prisma      data model
prisma/migrations         committed migrations
prisma.config.ts          Prisma 7 config (schema path, migrations path, DATABASE_URL)
public/logo.png           brand logo
```

Source lives in `src/`. Create new folders (components, features) only when a real need shows up, and keep structure consistent once chosen.

## Domain rules

Fields, enums and relations live in `prisma/schema.prisma`. Rules the schema does not enforce or explain:

- A `Decision` is the ADR. `number` is per project and shown as `ADR-024`. Next number = `max(number)+1`, computed inside a transaction.
- `content` holds the whole document as MDX: Context, Decision drivers, Considered options, Decision, Consequences, References.
- `supersedes` / `supersededBy` is a one-to-one chain, used when a new ADR replaces an old one.
- `related` / `relatedTo`: store one direction, query both.
- Tag names are lowercase. The database does not enforce it, so normalize on write.
- `repository` is "owner/repo"; null means "Not connected".

Conventions: `cuid()` ids, camelCase fields mapped to snake_case columns/tables with `@map`/`@@map`, `createdAt` on every model, `updatedAt` on models that can be edited.

## Data access

- Import `prisma` from `@/lib/prisma`. Never create another client or import `PrismaClient` from `@prisma/client`.
- Import generated types from `@/app/generated/prisma/client`.
- `prisma migrate dev` does not regenerate the client. Run `npx prisma generate` after schema changes.
- With `cacheComponents`, a query outside `<Suspense>` fails the build. Query in an async component inside `<Suspense>` when data must be fresh, or cache it with `"use cache"`.

## Visual identity

Editorial look: technical precision, strong typography, restrained palette (**Ink & Ice**). Avoid generic SaaS styling. Dark mode is the default.

Tokens live in `src/app/globals.css` as OKLCH CSS variables: `--background-*` (base, surface, raised, overlay, subtle, muted, interactive), `--brand-primary`, `--text-*`, `--border-default`, `--status-*` (success, warning, info, error). Use tokens, never raw hex/OKLCH in components. Add new tokens to `globals.css` and expose them through `@theme inline` when Tailwind needs them.

Fonts (`src/app/layout.tsx`, `next/font/google`):

- `font-sans`: DM Sans (UI)
- `font-serif`: Newsreader (editorial headings, document text)
- `font-mono`: IBM Plex Mono (code, ADR numbers, metadata)

## Engineering rules

- TypeScript strict. No `any` without a comment saying why.
- Accessibility is required: semantic HTML, keyboard support, visible focus, enough contrast on the dark theme.
- Keep separation of concerns: UI components do not talk to Prisma directly; keep queries in small data access modules.
- Composition over configuration-heavy components.
- Server Components by default; add `"use client"` only where interactivity needs it.
- Never commit `.env` files (except `.env.example`) or generated Prisma output.
- Commit messages: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:` ...).
- Before calling work done, run `npm run lint` and `npm run build`. Report failures, do not hide them.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
