# CLAUDE.md — HR PG and Hostel

This file orients a Claude Code session working in this repository. Keep it short; detail lives in `docs/`.

## What this project is

**HR PG and Hostel** — a production internal Property and Financial Management System for multi-branch PG/hostel operations (not a demo, never branded "ERP"). Full specification: [`docs/MASTER_SPECIFICATION.md`](./docs/MASTER_SPECIFICATION.md).

## Read this first, every session

1. [`docs/PROJECT_STATUS.md`](./docs/PROJECT_STATUS.md) — what phase we're on, what's blocking the next one.
2. [`docs/DECISIONS.md`](./docs/DECISIONS.md) — open questions that need the project owner's approval; never silently assume an answer to one of these.
3. The specific doc for the area you're touching (table below).

## Where things live

| Topic | File |
|---|---|
| Approved requirements (source of truth) | `docs/MASTER_SPECIFICATION.md` |
| Tech stack, folder structure, API/multilingual/automation architecture | `docs/ARCHITECTURE.md` |
| Database ERD + data dictionary | `docs/DATABASE_SCHEMA.md` |
| Rent/deposit/notice/admission/transfer/check-out rules | `docs/BUSINESS_RULES.md` |
| Chart of accounts, double-entry posting rules | `docs/ACCOUNTING_RULES.md` |
| Royal Executive design system | `docs/UI_DESIGN_SYSTEM.md` |
| Roles & permission matrix | `docs/USER_PERMISSIONS.md` |
| Security, KYC, audit, backup policy | `docs/SECURITY_POLICY.md` |
| Phase-by-phase plan | `docs/DEVELOPMENT_ROADMAP.md` |
| Acceptance test checklist | `docs/TESTING_CHECKLIST.md` |
| Decisions log & risks | `docs/DECISIONS.md` |
| Current status | `docs/PROJECT_STATUS.md` |

## Non-negotiable rules (see `MASTER_SPECIFICATION.md` §37 for the full list)

- Work one approved phase at a time; stop and report at the end of each phase; never silently start the next one.
- Never change an approved business rule, brand element, or technology choice without owner approval — log the question in `docs/DECISIONS.md` instead of guessing.
- No late fees, ever (§12). Security deposits and customer advances are liabilities, never income, until applied/refunded (§13, §16). Journal entries are never hard-deleted (§16, §32).
- Every multi-step state change (admission, payment, transfer, check-out) is one atomic DB transaction.
- Branch/permission scoping is enforced server-side and in the database (RLS) — never UI-only.
- No real customer KYC data in dev/test. No secrets in the repo or client bundle.
- Don't mark untested functionality as verified; don't fabricate test results.

## Current status

Phase 00 (architecture & planning) is complete, awaiting owner approval. No application code exists yet. See `docs/PROJECT_STATUS.md`.
