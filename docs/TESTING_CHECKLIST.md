# Acceptance Testing Checklist — HR PG and Hostel

Status: the 27 mandatory scenarios are **Approved** ([`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §38), expanded here into a concrete, checkable list. "Production readiness is never declared from visual appearance or successful compilation alone" (spec §38) — every box below requires an actual test run (unit, integration, or e2e) with real output, logged in that phase's completion report.

Status legend: `[ ]` not yet implemented/tested · each item names the phase it belongs to and the primary test layer.

## 1. Concurrency & Idempotency

- [ ] Two users attempt to allocate the same bed simultaneously → exactly one succeeds, the other gets a clear conflict, no double allocation. *(Phase 02, integration)*
- [ ] A payment is submitted twice (double-click / retry) with the same idempotency key → recorded once. *(Phase 04, integration)*
- [ ] The monthly billing scheduler runs twice for the same period → exactly one `rent_charges` row per `(admission_id, billing_period_start)`. *(Phase 04, integration)*
- [ ] The Daily Hisab generation job runs twice for the same day → exactly one report/upload, no duplicate Drive file. *(Phase 07, integration)*

## 2. Rent & Payments

- [ ] A customer makes a partial payment → charge status `partial`, correct remaining balance. *(Phase 04, unit+integration)*
- [ ] A customer makes an advance payment (no charge yet) → recorded as Customer Advance Liability, not revenue. *(Phase 04, integration)*
- [ ] A customer changes their monthly rent due date → future billing uses the new date; past charges are untouched. *(Phase 04, integration)*
- [ ] A monthly due date falls in a shorter month (e.g. due day 31 in February) → resolved per the confirmed short-month rule (D-01), exactly one charge for the month. *(Phase 04, unit)*
- [ ] A customer joins mid-month → first rent entered manually per admission; subsequent months follow the configured schedule. *(Phase 03/04, integration)*
- [ ] A daily-rent customer extends their stay → additional charge for the extended days using the confirmed day-counting rule (D-02). *(Phase 04, unit)*

## 3. Deposits & Settlement

- [ ] A customer pays a partial security deposit → agreed vs. held amounts both visible and distinct. *(Phase 03/04, integration)*
- [ ] A customer receives a deposit refund → refund never exceeds amount held after valid adjustments; posts correctly; marked paid only once the payout transaction exists. *(Phase 05, integration)*
- [ ] A customer checks out with pending rent → settlement correctly shows a collectible (negative) balance; check-out is not blocked. *(Phase 05, integration)*
- [ ] A customer checks out with a pending refund → refund recorded as `pending` until actually paid, never auto-marked paid. *(Phase 05, integration)*

## 4. Transfers

- [ ] A customer transfers rooms → old allocation closed, new one opened atomically; rent rate updated only if applicable; history preserved. *(Phase 05, integration)*
- [ ] A customer transfers branches → revenue/expense correctly attributed to old branch before and new branch after the transfer date; no duplicate customer or payment records. *(Phase 05, integration)*

## 5. Accounting Integrity

- [ ] A vendor bill is recorded and later paid → expense recognized once at recording, payable cleared at payment, no duplicate expense. *(Phase 08, integration)*
- [ ] Cash is transferred to a bank account → recorded as an internal transfer, not income or expense. *(Phase 04, unit)*
- [ ] A financial transaction is reversed → original entry preserved (never hard-deleted), reversing entry balances it, net effect correct. *(Phase 04, integration)*
- [ ] All journal entries remain balanced → DB-level check rejects any attempt to post an unbalanced entry, across every module that posts (admission, payment, expense, salary, vendor bill). *(Every phase that posts entries, integration)*
- [ ] Branch-wise reports reconcile with consolidated reports for the same period, across every financial report type. *(Phase 06, integration)*

## 6. Access Control

- [ ] An unauthorized user requests another branch's data → denied at both the API layer and by RLS, verified by a test that bypasses the UI entirely. *(Phase 01 pattern, re-verified every phase that adds a table)*
- [ ] An unauthorized staff member requests KYC documents → denied; attempted access (success or denial) is logged. *(Phase 03, integration)*

## 7. Automation & Resilience

- [ ] A Google Drive upload fails → job retried per policy, failure logged, Owner notified after exhausting retries, manual regeneration available. *(Phase 07, integration)*
- [ ] A database backup fails → logged as failed, Owner notified. *(Phase 07/09, manual + integration)*
- [ ] A backup is restored → restore drill completed and logged, data verified intact. *(Phase 09, manual drill)*

## 8. Multilingual

- [ ] Gujarati and Hindi PDFs are generated correctly (script shaping, correct labels from the shared catalog). *(Phase 07, manual + visual check)*
- [ ] Language is switched during admission entry → in-progress form data is not lost. *(Phase 03, e2e)*

## 9. Non-Functional

- [ ] Performance: list/report screens remain responsive with representative data volume (defined per phase, server-side pagination verified, not client-side "load all"). *(Phase 09, load test)*
- [ ] Security review against [`SECURITY_POLICY.md`](./SECURITY_POLICY.md) completed with no open critical findings. *(Phase 09)*
- [ ] Mobile/PWA: core workflows (find customer, collect rent, add expense, view vacant beds, download receipt, view ledger) usable on a phone-width viewport. *(Phase 09, manual + e2e)*
- [ ] Offline financial submission on the PWA never reports success until server-verified sync. *(Phase 09, manual)*

## 10. Reporting Discipline

Every completion report (spec §39) must list, for each checklist item it claims to address: the actual test command run and its actual output. An item is left `[ ]` — not checked off — if it was not actually executed, even if the surrounding feature looks complete.
