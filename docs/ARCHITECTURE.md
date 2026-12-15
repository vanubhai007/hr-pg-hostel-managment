# Architecture — HR PG and Hostel

Status: **Proposed**, pending owner approval before Phase 01. Derived from the approved stack in [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §4.

## 1. Technology Stack

| Layer | Choice | Notes |
|---|---|---|
| Frontend framework | Next.js (App Router) | SSR + server actions avoid a separate API layer for most CRUD |
| Language | TypeScript, `strict: true` | No `any` in domain/accounting code |
| Styling | Tailwind CSS | Tokens map to Royal Executive theme ([`UI_DESIGN_SYSTEM.md`](./UI_DESIGN_SYSTEM.md)) |
| UI components | shadcn/ui | Copied into repo, themeable, accessible primitives (Radix) |
| Icons | Lucide | Outline style per design brief |
| Backend | Next.js Route Handlers + Server Actions | No separate backend service in Phase 01–06 |
| Database | PostgreSQL | Normalized, transactional |
| DB platform | Supabase | Managed Postgres + Auth + Storage + RLS |
| Auth | Supabase Auth | Email/password initially; MFA evaluated post-MVP |
| File storage | Supabase Storage, private buckets | Signed URLs, short TTL |
| PDF generation | Server-side (e.g. a headless-Chromium or PDF-kit based renderer, decided in Phase 01 spike) | Must support Gujarati/Devanagari shaping |
| Excel export | A maintained XLSX library (e.g. `exceljs`), decided in Phase 01 spike | Streamed for large reports |
| Scheduling / jobs | Postgres-backed job queue (`scheduled_jobs` table) driven by a cron-triggered Next.js route or Supabase Edge Function | Retries + idempotency keys |
| External docs | Google Drive API (service account, domain-wide delegation or shared-drive folder) | Daily Hisab PDFs only; never public |
| Messaging | Manual WhatsApp (share-link / click-to-chat) now; WhatsApp Business Platform API later | No scraping/unofficial automation |
| Source control | Git / GitHub | Trunk-based with short-lived feature branches per phase |
| Hosting | Vercel (or approved alternative) | Separate Preview (staging) and Production environments |
| Mobile | Progressive Web App | Installable, offline-tolerant shell; no financial writes while offline (§34 of spec) |

All exact package versions are pinned and verified against official docs at the start of Phase 01, not guessed here.

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Next.js App                          │
│  ┌───────────────┐   ┌────────────────┐   ┌───────────────┐ │
│  │  UI (RSC/CSR)  │──▶│ Server Actions /│──▶│  Domain        │ │
│  │  app/**        │   │ Route Handlers  │   │  Services      │ │
│  └───────────────┘   └────────────────┘   │  (lib/server/*)│ │
│                                             └───────┬────────┘ │
│                                                     │          │
│                               ┌─────────────────────┼────────┐│
│                               │ Accounting Engine    │        ││
│                               │ (ledger-first, see   │        ││
│                               │ ACCOUNTING_RULES.md) │        ││
│                               └─────────────────────┬────────┘│
└─────────────────────────────────────────────────────┼─────────┘
                                                        ▼
                                          ┌─────────────────────────┐
                                          │ Supabase (Postgres, RLS) │
                                          │ Auth · Storage · DB      │
                                          └─────────────────────────┘
                                                        │
                      ┌─────────────────────────────────┼─────────────────────┐
                      ▼                                 ▼                     ▼
          ┌────────────────────┐          ┌─────────────────────┐  ┌───────────────────┐
          │ Scheduled Jobs      │          │ Google Drive API     │  │ WhatsApp (manual/  │
          │ (Daily Hisab, rent  │          │ (Daily Hisab PDFs)   │  │ Business API later)│
          │ generation, backups)│          └─────────────────────┘  └───────────────────┘
          └────────────────────┘
```

**Principles**

- The database is the single source of truth; the accounting journal is the single source of truth *for money*. No report computes figures a different way than the journal.
- All multi-step state changes (admission, check-out, transfer, payment allocation) run inside a single Postgres transaction via a domain service — never as several independent client calls.
- Branch and organization scoping is enforced twice: Postgres Row Level Security *and* server-side authorization checks. The UI hiding a control is never the only protection.
- Server Actions/Route Handlers are the only place with the service-role key; it never reaches the browser.

## 3. Application Folder Structure (Proposed)

```
hr-pg-hostel-managment/
├── app/
│   ├── (auth)/                      # login, forgot-password
│   ├── (app)/
│   │   ├── dashboard/
│   │   ├── property/                # branches, floors, rooms, beds
│   │   ├── customers/               # inquiries, bookings, admissions, profiles, transfers, check-outs
│   │   ├── accounts/                # rent collection, income, expenses, ledgers, deposits
│   │   ├── reports/                 # daily hisab, financial & operational reports
│   │   └── more/                    # staff, vendors, owners, inventory, assets, maintenance,
│   │                                 # visitors, notifications, users, settings, audit, backups
│   ├── api/                         # webhook-style route handlers (jobs, Drive callbacks)
│   └── layout.tsx
├── components/
│   ├── ui/                          # shadcn/ui primitives (themed)
│   └── shared/                      # app-specific composite components (tables, forms, cards)
├── lib/
│   ├── server/
│   │   ├── accounting/              # posting engine, chart of accounts, ledger queries
│   │   ├── property/                # branch/floor/room/bed services + availability engine
│   │   ├── customers/                # inquiry/booking/admission/transfer/checkout services
│   │   ├── rent/                    # billing engine (monthly/daily/manual), due-date logic
│   │   ├── payments/                # payment capture, allocation, idempotency
│   │   ├── reports/                 # report query + PDF/Excel generation
│   │   ├── staff/                   # attendance, salary
│   │   ├── vendors/                 # vendor & property-owner ledgers
│   │   ├── inventory/               # stock & asset services
│   │   ├── notifications/           # internal notification + WhatsApp share links
│   │   ├── jobs/                    # scheduled job runner, Daily Hisab, backups
│   │   ├── drive/                   # Google Drive upload client
│   │   └── auth/                    # permission checks, session helpers
│   ├── shared/                      # pure functions: money math, date math, validation schemas
│   └── i18n/                        # translation loader, locale middleware
├── db/
│   ├── migrations/                  # SQL migrations (numbered, forward-only)
│   ├── seed/                        # synthetic dev/test seed data only
│   └── policies/                    # RLS policy SQL, grouped by table
├── locales/
│   ├── en/
│   ├── gu/
│   └── hi/
├── docs/                            # this documentation set
├── tests/
│   ├── unit/
│   ├── integration/                 # DB-backed service tests
│   └── e2e/                         # Playwright flows
├── CLAUDE.md
├── README.md
├── CHANGELOG.md
└── .env.example
```

Rationale: domain logic lives in `lib/server/<domain>`, independent of the `app/` route tree, so the accounting engine, rent engine and availability engine are each unit-testable without rendering a page, and so a future non-Next.js job runner could import the same services.

## 4. Module Dependency Map

```
app/(app)/*            → lib/server/<domain> services   (never raw DB calls from routes)
lib/server/customers   → lib/server/property (bed availability)
lib/server/customers   → lib/server/rent (generate first charge)
lib/server/customers   → lib/server/accounting (post admission entries)
lib/server/payments    → lib/server/accounting (post payment entries)
lib/server/rent        → lib/server/accounting (post earned-rent entries)
lib/server/vendors     → lib/server/accounting (post bill/payment entries)
lib/server/staff       → lib/server/accounting (post salary entries)
lib/server/inventory   → lib/server/accounting (post asset/expense entries, where applicable)
lib/server/jobs        → lib/server/reports, lib/server/drive, lib/server/notifications
lib/server/reports     → lib/server/accounting (read-only; reports never bypass the journal)
lib/server/*           → lib/shared (money/date/validation) — no domain module depends on another
                           domain module's internals, only on its public service interface
lib/i18n                → used by app/* and lib/server/reports (PDF labels) and lib/server/notifications
```

**Rule:** only the **accounting** module writes to `journal_entries`/`journal_lines`. Every other domain module that affects money calls `accounting.post(...)`; none inserts ledger rows directly. This keeps the journal internally consistent and is the basis of the "balanced journal" test in [`TESTING_CHECKLIST.md`](./TESTING_CHECKLIST.md).

## 5. API Architecture

- **Server Actions** for form-driven mutations inside the app (admission, payment, expense entry, transfer, check-out) — co-located with the page, typed end-to-end, no separate REST contract to version for internal UI.
- **Route Handlers** (`app/api/**`) for: (a) anything invoked by an external trigger (cron/scheduler, Google Drive callback), (b) report file downloads needing streamed responses, (c) a future public API surface if ever needed.
- Every server action/route handler: validates input with a shared schema (`lib/shared/validation`), resolves the authenticated user + their branch scope, calls exactly one domain service, and returns a typed result — no business logic in the route/action itself.
- Idempotency: payment-creating endpoints require a client-generated idempotency key stored with a unique constraint, so retried submissions (double-click, flaky network) are rejected, not duplicated.
- Pagination/filtering for list endpoints is always server-side (cursor or offset+limit with indexed columns), never "fetch all and filter in the browser."

## 6. Multilingual Architecture

- Centralized i18n: JSON/ICU message catalogs under `locales/{en,gu,hi}/<namespace>.json`, loaded by a small typed wrapper (`lib/i18n`) — components call `t('namespace.key')`, never inline literals.
- Locale resolution: user's saved preference (from `user_profiles.preferred_language`) → browser `Accept-Language` → default `en`. Switching locale updates the preference and the active UI language without discarding in-progress form state (locale is a React context value, not a route remount that would lose form state).
- Database stores language-independent values: enums/status codes/keys in English identifiers; only user-entered free text (names, addresses, remarks) is natural-language and stored as Unicode (`text`/`citext`, UTF-8).
- PDF generation selects a font subset supporting Gujarati/Devanagari shaping (verified in a Phase 01 spike) and renders report labels from the same catalogs used by the UI, so a Gujarati Daily Hisab and the English UI use identical terminology.
- Currency: all monetary display uses `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR' })`-equivalent formatting server-side for PDFs and client-side for the UI; stored values are integer paise (§Database) regardless of display locale.
- Dates: stored as `timestamptz`, always computed/displayed against `Asia/Kolkata` for business-day logic (Daily Hisab, rent due dates), while timestamps remain UTC in storage.

## 7. Automation & Google Drive Integration Strategy

- **Job model:** a `scheduled_jobs` table (see [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md)) records job type, scheduled time, status, attempt count, last error. A scheduler (platform cron hitting a protected Route Handler, or Supabase Edge Function cron) enqueues due jobs; a worker processes them with row-level locking (`FOR UPDATE SKIP LOCKED`) so concurrent runs cannot double-process the same job — directly addressing "scheduler runs twice" in the testing checklist.
- **Daily Hisab job:** runs after midnight IST for the previous completed business day; generates the PDF from journal/report queries, uploads to Drive at the mandated path, records the Drive file ID and checksum on the job row, and is safe to re-run manually (idempotent on `(branch_id, report_date)` unique constraint with "replace" semantics that preserve the prior revision's audit trail rather than silently overwriting it).
- **Google Drive auth:** a dedicated Google Cloud service account with access restricted to the target shared Drive/folder; credentials stored only as server-side environment variables, never in the repo or client bundle.
- **Retry policy:** exponential backoff, capped attempts, then the job is marked `failed` and an internal + (where configured) external notification alerts the Owner; manual regeneration is always available from **Reports**.
- **Rent generation job:** a separate daily job creates due rent charges for active admissions whose billing cycle has arrived; it is also idempotent per `(admission_id, billing_period)` to satisfy "billing scheduler runs twice."
- **Notifications job:** evaluates upcoming/overdue conditions (rent, notice, agreements, salary, inventory, maintenance) and writes rows to `notifications`; delivery channel (in-app now, WhatsApp/email later) is a separate concern from detection.

## 8. Backup and Recovery Strategy (Proposed)

- Supabase's managed automated daily Postgres backups as the primary mechanism, supplemented by a periodic logical export (`pg_dump`) retained in a separate secure storage location, so recovery does not depend solely on the hosting platform's own backup of itself.
- Backup job logs success/failure with checksums; failures notify the Owner.
- Quarterly (minimum) restore drill into a scratch environment, logged in `backup_logs`.
- Private documents (KYC, agreements, bill photos) live in Supabase Storage, which is covered by the same platform backup; a periodic integrity check confirms storage object counts reconcile with DB references.
- Retention period and RTO/RPO targets: open decision, see [`DECISIONS.md`](./DECISIONS.md) D-06 — requires owner input on acceptable data-loss window before this is finalized.

## 9. Hosting Requirements & Expected Cost Categories (Proposed — indicative only, not a quote)

| Category | Purpose | Notes |
|---|---|---|
| App hosting (Vercel or equivalent) | Next.js SSR + static hosting, Preview + Production | Usually tiered by bandwidth/build minutes |
| Database + Auth + Storage (Supabase) | Postgres, Auth, Storage, RLS | Tiered by DB size, storage, bandwidth, and monthly active users |
| Google Workspace / Cloud project | Drive API service account | Typically no extra cost beyond an existing Workspace/Drive quota |
| Domain + TLS | Custom domain | Low fixed annual cost; TLS typically included by host |
| Backup storage (secondary) | Off-platform logical backup copies | Object storage, usage-based |
| WhatsApp Business Platform (future) | Template-based notifications | Usage-based, per-conversation pricing from Meta/BSP |
| Monitoring/error tracking (optional) | Operational visibility | Often free tier sufficient at this scale |

No paid tier is purchased and no production service is exposed without explicit owner approval, per spec §4.

## 10. Environments

- **Development:** local or ephemeral cloud session, synthetic seed data only, separate Supabase project.
- **Staging/Preview:** mirrors production schema, synthetic or anonymized data only, used for owner acceptance review per phase.
- **Production:** real data, real Drive folder, restricted access, protected branches/deploys.

Environment variables are documented (names only, no values) in [`.env.example`](../.env.example).
