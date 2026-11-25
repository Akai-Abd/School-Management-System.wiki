# EduNexa — School Management System Wiki

**EduNexa** (`school-erp`) is a TypeScript monorepo implementing a modular-monolith **School ERP** and **SSR Public School Website** that runs from one codebase in either **Standalone** (single-school self-hosted) or **Cloud SaaS** (multi-school) mode.

> Full product specification: [`School Management System v1.1.md`](https://github.com/Akai-Abd/School-Management-System/blob/main/School%20Management%20System%20v1.1.md)

---

## 1. Architecture & Monorepo Layout

```mermaid
flowchart LR
  Web["apps/web\nReact 18 + Vite 6 + Bootstrap 5"] -->|"Cookie (school_erp_sid) + X-CSRF-Token"| API["apps/api\nExpress Modular Monolith"]
  Contracts["packages/contracts\nShared Zod Schemas & Constants"] -.-> Web
  Contracts -.-> API
  API -->|"forTenant(schoolId) + withTenantTx (RLS)"| PG[("PostgreSQL 16")]
  API -->|"BullMQ Queues"| Redis[("Redis 7")]
  API -->|"StorageAdapter"| Storage["Local Disk / S3"]
```

| Path | Purpose |
|---|---|
| `apps/api` | Express API, Prisma schema & SQL migrations (`0001`–`0006`), BullMQ queues, `pdfkit`/`exceljs` exports, OpenAPI 3.1 (`/docs`, `/openapi.json`), SSR public website |
| `apps/web` | React 18 SPA (`vite.config.ts` proxies `/api` and `/public` to `http://localhost:4000`) |
| `packages/contracts` | Shared Zod DTOs, pagination/error schemas, `SYSTEM_ROLE_KEYS`, `CONFIGURABLE_MODULE_KEYS`, `PERMISSION_ACTIONS` |
| `docker/` | `docker-compose.yml` (PostgreSQL 16 + Redis 7 for dev) and `docker-compose.prod.yml` (adds `api` container) |
| `.github/workflows/ci.yml` | CI pipeline on `main`/`master` and PRs (Node 22, pnpm 9.15.0: contracts build, `db:generate`, `typecheck`, `build`, `test`) |

---

## 2. Deployment Modes (`APP_MODE`)

Controlled by `APP_MODE` in `apps/api/src/config/env.ts`:

- **`standalone`** (default): Single-school self-hosted deployment bootstrapped via `pnpm db:bootstrap` (`apps/api/prisma/seed.ts`).
- **`saas`**: Multi-school platform mode with `/api/v1/platform` endpoints (`plans`, `schools` onboarding, support access grants) gated by `requirePlatformAdmin`.

---

## 3. Security & Tenant Isolation

### Defense-in-Depth Multi-Tenancy
1. **Application Layer (`forTenant(schoolId)` in `apps/api/src/lib/prisma.ts`)**: Prisma `$extends` middleware scopes reads, writes, and bulk operations across 90+ tenant-owned models to `req.auth.activeSchoolId`, and validates single-record queries against cross-tenant reads/writes.
2. **Database Layer (`withTenantTx` + Migration `0004_phase6_rls`)**: Enables `FORCE ROW LEVEL SECURITY` on tenant tables via policy `tenant_isolation_policy` bound to `SET LOCAL app.current_school_id` (with non-superuser role `school_erp_app`).
3. **Atomic Sequences (`nextDocumentNumber`)**: Generates race-free, school-scoped document numbers from `document_sequences`.

### Authentication, CSRF & RBAC
- **Passwords & MFA**: `Argon2id` password hashing and TOTP MFA (`/api/v1/auth/mfa/setup`, `/api/v1/auth/mfa/verify`).
- **Sessions**: Opaque token hashed with SHA-256 in PostgreSQL (`school_erp_sid` HTTP-only, `SameSite=Lax` cookie).
- **CSRF & Origin**: Mutating requests (`POST`, `PUT`, `PATCH`, `DELETE`) require `requireCsrf`, checking `Origin` against `APP_ORIGIN` and comparing `x-csrf-token` with `crypto.timingSafeEqual`.
- **RBAC & Module Flags**: Permissions follow `<module>.<action>` (`view`, `create`, `update`, `archive`, `approve`, `reject`, `export`, `publish`, `manage`), scoped per `(school_membership_id, school_id, role_id)`. Routes also enforce `requireModule('<moduleKey>')`.
- **System Roles (`SYSTEM_ROLE_KEYS`)**: `super_admin`, `school_admin`, `teacher`, `parent`, `student`, `accountant`, `librarian`, `driver`, `hostel_warden`.
- **Configurable Modules (`CONFIGURABLE_MODULE_KEYS`)**: `students`, `staff`, `academic`, `attendance`, `timetable`, `exams`, `online_exams`, `homework`, `fees`, `accounting`, `library`, `transport`, `hostel`, `communications`, `reports`, `website`, `imports`.

### Uploads, Public Forms & Offline Licensing
- **File Uploads (`detectAllowedMime` in `apps/api/src/lib/storage.ts`)**: Inspects magic bytes and allows only `image/png`, `image/jpeg`, `image/webp`, and `application/pdf` (blocking SVG/HTML/executables). Supports `local` disk and `s3` (`@aws-sdk/client-s3` + presigned URLs).
- **Public Website Hardening (`apps/api/src/modules/website/website.routes.ts`)**: Self-hosted assets under `/public/assets`, `sanitizeRichHtml` for CMS pages, `express-rate-limit` + same-origin checks on public Admissions/Contact POSTs, and allowlisted form error codes.
- **Offline Licensing (`apps/api/src/lib/license.ts`)**: HMAC-SHA256 signed base64url payloads (`signOfflineLicense` / `verifyOfflineLicense`) with configurable expiry and `graceDays` (default 14).

---

## 4. API & Web Routes

### Backend (`apps/api/src/app.ts`)
- **Health & Docs**: `GET /healthz`, `GET /readyz`, `GET /docs` (Swagger UI), `GET /openapi.json`
- **Public School Website (SSR)**: `GET /public` (redirects to active school or `/login`), `GET /public/:schoolSlug/:pageSlug?` (built-in slugs: `home`, `about`, `academics`, `classes`, `teachers`, `admissions`, `events`, `news`, `gallery`, `contact`), plus `POST /public/:schoolSlug/admissions/submit` and `POST /public/:schoolSlug/contact/submit`
- **REST API (`/api/v1/*`)**:
  - Core & Access: `/auth`, `/platform`, `/settings`, `/audit-logs`, `/files`, `/me`, `/dashboards`, `/reports`, `/imports`, `/` (`rbacRouter`)
  - Academics: `/academic`, `/staff`, `/students`, `/attendance`, `/timetable`, `/exams`, `/online-exams`, `/homework`, `/promotions`
  - Finance & Operations: `/fees`, `/accounting`, `/library`, `/transport`, `/hostel`, `/notifications`, `/website`

### Frontend (`apps/web/src/App.tsx`)
- **Auth**: `/login`, `/forgot-password`, `/reset-password`
- **Root (`/`)**: Redirects unauthenticated visitors to `/public`; opens the Dashboard for signed-in users.
- **Protected App Routes**: `/academic`, `/students`, `/staff`, `/attendance`, `/timetable`, `/exams`, `/online-exams`, `/homework`, `/fees`, `/accounting`, `/library`, `/transport`, `/hostel`, `/website`, `/notifications`, `/platform`, `/settings`.

---

## 5. Configuration Reference

Environment variables are validated at startup with Zod in `apps/api/src/config/env.ts` (template in `.env.example`):

| Variable | Default / Options | Notes |
|---|---|---|
| `APP_MODE` | `standalone` \| `saas` | Default: `standalone` |
| `NODE_ENV` | `development` \| `test` \| `production` | Production enforces strict checks below |
| `PORT` | `4000` | API server port |
| `APP_ORIGIN` | `http://localhost:5173` | Allowed CORS and CSRF `Origin` |
| `LOG_LEVEL` | `info` | `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `silent` |
| `DATABASE_URL` | `postgresql://school_erp:school_erp_dev@localhost:5432/school_erp?schema=public` | PostgreSQL 16 connection string |
| `REDIS_URL` | `redis://localhost:6379` | Redis 7 connection string for BullMQ |
| `SESSION_SECRET` | `dev-session-secret-change-in-production-32` | Must not start with `dev-` when `NODE_ENV=production` |
| `SESSION_TTL_HOURS` | `24` | `1`–`720` hours |
| `COOKIE_SECURE` | `false` | Set `true` behind HTTPS in production |
| `ENABLE_DEMO_QUICK_SIGNIN` | `false` | Dev/demo passwordless role login; rejected if `true` in `production` |
| `STORAGE_DRIVER` | `local` \| `s3` | `s3` requires `S3_BUCKET`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` (optional `S3_ENDPOINT`) |
| `LOCAL_STORAGE_DIR` | `./storage` | Local file root when `STORAGE_DRIVER=local` |
| `MAX_UPLOAD_MB` | `10` | `1`–`100` MB |
| `INSTALL_BOOTSTRAP_TOKEN` | — | Defined in `.env.example` |
| `BOOTSTRAP_ADMIN_EMAIL`, `BOOTSTRAP_ADMIN_PASSWORD`, `BOOTSTRAP_SCHOOL_NAME`, `BOOTSTRAP_SCHOOL_SLUG` | `admin@school.local` / `ChangeMe123!` / `Demo Public School` / `demo-school` | Optional overrides read by `apps/api/prisma/seed.ts` when bootstrapping an empty DB |

---

## 6. Local Setup & Commands

### Prerequisites
- Node.js `>= 22`, pnpm `9.15.0`
- PostgreSQL 16 and Redis 7 (native or via Docker)

### Bootstrap & Run
```bash
pnpm install
cp .env.example .env

# Optional: start PostgreSQL 16 + Redis 7 via Docker
docker compose -f docker/docker-compose.yml up -d

# Push schema, apply SQL partial-index & RLS migrations, grant RLS role, and seed
pnpm db:push
for f in apps/api/prisma/migrations/000*/migration.sql; do
  sudo -u postgres psql -d school_erp -v ON_ERROR_STOP=1 -f "$f"
done
sudo -u postgres psql -d school_erp -c "GRANT school_erp_app TO school_erp;" 2>/dev/null || true
pnpm db:bootstrap

# Start API (:4000) and Web (:5173)
pnpm dev
```

### Workspace Scripts (`package.json`)
| Command | Action |
|---|---|
| `pnpm dev` | Runs `@school-erp/api` (`tsx watch`) and `@school-erp/web` (`vite`) in parallel |
| `pnpm build` | Builds `@school-erp/contracts`, `@school-erp/api`, and `@school-erp/web` |
| `pnpm typecheck` | Runs `tsc --noEmit` across all workspace packages (including API tests) |
| `pnpm test` | Runs Vitest across workspace packages |
| `pnpm db:generate` / `db:push` / `db:migrate` / `db:bootstrap` | Prisma client generation, schema push, dev migrations, and initial seed |