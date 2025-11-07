# Requirements

## Business Goals
Provide a community-driven catalogue of startup ideas (“IdeaNick”) where users can discover, share, and discuss ideas with rich media attachments, while moderators keep the content trustworthy.

## Functional Requirements
1. **User Accounts**
   - Visitors can create an account with nick, email, and password.
   - Users can sign in and out, update profile data (name, avatar), and reset passwords.
   - The system issues JWT tokens for authenticated requests.
2. **Idea Browsing**
   - Public list view with infinite scrolling, filtering by free-text search.
   - Individual idea page showing full description, author, creation date, and media.
   - Non-authenticated users can read ideas but cannot like or edit them.
3. **Idea Management**
   - Authenticated users can create ideas with fields: name, nick, description, text (HTML), images, certificate, documents.
   - Users can edit their own ideas.
   - Users can like/unlike ideas; the UI updates counts optimistically.
4. **Media Uploads**
   - Images stored on Cloudinary with multiple derived transformations (preview, large).
   - Documents and certificates stored on AWS S3.
   - Upload process secured with pre-signed URLs or presets issued by the backend.
5. **Moderation**
   - Users with `BLOCK_IDEAS` permission can block ideas, removing them from public listings.
   - Blocked ideas remain in the database for auditing.
6. **Notifications**
   - Send welcome email upon successful registration.
   - Monthly cron job sends digest of most liked ideas via Brevo.
7. **Observability**
   - All critical errors reported to Sentry (backend and frontend).
   - Product analytics captured via Mixpanel on key user interactions (e.g., liking ideas).

## Non-functional Requirements
- **Security**: Hash passwords with salted algorithms; enforce JWT secrets via environment variables; validate inputs with zod.
- **Performance**: Paginated list endpoint must respond in under 500 ms under nominal load; uploads should avoid proxying large payloads through the backend.
- **Reliability**: Database interactions must be atomic; cron tasks should handle failures gracefully (log and alert).
- **Scalability**: Services must be containerised (Docker) and configurable via environment variables for deployment flexibility.
- **Maintainability**: Shared TypeScript types eliminate duplication; automated linting/formatting required pre-commit.
- **Testability**: Provide Jest-based unit tests for core utilities, routes, and shared modules; enable mocking for external services (Sentry, Brevo, AWS).

## Assumptions & Constraints
- PostgreSQL with full-text search enabled is available.
- Cloudinary and AWS S3 credentials supplied per environment.
- Hosted environment supports Node.js 18+, pnpm, and Docker images.
- If external dependencies are unavailable (development), mock adapters should provide parity (see `*.mock.ts` files).
