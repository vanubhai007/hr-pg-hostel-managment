# Business Rules — HR PG and Hostel

Status: rules marked **Approved** come directly from [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) and must not change without owner sign-off. Rules marked **Proposed** are this document's working interpretation of an approved rule that left an edge case open, and are tracked in [`DECISIONS.md`](./DECISIONS.md) until confirmed.

## 1. Rent Calculation and Billing

### 1.1 Rent Types — Approved
Three types per admission: **Monthly**, **Daily**, **Manual**. Set once at admission (`admissions.stay_type`), changeable only by an authorized user with a logged reason (not a routine edit).

### 1.2 Monthly Rent — Approved
- Each admission has its own `rent_due_day` (1–31), chosen at admission. Customers are never forced onto the 1st.
- The rent engine generates one `rent_charges` row per billing period per admission, `billing_period_start`/`billing_period_end` spanning one calendar month aligned to the due day, with `due_date` = the due day of that period.
- Changing the due day going forward creates a new `rent_plans` row with `effective_from` = the next unbilled period; already-generated `rent_charges` are never rewritten.
- The `(admission_id, billing_period_start)` unique constraint (see [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md)) is the hard guarantee against duplicate billing, independent of how many times the generation job runs.

### 1.3 Short-Month Due Dates — Proposed (D-01)
When `rent_due_day` is 29, 30 or 31 and the billing month has fewer days, the due date falls on the **last valid day of that month** (e.g. due day 31 in February → 28th or 29th). This mirrors standard subscription-billing convention and keeps exactly one charge per calendar month. **Requires owner confirmation before Phase 04.**

### 1.4 Mid-Month Admission — Approved
The **first** rent amount and its billing period are entered **manually** by the admitting staff member during admission (`admissions.admission_date` to a staff-chosen first `billing_period_end`) — never auto-prorated. From the second period onward, the rent engine takes over on the configured due day.

### 1.5 Daily Rent — Approved
`amount = chargeable_days × daily_rate`. Supports stay extension (update `expected_checkout_date`, generate an additional `rent_charges` row for the extended days), daily collection or advance payment, and manual adjustment by an authorized user (logged).

### 1.6 Check-in/Check-out Day Counting — Proposed (D-02)
Proposed convention: the **check-in day is chargeable; the check-out day is not**, i.e. `chargeable_days = checkout_date − checkin_date` (standard hospitality "nights stayed" counting). **Requires owner confirmation before Phase 04** — alternative conventions (both days chargeable, or neither) are explicitly possible and must be picked deliberately, not defaulted silently.

### 1.7 Manual Rent — Approved
For arrangements that don't fit monthly/daily (e.g. negotiated flat terms), an authorized user creates `rent_charges` rows directly, with the same duplicate-prevention and audit requirements as the other two types.

### 1.8 Rent Adjustments — Approved
Supported against any `rent_charges` row or going forward: partial payment, full payment, advance payment (held in `deposit_transactions`-style ledger as a customer-advance liability until applied), discount, additional charge, manual adjustment, future rate change, room-transfer rate change. Every rate change is logged in `rent_rate_history` with its effective date — history is never overwritten.

### 1.9 Late Fees — Approved, absolute rule
**No late fee is ever auto-charged, and no late-fee income account is posted to.** Overdue rent is shown only through the Pending Rent dashboard metric, the Outstanding Rent report, and reminder notifications. If the owner later wants a late fee, that is a new, separately approved business rule — not an extension of this one.

## 2. Security Deposit Logic — Approved

- Deposit amount is **always entered manually** at admission; there is no system-computed or forced default (not "one month's rent").
- `deposit_transactions.type = 'agreed'` records the amount agreed, separate from `'received'`/`'additional'` rows that record money actually collected. The customer profile shows both "agreed" and "held" figures so partial/pending deposits are always visible, never conflated with the agreed amount.
- Supported states: no deposit; full; partial; pending (agreed > held); additional deposit later; adjustment (`'applied'` against rent/charges at check-out or mid-stay with authorization); refund (`'refunded'`).
- **Deposits are a liability** (`Security Deposit Liability` account) from the moment they are received until refunded or applied — never revenue.
- A refund can never exceed `held − already_applied − already_refunded` for that admission; this is enforced in the settlement/refund service, not just the UI.

## 3. Notice Period Management — Approved

- Configured per branch (`branches.notice_period_days`), but **snapshotted onto the admission** (`admissions.notice_period_days_snapshot`) at admission time, so a later change to the branch default never silently changes an existing customer's agreed notice period.
- `notices` records: submission date, expected leaving date, the notice-period length that applied, completion status, and any authorized manual exception with a reason.
- No automatic monetary deduction for insufficient notice. If the owner wants a contractual notice-shortfall deduction, that is a distinct approved rule to be added explicitly (open item D-03 in [`DECISIONS.md`](./DECISIONS.md)) — it is never inferred by the system on its own.

## 4. Admission Workflow — Approved

