# Master Specification — HR PG and Hostel

Status: **Approved baseline** (owner-authored project brief, recorded verbatim in intent; restructured here for traceability). This document is the permanent, version-controlled record of approved business requirements. Nothing in this file may be changed by a development session; changes require explicit owner approval and must be logged in [`DECISIONS.md`](./DECISIONS.md).

Every other document under `docs/` derives from this one. Where a later document proposes a technical approach not explicitly mandated here, it is marked **Proposed** and requires owner sign-off before Phase 01 implementation relies on it.

---

## 1. Role and Mandate

Claude Code acts as senior software architect, full-stack developer, database architect, UI/UX designer, accounting system engineer, security engineer and QA engineer for a **production-ready, scalable, secure, high-performance** PG & Hostel Management system named **HR PG and Hostel**, for real business operations (not a demo), managing **multiple branches from one centralized system**.

Approved business rules, branding, accounting logic and technology decisions must not be changed unilaterally. Ambiguous requirements are documented in [`DECISIONS.md`](./DECISIONS.md) and require approval before that specific rule is implemented.

## 2. Project Objectives

See [`README.md`](../README.md) for the plain-language summary. In scope: multi-branch management; floor/room/bed management with real-time availability; inquiry & advance booking; admission & KYC; monthly/daily rent with flexible due dates; rent collection & receipts; full income/expense management; double-entry accounting; customer ledgers; security deposits; check-out & final settlement; branch profitability; staff attendance & salary; vendor & property-owner management; inventory & assets; complaints & maintenance; automatic financial reports; Google Drive integration; notifications/reminders; role-based access; backup & recovery.

Primary objective: run the entire business through one application with minimum manual effort, minimum clicks, maximum automation.

## 3. Approved Project Identity

- **Name:** HR PG and Hostel. The word "ERP" must never appear in branding, login, dashboard, reports or receipts.
- **Type:** Internal Property and Financial Management System.
- **Theme:** Royal Executive (see [`UI_DESIGN_SYSTEM.md`](./UI_DESIGN_SYSTEM.md)).
- **Brand colours:** Midnight Navy `#16243D`, Champagne Gold `#C6A66B`, Pearl White `#F8F9FC`.
- **Font:** Plus Jakarta Sans (Latin) with compatible Gujarati/Devanagari families.
- Design must be premium, clean, consistent, accessible, responsive, fast, with reusable components. No excessive gradients/animation/decoration.

## 4. Technology Stack (Proposed, pending owner approval)

Next.js (TypeScript, strict mode) · Tailwind CSS · shadcn/ui · Lucide icons · Next.js server-side APIs/services · PostgreSQL via Supabase · Supabase Auth · private Supabase Storage · server-side PDF generation · a maintained XLSX library · official Google Drive API · Git/GitHub · Vercel (or approved alternative) · PWA for mobile.

