# Delivery Plan

## Phase 0 – Foundation
1. Initialise pnpm workspace with `backend`, `webapp`, and `shared` packages.
2. Configure TypeScript, ESLint, Prettier, Jest, Husky, and lint-staged across the monorepo.
3. Provision Docker Compose with PostgreSQL and seed scripts; add `.env.example` templates for each package.

## Phase 1 – Shared Package
1. Implement shared zod validators for environment variables and DTOs.
2. Add utility helpers (`pick`, `omit`, `getKeysAsArray`) and cloud helpers for Cloudinary/S3 URLs.
3. Cover shared utilities with Jest tests to guarantee stability before backend/webapp integrate them.

## Phase 2 – Backend Service
1. Model database schema in Prisma (users, ideas, likes) and run initial migration.
2. Implement infrastructure adapters: environment loader, Prisma client, logger, Sentry, passport JWT, Cloudinary, and S3.
3. Scaffold tRPC router with auth routes (signUp, signIn, getMe, update profile/password).
4. Implement idea routes (create, update, get, list, like, block) ensuring zod validation and permission checks.
5. Add cron job for monthly digest and email sending pipeline (MJML templates + Brevo integration).
6. Expose Express server with error handling, static webapp serving, and `/trpc-playground`.
7. Write unit/integration tests for critical procedures and utilities.

## Phase 3 – Web Application
1. Bootstrap Vite + React project structure with routing, layout, and global providers (React Query, Nanostores, Sentry).
2. Build shared UI components (Segment, Button, Input, Alert, Loader, Upload widgets) using SCSS modules.
3. Implement authentication pages (Sign In/Up/Out, Edit Profile) wired to backend tRPC procedures.
4. Implement idea pages (list with infinite scroll, view details with likes and media, create/edit forms).
5. Integrate upload flows with Cloudinary/S3 helpers and optimistic UI updates for likes.
6. Add Mixpanel instrumentation for key interactions and ensure accessibility (form validation, focus states).
7. Write Jest/React Testing Library tests for core components and hooks.

## Phase 4 – Hardening
1. Configure Husky hooks to run lint, type-check, and tests before commits.
2. Implement Docker-based dev workflow and document environment setup.
3. Add Sentry release scripts and deployment automation (Heroku container or equivalent).
4. Conduct end-to-end sanity checks: user registration, idea lifecycle, moderation, cron simulations.
5. Review architecture compliance, update documentation (`architecture.md`, `arch-rules.md`, `requirements.md`).

## Phase 5 – Launch & Iteration
1. Deploy tagged release to production environment.
2. Monitor Sentry and Mixpanel dashboards for errors and user behaviour.
3. Collect stakeholder feedback and feed new stories into the backlog via the Product Requirements Agent.
