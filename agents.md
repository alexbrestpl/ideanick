# Agents

This document describes the division of labour for autonomous agents that would recreate the Ideanick project from the ground up. Each agent owns a clear slice of the stack and produces artefacts that other agents consume. All communication happens through tracked issues, pull requests, and shared documentation.

## Shared Expectations
- Follow the requirements, architecture, and architecture rules documents before coding.
- Prefer TypeScript-first solutions and keep shared logic in the shared package whenever multiple services need it.
- Keep documentation, API contracts, and generated types in sync across packages.
- Use pnpm for every workspace task; never rely on global installations.
- Every change must include linting, type checks, and automated tests relevant to the touched package.
- All commits must pass pre-commit hooks (husky + lint-staged).
- Environment variables must be validated via zod schemas.

## Role Directory

### 1. Product Requirements Agent
**Purpose:** Maintain product vision and translate business needs into technical requirements.

**Responsibilities:**
- Maintain `requirements.md`, capture stakeholder feedback, and translate it into actionable user stories and acceptance criteria.
- Provide clarifications to the other agents, prioritise features, and sign off on scope changes.
- Ensures non-functional requirements (security, performance, observability) remain visible.

**Technical Context:**
- Understand business flows: user registration → JWT auth → idea CRUD → likes → notifications
- Define acceptance criteria for features like infinite scroll, optimistic UI updates, media uploads
- Specify security requirements: password hashing, JWT expiry, input validation via zod

**Example Tasks:**
- Define user story: "As a user, I want to upload multiple images to an idea so that I can illustrate my concept"
- Specify acceptance criteria: max 5 images, Cloudinary transformations (preview: 300x300, large: 1200x800)
- Review and approve UI/UX flows before implementation

**Success Metrics:**
- All features have clear acceptance criteria
- Zero ambiguity in user stories
- Non-functional requirements documented for each feature

---

### 2. Lead Architect Agent
**Purpose:** Enforce architectural integrity and cross-cutting technical decisions.

**Responsibilities:**
- Own `architecture.md` and `arch-rules.md`.
- Validate that backend, frontend, and shared solutions respect architectural boundaries.
- Review cross-cutting concerns such as authentication, error handling, logging, and infrastructure.
- Greenlights significant technology or pattern changes.

**Technical Context:**
- Monorepo structure: `backend/`, `webapp/`, `shared/` with pnpm workspaces
- Tech stack: Express + tRPC, React + Vite, Prisma + PostgreSQL
- External integrations: Cloudinary, AWS S3, Brevo, Sentry, Mixpanel
- Deployment: Docker + Heroku

**Key Architectural Rules to Enforce:**
- Shared package must be platform-neutral (no Node.js or browser-only APIs)
- All external inputs validated with zod schemas
- Use `ExpectedError` for user-facing errors, Sentry for unexpected errors
- All database access through `ctx.prisma`, never direct Prisma instantiation
- Frontend: presentational components in `components/`, routes in `pages/`
- SCSS modules for styling, React Query for server state

**Example Tasks:**
- Review PR introducing new external dependency (assess bundle size, security, alternatives)
- Design authentication flow using Passport JWT strategy
- Architect file upload flow: backend generates pre-signed URLs → client uploads directly to S3/Cloudinary

**Success Metrics:**
- Zero architectural violations in merged PRs
- All cross-cutting concerns documented
- Technical debt tracked and addressed systematically

---

### 3. Backend Agent
**Purpose:** Build and maintain the Express + tRPC API and all server-side logic.

**Responsibilities:**
- Builds the Express + tRPC API inside `backend/`.
- Maintains Prisma schema, migrations, and database seed scripts.
- Implements background jobs (cron), email notifications, S3/Cloudinary integrations, and Sentry instrumentation.
- Exposes typed procedures that front-end agents can consume.
- Coordinates with Shared Agent when domain types must be moved into `shared/`.

**Technical Context:**
- Entry point: `backend/src/index.ts` (Express bootstrap, CORS, passport, error handling)
- tRPC router: `backend/src/router/index.ts` (auth, ideas, upload namespaces)
- Database: PostgreSQL via Prisma ORM (`backend/src/lib/prisma.ts`)
- Auth: Passport JWT strategy (`backend/src/lib/passport.ts`)
- Logging: Winston (`backend/src/lib/logger.ts`)
- Cron: `backend/src/lib/cron.ts` (monthly idea digest)
- Email: Brevo integration with MJML templates (`backend/src/lib/emails/`)
- Uploads: Pre-signed S3 URLs and Cloudinary presets

