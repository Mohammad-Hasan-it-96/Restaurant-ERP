# TASK-021: Customer app: closed state, overnight hours and order status refresh

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Customer app | M | F-16 | TASK-008 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

The customer app must stop a customer early when the restaurant is closed, offer correct time slots for hours that pass midnight, and show current order status.

## 2. Business Context

Customers fill a whole form and are rejected at the end, or see an old status and call the restaurant.

## 3. Current State

- `is_open_now` only drives a badge (`customer-spa/src/components/Header.jsx:22`).
- Slot logic compares `"HH:MM"` strings and uses the browser clock (`CheckoutModal.jsx:39-65`).
- "My orders" loads once and hides errors (`MyOrders.jsx:297-304`).
- With no order type enabled the form submits `delivery` (`CheckoutModal.jsx:87`).
- Missing settings mean every feature is on (`utils/features.js:19`).

## 4. Problem Statement

The UI does not reflect server rules.

## 5. Scope

- When closed and scheduled delivery is not possible: show the closed message on the cart/checkout button and block checkout. Add `order_closed_message` to the public settings payload.
- Rewrite slot calculation with minutes-since-midnight and support for closing after midnight. Use a server time value: add `server_time` (ISO with offset) and `timezone` to public settings.
- "My orders": refresh on open, a manual refresh button, and automatic refresh every 30 seconds while an order is pending/accepted/ready and the page is visible. Show an error line when loading fails.
- No enabled order type → show "ordering unavailable" instead of the form.
- When the settings request fails → show a retry screen instead of assuming all features are on.
- Remove the old statuses `preparing`, `cancelled`, `cancelled_by_admin` from SPA maps only if the API can no longer return them (it cannot after migration `2026_06_17_000000`).

## 6. Out of Scope

- No websockets or push.
- No multi-day scheduling.
- No redesign.

## 7. Repository Evidence

- `app/Http/Controllers/API/V1/PublicSettingsController.php`
- `app/Services/SystemConfigService.php:236-285`
- `customer-spa/src/components/HeroStrip.jsx:30-33`
- `customer-spa/src/hooks/useRestaurantData.js`

## 8. Implementation Requirements

- The server stays the authority; the SPA check is for comfort only.
- The public settings response is cached by the browser (`cache.headers`); `server_time` and `is_open_now` would become stale. Exclude the settings route from the cache header or use a short max-age for it.
- Adding fields to the payload is backward compatible.

## 9. Suggested Implementation Approach

1. Backend payload fields + cache decision.
2. Pure functions for slot math in `customer-spa/src/utils/hours.js`.
3. Wire UI.
4. Polling with `document.visibilityState`.

## 10. Acceptance Criteria

- [ ] Hours 18:00–02:00: at 23:30 restaurant time, scheduled slots until 02:00 are offered.
- [ ] Closed restaurant: checkout cannot be opened; message shown.
- [ ] A status change by staff appears in "My orders" within about 30 seconds without reload.

## 11. Required Tests

- Backend: payload test for the new fields. SPA: list manual checks in the report.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None.

## 13. Dependencies

- Must be completed first: `TASK-008`
- Tasks that wait for this one: None.

## 14. Risks

- Polling adds requests; limits are per customer token (60/min), far above 2/min.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
