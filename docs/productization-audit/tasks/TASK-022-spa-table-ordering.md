# TASK-022: Customer app: table ordering with a table link

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Customer app | M | F-18 | TASK-008 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Enable dine-in ordering in the customer app when `core.table_ordering` is on: the customer opens a link (from a QR code) that carries the table number and orders without typing an address.

## 2. Business Context

Dine-in QR ordering is a main selling point for restaurants. The backend already supports it; the app hides it.

## 3. Current State

- Backend accepts `order_type = table` with `table_number` (`app/Http/Requests/StoreOrderRequest.php:55-57`).
- SPA offers only delivery and takeaway (`CheckoutModal.jsx:76`); the table block is commented out (`:323-337`).
- No list of tables exists; `table_number` is free text.

## 4. Problem Statement

Feature present in the backend, absent in the UI.

## 5. Scope

- SPA reads `?table=12` from the URL, stores it for the session, pre-selects order type `table`, and shows the table number read-only.
- If the flag is on and no table parameter is present, the type "table" is offered with a manual table number input.
- Admin: a simple page "Table links" (inside `@feature('core.table_ordering')`) that takes a number range and prints the links as QR codes for printing. Generate QR codes in the browser without a new PHP package; if a JS library is needed, stop and ask.
- Name and phone stay required as today.

## 6. Out of Scope

- No tables database table, no seat map, no "call waiter".
- No change to the order status flow for dine-in.
- No payment at table.

## 7. Repository Evidence

- `customer-spa/src/components/CheckoutModal.jsx:67-90,190-211,323-337`
- `config/system_features.php` (`core.table_ordering`)
- `resources/views/layouts/app.blade.php` (sidebar)

## 8. Implementation Requirements

- When the flag is off, a `?table=` parameter is ignored.
- Table number validation on the client mirrors the server rule (1–50 characters).

## 9. Suggested Implementation Approach

1. SPA URL parameter + checkout type.
2. Admin links page.
3. Manual test with the flag on and off.

## 10. Acceptance Criteria

- [ ] Opening `/spa/?table=7` and ordering creates an order with `order_type = table`, `table_number = 7`.
- [ ] With `FEATURE_TABLE_ORDERING=false` the same link orders as delivery/takeaway only.
- [ ] The admin page prints links for tables 1–20.

## 11. Required Tests

- Backend table order test exists from TASK-003. Add a feature test for the admin links page (flag on → 200, flag off → 403).

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None.

## 13. Dependencies

- Must be completed first: `TASK-008`
- Tasks that wait for this one: None.

## 14. Risks

- A customer can edit the table number in the URL. Acceptable for a first version; staff confirm at the table.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