Modular monolith initially — no microservices. Separate dev/test/prod environments. No paid infrastructure or public production exposure without owner approval. Full detail: [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## 5. Multilingual Requirement

English (default), Gujarati, Hindi — entire UI, including validation messages, notifications, statuses and PDF report headings. Centralized i18n architecture, no hardcoded UI strings, per-user persisted language preference, no data loss on language switch, correct Gujarati/Hindi PDF rendering, Unicode names/addresses, language-independent DB keys/statuses/identifiers, INR currency formatting, `Asia/Kolkata` timezone. Financial calculations are identical regardless of language. Detail: [`ARCHITECTURE.md`](./ARCHITECTURE.md) §Multilingual Architecture.

## 6. Navigation (exactly six sections)

1. **Dashboard** — overview, branch selector, live occupancy, financial overview, pending rent, notifications, quick actions.
2. **Property** — branches, floors, rooms, beds, availability, configuration.
3. **Customers** — inquiries, advance bookings, admissions, active customers, profiles, transfers, check-outs, past customers.
4. **Accounts** — rent collection, income, expenses, cash/bank accounts, ledgers, deposits, financial transactions.
5. **Reports** — Daily Hisab, financial reports, operational reports, branch performance, PDF/Excel exports.
6. **More** — staff, attendance, salary, vendors, property owners, inventory, assets, maintenance, visitor register, notifications, user management, settings, audit logs, backup/recovery.

Global search, branch selection and quick actions must be available throughout. No unnecessary navigation depth.

## 7. Multi-Branch Management

Unlimited logical branches (infra permitting). Each branch: unique ID, name, type (Boys/Girls/Mixed), address, contact, owned/rented flag, property-owner details, monthly property rent, property deposit, agreement documents, agreement start/expiry, assigned manager, branch-specific notice period, default monthly/daily rent, active/inactive status. Independent operational & financial records per branch; Owner sees per-branch and consolidated views. **Branch isolation is enforced at database and backend level, not UI-only.**

## 8. Floor, Room and Bed Management

Hierarchy: Organization → Branch → Floor → Room → Bed.

Room fields: unique ID, room number, floor, room type, AC/Non-AC, bed capacity, default monthly/daily rent, facilities, operational status. Beds are auto-generated per configured capacity.

Bed statuses: Vacant, Occupied, Reserved, Maintenance, Inactive.

Interactive visual availability screen with counts: total/vacant/partial/full rooms; total/occupied/vacant/reserved/maintenance beds; occupancy %. Clicking a bed shows details and permitted actions.

**Hard invariants (DB-level):** no overlapping active allocations on one bed; no two customers on the same bed at once; occupied beds/rooms with active allocations cannot be deleted; future reservations use date ranges and must never make a currently-occupied bed appear vacant/reserved "now".

## 9. Customer Inquiry and Booking

Inquiry fields: name, mobile, gender, preferred branch, budget, expected joining date, stay type, follow-up date, source, remarks, status.

Inquiry statuses: New, Contacted, Visit Scheduled, Visited, Follow-up, Booked, Converted to Admission, Closed/Cancelled.

Advance booking: customer details; branch/room/bed selection; expected joining/leaving dates; token amount; payment method; booking validity; receipt; cancellation; refund; approved cancellation charges; conversion to admission. **Booking advances are liabilities (customer advances) until applied — never automatically recognized as revenue.** No duplicate/overlapping bed reservations.

## 10. Customer Admission and KYC

Single admission screen, three sections:

**A. Customer Details** — full name, mobile, gender, job/student profile, company/college, permanent address, Aadhaar verification details, Aadhaar document upload (masked where legally appropriate; full Aadhaar number storage is **not** a default requirement — see [`SECURITY_POLICY.md`](./SECURITY_POLICY.md) and open decision in [`DECISIONS.md`](./DECISIONS.md)).

**B. Stay Details** — branch, room, bed, admission date, stay type, monthly/daily rent rate, first billing period, flexible rent due date, expected check-out date (if applicable).

**C. Financial Details** — first rent amount, security deposit, discount, other charges, amount received, payment method, financial account, payment reference, remarks.

On save, atomically (single DB transaction): create/reuse customer → create admission/stay record → validate & allocate bed → create rent charge(s) → create deposit record → record payment (if any) → post accounting journal entries → (post-transaction, async/retryable) generate receipt, update dashboard/ledger, generate admission PDF. **A failed admission must leave no partial customer/payment/bed-allocation records.**

## 11. Customer Profile

Permanent profile independent of individual stays: personal details; current admission/branch/room/bed/rent/due-date; pending rent; deposit held; advance balance; payment history; ledger; KYC documents; previous admissions; transfers; check-out history; complaints. Search by name/mobile/customer ID/room/bed/branch. Quick actions: Collect Rent, View Ledger, Edit, Download Admission Form, Transfer Bed, Check-out, Download Receipt, Share documents. Returning customers reuse their verified profile — no unnecessary duplicates.

## 12. Rent Management — Final Approved Rules

Three rent types: **Monthly**, **Daily**, **Manual**.

**Monthly:** per-customer configurable due date (not forced to the 1st); changeable going forward without rewriting history; auto-generated charges; no duplicate billing per customer/period; billing period vs. due date vs. payment date are clearly distinct. **Open decision:** short-month (29th/30th/31st) due-date handling — proposed default "last valid day of month", pending approval ([`DECISIONS.md`](./DECISIONS.md) D-01).

**Mid-month admission:** first rent amount entered manually by staff (no forced proration); subsequent months follow the configured schedule.

**Daily:** chargeable days × daily rate; supports extensions, daily collection/advance, manual adjustment. **Open decision:** check-in/check-out day-counting policy — pending approval (D-02).

**Adjustments supported:** partial payment, full payment, advance payment, rent discount, additional charges, manual adjustment, future rate changes, room-transfer rate changes. Historical rent rate + effective date always preserved.

**Late fee — final rule: NONE.** No automatic late fee, ever. Overdue rent is surfaced only via reminders and pending-payment reports.

## 13. Security Deposit Management

Rule: **Manual** — amount entered manually at every admission, never forced to a fixed/one-month default. Supports: no deposit, full, partial, pending, additional deposit, adjustment, refund, remaining refundable balance. Agreed amount vs. amount actually received/held are tracked separately. **Deposits are liabilities, not income.** Separate deposit transaction history. Refund can never exceed deposit actually held after valid adjustments.

## 14. Notice Period Management

Configured per branch: no notice period, or custom days; tracks submission date, expected leaving date, actual check-out date, completion status, authorized manual exceptions. The applicable policy is **snapshotted onto the admission record** at the time it applies, so later branch-setting changes never silently alter existing agreements. No automatic deduction for insufficient notice unless the owner separately approves specific contractual deduction rules (open decision D-03).

## 15. Rent Collection and Payment Management

Workflow: Search Customer → View Outstanding → Enter Amount → Select Method → Save.

Methods: Cash, UPI, Bank Transfer, Cheque, Split Payment. Supports full/partial/advance payment, many-to-many payment↔charge allocation, payment reference, history, unique receipt number, PDF/print/WhatsApp receipt. Every payment records the actual cash/bank account that received it. UPI is a payment *method*, not an accounting asset, unless a clearing account is explicitly configured. Cheques track Received/Cleared/Bounced. **Idempotency protection required** against duplicate submission. An unverified online payment reference is **not** proof of settlement. Every successful payment creates the correct accounting entries.

## 16. Accounting Architecture

Full double-entry engine — never income-minus-expense shortcuts. Every posted transaction has balanced debit/credit journal lines. Chart of accounts: Assets, Liabilities, Equity, Revenue, Expenses. Required ledgers and posting rules: see [`ACCOUNTING_RULES.md`](./ACCOUNTING_RULES.md) (verbatim posting-rule table reproduced there). Critical rules: deposits & customer advances are liabilities until applied/refunded; owner capital is not income; owner drawings are not an operating expense; internal cash↔bank transfers are neither income nor expense; no duplicate expense/revenue recognition; discounts/adjustments traceable; **posted journal entries are never hard-deleted** — corrections use reversing/correcting entries; every transaction records branch, creator, date, unique ID; all money uses exact decimal/integer-paise arithmetic, never floating point; transaction totals reconcile to the journal; the journal is the single source of truth for reports. Supports opening balances and period locking. Authorized users post directly (no approval workflow for ordinary entries); corrections/refunds/reversals require elevated permission + confirmation.

## 17. Income Management

Configurable categories (defaults: Monthly Rent, Daily Rent, Admission Charges, Food, Laundry, Electricity, Parking, Other Service Income, Other Income). Fields: date, branch, category, amount, method, account, related customer (optional), reference, remarks, supporting document. Rent collections must never be re-entered as unrelated income. All income goes through the centralized accounting service.

## 18. Expense Management

Configurable categories (defaults: Property Rent, Electricity, Water, Staff Salary, Food & Grocery, Cleaning, Repairs, Maintenance, Internet, Marketing, Transportation, Office Expenses, Other). Fields: date, branch, category, amount, vendor (optional), payment status, method, account, bill number, remarks, bill photo. Supports paid/unpaid, recurring templates, later vendor payment. Authorized users may add custom categories. Entry stays short.

## 19. Room and Branch Transfer

Supports bed↔bed, room↔room, floor↔floor, branch↔branch transfers. Validates new-bed availability; records effective date; atomically ends old allocation and creates new one; updates bed statuses atomically; updates rent rate where applicable; preserves prior rent/payment history, customer identity and full transfer history. Inter-branch transfers correctly attribute revenue/expense to the right branch. No duplicate customer profiles or duplicate payments.

## 20. Check-out and Final Settlement

Workflow: select active customer → review notice → confirm leaving date → calculate outstanding rent → add approved additional charges → review deposit held → review available advances → apply valid adjustments → compute final balance → confirm → release bed → stop future billing → generate settlement report → preserve history.

**Settlement formula:**
`Final Balance = Deposits Held + Applicable Customer Advances − Outstanding Rent − Approved Additional Charges`
Positive → refund payable. Negative → amount collectible from customer. Post-checkout outstanding balances are supported. Refunds are **not** marked paid until the actual refund transaction is recorded. Released beds may be set Vacant or Maintenance depending on condition.

## 21. Dashboard

Royal Executive theme, responsive. Metrics: Property (branches, rooms, vacant rooms, beds total/occupied/vacant/reserved/maintenance, occupancy %); Customer (active customers, today's admissions/check-outs, advance bookings, upcoming check-outs, pending inquiries); Financial (today's income/expenses, monthly rent earned/collected, pending rent, deposits held, cash/bank balance, operating cash flow, accrual P&L). Quick actions: New Admission, Collect Rent, Add Income, Add Expense, View Vacant Beds, Check-out, Daily Hisab. Branch + date-range filters; actionable metrics link to underlying records; live occupancy/balances are never incorrectly scaled by the selected reporting period. All production values come from real DB records — never hardcoded sample data.

## 22. Staff Management

Profile, branch, designation, joining date, salary structure, attendance (present/absent), leave, salary advance, salary payable, salary payment, staff ledger, salary slip, active/inactive. Salary earned vs. salary paid is accounted for without duplicate expense recognition, per approved salary/attendance policy (policy detail pending — D-04).

## 23. Property Owner and Vendor Management

**Property owner:** contact, assigned property, monthly rent, property deposit paid, agreement details/expiry, rent due date, payment history, outstanding balance.
**Vendor:** details, category, bills, payments, outstanding balance, supporting documents, individual ledger.
Both integrate with the centralized accounting engine.

## 24. Inventory and Asset Management

**Consumables** (cleaning materials, grocery, toiletries, maintenance materials, other): purchase, stock-in/out, branch transfer, adjustment, low-stock alert, stock history.
**Fixed assets** (beds, mattresses, furniture, AC, fans, fridges, washing machines, other equipment): unique ID, name, purchase date/cost, branch, room, warranty, condition, maintenance history, disposal status. Depreciation per approved accounting policy (policy detail pending — D-05). Not every fixed-asset purchase is automatically an operating expense.

## 25. Complaint and Maintenance Management

Complaint ID, customer, branch, room/bed, category, description, priority, assigned staff, photo, reported/completion date, maintenance expense, resolution remarks. Statuses: Pending, Assigned, In Progress, Completed, Cancelled. Affected beds may be blocked for maintenance. Maintenance expenses integrate with accounting without duplication.

## 26. Reporting System

Financial reports: Daily Hisab; daily/monthly income & expense; rent collection; outstanding rent; customer/vendor/staff ledgers; security deposit report; customer advance report; cash book; bank book; general ledger; trial balance; balance sheet; cash flow statement; accrual P&L; branch-wise and consolidated P&L.
Operational reports: branch summary; room/bed availability; occupancy; admission; check-out; inquiry; advance booking; customer history; staff attendance; salary; asset; inventory; maintenance.
All support branch selection, date range, search, filters, pagination, PDF download, Excel export, print — respecting permissions and filters, generated server-side efficiently.

## 27. Automatic Daily Hisab PDF (Mandatory)

Generated per completed business day in `Asia/Kolkata`. Contents: date; branch-wise summary; opening cash/bank balances; rent received; other income; deposits received; advances received; expense payments; salary payments; vendor payments; deposit refunds; other cash movements; closing cash/bank balances; individual income/expense transactions; account-wise summary; cash/bank reconciliation; admissions; check-outs; occupancy summary.

Saved to Google Drive at `HR PG and Hostel / Daily Hisab / Year / Month /`, filename `DD MM YYYY.pdf` (e.g. `15 12 2026.pdf`). Generated for the *previous completed day*, after midnight, via a configurable scheduler. Must: prevent duplicate generation/upload; retry failed jobs/uploads; log generation & upload; notify Owner on repeated failure; support manual regeneration; preserve revision history on historical corrections; record Drive file IDs. Reports/documents never go to publicly accessible folders. Drive storage is **not** a substitute for database backups.

## 28. Notifications and Automation

Internal notifications for: upcoming/overdue rent, new admission, payment received, advance booking, upcoming check-out, notice-period expiry, property rent due, agreement expiry, staff salary due, pending maintenance, low inventory, failed automation/backup/Drive-upload.

Manual WhatsApp sharing supported from day one; architecture allows future official WhatsApp Business Platform integration, consent/opt-in/template-compliant only — **no unofficial scraping/automation**. Reliable job queue/scheduler with retries, idempotency, failure monitoring. No hardcoded provider credentials.

## 29. User Roles and Permissions

Four primary roles — **Owner, Admin, Manager, Staff** — with scopes as specified (full detail and permission matrix: [`USER_PERMISSIONS.md`](./USER_PERMISSIONS.md)). Permissions are granular and configurable independently of role names; enforced at backend/DB level, never only via hidden/disabled UI controls.

## 30. Database Architecture

Normalized PostgreSQL schema; proposed logical entities grouped by domain (Organization/Property, Customers/Operations, Rent/Payments, Accounting, Staff/Vendors, Inventory/Maintenance, Security/Automation) — full list and detailed ERD/data dictionary: [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md). Every table: appropriate PK/FK/constraints/indexes, org/branch scope where required, created/modified timestamps, creator reference where relevant, unique business identifiers where required. Transactions for critical operations; invariants enforced via DB constraints + trusted server-side services; single accounting source of truth; no duplicate derived balances without a clear reconciliation strategy.

## 31. Data Security and Privacy

Mandatory: secure auth; server-side authorization; Row Level Security where applicable; branch-level isolation; secure sessions; input validation; rate limiting; common-vulnerability protections; secure uploads with size/type validation; private document storage with short-lived signed URLs; encryption in transit/at rest where supported; secure env vars; audit logging; restricted access to sensitive records; secure backups. No secrets in frontend code or committed to GitHub. No full Aadhaar numbers in logs/URLs/notifications/ordinary reports/analytics — prefer masked Aadhaar and minimum necessary KYC. Consent/retention/deletion policy documented before processing real KYC documents. **No real customer KYC in dev/test.** Full detail: [`SECURITY_POLICY.md`](./SECURITY_POLICY.md).

## 32. Audit Log and Financial Integrity

Logged events: login, customer create/update, admission, bed allocation, room transfer, check-out, payment/income/expense entry, financial reversal, refund, settings change, permission change, sensitive-document access. Fields: user, action, entity type/ID, timestamp, branch, safe before/after values, reason where required. No sensitive KYC values or credentials in audit logs. Audit records are protected from unauthorized modification. **Financial entries are never hard-deleted.**

## 33. Backup and Recovery

Scheduled DB backups, verification, secure storage, history, restore testing, failure notifications, documented recovery strategy covering both DB records and required private documents. Retention periods and RPO/RTO defined before production (open decision D-06). Backups are never declared successful without verified completion.

## 34. Performance and User Experience

Minimum tabs/clicks; single-screen admission; fast search; fast rent collection; short expense forms; sensible defaults; responsive, server-side-filtered/paginated tables; efficient indexed queries; optimized/lazy asset loading; clear loading/error states; duplicate-submission prevention. Target one-action workflows for: find customer, collect rent, add expense, view vacant beds, download receipt, view ledger. Offline financial submissions never appear successful unless actually synced/verified. No caching of sensitive documents on shared devices.

## 35. Project Documentation Set

`CLAUDE.md`, `README.md`, and the thirteen files under `docs/` (this file plus `ARCHITECTURE.md`, `DATABASE_SCHEMA.md`, `BUSINESS_RULES.md`, `ACCOUNTING_RULES.md`, `UI_DESIGN_SYSTEM.md`, `USER_PERMISSIONS.md`, `SECURITY_POLICY.md`, `DEVELOPMENT_ROADMAP.md`, `TESTING_CHECKLIST.md`, `DECISIONS.md`, `PROJECT_STATUS.md`), plus `CHANGELOG.md` and `.env.example`. `CLAUDE.md` stays concise and routes future sessions to the detailed docs. Approved decisions are permanent and version-controlled in `DECISIONS.md`. All docs are updated after every completed phase.

## 36. Phase-Wise Roadmap

Phase 00 (Architecture & Planning, **this phase**) → 01 (Foundation) → 02 (Property) → 03 (Customers) → 04 (Rent & Accounting) → 05 (Transfers & Check-outs) → 06 (Dashboard & Reports) → 07 (Automation & Integrations) → 08 (Additional Management) → 09 (Final Audit & Deployment). No phase starts without explicit owner approval. Detail: [`DEVELOPMENT_ROADMAP.md`](./DEVELOPMENT_ROADMAP.md).

## 37. Development Rules

Per phase: read spec → read project status → inspect codebase → review dependencies → plan → flag unresolved rules → implement only the authorized phase → migrations → full-stack integration → authorization/validation → tests → lint/typecheck/test/build → fix regressions → update docs → completion report → **stop for approval**.

Never: silently remove approved features; change business rules without approval; replace working systems unnecessarily; hardcode production data; create fake buttons; mark unfinished work complete; hide known errors; disable security to bypass bugs; run destructive production DB operations without explicit authorization; touch unrelated modules without justification. Seed data is synthetic, dev/test only.

## 38. Mandatory Testing Scenarios

Full list carried into [`TESTING_CHECKLIST.md`](./TESTING_CHECKLIST.md) as the acceptance checklist, including concurrency on bed allocation, duplicate payment/scheduler runs, partial/advance payments, deposit refund, due-date edge cases, mid-month join, daily-rent extension, room/branch transfer, check-out with pending rent/refund, vendor bill lifecycle, cash↔bank transfer, financial reversal, cross-branch authorization, Drive-upload failure, duplicate report-generation run, backup failure/restore, Gujarati/Hindi PDF generation, language switch mid-entry, branch-vs-consolidated reconciliation, and balanced-journal verification.

## 39. Phase Completion Report Format

Every phase ends with: Phase Number & Name; Status (Completed / Partially Completed / Blocked); Features Implemented; Files Created/Modified; Database Changes; Security Checks; Test Results (real commands/output only); Known Issues; Pending Decisions (owner-approval items only); Next Phase. No fabricated test results; no untested functionality marked verified.

## 40. First Task Scope

Phase 00 only: requirement audit, architecture, folder structure, module map, ERD, data dictionary, accounting architecture, rent/billing logic, deposit logic, admission/check-out workflows, role/permission matrix, multilingual architecture, UI design system, API architecture, automation/Drive strategy, backup/recovery strategy, hosting requirements & cost categories, phase roadmap, risks & unresolved rules, acceptance testing checklist. **No application code, no dependency installation, no production infrastructure** in this phase. Repository was empty at phase start, so the documentation structure below was created fresh rather than reverse-engineered from existing code.

---

*Source: owner-approved project brief, recorded 2026-12-15. See [`DECISIONS.md`](./DECISIONS.md) for every point marked "Proposed" or "pending" above — each requires explicit owner sign-off before Phase 01 begins.*
