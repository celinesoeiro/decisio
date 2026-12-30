<p align="center">
  <img src="public/logo.png" alt="Decisio logo" width="96" />
</p>

<h1 align="center">Decisio</h1>
<p align="center"><em>Engineering decisions, documented.</em></p>

Decisio is an Architecture Decision Record (ADR) management app. Software engineers and architects use it to document, organize, review and revisit architectural decisions across several projects.

Architecture is not only the decisions we make. It is also the reasoning behind them, and Decisio exists to keep that reasoning.

> **Status:** early development. The brand theme, typography and data model are in place. Features are not built yet.

## Why this project exists

Decisio is a personal, open-source study project about software architecture and engineering principles. It is a place to try architectural patterns, weigh trade-offs, and build projects that are maintainable, scalable and testable.

The scope is kept small on purpose, so the focus stays on engineering quality and not on the number of features. The initial UI was designed with Lovable. The architecture and business logic are written by hand as part of the learning process.

The project also uses its own idea: significant decisions made while building Decisio will be recorded as ADRs inside Decisio.

### What it explores

- Software architecture and architectural patterns
- Separation of concerns and domain modeling
- Dependency management and inversion
- Component composition and reuse
- State management
- Design token architecture
- Testing strategies
- Accessibility
- Maintainability and extensibility
- Architectural decision-making and documentation

## Features (planned)

- **Overview**: a dashboard with recent decisions, project summaries and decisions awaiting review.
- **Decision registry**: a searchable, filterable list of ADRs.
- **Decision management**: create, edit, organize and view ADRs.
- **Project management**: group decisions by software project.
- **Decision lifecycle**: move decisions through Draft, Proposed, Accepted, Rejected, Deprecated, Superseded and Blocked.
- **Markdown support**: write and render structured technical documents.

Each ADR holds its context, decision drivers, considered alternatives, chosen solution, consequences, references and metadata. An ADR can supersede an older one and link to related decisions.

## Tech stack

- [Next.js 16](https://nextjs.org) (App Router) with React 19 and TypeScript
- [Tailwind CSS 4](https://tailwindcss.com)
- [Prisma ORM 7](https://www.prisma.io) with PostgreSQL

Other tools and patterns will be added only when a real requirement calls for them.

## Getting started

Requirements: Node.js 20+ and Docker (or your own PostgreSQL database).

```bash
git clone <repo-url> decisio
cd decisio
npm install
```

Create your `.env` file. The example values match the local Docker database; change `DATABASE_URL` if you use another one:

```bash
cp .env.example .env
```

Start PostgreSQL and wait until it is ready:

```bash
docker compose up -d --wait
```

Generate the Prisma client and apply the schema:

```bash
npx prisma generate
npx prisma migrate dev
```

Start the dev server:

```bash
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

### Scripts

| Command         | What it does                 |
| --------------- | ---------------------------- |
| `npm run dev`   | Start the development server |
| `npm run build` | Build for production         |
| `npm run start` | Serve the production build   |
| `npm run lint`  | Run ESLint                   |

## Project structure

```
src/app/                  Next.js App Router (layout, pages, global styles and design tokens)
src/app/generated/prisma  Generated Prisma client (not committed)
prisma/schema.prisma      Data model: users, projects, decisions, tags
prisma.config.ts          Prisma configuration
public/                   Static assets, including the logo
```

## Visual identity

Decisio uses an editorial look: technical precision, careful typography and a restrained palette. It avoids generic SaaS styling. The default theme is dark, with the **Ink & Ice** palette:

| Role           | Color     |
| -------------- | --------- |
| Background     | `#080e14` |
| Brand accent   | `#82c2dc` |
| Primary text   | `#e0eaee` |
| Secondary text | `#8a98a0` |

Typefaces: **DM Sans** for the interface, **Newsreader** for editorial text and **IBM Plex Mono** for code and metadata.
