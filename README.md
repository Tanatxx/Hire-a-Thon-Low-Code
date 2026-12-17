# Tofu ERP: Inventory & Invoicing (NocoBase)

An internal ERP for a local tofu manufacturer, built on [NocoBase](https://www.nocobase.com/) for the Hire-a-Thon elimination round.

It covers the two core modules in the brief:

- **Inventory stock:** current stock per product, plus a full history of every change: *why* it changed, *when*, *by how much*, and *who* made it.
- **Invoices:** income (sales) and expense (purchases), with line items, automatic subtotal and total, discounts, payments, fulfillment, and picture attachments.

---

## Table of contents

1. [Quick start](#quick-start)
2. [Turning the brief into requirements](#turning-the-brief-into-requirements)
3. [Database design](#database-design)
4. [Business logic (workflows)](#business-logic-workflows)
5. [User interface](#user-interface)
6. [Application security](#application-security)
7. [Sample data](#sample-data)
8. [Design decisions & trade-offs](#design-decisions--trade-offs)
9. [Known limitations & next steps](#known-limitations--next-steps)
10. [Maintenance](#maintenance)

---

## Quick start

### Requirements

- Docker Desktop
- Git

### Run with the included database dump

```bash
git clone https://github.com/Tanatxx/Hire-a-Thon-Low-Code
cd <repo-folder>
cp .env.example .env          # fill in DB_DATABASE, DB_USER, DB_PASSWORD

# 1. Start only the database first
docker compose up -d postgres

# 2. Restore the dump into the empty database
docker compose cp dump.sql postgres:/tmp/dump.sql
docker compose exec postgres psql -U <DB_USER> -d <DB_DATABASE> -f /tmp/dump.sql

# 3. Start NocoBase
docker compose up -d
```

Open <http://localhost:13000>.

| Account | Role | Purpose |
|---|---|---|
| Admin account (credentials shared privately) | Admin | Full access, UI configuration |
| `staff@test.com` | Staff | Day-to-day user with restricted permissions |

> NocoBase stores the schema, UI, workflows and permissions **in the database**, so `dump.sql` contains the whole application, not just data. Uploaded files (invoice pictures) live in `storage/uploads` and are not part of the dump.

---

## Turning the brief into requirements

The brief was deliberately vague, so these are the assumptions I made and the requirements I derived from it:

| Stakeholder said | Interpreted as |
|---|---|
| "See why stock increased/decreased, at what time, for what reason, and who applied it" | Stock is **never edited directly**. Every change is an append-only **stock movement** row with product, signed quantity, reason, note, timestamp and user. |
| "Seasoned Tofu: pack **or** pcs" | A product can be bought or sold in **several units**, each with a conversion **factor** to one base unit. Stock is always stored in the base unit. |
| "Income and expense invoices" | One `invoices` table with a `type` field, not two tables. Both share the same structure. |
| "Automatically calculate subtotal, total, allow discount" | Line subtotal = quantity × unit price. Invoice total = sum of lines minus a **percent or fixed** discount. Calculated **on the server**. |
| "Payments: pending/paid" | Payments are **records**, not a checkbox, so partial payments are possible. Status is derived: pending → partially paid → paid. |
| "Fulfillments: pending/fulfilled" | Fulfilling an invoice is what **moves stock**: purchases add stock, sales remove it. |

---

## Database design

### Entity-relationship diagram

```mermaid
erDiagram
    units ||--o{ products : "base unit of"
    units ||--o{ product_units : "used in"
    products ||--o{ product_units : "sold/bought in"
    products ||--o{ stock_movements : "has history"
    products ||--o{ invoice_items : "appears on"
    product_units ||--o{ invoice_items : "unit chosen"
    invoices ||--o{ invoice_items : "contains"
    invoices ||--o{ payments : "paid by"
    invoice_items ||--o{ stock_movements : "caused"

    units {
        bigint id PK
        string name UK
        string symbol UK
    }
    products {
        bigint id PK
        string name UK
        string category "ingredient | product"
        bigint baseUnitId FK
        decimal minStock
        decimal currentStock "maintained by workflow"
    }
    product_units {
        bigint id PK
        bigint productId FK
        bigint unitId FK
        double factor "base units per 1 of this unit"
        string label "display only"
    }
    stock_movements {
        bigint id PK
        bigint productId FK
        double quantity "signed, in base unit"
        string reason "purchase | sale | production | waste | adjustment | return"
        text note
        bigint invoiceItemId FK "nullable"
        bigint createdById FK
        datetime createdAt
    }
    invoices {
        bigint id PK
        string number UK "INV-YYYYMM####"
        string type "income | expense"
        date date
        string discountType "percent | amount"
        decimal discountValue
        decimal subtotal "calculated"
        decimal total "calculated"
        string paymentStatus "pending | partial | paid"
        string fulfillmentStatus "pending | fulfilled"
        datetime fulfilledAt
        bigint createdById FK
        datetime createdAt
    }
    invoice_items {
        bigint id PK
        bigint invoiceId FK
        bigint productId FK
        bigint productUnitId FK
        decimal quantity
        decimal unitPrice
        decimal subtotal "formula: quantity * unitPrice"
    }
    payments {
        bigint id PK
        bigint invoiceId FK
        decimal amount
        string method "cash | bank | aba"
        datetime paidAt
        text note
    }
```

### Tables

| Table | Purpose |
|---|---|
| `units` | Master list of units (kg, L, pcs, pack). |
| `products` | Ingredients and finished products. Each has one **base unit** that stock is counted in. |
| `product_units` | Which units a product can be bought or sold in, and the conversion factor (e.g. Seasoned Tofu: pcs × 1, pack × 6). |
| `stock_movements` | Append-only ledger of every stock change. **This is the source of truth for stock.** |
| `invoices` | Invoice header: type, date, discount, totals and statuses. |
| `invoice_items` | Invoice lines. Linked to the product and the unit chosen. |
| `payments` | Payments against an invoice. Supports partial payment. |

### Key modelling rules

- **Foreign keys use `ON DELETE RESTRICT` everywhere.** A unit in use, a product with history, or an invoice with items or payments cannot be deleted by accident.
- **Foreign keys are named after the table they point to and stored on the "many" side** (`productId` on `stock_movements`, `invoiceId` on `invoice_items`).
- **Money uses `decimal`, not `double`,** to avoid floating-point rounding errors.
- **Quantities are stored in the base unit** on stock movements, so stock can be summed directly regardless of how it was bought or sold.
- **No repeating columns.** There is no `soybean_stock` or `tofu_stock` column: products are rows, and history is rows.

---

## Business logic (workflows)

All business rules run **on the server** as NocoBase workflows, never only in the browser. They run **synchronously**, so the user sees correct numbers immediately and a failed rule cannot leave data half-updated.

| # | Workflow | Trigger | What it does |
|---|---|---|---|
| 1 | **Update current stock** | Stock movement created | Sets `products.currentStock` = **SUM** of all that product's movements. It recalculates the full sum each time, rather than adding to the previous value, so the figure cannot drift out of sync. |
| 2 | **Calculate invoice totals** | Invoice created or updated | `subtotal` = SUM of item subtotals. `total` = subtotal minus the discount (percent or fixed), never below 0. |
| 3 | **Create stock movements on fulfillment** | Invoice `fulfillmentStatus` changes to `fulfilled` | Loops over the invoice items and creates one stock movement each: quantity × unit factor, **positive for purchases and negative for sales**, with reason `purchase`/`sale`, a link to the invoice item, and the invoice number as the note. This automatically triggers workflow 1. |
| 4 | **Update payment status** | Payment created | Compares total paid with the invoice total → `pending` / `partial` / `paid`. |
| 5 | **Block fulfillment if not enough stock** | *Pre-action event* on invoice update | Before a **sale** is fulfilled, it checks every item. If any product would go negative, the request is **rejected** with a message such as *"Not enough stock for Regular Tofu. Available: 0, needed: 1000"* and nothing is saved. It runs in **global** mode, so it also protects direct API calls, not just the button. |

### Example

Selling **2 packs of Seasoned Tofu** (1 pack = 6 pcs):

1. Invoice item: product Seasoned Tofu, unit `pack (6 pcs)`, quantity 2
2. Workflow 5 checks: needed 2 × 6 = 12 pcs ≤ current stock? Otherwise it blocks the request.
3. Workflow 3 creates stock movement: **−12**, reason `sale`, note `INV-…`
4. Workflow 1 updates Seasoned Tofu `currentStock`

### Who made an automatic stock movement?

Movements created by the fulfillment workflow are written by the system, so their **Created by** field is empty. They stay fully traceable: each one links to its **invoice item**, and its **note** holds the **invoice number**. The invoice records who created it, and its **Fulfilled at** field records when it was fulfilled. Manual adjustments always show the user who made them.

---

## User interface

| Menu | Page | Highlights |
|---|---|---|
| Inventory | **Units** | Simple master data. |
| Inventory | **Products** | Current stock column. Units and factors are edited in a sub-table inside the product form. The View popup shows the product's full stock history. |
| Inventory | **Stock movements** | Newest-first history with filters (product, reason, date, user). **Adjust stock** form with required reason and note. **No edit or delete.** |
| Sales & Purchases | **Invoices** | Filters by number, type, date and status. Line items are entered in one form (sub-table), and the unit dropdown only shows units belonging to the chosen product. The View popup shows details, items and payments, with an **Add payment** form. A **Mark fulfilled** button with a confirmation dialog. **Edit** and **Mark fulfilled** are hidden once an invoice is fulfilled. |

UX choices:

- An invoice and its items are created **in a single form**, the way an invoice is written on paper.
- Calculated fields (subtotal, total, current stock, statuses) are **read-only** or absent from forms.
- Invoice numbers are generated automatically (`INV-YYYYMM####`) and cannot be typed by users.

---

## Application security

The UI hides buttons, but **permissions are enforced on the server (RBAC)**, so they also apply to someone calling the REST API directly.

### Roles

| Collection | Staff: View | Add | Edit | Delete |
|---|---|---|---|---|
| Units, Products, Product units | ✅ | ❌ | ❌ | ❌ |
| Stock movements | ✅ | ✅ | ❌ | ❌ |
| Invoices | ✅ | ✅ | ✅ *restricted* | ❌ |
| Invoice items | ✅ | ✅ | ✅ | ✅ |
| Payments | ✅ | ✅ | ❌ | ❌ |

- **Invoices → Edit** has a **data scope** of `fulfillmentStatus = pending`, so fulfilled invoices are locked at the API level.
- **Invoices → Edit field permissions** exclude `subtotal`, `total` and `paymentStatus`, so users cannot fake totals or mark an invoice paid. Only workflows write these fields.
- **Stock movements can never be edited or deleted.** Mistakes are corrected with a new `adjustment` movement, keeping the audit trail honest.
- Staff has **no system permissions** (cannot configure the UI, plugins or settings).
- Admin keeps full access for configuration.

### Files

- Invoice attachments accept **images only**.

---

## Sample data

The dump includes a small, realistic scenario. Some steps were done by **Admin** and some by **Staff**, so the history shows different users.

| # | Who | What happened | Result |
|---|---|---|---|
| 1 | Admin | Opening stock count (adjustment) | Soybeans 200, Seasonings 20, Packaging 1000 |
| 2 | Admin | **Purchase** `INV-…07`: Soybeans 100 kg × 0.80 + Packaging 500 pcs × 0.05, $5 discount | Total **100.00**, paid in full, fulfilled → stock in |
| 3 | Staff | **Production** batch 001 (adjustments) | −50 soybeans, −5 L seasonings, −300 packaging → +150 Regular, +100 Soft, +60 Seasoned Tofu |
| 4 | Staff | **Sale** `INV-…08`: Regular Tofu 100 pcs × 0.50 + Seasoned Tofu 5 packs × 4.00, 5% discount | Total **66.50**, **partially paid** (30.00), fulfilled → −100 Regular, −30 Seasoned (5 packs × 6 pcs) |
| 5 | Admin | **Sale** `INV-…09`: Soft Tofu 40 pcs × 0.60 | Total **24.00**, left **pending** (unpaid, not fulfilled) |
| 6 | Staff | **Waste**: 5 Soft Tofu damaged during delivery | −5 Soft Tofu |

The invoice list therefore shows every status: Paid, Partially paid and Pending, as well as Fulfilled and Pending.

### Expected stock after the scenario

| Product | Current stock |
|---|---|
| Soybeans | 250 kg |
| Seasonings | 15 L |
| Packaging | 1,200 pcs |
| Regular Tofu | 50 pcs |
| Soft Tofu | 95 pcs |
| Seasoned Tofu | 30 pcs |

### Things to try

- Try to **fulfil a sale for more stock than exists** (e.g. Regular Tofu × 1000). The request is rejected with a message, and nothing changes.
- Log in as **staff** and try to edit a fulfilled invoice or a stock movement. The buttons are hidden, and the API refuses the request.
- Add payments to the pending invoice and watch its status move from **Pending** to **Partially paid** to **Paid**.

---

## Design decisions & trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| **Ledger (stock movements) instead of editing a stock number** | Gives the "why / when / who" history the client asked for, and stock can always be rebuilt from history. | Needs a workflow to keep `currentStock` up to date. |
| **`currentStock` stored on products, recalculated as a full SUM** | Fast to display and filter. A full SUM avoids drift. | Slightly redundant data. It is never edited by users and is always rebuildable. |
| **Stock moves on *fulfillment*, not on invoice creation** | An invoice can be drafted, edited or paid before goods actually arrive or leave. | One extra step for users (the Mark fulfilled button). |
| **`product_units` with a factor** | Handles "pack or pcs" cleanly and supports any future unit (box, crate) without schema changes. | One more table and one more choice when entering an item. |
| **`invoice_items` stores both `productId` and `productUnitId`** | Lets the form filter units by the chosen product. | Slight redundancy (the unit already knows its product). A mismatch is prevented by the filtered dropdown. |
| **`label` on `product_units`** | Readable dropdown text such as "pack (6 pcs)". | Display-only field. The real data is `unitId` and `factor`. |
| **Payments as records instead of a status field** | Supports partial payment, payment method and date. | Payment status must be derived by a workflow. |
| **`ON DELETE RESTRICT` on every relation** | Prevents accidental loss of history. | Test data must be cleared with SQL rather than from the UI. |
| **Single `invoices` table with `type`** | Income and expense have identical structure, so no duplication. | Every query must consider `type`. |

---

## Known limitations & next steps

These are outside the elimination-round scope, but would be natural next steps:

- **Cancelling or returning a fulfilled invoice.** Currently fulfillment is one-way. Next: a "Return" action that creates reversing movements with reason `return`.
- **Production orders.** Production is currently recorded with manual adjustments (−soybeans, +tofu). Next: a production table with a bill of materials that creates both movements automatically.
- **Customers and suppliers.** A `contacts` table linked to invoices.
- **Low-stock alerts.** `minStock` is stored; next is highlighting rows and sending notifications when stock goes below it.
- **Unique product + unit rule.** Enforce `UNIQUE(productId, unitId)` on `product_units` at the database level.
- **Multi-currency (USD/KHR).**
- **Overpayment guard.** Prevent payments that exceed the invoice total.

---

## Maintenance

### Check that all workflows are on

All five workflows must be **enabled** (Settings → Workflow). If a workflow is off, its rule silently stops applying. For example, stock movements would still be saved, but current stock would not update.

### Rebuild current stock from history

Because stock movements are the source of truth, `currentStock` can always be rebuilt from them, for example after a restore or a bulk import:

```sql
UPDATE products p
SET "currentStock" = COALESCE(
  (SELECT SUM(quantity) FROM stock_movements m WHERE m."productId" = p.id), 0
);
```

Run it with `docker compose exec postgres psql -U <DB_USER> -d <DB_DATABASE>`.

---

## Project structure

```
.
├── docker-compose.yml   # NocoBase + PostgreSQL
├── .env.example         # database settings template
├── dump.sql             # full database: schema, UI, workflows, roles, sample data
└── README.md
```
