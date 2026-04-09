# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start dev server with Turbopack (http://localhost:3000)
npm run build    # Production build (also uses Turbopack)
npm run start    # Start production server
npm run lint     # Run ESLint
```

No test runner is configured yet.

## Project Purpose

**Taskflow** — a Trello-like project management app (boards, lists, cards). The codebase is an early-stage scaffold: routing and layout structure are in place, but auth logic, database, and core features are not yet implemented.

## Architecture

### Route Groups

The app uses three Next.js route groups to separate layout concerns:

- `(marketing)/` — public landing page, no auth required
- `(auth)/` — sign-in / sign-up pages, centered card layout
- `(platform)/` — protected app shell; `layout.tsx` has a `TODO` for an auth guard that should redirect unauthenticated users to `/sign-in`

### Key TODOs in the scaffold

- `(platform)/layout.tsx` — add authentication guard / redirect
- `(platform)/dashboard/layout.tsx` — add sidebar/navigation
- `(platform)/dashboard/page.tsx` — render board list/grid
- `(auth)/sign-in/page.tsx` and `sign-up/page.tsx` — wire up auth provider / form

### Styling

Tailwind CSS v4 with `@import "tailwindcss"` syntax (no `tailwind.config.js` needed). Design tokens are CSS custom properties defined in `globals.css` using `oklch` color values. Dark mode uses the `.dark` class variant.

### Components

shadcn/ui components live in `src/components/ui/`. Add new ones with:

```bash
npx shadcn@latest add <component-name>
```

### Path Alias

`@/*` maps to `./src/*` — use this for all internal imports.