Single screen, three sections (Customer / Stay / Financial — see [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §10). On save, one database transaction:

1. Resolve the `customers` row — reuse if the staff member selected an existing profile, otherwise create one.
2. Create the `admissions` row.
3. **Validate bed availability** — re-check inside the transaction (not just at form-load) that the bed is still vacant/reservable for the requested start date, to close the race described in the "two users allocate the same bed" test.
4. Create the `bed_allocations` row and update the bed's derived status.
5. Create the first `rent_charges` row (per §1.2/§1.4/§1.5 above) and, where the schedule is known, the `rent_plans` header.
6. Create the `deposit_transactions` "agreed" row (and "received" row if a deposit payment is taken now).
7. If payment was collected now, create the `payments` row and its `payment_allocations`.
8. Post the accounting journal entries for all of the above via the single accounting service (never multiple ad hoc inserts) — see [`ACCOUNTING_RULES.md`](./ACCOUNTING_RULES.md).
9. Commit.

After commit (async, retryable, outside the transaction): generate the receipt PDF (if paid), generate the admission form PDF, update dashboard caches, fire the "new admission" notification. A failure in step 9 never rolls back steps 1–8 and never blocks the user — it is retried by the job queue.

If **any** of steps 1–8 fails, the whole transaction rolls back: no customer/bed/payment is left half-created. This directly satisfies the "admission must not leave partial records" requirement.

## 5. Room / Branch Transfer Workflow — Approved

1. Validate the destination bed is available for the transfer date (same availability check as admission, same race protection).
2. Within one transaction: close the current `bed_allocations` row (`allocated_to = transfer_date`), open a new one on the destination bed, update both beds' derived status, record `room_transfers`.
3. If the new room/branch carries a different rent rate, write a new `rent_plans` row and a `rent_rate_history` entry effective from the transfer date; prior billed periods are untouched.
4. For a branch transfer, income/expense attribution from the transfer date forward uses the new `branch_id`; everything before it stays attributed to the old branch — no retroactive re-attribution.
5. The customer's identity, payment history and ledger carry over unchanged; no duplicate `customers` row is created.

## 6. Check-out and Settlement Workflow — Approved

Steps (per [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §20): select customer → review notice → confirm leaving date → compute outstanding rent (sum of unpaid/partial `rent_charges` through the leaving date) → add any approved additional charges → read deposit held (`deposit_transactions` balance) → read available customer advances → apply valid adjustments → compute:

```
net_amount = deposit_held + customer_advances_available − outstanding_rent − approved_additional_charges
```

- `net_amount > 0` → refund payable, recorded in `refunds` with `status = 'pending'` until the actual payout transaction exists.
- `net_amount < 0` → amount collectible; the admission can be checked out with this balance still outstanding (checkout is not blocked on payment), and it remains visible against the customer profile until settled.
- On confirm: release the bed (status → Vacant or Maintenance, staff's choice, based on condition), set `admissions.status = 'checked_out'`, stop any further rent-charge generation for that admission, write the `settlements` row, post accounting entries for deposit/advance application, generate the settlement report.
- A refund is only marked `paid` when its own payment transaction is recorded — never implicitly alongside the settlement.

## 7. Inquiry and Booking Lifecycle — Approved

Inquiry statuses progress New → Contacted → Visit Scheduled → Visited → Follow-up → Booked → Converted to Admission, or Closed/Cancelled at any point. Booking:

- Reserves a bed via `bed_reservations` for a bounded validity window; the token amount is recorded as a customer-advance liability (`deposit_transactions`-equivalent advance entry), never revenue.
- On cancellation: any approved cancellation charge is recognized as income only up to the amount actually forfeited, and the remainder is refunded or released back as an available advance.
- On conversion to admission: the booking's reserved bed and token amount flow directly into the admission workflow (§4) as the opening advance/payment, with no duplicate reservation or duplicate payment row.
- If a booking expires unconverted (past `validity_date`) without cancellation, it is auto-expired by the same scheduled-job mechanism used for rent generation, releasing the bed reservation.

## 8. Multilingual Consistency — Approved

All business-rule output (rent charge descriptions, receipt line items, PDF labels, notification text) is rendered from the same translation catalogs used elsewhere in the app (see [`ARCHITECTURE.md`](./ARCHITECTURE.md) §6). Switching the UI language never changes a stored amount, date, or status code — only its displayed label. This is the basis of the "Gujarati/Hindi PDF" and "language switch mid-entry" tests in [`TESTING_CHECKLIST.md`](./TESTING_CHECKLIST.md).

## 9. Open Business-Rule Decisions

Tracked in full in [`DECISIONS.md`](./DECISIONS.md):
- **D-01** short-month due-date rule (§1.3)
- **D-02** check-in/check-out day counting (§1.6)
- **D-03** notice-shortfall deduction policy (§3)
- **D-04** staff salary/attendance calculation policy (referenced from [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §22)
- **D-05** fixed-asset depreciation policy (referenced from §24)
