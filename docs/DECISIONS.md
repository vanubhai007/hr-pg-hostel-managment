# Decisions Log — HR PG and Hostel

This is the permanent, version-controlled record of approved decisions and open questions requiring owner approval, per [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §35/§37. Entries are never deleted; a reversed decision is recorded as a new dated entry that supersedes the old one, with both kept.

## How to use this log

- **Open** items block the referencing phase until the owner decides. Phase work on that specific rule does not proceed on an assumption; everything else in the phase proceeds normally.
- **Resolved** items record the owner's actual answer and the date, and the proposing document is updated to match.

---

## Open Decisions

### D-01 — Short-month rent due-date handling
**Where it matters:** [`BUSINESS_RULES.md`](./BUSINESS_RULES.md) §1.3, Phase 04.
**Question:** when `rent_due_day` is 29/30/31 and the billing month is shorter, which day is the due date?
**Proposed default:** last valid day of that month.
**Status:** Open — confirm before Phase 04.

### D-02 — Check-in/check-out day counting for daily rent
**Where it matters:** [`BUSINESS_RULES.md`](./BUSINESS_RULES.md) §1.6, Phase 04.
**Question:** is the check-in day chargeable, the check-out day, both, or neither?
**Proposed default:** check-in day chargeable, check-out day not (standard "nights stayed").
**Status:** Open — confirm before Phase 04.

### D-03 — Notice-period shortfall deduction policy
**Where it matters:** [`BUSINESS_RULES.md`](./BUSINESS_RULES.md) §3, Phase 05.
**Question:** should insufficient notice trigger any contractual deduction (e.g. forfeit N days' deposit), and if so, how is it calculated and who can authorize it?
**Proposed default:** none — no automatic deduction of any kind unless/until the owner defines an explicit rule.
**Status:** Open — only needed if the owner wants a deduction rule at all; otherwise the "no deduction" default stands permanently.

### D-04 — Staff salary & attendance calculation policy
**Where it matters:** [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §22, Phase 08.
**Question:** salary structure model (fixed/hourly/per-day), how attendance (present/absent/leave/half-day) maps to salary deductions, advance-against-salary rules.
**Status:** Open — needed before Phase 08 design, not blocking Phases 00–07.

### D-05 — Fixed-asset depreciation and inventory costing policy
**Where it matters:** [`ACCOUNTING_RULES.md`](./ACCOUNTING_RULES.md) §5, [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §24, Phase 08.
**Question:** depreciation method (straight-line vs. other) and useful-life defaults per asset category; whether consumable inventory is expensed on purchase or tracked at cost (perpetual inventory).
**Proposed default:** straight-line depreciation; consumables expensed on purchase (no perpetual inventory costing) unless the owner wants cost tracking.
**Status:** Open — needed before Phase 08.

### D-06 — Backup retention period and recovery objectives (RPO/RTO)
**Where it matters:** [`SECURITY_POLICY.md`](./SECURITY_POLICY.md) §6, [`ARCHITECTURE.md`](./ARCHITECTURE.md) §8, Phase 07/09.
**Question:** acceptable data-loss window (RPO) and acceptable downtime for recovery (RTO); how long backups are retained.
**Status:** Open — needed before Phase 09 go-live, should be discussed by Phase 07.

### D-07 — Money column representation
**Where it matters:** [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) §0, Phase 01.
**Question:** `numeric(14,2)` rupees (current proposal) vs. integer paise columns.
**Proposed default:** `numeric(14,2)` — exact decimal in Postgres either way; `numeric` is simpler to read in ad hoc queries and reports.
**Status:** Open, low-stakes — confirm or accept default at Phase 01 migration review.

### D-08 — Vendor bill ↔ payment linkage shape
**Where it matters:** [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) §2.5, Phase 08.
**Question:** whether vendor bill payments reuse the generic `payments`/`payment_allocations` tables or a dedicated `vendor_bill_payments` table.
**Status:** Open — resolved during Phase 08 migration design, not blocking earlier phases.

### D-09 — Customer mobile-number dedupe strictness
**Where it matters:** [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) §2.2, Phase 03.
**Question:** should `customers.mobile_number` carry a soft-unique index per organization (warn on duplicate) given shared family numbers are common, or stay fully unconstrained?
**Proposed default:** unconstrained with a staff-assisted "possible duplicate" search warning at admission time, not a hard constraint.
**Status:** Open — confirm before Phase 03.

### D-10 — Final chart-of-accounts code list
**Where it matters:** [`ACCOUNTING_RULES.md`](./ACCOUNTING_RULES.md) §3, Phase 04.
**Question:** lock the exact account codes/granularity before migrations (e.g. whether each income/expense category gets its own GL account or shares a parent with category as a dimension).
**Proposed default:** category as a dimension (`categories` table) against a smaller set of GL accounts, as drafted in §3 of that document.
**Status:** Open — confirm at Phase 04 migration review.

### D-11 — Full Aadhaar capture vs. masked-only, and retention/deletion policy
**Where it matters:** [`SECURITY_POLICY.md`](./SECURITY_POLICY.md) §4, [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §10/§31, Phase 03.
**Question:** does the business need to capture the full Aadhaar number at all (vs. masked + document image only), and what are the consent/retention/deletion rules for KYC documents?
**Proposed default:** masked number only (last 4 digits) + private document image; full number never stored as plain structured data.
**Status:** Open, legally sensitive — **requires explicit owner decision**, ideally with legal/compliance input, before Phase 03 KYC capture is built.

### D-12 — MFA requirement for Owner/Admin
**Where it matters:** [`SECURITY_POLICY.md`](./SECURITY_POLICY.md) §1, Phase 01/09.
**Question:** require multi-factor authentication for the highest-privilege roles?
**Proposed default:** recommended yes, not yet approved.
**Status:** Open — confirm before Phase 09 go-live.

---

## Technical Risks (for owner awareness, not blocking Phase 00)

- **R-1 Gujarati/Devanagari PDF rendering:** font shaping/embedding in the chosen server-side PDF pipeline needs a concrete spike (Phase 01) before it's safe to assume; some PDF libraries handle complex script shaping poorly.
- **R-2 Scheduler reliability on serverless hosting:** if the final host doesn't offer native reliable cron, the job-queue mechanism in [`ARCHITECTURE.md`](./ARCHITECTURE.md) §7 depends on an external scheduler trigger hitting a protected endpoint — a single point of failure to monitor.
- **R-3 RLS policy complexity at scale:** many tables with branch-scoped RLS plus permission-aware write policies can get slow or hard to maintain if not kept consistent; a shared policy-generation convention is needed early (Phase 01) rather than ad hoc per table.
- **R-4 WhatsApp Business Platform onboarding:** official API access involves Meta/BSP approval lead time and template-approval overhead; the manual-share fallback should remain fully functional independent of that integration's timeline.
- **R-5 Multi-branch reconciliation correctness:** branch-vs-consolidated report reconciliation (testing checklist §5) is only as reliable as consistent branch attribution on every transaction, including edge cases like branch transfers mid-period — needs deliberate test coverage, not just manual review.
- **R-6 Synthetic data realism:** overly simple seed data can hide bugs in rent generation, settlement, and reconciliation logic; Phase 04+ seed scripts should include deliberately awkward cases (mid-month joins, short months, partial payments) from the start.

## Resolved Decisions

*(none yet — this project is at Phase 00)*
