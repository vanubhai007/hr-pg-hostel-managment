# HR PG and Hostel

A production, multi-branch PG (paying-guest) and hostel management system: property/bed management, customer admission & KYC, flexible monthly/daily rent billing, full double-entry accounting, security deposits, rent collection, check-out settlement, staff/vendor/inventory management, automated daily financial reports, and role-based multi-branch access — in English, Gujarati and Hindi.

This is an internal Property and Financial Management System. It is never branded or referred to as an "ERP."

## Project Status

**Phase 00 — Architecture and Project Planning: complete, awaiting owner approval.** No application code exists yet; this repository currently holds only the approved planning documentation. See [`docs/PROJECT_STATUS.md`](./docs/PROJECT_STATUS.md).

## Documentation

Start with [`CLAUDE.md`](./CLAUDE.md) for a quick map, or go directly to:

- [`docs/MASTER_SPECIFICATION.md`](./docs/MASTER_SPECIFICATION.md) — the approved requirements (source of truth).
- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — proposed technology stack and system architecture.
- [`docs/DATABASE_SCHEMA.md`](./docs/DATABASE_SCHEMA.md) — entity relationship diagrams and data dictionary.
- [`docs/BUSINESS_RULES.md`](./docs/BUSINESS_RULES.md) — rent, deposit, notice, admission, transfer and check-out rules.
- [`docs/ACCOUNTING_RULES.md`](./docs/ACCOUNTING_RULES.md) — chart of accounts and double-entry posting rules.
- [`docs/UI_DESIGN_SYSTEM.md`](./docs/UI_DESIGN_SYSTEM.md) — the "Royal Executive" design system.
- [`docs/USER_PERMISSIONS.md`](./docs/USER_PERMISSIONS.md) — roles and the permission matrix.
- [`docs/SECURITY_POLICY.md`](./docs/SECURITY_POLICY.md) — security, KYC, audit and backup policy.
- [`docs/DEVELOPMENT_ROADMAP.md`](./docs/DEVELOPMENT_ROADMAP.md) — the phase-by-phase build plan.
- [`docs/TESTING_CHECKLIST.md`](./docs/TESTING_CHECKLIST.md) — the mandatory acceptance test checklist.
- [`docs/DECISIONS.md`](./docs/DECISIONS.md) — open decisions awaiting owner approval, and known technical risks.
- [`CHANGELOG.md`](./CHANGELOG.md) — what changed, phase by phase.

## Proposed Technology Stack

Next.js (TypeScript) · Tailwind CSS + shadcn/ui · PostgreSQL via Supabase (Auth + Storage + RLS) · server-side PDF/Excel generation · Google Drive API · Vercel hosting · Progressive Web App.

Full detail and rationale: [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md). Nothing here is installed or deployed yet — see Project Status above.

## Getting Started

There is nothing to run yet. Phase 01 (Project Foundation) will add the application scaffold once the Phase 00 documentation is approved by the project owner.