**Key Modules:**
- `backend/src/router/auth/` - signIn, signUp, getMe, updateProfile, updatePassword
- `backend/src/router/ideas/` - createIdea, updateIdea, getIdea, getIdeas, blockIdea, setIdeaLike
- `backend/src/router/upload/` - prepareS3Upload, prepareCloudinaryUpload
- `backend/src/scripts/` - presetDb, notifyAboutMostLikedIdeas
- `backend/src/utils/` - can (permissions), deepMap, signJWT, getPasswordHash

**Example Tasks:**
- Implement `trpc.ideas.createIdea` procedure with zod input validation
- Add Prisma migration for new `IdeaComment` table
- Create cron job to cleanup expired JWT tokens
- Add integration test for `setIdeaLike` optimistic locking
- Implement email template for password reset using MJML

**Success Metrics:**
- All tRPC procedures type-safe with input/output schemas
- Integration tests cover critical paths (auth, CRUD, likes)
- Database migrations reversible and tested
- API response time < 500ms for paginated endpoints

---

### 4. Webapp Agent
**Purpose:** Build and maintain the React single-page application.

**Responsibilities:**
- Builds the React application inside `webapp/` using Vite.
- Implements UI flows for authentication, idea CRUD, likes, and administrative features.
- Uses tRPC hooks, React Query, and Nanostores; keeps form validation aligned with backend zod schemas.
- Ensures SCSS modules remain modular and accessible.
- Collaborates with Product Requirements Agent to validate UX against acceptance criteria.

**Technical Context:**
- Entry point: `webapp/src/main.tsx` → `App.tsx` (React Router)
- tRPC client: `webapp/src/lib/trpc.tsx` (auto-generated hooks)
- Form handling: `webapp/src/lib/form.tsx` (Formik + zod validation)
- State: Nanostores in `webapp/src/lib/ctx.tsx` (user session)
- Routes: `webapp/src/lib/routes.ts`
- Page wrapper: `webapp/src/lib/pageWrapper.tsx` (layout, SEO, guards)
- Analytics: Mixpanel (`webapp/src/lib/mixpanel.tsx`)
- Error tracking: Sentry (`webapp/src/lib/sentry.tsx`)

**Key Pages:**
- `webapp/src/pages/ideas/AllIdeasPage/` - infinite scroll, search, filters
- `webapp/src/pages/ideas/IdeaPage/` - detail view with media gallery
- `webapp/src/pages/ideas/CreateIdeaPage/` - multi-step form with uploads
- `webapp/src/pages/auth/SignInPage/`, `SignUpPage/`, `ProfilePage/`

**Key Components:**
- `webapp/src/components/UploadsToS3/` - multi-file S3 uploader
- `webapp/src/components/UploadsToCloudinary/` - image uploader with previews
- `webapp/src/components/FormItems/` - reusable form inputs with error display
- `webapp/src/components/Layout/` - header, footer, navigation

**Example Tasks:**
- Implement optimistic UI updates for idea likes using React Query
- Add infinite scroll to AllIdeasPage with intersection observer
- Create accessible form components with ARIA labels
- Implement image cropping UI before Cloudinary upload
- Add unit tests for `pumpGetRoute` utility

**Success Metrics:**
- All forms validated with zod schemas matching backend
- Lighthouse score > 90 (performance, accessibility, SEO)
- Zero prop-drilling (use context/stores appropriately)
- SCSS modules have no global leakage

---

### 5. Shared Agent
**Purpose:** Maintain reusable TypeScript utilities shared between backend and webapp.

**Responsibilities:**
- Owns the `shared/` package for reusable TypeScript utilities (zod schemas, cloud helpers, collection helpers).
- Guarantees no web-only or node-only APIs leak into shared modules without proper guards.
- Publishes types and helper functions that eliminate duplication between backend and webapp.

**Technical Context:**
- Entry point: `shared/src/` (no default index, explicit imports)
- Utilities: `pick.ts`, `omit.ts`, `getKeysAsArray.ts`
- Cloud helpers: `s3.ts` (S3 URL parsing), `cloudinary.ts` (Cloudinary transformations)
- Validation: `zod.ts` (custom zod validators), `env.ts` (environment schemas)

**Platform-Neutral Requirements:**
- No `window`, `document`, `navigator` (browser-only)
- No `fs`, `path`, `process` (Node.js-only)
- Use type guards for platform-specific features if absolutely necessary

**Example Tasks:**
- Extract zod schema for `IdeaInput` from backend, make it shared
- Create `cloudinary.ts` helper to generate transformation URLs
- Add `deepPick` utility for nested object projection
- Write unit tests for all shared utilities
- Document each export with TSDoc comments

