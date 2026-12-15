# Database Schema — HR PG and Hostel

Status: **Proposed logical design**, pending owner approval before migrations are written in Phase 01. PostgreSQL (Supabase). This expands the entity list in [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §30 into a full ERD and data dictionary.

## 0. Conventions

- All primary keys: `id uuid primary key default gen_random_uuid()`.
- All monetary columns: `numeric(14,2)` storing **rupees with paise precision**, never `float`/`double`. (Alternative considered: integer paise — either is acceptable; `numeric(14,2)` is the Phase 01 default because Postgres `numeric` arithmetic is already exact decimal. This choice is confirmed in [`DECISIONS.md`](./DECISIONS.md) D-07.)
- `created_at timestamptz not null default now()`; `updated_at timestamptz not null default now()` (maintained by trigger) on every mutable table.
- `created_by uuid references user_profiles(id)` on every table where provenance matters.
- Every operational table that is not itself scoped through a parent carries `branch_id uuid not null references branches(id)` for direct RLS filtering, even when it is reachable indirectly, so Row Level Security never requires a multi-join policy.
- Soft-delete, not hard-delete, for anything with financial or audit relevance: `status`/`is_active` columns rather than `DELETE`. Hard `DELETE` is reserved for genuinely transient rows (e.g. unused drafts) and is explicitly called out below where used.
- Enum-like columns are implemented as Postgres `enum` types or `text` + `check` constraint — decided per column in migration review; both are shown here simply as "enum(...)".
- Every `enum` and status value is a stable English code; translated display text lives in `locales/*` (see [`ARCHITECTURE.md`](./ARCHITECTURE.md) §6), never in the database.

## 1. Entity Relationship Diagrams (by domain)

### 1.1 Organization & Property

```mermaid
erDiagram
    organizations ||--o{ branches : has
    branches ||--o{ floors : has
    floors ||--o{ rooms : has
    rooms ||--o{ beds : has
    branches ||--o{ rooms : "scopes (denormalized)"
    branches ||--o{ beds : "scopes (denormalized)"
    property_owners ||--o{ property_agreements : has
    branches ||--o{ property_agreements : covers
```

### 1.2 Customers & Operations

```mermaid
erDiagram
    customers ||--o{ customer_documents : has
    customers ||--o{ inquiries : makes
    inquiries ||--o{ follow_ups : has
    customers ||--o{ bookings : makes
    bookings }o--|| beds : reserves
    beds ||--o{ bed_reservations : has
    customers ||--o{ admissions : has
    admissions }o--|| beds : "currently occupies"
    admissions ||--o{ bed_allocations : "occupancy history"
    admissions ||--o{ room_transfers : has
    admissions ||--o{ notices : has
    admissions ||--o{ settlements : "ends with"
```

### 1.3 Rent & Payments

```mermaid
erDiagram
    admissions ||--o{ rent_plans : has
    admissions ||--o{ rent_rate_history : has
    admissions ||--o{ rent_charges : generates
    customers ||--o{ payments : makes
    payments ||--o{ payment_allocations : allocates
    rent_charges ||--o{ payment_allocations : "paid via"
    payments ||--|| receipts : produces
    admissions ||--o{ deposit_transactions : has
    deposit_transactions ||--o{ refunds : "may produce"
    settlements ||--o{ refunds : "may produce"
```

### 1.4 Accounting

```mermaid
erDiagram
    chart_of_accounts ||--o{ journal_lines : "posted to"
    journal_entries ||--o{ journal_lines : contains
    financial_accounts ||--o{ payments : receives
    financial_periods ||--o{ opening_balances : has
    financial_accounts ||--o{ bank_reconciliations : has
    categories ||--o{ income_records : classifies
    categories ||--o{ expense_records : classifies
    income_records }o--|| journal_entries : posts
    expense_records }o--o| journal_entries : posts
```

### 1.5 Staff & Vendors

```mermaid
erDiagram
    branches ||--o{ staff : employs
    staff ||--o{ attendance : has
    staff ||--o{ leave_records : has
    staff ||--o{ salary_records : has
    vendors ||--o{ vendor_bills : issues
    branches ||--o{ vendor_bills : receives
```

### 1.6 Inventory & Maintenance

```mermaid
erDiagram
    branches ||--o{ inventory_items : stocks
    inventory_items ||--o{ stock_movements : has
    branches ||--o{ assets : owns
    assets ||--o{ asset_maintenance : has
    branches ||--o{ complaints : logs
    complaints ||--o{ maintenance_tasks : spawns
```

### 1.7 Security & Automation

```mermaid
erDiagram
    organizations ||--o{ user_profiles : has
    roles ||--o{ role_permissions : grants
    permissions ||--o{ role_permissions : "granted via"
    user_profiles }o--|| roles : has
    user_profiles ||--o{ user_branches : "scoped to"
    branches ||--o{ user_branches : "scopes"
    organizations ||--o{ audit_logs : records
    organizations ||--o{ scheduled_jobs : runs
    scheduled_jobs ||--o{ report_files : produces
```

---

## 2. Data Dictionary

Legend: **PK** primary key · **FK** foreign key · **UQ** unique constraint · **IDX** indexed · **NN** not null.

### 2.1 Organization & Property

#### `organizations`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| name | text | NN | Display name |
| legal_name | text | | |
| gstin | text | | nullable, India GST ID |
| default_language | text | NN, default `en` | |
| timezone | text | NN, default `Asia/Kolkata` | |
| created_at / updated_at | timestamptz | NN | |

#### `branches`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| organization_id | uuid | FK→organizations, NN, IDX | |
| code | text | UQ per organization | Business ID shown in UI |
| name | text | NN | |
| type | enum(boys, girls, mixed) | NN | |
| address | text | NN | |
| contact_number | text | NN | |
| ownership_type | enum(owned, rented) | NN | |
| property_owner_id | uuid | FK→property_owners, nullable | Required if `rented` |
| monthly_property_rent | numeric(14,2) | nullable | |
| property_security_deposit | numeric(14,2) | nullable | |
| agreement_start_date / agreement_expiry_date | date | nullable | |
| manager_user_id | uuid | FK→user_profiles, nullable | |
| notice_period_days | int | NN, default 0 | Branch default; snapshotted onto `admissions` |
| default_monthly_rent / default_daily_rent | numeric(14,2) | nullable | |
| status | enum(active, inactive) | NN, default active | |
| created_at / updated_at | timestamptz | NN | |

#### `floors`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| branch_id | uuid | FK→branches, NN, IDX | |
| name | text | NN | e.g. "Ground", "First" |
| sort_order | int | NN, default 0 | |
| created_at / updated_at | timestamptz | NN | |

#### `rooms`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| floor_id | uuid | FK→floors, NN, IDX | |
| branch_id | uuid | FK→branches, NN, IDX | Denormalized for RLS/perf |
| room_number | text | NN, UQ per branch | |
| room_type | text | NN | e.g. "2-sharing", "4-sharing" |
| is_ac | boolean | NN, default false | |
| bed_capacity | int | NN, check > 0 | Drives auto bed creation |
| default_monthly_rent / default_daily_rent | numeric(14,2) | nullable | |
| facilities | text[] | | |
| status | enum(active, inactive) | NN, default active | |
| created_at / updated_at | timestamptz | NN | |

#### `beds`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| room_id | uuid | FK→rooms, NN, IDX | |
| branch_id | uuid | FK→branches, NN, IDX | Denormalized |
| bed_code | text | NN, UQ per room | e.g. "A" |
| status | enum(vacant, occupied, reserved, maintenance, inactive) | NN, default vacant, IDX | Derived/cached; source of truth is active `bed_allocations`/`bed_reservations` |
| created_at / updated_at | timestamptz | NN | |

**Invariant (DB-level):** an `EXCLUDE` constraint (via `btree_gist`) on `bed_allocations (bed_id, daterange(allocated_from, allocated_to))` with `WHERE allocated_to IS NULL OR future-open ranges` prevents two overlapping active occupancies of one bed. Deletion of a `room`/`bed` is blocked by FK `RESTRICT` while any `bed_allocations` row references it with `allocated_to IS NULL`.

#### `property_owners`
| id (PK) | name (NN) | contact (NN) | created_at/updated_at |

#### `property_agreements`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| branch_id | uuid | FK→branches, NN | |
| property_owner_id | uuid | FK→property_owners, NN | |
| monthly_rent | numeric(14,2) | NN | |
| deposit_paid | numeric(14,2) | NN, default 0 | |
| start_date / expiry_date | date | NN | |
| rent_due_day | int | NN | 1–31 |
| document_path | text | nullable | Storage path |
| created_at / updated_at | timestamptz | NN | |

### 2.2 Customers & Operations

#### `customers`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| organization_id | uuid | FK→organizations, NN, IDX | Customers are org-wide so a returning customer is reused across branches |
| full_name | text | NN, IDX | |
| mobile_number | text | NN, IDX | Not globally unique (shared family numbers happen); dedupe is a staff-assisted search step, not a DB constraint |
| gender | enum(male, female, other) | NN | |
| profile_type | enum(job, student) | nullable | |
| workplace_or_college | text | nullable | |
| permanent_address | text | NN | |
| aadhaar_masked | text | nullable | Last 4 digits only; see [`SECURITY_POLICY.md`](./SECURITY_POLICY.md) |
| created_at / updated_at | timestamptz | NN | |

#### `customer_documents`
| id (PK) | customer_id (FK, NN, IDX) | doc_type (text, NN) | storage_path (text, NN) | is_sensitive (bool, NN, default true) | uploaded_by (FK user_profiles) | uploaded_at (timestamptz, NN) |

#### `inquiries`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| branch_id | uuid | FK→branches, NN, IDX | Preferred branch |
| customer_name / mobile_number | text | NN | Pre-admission, no `customers` row yet |
| gender | enum(male, female, other) | nullable | |
| budget | numeric(14,2) | nullable | |
| expected_joining_date | date | nullable | |
| stay_type | enum(monthly, daily) | nullable | |
| follow_up_date | date | nullable | |
| source | text | nullable | |
| remarks | text | nullable | |
| status | enum(new, contacted, visit_scheduled, visited, follow_up, booked, converted, closed) | NN, default new, IDX | |
| converted_customer_id | uuid | FK→customers, nullable | Set on conversion |
| created_by | uuid | FK→user_profiles | |
| created_at / updated_at | timestamptz | NN | |

#### `follow_ups`
| id (PK) | inquiry_id (FK, NN, IDX) | follow_up_date (date, NN) | notes (text) | done (bool, NN default false) | created_by | created_at |

#### `bookings`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| branch_id | uuid | FK→branches, NN, IDX | |
| customer_id | uuid | FK→customers, NN, IDX | Created on the fly if new |
| room_id / bed_id | uuid | FK→rooms / beds, NN | |
| expected_joining_date | date | NN | |
| expected_leaving_date | date | nullable | |
| token_amount | numeric(14,2) | NN, default 0 | |
| payment_method | enum(cash, upi, bank_transfer, cheque, split) | nullable | |
| validity_date | date | NN | Auto-release date if not converted |
| cancellation_charge | numeric(14,2) | nullable | |
| status | enum(booked, converted, cancelled, expired) | NN, default booked, IDX | |
| created_by | uuid | FK→user_profiles | |
| created_at / updated_at | timestamptz | NN | |

#### `bed_reservations`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| bed_id | uuid | FK→beds, NN, IDX | |
| booking_id | uuid | FK→bookings, nullable | |
| admission_id | uuid | FK→admissions, nullable | Current occupancy also recorded here for the "reserved for later / occupied now" distinction |
| reserved_from | date | NN | |
| reserved_to | date | nullable | Null = open-ended (current occupancy) |
| status | enum(active, released, cancelled) | NN, default active, IDX | |
| created_at | timestamptz | NN | |

**Invariant:** `EXCLUDE USING gist (bed_id WITH =, daterange(reserved_from, reserved_to, '[]') WITH &&) WHERE (status = 'active')` prevents overlapping reservations on the same bed, while allowing a **future** reservation that does not overlap the current open-ended occupancy — directly satisfying spec §8's "future reservations must not mark a currently occupied bed as vacant/reserved now."

#### `admissions`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| branch_id | uuid | FK→branches, NN, IDX | |
| customer_id | uuid | FK→customers, NN, IDX | |
| bed_id | uuid | FK→beds, NN, IDX | Current bed; history in `bed_allocations` |
| admission_date | date | NN | |
| stay_type | enum(monthly, daily, manual) | NN | |
| rent_due_day | int | nullable | 1–31; monthly only |
| expected_checkout_date | date | nullable | |
| notice_period_days_snapshot | int | NN | Copied from branch at admission time (spec §14) |
| status | enum(active, checked_out, transferred_out) | NN, default active, IDX | |
| created_by | uuid | FK→user_profiles | |
| created_at / updated_at | timestamptz | NN | |

#### `bed_allocations`
| id (PK) | admission_id (FK, NN, IDX) | bed_id (FK, NN, IDX) | allocated_from (date, NN) | allocated_to (date, nullable = current) | created_at |

#### `room_transfers`
| id (PK) | admission_id (FK, NN, IDX) | from_bed_id (FK) | to_bed_id (FK) | transfer_date (date, NN) | new_rent_rate (numeric(14,2), nullable) | reason (text) | created_by | created_at |

#### `notices`
| id (PK) | admission_id (FK, NN, IDX) | submitted_date (date, NN) | expected_leaving_date (date, NN) | notice_period_days (int, NN) | status (enum: pending, completed, exception) | exception_reason (text, nullable) | created_by | created_at |

#### `settlements`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| admission_id | uuid | FK→admissions, NN, UQ | One settlement per admission |
| checkout_date | date | NN | |
| outstanding_rent | numeric(14,2) | NN | |
| additional_charges | numeric(14,2) | NN, default 0 | |
| deposit_applied | numeric(14,2) | NN, default 0 | |
| advance_applied | numeric(14,2) | NN, default 0 | |
| net_amount | numeric(14,2) | NN | Signed: positive = refund payable, negative = collectible (spec §20 formula) |
| status | enum(pending, settled) | NN, default pending, IDX | "settled" only once any refund/collection is actually recorded |
| created_by | uuid | FK→user_profiles | |
| created_at / updated_at | timestamptz | NN | |

### 2.3 Rent & Payments

#### `rent_plans`
| id (PK) | admission_id (FK, NN, IDX) | rent_type (enum: monthly, daily, manual) | rate (numeric(14,2), NN) | due_day (int, nullable) | effective_from (date, NN) | effective_to (date, nullable) | created_by | created_at |

#### `rent_rate_history`
| id (PK) | admission_id (FK, NN, IDX) | rate (numeric(14,2), NN) | effective_from (date, NN) | effective_to (date, nullable) | reason (text) | created_by | created_at |

*(`rent_plans` holds the active configuration row set used to generate charges; `rent_rate_history` is the immutable audit trail of every rate change, including those from room transfers. Both are written together by the rent service — never edited directly from the UI.)*

#### `rent_charges`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| admission_id | uuid | FK→admissions, NN, IDX | |
| branch_id | uuid | FK→branches, NN, IDX | |
| billing_period_start / billing_period_end | date | NN | |
| due_date | date | NN, IDX | |
| amount | numeric(14,2) | NN | |
| amount_paid | numeric(14,2) | NN, default 0 | Denormalized running total, reconciled against `payment_allocations` |
| status | enum(pending, partial, paid, waived) | NN, default pending, IDX | |
| journal_entry_id | uuid | FK→journal_entries, nullable | Earned-rent posting |
| created_at / updated_at | timestamptz | NN | |
| | | **UQ** `(admission_id, billing_period_start)` | Prevents duplicate billing — directly satisfies the "billing scheduler runs twice" test |

#### `payments`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| branch_id | uuid | FK→branches, NN, IDX | |
| customer_id | uuid | FK→customers, NN, IDX | |
| admission_id | uuid | FK→admissions, nullable | |
| amount | numeric(14,2) | NN, check > 0 | |
| method | enum(cash, upi, bank_transfer, cheque, split) | NN | |
| financial_account_id | uuid | FK→financial_accounts, NN | Actual receiving cash/bank account |
| reference_number | text | nullable | UPI ref / cheque no. |
| cheque_status | enum(received, cleared, bounced) | nullable | Only for method=cheque |
| idempotency_key | text | NN, **UQ** | Client-generated; rejects duplicate submits |
| received_by | uuid | FK→user_profiles, NN | |
| received_at | timestamptz | NN | |
| journal_entry_id | uuid | FK→journal_entries, NN | |
| created_at | timestamptz | NN | |

#### `payment_allocations`
| id (PK) | payment_id (FK, NN, IDX) | rent_charge_id (FK→rent_charges, nullable) | deposit_transaction_id (FK→deposit_transactions, nullable) | allocated_amount (numeric(14,2), NN) | created_at |

*Check constraint: exactly one of `rent_charge_id` / `deposit_transaction_id` is set (or neither, for a pure advance held unapplied). Sum of allocations for a payment never exceeds the payment's `amount`.*

#### `receipts`
| id (PK) | payment_id (FK, NN, UQ) | receipt_number (text, NN, UQ) | pdf_storage_path (text, nullable) | generated_at (timestamptz, NN) |

#### `deposit_transactions`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| admission_id | uuid | FK→admissions, NN, IDX | |
| type | enum(agreed, received, additional, applied, refunded) | NN | `agreed` row records the manually-entered target amount; others move actual money |
| amount | numeric(14,2) | NN | |
| payment_id | uuid | FK→payments, nullable | Set when type=received/additional |
| journal_entry_id | uuid | FK→journal_entries, nullable | |
| created_by | uuid | FK→user_profiles | |
| created_at | timestamptz | NN | |

#### `refunds`
| id (PK) | settlement_id (FK, nullable) | deposit_transaction_id (FK, nullable) | customer_id (FK, NN) | amount (numeric(14,2), NN) | method (enum, NN) | financial_account_id (FK, NN) | status (enum: pending, paid) | journal_entry_id (FK, nullable until paid) | paid_at (timestamptz, nullable) | created_by | created_at |

### 2.4 Accounting

#### `chart_of_accounts`
| id (PK) | code (text, NN, UQ) | name (text, NN) | type (enum: asset, liability, equity, revenue, expense) | parent_account_id (FK self, nullable) | is_system (bool, NN default true) | created_at |

#### `journal_entries`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| branch_id | uuid | FK→branches, NN, IDX | |
| entry_date | date | NN, IDX | |
| reference_type | text | NN | e.g. `admission`, `payment`, `vendor_bill` |
| reference_id | uuid | NN, IDX | Polymorphic pointer to the originating row |
| description | text | nullable | |
| reversed_by_entry_id | uuid | FK self, nullable | Set when this entry is reversed; original row is never deleted |
| created_by | uuid | FK→user_profiles | |
| created_at | timestamptz | NN | |

#### `journal_lines`
| id (PK) | journal_entry_id (FK, NN, IDX) | account_id (FK→chart_of_accounts, NN, IDX) | debit (numeric(14,2), NN default 0) | credit (numeric(14,2), NN default 0) | customer_id/vendor_id/staff_id (FK, nullable — sub-ledger pointer) | created_at |

**Invariant:** a deferred trigger on `journal_entries` checks, per entry, `SUM(debit) = SUM(credit)` across its `journal_lines` and rejects the transaction otherwise — the DB-level guarantee behind "all journal entries remain balanced."

#### `financial_accounts`
| id (PK) | branch_id (FK, nullable — null = organization-level/shared account) | name (text, NN) | type (enum: cash, bank, upi_clearing) | account_number_masked (text, nullable) | opening_balance (numeric(14,2), NN default 0) | is_active (bool, NN default true) | created_at |

#### `financial_periods`
| id (PK) | organization_id (FK, NN) | period_start (date, NN) | period_end (date, NN) | status (enum: open, locked) | locked_by (FK, nullable) | locked_at (timestamptz, nullable) |

#### `opening_balances`
| id (PK) | financial_period_id (FK, NN) | account_id (FK, NN) | amount (numeric(14,2), NN) | created_at |

#### `bank_reconciliations`
| id (PK) | financial_account_id (FK, NN) | statement_date (date, NN) | statement_balance (numeric(14,2), NN) | reconciled_balance (numeric(14,2), NN) | status (enum: draft, reconciled) | created_by | created_at |

#### `income_records`
| id (PK) | branch_id (FK, NN) | category_id (FK→categories, NN) | amount (numeric(14,2), NN) | method (enum, NN) | financial_account_id (FK, NN) | customer_id (FK, nullable) | reference (text) | remarks (text) | document_path (text, nullable) | journal_entry_id (FK, NN) | created_by | created_at |

#### `expense_records`
| id (PK) | branch_id (FK, NN) | category_id (FK→categories, NN) | amount (numeric(14,2), NN) | vendor_id (FK, nullable) | payment_status (enum: paid, unpaid) | method (enum, nullable) | financial_account_id (FK, nullable) | bill_number (text, nullable) | remarks (text) | document_path (text, nullable) | journal_entry_id (FK, nullable until paid) | created_by | created_at |

#### `categories`
| id (PK) | organization_id (FK, NN) | kind (enum: income, expense) | name (text, NN) | is_system (bool, NN default false) | is_active (bool, NN default true) |

### 2.5 Staff & Vendors

#### `staff`
| id (PK) | branch_id (FK, NN) | full_name (text, NN) | designation (text, NN) | joining_date (date, NN) | salary_structure (jsonb, NN) | status (enum: active, inactive) | created_at |

#### `attendance`
| id (PK) | staff_id (FK, NN, IDX) | date (date, NN) | status (enum: present, absent, leave, half_day) | created_by | created_at | **UQ** `(staff_id, date)` |

#### `leave_records`
| id (PK) | staff_id (FK, NN) | from_date (date, NN) | to_date (date, NN) | type (text) | status (enum: pending, approved, rejected) | created_at |

#### `salary_records`
| id (PK) | staff_id (FK, NN) | period_start (date, NN) | period_end (date, NN) | gross_amount (numeric(14,2), NN) | advances_deducted (numeric(14,2), NN default 0) | net_payable (numeric(14,2), NN) | status (enum: payable, paid) | journal_entry_id (FK, nullable until paid) | created_at |

#### `vendors`
| id (PK) | organization_id (FK, NN) | name (text, NN) | category (text) | contact (text) | created_at |

#### `vendor_bills`
| id (PK) | vendor_id (FK, NN) | branch_id (FK, NN) | bill_number (text, NN) | bill_date (date, NN) | amount (numeric(14,2), NN) | status (enum: unpaid, partial, paid) | journal_entry_id (FK, NN — recorded on booking) | created_at |

*(Payment against a bill posts a second journal entry per the posting-rule table in [`ACCOUNTING_RULES.md`](./ACCOUNTING_RULES.md); `vendor_bills.status` is updated from the sum of its payments, tracked in a `vendor_bill_payments` join row or directly via `payment_allocations`-style linkage — finalized in Phase 01 migration review.)*

### 2.6 Inventory & Maintenance

#### `inventory_items`
| id (PK) | branch_id (FK, NN) | name (text, NN) | category (text) | unit (text, NN) | reorder_level (numeric, NN default 0) | created_at |

#### `stock_movements`
| id (PK) | item_id (FK, NN, IDX) | branch_id (FK, NN) | movement_type (enum: purchase, stock_in, stock_out, transfer_in, transfer_out, adjustment) | quantity (numeric, NN) | related_branch_id (FK, nullable — transfers) | reference (text) | created_by | created_at |

*Current stock is derived from `SUM(quantity)` over movements (signed by type), not stored as a mutable counter, to avoid drift.*

#### `assets`
| id (PK) | branch_id (FK, NN) | room_id (FK, nullable) | name (text, NN) | purchase_date (date, NN) | purchase_cost (numeric(14,2), NN) | warranty_expiry (date, nullable) | condition (text) | disposal_status (enum: in_use, disposed) | created_at |

#### `asset_maintenance`
| id (PK) | asset_id (FK, NN) | date (date, NN) | description (text) | cost (numeric(14,2), nullable) | created_by | created_at |

#### `complaints`
| id (PK) | branch_id (FK, NN) | customer_id (FK, nullable) | room_id / bed_id (FK, nullable) | category (text, NN) | description (text, NN) | priority (enum: low, medium, high) | assigned_staff_id (FK, nullable) | photo_path (text, nullable) | reported_date (date, NN) | completion_date (date, nullable) | maintenance_expense_id (FK→expense_records, nullable) | status (enum: pending, assigned, in_progress, completed, cancelled) | resolution_remarks (text, nullable) | created_at |

#### `maintenance_tasks`
| id (PK) | complaint_id (FK, nullable) | branch_id (FK, NN) | description (text, NN) | assigned_staff_id (FK, NN) | status (enum: pending, in_progress, completed) | due_date (date, nullable) | completed_at (timestamptz, nullable) | created_at |

### 2.7 Security & Automation

#### `user_profiles`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK, = `auth.users.id` | Supabase Auth link |
| organization_id | uuid | FK→organizations, NN | |
| full_name | text | NN | |
| email | text | NN, UQ | |
| phone | text | nullable | |
| preferred_language | enum(en, gu, hi) | NN, default en | |
| role_id | uuid | FK→roles, NN | |
| status | enum(active, inactive) | NN, default active | |
| created_at / updated_at | timestamptz | NN | |

#### `roles`
| id (PK) | organization_id (FK, NN) | name (text, NN) | is_system (bool, NN default true — Owner/Admin/Manager/Staff) |

#### `permissions`
| id (PK) | code (text, NN, UQ) | description (text, NN) | module (text, NN) |

#### `role_permissions`
| role_id (FK, PK part) | permission_id (FK, PK part) — composite PK `(role_id, permission_id)` |

#### `user_branches`
| user_id (FK, PK part) | branch_id (FK, PK part) — composite PK `(user_id, branch_id)` | Explicit allow-list of branches a non-Owner user may access |

#### `audit_logs`
| id (PK) | user_id (FK, NN, IDX) | action (text, NN) | entity_type (text, NN) | entity_id (uuid, NN, IDX) | branch_id (FK, nullable) | before_value (jsonb, nullable — sanitized) | after_value (jsonb, nullable — sanitized) | reason (text, nullable) | created_at (timestamptz, NN, IDX) |

*Never contains raw KYC values or credentials (enforced by the audit-writing service, which redacts sensitive fields before serializing before/after values). Append-only: no `UPDATE`/`DELETE` grant on this table for any application role.*

#### `document_access_logs`
| id (PK) | user_id (FK, NN) | document_id (uuid, NN) | document_type (text, NN) | accessed_at (timestamptz, NN) | reason (text, nullable) |

#### `notifications`
| id (PK) | organization_id (FK, NN) | branch_id (FK, nullable) | type (text, NN) | title (text, NN) | body (text, NN) | related_entity_type / related_entity_id (nullable) | target_user_id (FK, nullable — null = broadcast to role) | status (enum: unread, read) | created_at |

#### `scheduled_jobs`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| job_type | text | NN, IDX | e.g. `daily_hisab`, `rent_generation`, `backup` |
| branch_id | uuid | FK→branches, nullable | Null = org-wide job |
| scheduled_for | timestamptz | NN, IDX | |
| status | enum(pending, running, succeeded, failed) | NN, default pending, IDX | |
| attempt_count | int | NN, default 0 | |
| last_error | text | nullable | |
| payload | jsonb | nullable | |
| locked_at | timestamptz | nullable | `FOR UPDATE SKIP LOCKED` worker claim |
| created_at / updated_at | timestamptz | NN | |
| | | **UQ** `(job_type, branch_id, payload->>'period_key')` where applicable | Prevents duplicate runs for the same period |

#### `report_files`
| id (PK) | report_type (text, NN) | branch_id (FK, nullable) | period_start / period_end (date) | storage_path (text, nullable) | drive_file_id (text, nullable) | checksum (text, nullable) | status (enum: generated, uploaded, failed) | generated_at (timestamptz, NN) |

#### `backup_logs`
| id (PK) | backup_type (text, NN) | status (enum: succeeded, failed) | started_at (timestamptz, NN) | finished_at (timestamptz, nullable) | size_bytes (bigint, nullable) | checksum (text, nullable) | error (text, nullable) |

#### `application_settings`
| id (PK) | organization_id (FK, NN) | key (text, NN) | value (jsonb, NN) | updated_by (FK) | updated_at (timestamptz, NN) | **UQ** `(organization_id, key)` |

---

## 3. Row Level Security Approach (Proposed)

- Every scoped table has RLS enabled with a policy of the shape: `branch_id IN (SELECT branch_id FROM user_branches WHERE user_id = auth.uid())`, bypassed only for `role = Owner` (checked via a `SECURITY DEFINER` helper function, not by trusting a client-supplied claim).
- Service-role (server-only) connections used by scheduled jobs bypass RLS deliberately and are never reachable from the browser.
- Write policies additionally require the acting user's role to hold the relevant `permission` code (looked up via `role_permissions`), so RLS enforces both branch scope and feature permission — satisfying spec §29's "enforce authorization at backend and database levels."

## 4. Indexing Strategy (indicative — finalized per query plan in Phase 01)

- Every FK column is indexed.
- Composite indexes for hot list screens: `rent_charges (branch_id, status, due_date)`, `payments (branch_id, received_at)`, `admissions (branch_id, status)`, `beds (branch_id, status)`.
- Full-text/trigram index on `customers (full_name, mobile_number)` for the global customer search.
- Partial index `beds (status) WHERE status = 'vacant'` to accelerate the availability screen.

## 5. Open Items

See [`DECISIONS.md`](./DECISIONS.md) for: D-07 (numeric vs. integer-paise money columns), D-08 (final shape of `vendor_bills` ↔ payment linkage), D-09 (whether `customers.mobile_number` should carry a soft-dedupe unique index per organization).
