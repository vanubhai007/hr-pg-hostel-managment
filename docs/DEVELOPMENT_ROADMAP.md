# Development Roadmap — HR PG and Hostel

Status: phase sequence is **Approved** ([`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §36). Each phase's detailed deliverables and exit criteria below are this document's working breakdown, refined at the start of that phase. **No phase begins without explicit owner approval of the previous phase's completion report.**

## Phase 00 — Architecture and Project Planning *(this phase)*

**Deliverables:** this entire `docs/` set, `CLAUDE.md`, `README.md`, `.env.example`, `CHANGELOG.md`. No application code, no dependency installation, no production infrastructure.
**Exit criteria:** owner reviews and approves (a) the technology stack, (b) the database ERD/data dictionary, (c) the accounting architecture, (d) all open business-rule decisions in `DECISIONS.md`, (e) the phase roadmap itself.

## Phase 01 — Project Foundation

**Deliverables:** Next.js + TypeScript project scaffold; Tailwind + shadcn/ui themed with Royal Executive tokens; shared layout/navigation (six sections); i18n foundation with `en` catalog (gu/hi stub catalogs); Supabase project + Auth wiring; initial migrations for `organizations`, `branches`, `user_profiles`, `roles`, `permissions`, `role_permissions`, `user_branches`; RLS policy pattern established on one table as the template; accounting schema foundation (`chart_of_accounts`, `journal_entries`, `journal_lines`, `financial_accounts`) with the balanced-entry trigger; base test harness (unit + integration) wired into CI.
**Exit criteria:** a user can log in, see the themed shell with the six sections (empty states), switch language, and the balanced-journal DB constraint is proven by a passing integration test that attempts an unbalanced entry and gets rejected.

## Phase 02 — Property Management

**Deliverables:** branches, floors, rooms, beds CRUD; auto bed generation from room capacity; visual availability screen with counts/occupancy %; bed-status engine; DB-level overlap protection (`bed_allocations` exclusion constraint) and deletion guard for occupied beds/rooms.
**Exit criteria:** the "two users allocate the same bed simultaneously" scenario from [`TESTING_CHECKLIST.md`](./TESTING_CHECKLIST.md) is demonstrated to fail safely (one wins, one gets a clear conflict, no double-allocation).

## Phase 03 — Customer Management

**Deliverables:** inquiries + follow-ups; advance booking with token handling as a liability; single-screen admission (three sections) with the atomic admission transaction from [`BUSINESS_RULES.md`](./BUSINESS_RULES.md) §4; customer profile with search, history, quick actions; KYC document upload with masked Aadhaar and access logging; initial financial posting integration (earned rent + deposit + payment entries on admission).
**Exit criteria:** an admission with payment produces a balanced journal entry set and a correct customer ledger entry; a deliberately-failed admission (e.g. bed taken mid-transaction) leaves zero partial rows.

## Phase 04 — Rent and Accounting

**Deliverables:** rent engine for monthly/daily/manual per [`BUSINESS_RULES.md`](./BUSINESS_RULES.md) §1 (with D-01/D-02 resolved by then); scheduled rent-generation job with idempotency; payment capture with idempotency key, method-specific handling (cheque lifecycle, UPI as method not account), allocation across charges; deposit lifecycle; income/expense entry; full ledger views; receipts (PDF/print/WhatsApp share link).
**Exit criteria:** "billing scheduler runs twice" and "payment submitted twice" tests both pass with no duplication; all required ledgers reconcile to the journal.

## Phase 05 — Transfers and Check-outs

**Deliverables:** bed/room/floor/branch transfer workflow; notice management with per-admission snapshot; final settlement workflow and formula from [`BUSINESS_RULES.md`](./BUSINESS_RULES.md) §6; deposit/advance application at check-out; refund tracking (pending vs. paid).
**Exit criteria:** "customer checks out with pending rent" and "customer checks out with pending refund" tests pass; a branch transfer correctly splits revenue/expense attribution before/after the transfer date.

## Phase 06 — Dashboard and Reports

**Deliverables:** live dashboard per spec §21 (property/customer/financial overview, quick actions, branch + date filters, drill-through links); full financial and operational report set from spec §26 with branch/date filters, search, pagination, PDF/Excel export, print.
**Exit criteria:** branch-wise report totals reconcile exactly to the consolidated report for the same period (spec §38's reconciliation test); dashboard figures are never scaled incorrectly by the selected period (live occupancy/balances test).

## Phase 07 — Automation and Integrations

**Deliverables:** automatic rent generation job (promoted from Phase 04 prototype to production scheduling); Daily Hisab PDF generation + Google Drive upload per spec §27, with retry/idempotency/logging/failure notification/manual regeneration; internal reminder notifications per spec §28; WhatsApp manual-share integration + documented architecture for the official Business Platform API (no scraping); job monitoring; backup job wired per [`SECURITY_POLICY.md`](./SECURITY_POLICY.md) §6.
**Exit criteria:** "Daily Hisab generation job runs twice" and "Google Drive upload fails" tests both pass without duplicate files or lost reports; a simulated backup failure triggers an owner notification.

## Phase 08 — Additional Management

**Deliverables:** staff, attendance, salary (per D-04 once resolved); vendors and property owners with ledgers; inventory (consumables) and fixed assets (with depreciation per D-05 once resolved); complaints and maintenance; visitor register.
**Exit criteria:** salary-earned vs. salary-paid posts without duplicate expense recognition; a vendor bill → payment lifecycle reconciles in the vendor ledger.

## Phase 09 — Final Audit and Deployment

**Deliverables:** full functional testing pass against [`TESTING_CHECKLIST.md`](./TESTING_CHECKLIST.md); accounting reconciliation across every module; security audit against [`SECURITY_POLICY.md`](./SECURITY_POLICY.md); permission testing against [`USER_PERMISSIONS.md`](./USER_PERMISSIONS.md); performance testing; multilingual testing (including Gujarati/Hindi PDF rendering and mid-entry language switch); mobile/PWA testing; backup restoration drill; production deployment checklist; owner acceptance testing.
**Exit criteria:** owner sign-off for production go-live.

## Cross-Phase Rules

- Every phase follows the Development Rules in [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §37 and ends with a completion report in the §39 format.
- Documentation (`docs/*`, `CHANGELOG.md`, `PROJECT_STATUS.md`) is updated at the end of every phase, before the completion report is presented.
- A phase is never marked complete with fabricated or skipped test results.