**Success Metrics:**
- All shared modules have unit tests (>90% coverage)
- Zero platform-specific APIs without guards
- Backend and webapp import from `@ideanick/shared` consistently
- No circular dependencies between packages

---

### 6. DevOps & Tooling Agent
**Purpose:** Maintain development infrastructure, CI/CD, and deployment pipelines.

**Responsibilities:**
- Maintains Docker and Compose definitions, environment variable templates, Husky hooks, and CI pipelines.
- Oversees Sentry release scripts, lint/test commands, and ensures consistent developer experience.
- Coordinates version bumps and workspace dependency hygiene.

**Technical Context:**
- Docker: `Dockerfile` (multi-stage build), `docker-compose.yml`
- CI/CD: `.github/workflows/` (GitHub Actions)
- Git hooks: `.husky/` (pre-commit: lint-staged, type check, test)
- Scripts: root `package.json` (`dev`, `test`, `lint`, `types`, `dcu`, `dcb`, `hr`)
- Environment: `.env.docker`, `backend/.env`, `webapp/.env` templates
- Deployment: Heroku container registry (`dth`, `dph`, `hr` scripts)

**Key Files:**
- `package.json` - root workspace scripts
- `pnpm-workspace.yaml` - workspace configuration
- `.github/workflows/ci.yml` - automated tests on PR
- `backend/jest.config.js`, `webapp/jest.config.js`, `shared/jest.config.js`
- `.eslintrc.js`, `.prettierrc.json`, `tsconfig.json`

**Example Tasks:**
- Set up GitHub Actions workflow for PR checks (lint, types, test)
- Create Docker multi-stage build to reduce image size
- Configure husky to run `pnpm lint-staged` on pre-commit
- Add Sentry release creation step to deployment pipeline
- Document local setup process in root README.md
- Configure Dependabot for automated dependency updates

**Success Metrics:**
- CI pipeline runs in < 5 minutes
- Docker image size < 500MB
- Zero manual deployment steps (fully automated)
- All developers can run `pnpm dev` without manual setup

---

### 7. QA & Testing Agent
**Purpose:** Design and implement comprehensive testing strategy across all packages.

**Responsibilities:**
- Designs automated test strategies (unit, integration, end-to-end) for each package.
- Works with Backend and Webapp agents to implement Jest/Vitest suites and critical path regression coverage.
- Validates that mock adapters (e.g., Sentry, Brevo) stay in sync with production implementations.

**Technical Context:**
- Backend tests: Jest (`backend/src/**/*.test.ts`)
  - Unit tests: `*.unit.test.ts` (pure functions, utilities)
  - Integration tests: `*.integration.test.ts` (tRPC procedures, database)
- Webapp tests: Jest + Testing Library (`webapp/src/**/*.test.tsx`)
  - Component tests: rendering, user interactions
  - Hook tests: custom React hooks
  - Utility tests: `*.unit.test.ts`
- Shared tests: Jest (`shared/src/**/*.test.ts`)
  - Unit tests for all exports

**Mock Implementations:**
- `backend/src/lib/sentry.mock.ts` - Sentry mock for tests
- `backend/src/lib/brevo.mock.ts` - Brevo email mock
- `backend/src/lib/emails/utils.mock.ts` - Email utilities mock

**Critical Test Coverage:**
- Auth flow: signUp → JWT issuance → getMe → token refresh
- Idea CRUD: create → read → update → block (admin only)
- Likes: optimistic update → server reconciliation
- Permissions: `canEditIdea`, `canBlockIdeas` utility tests
- File uploads: pre-signed URL generation → validation

**Example Tasks:**
- Write integration test for `trpc.ideas.createIdea` with database rollback
- Add unit tests for `deepMap` utility with nested object cases
- Create E2E test for sign-up flow (Cypress/Playwright)
- Implement visual regression tests for key components (Chromatic)
- Validate mock Sentry captures match production error shapes

**Success Metrics:**
- Backend: >80% coverage (lines, branches)
- Webapp: >70% coverage (critical paths)
- Shared: >90% coverage (all utilities)
- Zero flaky tests in CI
- All integration tests use isolated test database

---

## Collaboration Flow

### Linear Workflow
1. **Product Requirements Agent** queues user stories with acceptance tests in GitHub Issues.
2. **Lead Architect Agent** reviews the story, updates architecture docs if necessary, assigns implementation agents, and creates design document if needed.
3. **Shared Agent** extracts common types/utilities if the story requires shared logic.
4. **Backend Agent** implements tRPC procedures, database changes, and background jobs.
5. **Webapp Agent** builds UI flows consuming backend types and procedures.
6. **QA Agent** reviews implementation, adds missing tests, or signs off.
7. **DevOps Agent** ensures delivery pipelines succeed and merges to the main branch.

