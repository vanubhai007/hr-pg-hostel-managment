# Accounting Rules — HR PG and Hostel

Status: **Approved** core rules and posting table are reproduced verbatim from [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §16; worked examples and chart-of-accounts codes below are this document's **Proposed** implementation detail.

## 1. Engine Principles — Approved

- Full double-entry bookkeeping. No report is ever computed as a simple income-minus-expense shortcut; every report reads from `journal_entries`/`journal_lines`.
- Every posted transaction has balanced debit and credit lines, enforced by a DB-level check (see [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) §2.4).
- Chart of accounts covers five types: Assets, Liabilities, Equity, Revenue, Expenses.
- Only the accounting module (`lib/server/accounting`) writes to the journal; every other domain module calls its posting service (see [`ARCHITECTURE.md`](./ARCHITECTURE.md) §4) — no domain module inserts ledger rows directly.
- All amounts use exact decimal arithmetic (`numeric(14,2)`) — never floating point.
- Posted journal entries are **never hard-deleted**. Corrections use a reversing entry (`journal_entries.reversed_by_entry_id`) plus a new correct entry, both visible in history.
- Every transaction records branch, creator, date and a unique ID.
- Opening balances and period locking are supported (`financial_periods`, `opening_balances`); once a period is `locked`, no new entry may post an `entry_date` inside it without explicit unlock.
- Ordinary entries post directly by any authorized user; reversals, refunds and corrections require an elevated permission and an explicit confirmation step.

## 2. Required Ledgers — Approved

Customer Ledger · Cash Book · Bank Book · Vendor Ledger · Property Owner Ledger · Staff Ledger · Security Deposit Ledger · Customer Advance Ledger · General Ledger · Owner Capital Ledger · Owner Drawings Ledger · Fixed Asset Register.

Each is a filtered view over `journal_lines` (by `account_id`/sub-ledger pointer such as `customer_id`/`vendor_id`/`staff_id`), not a separately-maintained balance — so every ledger reconciles to the journal by construction.

## 3. Chart of Accounts (Proposed codes)

| Code | Name | Type |
|---|---|---|
| 1000 | Cash | Asset |
| 1010 | Bank | Asset |
| 1020 | UPI Clearing | Asset |
| 1100 | Customer Receivable | Asset |
| 1200 | Fixed Assets | Asset |
| 1210 | Accumulated Depreciation | Asset (contra) |
| 1300 | Prepaid Expenses | Asset |
| 2000 | Security Deposit Liability | Liability |
| 2010 | Customer Advance Liability | Liability |
| 2100 | Vendor Payable | Liability |
| 2110 | Staff Salary Payable | Liability |
| 2120 | Property Owner Payable | Liability |
| 2200 | Deferred Rent Income | Liability |
| 3000 | Owner Capital | Equity |
| 3010 | Owner Drawings | Equity (contra) |
| 4000 | Rent Income | Revenue |
| 4010 | Admission Charges Income | Revenue |
| 4020 | Food / Laundry / Electricity / Parking / Other Service Income | Revenue |
| 4900 | Other Income | Revenue |
| 5000 | Property Rent Expense | Expense |
| 5010 | Electricity / Water Expense | Expense |
| 5020 | Staff Salary Expense | Expense |
| 5030 | Food & Grocery Expense | Expense |
| 5040 | Cleaning / Repairs / Maintenance Expense | Expense |
| 5050 | Internet / Marketing / Transportation / Office Expense | Expense |
| 5060 | Depreciation Expense | Expense |
| 5900 | Other Expense | Expense |

Exact code numbering and account granularity are finalized during Phase 01 migration review; the structure above fixes the five-type hierarchy and the accounts each posting rule below needs.

## 4. Posting Rules — Approved (verbatim)

| Transaction | Debit | Credit |
|---|---|---|
| Earned Rent | Customer Receivable | Rent Income |
| Rent Collection | Cash/Bank | Customer Receivable |
| Advance Rent Received | Cash/Bank | Customer Advance Liability |
| Advance Applied | Customer Advance Liability | Customer Receivable |
| Deposit Received | Cash/Bank | Security Deposit Liability |
| Deposit Refund | Security Deposit Liability | Cash/Bank |
| Deposit Applied | Security Deposit Liability | Customer Receivable |
| Expense Paid Directly | Expense | Cash/Bank |
| Vendor Bill Recorded | Expense/Asset | Vendor Payable |
| Vendor Bill Paid | Vendor Payable | Cash/Bank |
| Owner Capital Introduced | Cash/Bank | Owner Capital |
| Owner Withdrawal | Owner Drawings | Cash/Bank |
| Cash Deposited into Bank | Bank | Cash |
| Bank Withdrawal | Cash | Bank |

## 5. Additional Posting Scenarios — Proposed

| Transaction | Debit | Credit | Notes |
|---|---|---|---|
| Rent Discount at billing | Rent Income (contra) *or* reduce the charge before posting | Customer Receivable (reduced) | Discount is applied to the charge amount before the earned-rent entry, so it never creates a separate "discount expense" |
| Credit Note / Billing Correction | Rent Income | Customer Receivable | Reversing entry referencing the original `journal_entries.id` |
| Payment Reversal (bounced cheque) | Customer Receivable | Cash/Bank | Reverses the original "Rent Collection" entry exactly; `payments.cheque_status` moves to `bounced` |
| Salary Earned (accrual) | Staff Salary Expense | Staff Salary Payable | Posted when `salary_records` status becomes `payable` |
| Salary Paid | Staff Salary Payable | Cash/Bank | Posted when status becomes `paid` — never a second expense entry |
| Property Rent Accrued | Property Rent Expense | Property Owner Payable | |
| Property Rent Paid | Property Owner Payable | Cash/Bank | |
| Fixed Asset Purchase | Fixed Assets | Cash/Bank/Vendor Payable | Capitalized, not expensed, per spec §24 |
| Depreciation (period-end) | Depreciation Expense | Accumulated Depreciation | Policy pending owner approval — [`DECISIONS.md`](./DECISIONS.md) D-05 |
| Booking Token (advance) | Cash/Bank | Customer Advance Liability | Booking token is never revenue at receipt |
| Booking Cancellation Charge (approved) | Customer Advance Liability | Admission Charges Income (or a dedicated "Cancellation Income" account) | Only the forfeited portion is recognized as income |
| Booking Refund (remainder) | Customer Advance Liability | Cash/Bank | |
| Inventory Purchase (consumable) | Expense (category) *or* a short-lived Inventory Asset if tracked at cost | Cash/Bank/Vendor Payable | Consumables are typically expensed on purchase; raised in D-05 scope if the owner wants perpetual inventory costing |

## 6. Critical Financial Rules — Approved (restated)

1. Security deposits are **liabilities**.
2. Customer advances are **liabilities** until applied.
3. Owner capital is **not** business income.
4. Owner drawings are **not** an operating expense.
5. Internal cash↔bank transfers are **neither income nor expense**.
6. A vendor bill payment never duplicates the expense already recognized when the bill was recorded.
7. A rent receipt never duplicates revenue already recognized as "Earned Rent."
8. Discounts and adjustments are always traceable to their originating charge/entry.
9. Journal entries are never hard-deleted.
10. Every transaction carries branch, creator, date, unique ID.
11. All money is exact decimal — never floating point.
12. Transaction totals reconcile to the journal.
13. The journal is authoritative for every financial report.

## 7. Revenue Recognition — Approved

Rent is recognized as **earned** on the billing-period posting ("Earned Rent": Debit Customer Receivable, Credit Rent Income) at the start of the period it covers — not when billed in advance and not when collected. If rent is ever billed materially ahead of the period it covers (e.g. a lump-sum advance booking payment), the unearned portion sits in **Deferred Rent Income** (liability) and is recognized period-by-period, never recognized all at once on receipt. Billing date, payment date and revenue-recognition date are three distinct, independently tracked timestamps on every charge/payment pair.

## 8. Worked Example — Admission with Deposit and Partial Payment

Customer admits mid-month: first rent ₹6,000 (manual), deposit agreed ₹10,000, pays ₹8,000 cash now (₹6,000 rent + ₹2,000 toward deposit).

1. Earned Rent: Dr Customer Receivable ₹6,000 / Cr Rent Income ₹6,000.
2. Deposit agreed ₹10,000 is a memo (`deposit_transactions type='agreed'`) — **no journal entry**, since no cash has moved yet.
3. Rent Collection: Dr Cash ₹6,000 / Cr Customer Receivable ₹6,000.
4. Deposit Received: Dr Cash ₹2,000 / Cr Security Deposit Liability ₹2,000.

Result: Customer Receivable nets to ₹0 for this period, Cash is up ₹8,000, Security Deposit Liability carries ₹2,000 (₹8,000 still pending against the ₹10,000 agreed deposit — visible on the customer profile as "Deposit: ₹2,000 held / ₹10,000 agreed").

## 9. Worked Example — Check-out Settlement

At check-out: deposit held ₹10,000, no unapplied advances, outstanding rent ₹1,500, approved additional charge (bounced-cheque fee, say) ₹200.

`net_amount = 10,000 + 0 − 1,500 − 200 = 8,300` → refund payable ₹8,300.

Postings at settlement:
- Deposit Applied: Dr Security Deposit Liability ₹1,700 (covers rent ₹1,500 + charge ₹200) / Cr Customer Receivable ₹1,700 (clearing the outstanding rent/charge).
- Deposit Refund: Dr Security Deposit Liability ₹8,300 / Cr Cash/Bank ₹8,300 — posted **only when the refund payment is actually made**, per §20 of the spec; until then `refunds.status = 'pending'` and the liability still shows ₹8,300 held.

## 10. Period Locking — Proposed

A `financial_period` is locked by an Owner/Admin once reconciliation for that month is complete. Locking blocks any new `journal_entries.entry_date` inside the locked range; a correction to a locked period must be dated in the current open period and reference the original entry, preserving the locked period's reported figures exactly as published.

## 11. Open Items

See [`DECISIONS.md`](./DECISIONS.md): D-05 (depreciation method and inventory costing approach), D-07 (money column type, cross-referenced from database schema), D-10 (exact chart-of-accounts account-code list to lock before Phase 04 migrations).
