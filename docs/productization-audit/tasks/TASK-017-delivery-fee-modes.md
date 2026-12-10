# TASK-017: Delivery fee modes and delivery zone selection

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Business | L | F-08 | TASK-003, TASK-014 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Make delivery pricing a setting with four modes: `manual` (today), `zone`, `fixed`, `free`. In non-manual modes the customer sees the fee and the full total before ordering.

## 2. Business Context

"Staff types the price after the order" is one restaurant's habit. Most restaurants need a known fee at checkout. This is the largest business-rule gap for resale.

## 3. Current State

- Order saved with `total = subtotal`: `app/Services/OrderService.php:206` (create), `:384` (modify).
- Fee typed at accept; must be ≥ 1: `app/Http/Controllers/Admin/OrderController.php:94-125,169-178`.
- Zones exist (`delivery_zones`, `/api/v1/delivery-zones`) but the SPA never uses them (`customer-spa/src/components/CheckoutModal.jsx:67`). No zone is stored on orders.
- `estimated_delivery_fee` is accepted from the client as a hint (`app/Http/Requests/StoreOrderRequest.php:70`).

## 4. Problem Statement

Delivery pricing is fixed to one manual workflow.

## 5. Scope

- Settings (registry): `delivery_fee_mode` (select, default `manual`), `delivery_fixed_fee` (decimal).
- Migration: `orders.delivery_zone_id` (nullable FK, null on delete) and `orders.delivery_zone_name` (snapshot).
- API: accept `delivery_zone_id` for delivery orders; required when mode is `zone`. Expose the mode and fixed fee in public settings.
- Server: in `zone`, `fixed`, `free` modes compute `delivery_fee` at order time and set `total = subtotal + fee`. Ignore any fee sent by the client.
- Admin accept: in `manual` mode unchanged. In other modes the fee is pre-filled and accept needs no input; admin may still edit it while accepted (existing rule). Allow 0.
- SPA checkout: zone select (when mode is `zone`), a fee line and a total line (in non-manual modes), or the existing delivery note (manual).
- Admin order page and invoice show the zone name.

## 6. Out of Scope

- No distance or map-based pricing.
- No free-delivery threshold (later, with TASK-018).
- No driver management.
- Do not remove `estimated_delivery_fee`.

## 7. Repository Evidence

- `app/Models/DeliveryZone.php`
- `app/Http/Resources/V1/DeliveryZoneResource.php`
- `app/Http/Resources/V1/OrderResource.php`
- `resources/views/admin/orders/partials/modals.blade.php`
- `customer-spa/src/components/CheckoutModal.jsx:190-222,427`
- `customer-spa/src/i18n.js` (unused keys `deliveryZone`, `selectZone`, `noZones`)

## 8. Implementation Requirements

- Default mode `manual` keeps every existing installation behaving exactly as today.
- The zone fee is read from the database on the server at order time and stored on the order; later zone price changes do not alter old orders.
- Inactive or unknown zone → 422.
- Modify-order follows the same rules.
- New response fields only; no field removed or renamed.

## 9. Suggested Implementation Approach

1. Settings + migration + model fillable.
2. Service: a private `resolveDeliveryFee($data)` used by create and modify.
3. Request rules.
4. Admin accept flow per mode.
5. SPA.
6. Tests for each mode.

## 10. Acceptance Criteria

- [ ] Mode `manual`: all TASK-003 tests pass unchanged.
- [ ] Mode `zone`: order without zone is rejected; with a zone the saved `delivery_fee` equals the zone fee and `total = subtotal + fee`; a client-sent fee is ignored.
- [ ] Mode `fixed`: fee equals the setting. Mode `free`: fee 0 and accept works.
- [ ] SPA shows fee and total before submit in non-manual modes.

## 11. Required Tests

- `tests/Feature/Orders/DeliveryFeeModesTest.php` (four modes, modify, inactive zone, accept behaviour).

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- Two additive nullable columns on `orders`. Reversible.
- Old orders have no zone; views must handle null.

## 13. Dependencies

- Must be completed first: `TASK-003`, `TASK-014`
- Why more than one: `TASK-003` gives the tests that prove the default `manual` mode still behaves as before. `TASK-014` gives the settings registry where the new mode and fixed-fee settings are defined and validated.
- Tasks that wait for this one: `TASK-018`

## 14. Risks

- Reports sum `delivery_fee`; values now exist before acceptance. Reports filter by status, so totals for completed orders are unchanged; verify.
- The customer fork may have changed checkout; see the TASK-004 report if available.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
