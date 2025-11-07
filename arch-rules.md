# Architecture Rules

## Monorepo Boundaries
- Keep domain types and cross-service helpers in `shared/`. Backend-only logic must not leak into `webapp/`, and browser-only APIs must stay out of `backend/`.
- Use relative workspace imports (`@ideanick/...`) exclusively; avoid deep relative paths that break package encapsulation.
- Shared package must remain platform-neutral (no `window`, `document`, or Node-only modules such as `fs`).

## Type Safety
- Every external input (HTTP body, query, headers, env vars) must flow through zod schemas before use.
- tRPC procedures export input/output types to keep webapp strongly typed.
- Prisma queries must project only the fields needed by the client to prevent accidental data leakage.

## Error Handling
- Throw `ExpectedError` for user-facing validation failures to ensure consistent tRPC error formatting.
- Unhandled errors must bubble to the global Express handler and be reported to Sentry.
- Do not expose internal error messages to the client; return generic messages while logging detailed metadata.

## Logging & Observability
- Use `logger` from `backend/src/lib/logger` for all backend logs; do not `console.log`.
- Attach context (user id, request path, duration) via middleware instead of ad-hoc logging.
- Ensure Sentry initialisation remains idempotent and is invoked before other subsystems.

## Data Access
- Only `ctx.prisma` should interact with the database; do not instantiate Prisma clients in arbitrary files.
- For expensive operations always log duration (middleware already does this; reuse it when adding new layers).
- Maintain referential integrity with Prisma relations; never bypass the ORM for writes unless absolutely necessary.

## Authentication & Authorization
- Passport initialisation should happen once; new strategies must be added inside `lib/passport.ts`.
- Use helper utilities (e.g., `canEditIdea`, `canBlockIdeas`) rather than inline permission checks.
- Any new procedure that requires authentication must use `trpcLoggedProcedure` and expect `ctx.me` to be non-null.

## Frontend Structure
- Place presentational components in `components/` and route-level containers in `pages/`.
- Use SCSS modules for styling; avoid global styles except when extending the base reset.
- Keep state local where possible. Global stores must reside in `lib/stores` (or equivalent) with clear naming.
- Favour React Query for server state; avoid duplicating data in Nanostores.

## Forms & Validation
- All forms must use the `useForm` helper to ensure consistent error handling and alerts.
- Mirror backend validation by importing zod schemas from `@ideanick/backend`.
- Prevent direct mutation of Formik state; use provided helpers.

## File Uploads
- Obtain upload tokens or signed URLs via backend procedures before pushing assets to Cloudinary/S3.
- Store only canonical asset identifiers (public IDs, object keys) in the database.
- Ensure uploads have client-side size/type checks before hitting the network.

## Build & Tooling
- Use pnpm scripts defined per package; do not call `tsc`, `vite`, or other tools directly without scripts.
- Husky hooks must stay lightweight—lint staged files and run type checks/tests relevant to the changed package.
- Keep Docker definitions aligned with the current scripts so the same commands work locally and in CI.
