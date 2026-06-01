# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

EventHub is a full-stack event ticket-booking app used as a **QA / Playwright automation training playground**. The codebase has two layers (a Next.js frontend + Express/Prisma backend) plus a `tests/` suite, but the primary day-to-day work here is **writing and reviewing Playwright E2E tests** against the hosted instance — not changing the app.

## Commands

Run from the repo root unless noted.

```bash
npm run setup        # install deps in both backend/ and frontend/
npm run dev          # run backend (:3001) + frontend (:3000) concurrently
npm run seed         # seed 10 static events (backend/prisma/seed.js)
npm run db:push      # push Prisma schema to MySQL (non-interactive)
npm run migrate      # prisma migrate dev (interactive — needs a TTY)
npm run build        # next build (frontend)
npm run lint         # next lint (frontend)

npm test                          # all Playwright tests
npm run test:ui                   # Playwright UI mode
npm run test:report               # open the last HTML report
npx playwright test tests/<file>.spec.js --reporter=line   # single test file
npx playwright test -g "<title>"  # single test by title
```

Backend has no test/lint scripts — CI validates it with `node --check` and `npx prisma validate/format/generate`.

## Critical testing detail

`playwright.config.ts` sets `baseURL: https://eventhub.rahulshettyacademy.com` — **tests run against the deployed site, not `localhost`.** You do not need `npm run dev` running to execute tests. Tests are serial (`fullyParallel: false`, `retries: 0`), Chromium-only.

- Test files: `tests/<feature-name>.spec.js` (JS, not TS).
- Test account: `rahulshetty1@gmail.com` / `Magiclife1!`. Tests must be self-contained: login → action → assert.
- Locator priority: `data-testid` > role > label/placeholder > id > CSS. Never `page.waitForTimeout()` — use web-first `expect().toBeVisible()`.
- `data-testid` values and selector reference live in `.claude/skills/eventhub-domain/ui-selectors.md`.

## Architecture: the per-user sandbox model (most important concept)

Every authenticated request carries a JWT (`Authorization: Bearer`, 7-day expiry, `JWT_SECRET` in `backend/.env`). `authMiddleware` decodes it to `req.user`, and **all data is scoped to that `userId`** so each trainee gets an isolated view. Two non-obvious consequences:

- **`availableSeats` is computed per-user, not stored as the source of truth.** `eventService.withPersonalSeats()` and `bookingService` return `globalAvailableSeats − thisUser'sBookedQuantity`. Booking/cancelling a *dynamic* event does **not** mutate the event row's seats — cancellation just deletes the booking and the computed count recovers. (Exception: a same-event FIFO-overflow booking permanently `decrementSeats` so the number still visibly drops.)
- **Static (seeded) events are shared and immutable.** `isStatic: true` events have no `userId`; update/delete throw `ForbiddenError`. Only user-created (dynamic) events can be modified.

FIFO pruning limits, enforced in the services before create:
- Max **6** user-created dynamic events (`MAX_USER_DYNAMIC_EVENTS`) — oldest is deleted on overflow.
- Max **9** bookings per user (`MAX_USER_BOOKINGS`) — oldest is deleted on overflow, preferring a different event than the one being booked.

Other domain rules: `bookingRef` is `<FIRST-LETTER-OF-EVENT-TITLE>-XXXXXX` (uppercase), generated with collision retry. Accessing another user's booking by id/ref throws `ForbiddenError` → surfaced as "Access Denied". Full rules: `.claude/skills/eventhub-domain/business-rules.md`.

## Architecture: backend (`backend/`)

Strict layered flow — keep each layer to its job:

```
routes/ (Express + Swagger JSDoc) → controllers/ (thin HTTP) →
services/ (business logic, limits, JWT scoping) → repositories/ (pure Prisma) → MySQL
```

- `app.js` wires CORS, JSON, request logger, Swagger UI (`/api/docs`), the three route groups (`/api/auth`, `/api/events`, `/api/bookings`), `/api/health`, `/api/config` (feature flags), a 404, then `errorHandler` last.
- `utils/errors.js` defines domain errors (`NotFoundError`, `InsufficientSeatsError`, `ForbiddenError`, `ValidationError`); `middleware/errorHandler.js` maps them to HTTP status codes. Throw a domain error in services rather than returning HTTP from there.
- `validators/` are express-validator middleware applied in routes.
- Config in `src/config/`: `database.js` (Prisma singleton), `env.js` (validated env), `swagger.js`. Env template: `backend/.env.example`.
- Backend is plain JavaScript with JSDoc — no TypeScript, no transpile step.

## Architecture: frontend (`frontend/`)

Next.js 14 App Router + React 18 + TypeScript + Tailwind + **React Query v5** for all server state.

- `lib/api/client.*` is an Axios instance with interceptors; `lib/hooks/` (`useEvents`, `useBookings`, `useAuth`, `useDebounce`) wrap React Query and are the intended data-access path for components. `lib/providers.jsx` mounts the React Query + Toast providers in `app/layout.tsx`.
- **Mixed `.js`/`.ts` and some duplicated modules exist** (e.g. `client.js` + `client.ts`, `eventsApi.js` + `events.ts`). When editing API/hook code, confirm which file the importing component actually uses before changing one.
- Pages under `app/`: `events/`, `bookings/`, `admin/` (events + bookings), `login`, `register`.

## Custom agents (slash commands)

These are skills in `.claude/skills/` (invoke with `/<name>`):

- `/generate-tests <feature>` — writes Playwright tests with a browser-validation/self-healing loop.
- `/review-tests <file>` — reviews test files against the best-practices standard.
- `/create-scenarios <area>` — generates functional test scenarios (output in `docs/test-scenarios.md`).
- `/test-strategy <scenarios>` — assigns scenarios to test-pyramid layers (`docs/test-strategy.md`).

Two non-invocable reference skills auto-load for context: `eventhub-domain` (business rules, API, selectors, user flows) and `playwright-best-practices` (locator/assertion/POM/auth standards). Consult these before writing or reviewing tests.

## CI (`.github/workflows/`)

`ci.yml` runs on PRs to `main`: backend syntax + Prisma validate/format/generate, frontend `tsc --noEmit` + `next build`, and a `schema-drift` job that SSHes to the production server to diff the PR's Prisma schema against the live DB (read-only). **CI does not run the Playwright suite.** A committed `schema.prisma` must be pre-formatted (`cd backend && npx prisma format`) or the format check fails. `deploy.yml` reuses `ci.yml` as a pre-deploy gate.