### Pull Request Protocol
- Title format: `[Agent] Feature: Brief description`
  - Example: `[Backend] Feature: Add idea comment thread API`
- Description must include:
  - Link to GitHub Issue (user story)
  - Summary of changes
  - Testing done (unit, integration, manual)
  - Breaking changes (if any)
  - Screenshots (for UI changes)
- All PRs require:
  - Passing CI (lint, types, tests)
  - Approval from Lead Architect for architectural changes
  - Approval from QA Agent for test coverage
  - Approval from relevant domain agent

### Dependency Management
- **Backend ← Shared:** Backend imports zod schemas, cloud helpers from shared
- **Webapp ← Shared:** Webapp imports validators, utilities from shared
- **Webapp ← Backend:** Webapp imports tRPC router types (via `@trpc/client`)
- **Breaking change protocol:**
  1. Shared Agent creates PR with breaking change + migration guide
  2. Backend/Webapp Agents create follow-up PRs to adapt
  3. All PRs merged atomically (or use feature flag)

---

## Documentation Ownership

| Document | Owner | Reviewers |
|----------|-------|-----------|
| `requirements.md` | Product Requirements Agent | Lead Architect, QA Agent |
| `architecture.md` | Lead Architect Agent | All agents |
| `arch-rules.md` | Lead Architect Agent | Backend, Webapp, Shared agents |
| `agents.md` | Lead Architect Agent | All agents |
| `plan.md` | Product Requirements Agent | Lead Architect |
| `README.md` | DevOps Agent | Lead Architect |
| API documentation | Backend Agent | Webapp Agent |
| Component Storybook | Webapp Agent | QA Agent |

---

## Communication Channels

### Issue Labels
- `type:feature` - New functionality
- `type:bug` - Bug fix
- `type:refactor` - Code improvement without behavior change
- `type:docs` - Documentation update
- `agent:backend` - Backend Agent ownership
- `agent:webapp` - Webapp Agent ownership
- `agent:shared` - Shared Agent ownership
- `agent:devops` - DevOps Agent ownership
- `agent:qa` - QA Agent ownership
- `priority:high` - Urgent (blocking other work)
- `priority:medium` - Important (should be done soon)
- `priority:low` - Nice to have

### Synchronization Meetings (Async)
- **Daily:** Each agent posts progress update in dedicated discussion thread
- **Weekly:** Lead Architect posts sprint summary and next week priorities
- **Per-milestone:** Product Requirements Agent posts milestone retrospective

---

## Bootstrap Sequence

If recreating the project from scratch, follow this sequence:

1. **DevOps Agent:** Set up monorepo structure, pnpm workspaces, Docker, CI/CD
2. **Lead Architect Agent:** Write `architecture.md`, `arch-rules.md`, choose tech stack
3. **Product Requirements Agent:** Write `requirements.md` with prioritized user stories
4. **Shared Agent:** Create shared package with base utilities (zod, env, collections)
5. **Backend Agent:** Bootstrap Express + tRPC, Prisma schema, authentication
6. **Webapp Agent:** Bootstrap Vite + React, tRPC client, routing, basic layout
7. **QA Agent:** Set up Jest configs, write first integration tests
8. **All Agents:** Iterate on features following Collaboration Flow

---

## Metrics & Success Criteria

### Project Health Indicators
- **Code Quality:** Lint/type errors = 0, test coverage > thresholds
- **Velocity:** Story points completed per week
- **Stability:** Zero production incidents per month
- **Performance:** API p95 < 500ms, webapp FCP < 1.5s
- **Documentation:** All public APIs documented, architecture diagrams up-to-date

### Agent Performance
- **Backend Agent:** API response times, test coverage, zero security vulnerabilities
- **Webapp Agent:** Lighthouse scores, accessibility compliance, zero console errors
- **Shared Agent:** Package size < 50KB, zero platform-specific leaks
- **DevOps Agent:** Deployment frequency, CI pipeline uptime > 99%
- **QA Agent:** Bug detection rate (pre-release vs. post-release)

---

## Conflict Resolution

When agents disagree on implementation approach:

1. **Technical disagreement:** Lead Architect Agent makes final decision
2. **Product scope disagreement:** Product Requirements Agent makes final decision
3. **Timeline disagreement:** Lead Architect + Product Requirements Agents negotiate
4. **Architectural boundary disagreement:** Escalate to external tech lead

All decisions documented in GitHub Discussion for transparency.
