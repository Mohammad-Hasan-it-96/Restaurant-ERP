# TASK-009: Per-order access token for customers without an account token

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Security | M | F-03 | TASK-003 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

A customer who placed an order must always be able to view, cancel and modify **that order**, even when the server did not return an account token.

## 2. Business Context

After the takeover fix, a returning customer on a new device can order but cannot cancel or see the order. That creates phone calls and unwanted deliveries.

## 3. Current State

- Account token issued only for a brand-new phone: `app/Services/OrderService.php:96-136`.
- Show, cancel, modify need the account token and compare `order.customer_id`: `app/Http/Controllers/API/V1/OrderController.php` (`show`, `cancel`, `modify`).
- The SPA stores each order response in `localStorage` (`my_orders_data`).

## 4. Problem Statement

No credential exists for an order placed under an already-registered phone.

## 5. Scope

- Migration: `orders.access_token_hash` (char 64, nullable, indexed).
- On create and on modify: generate a random token, store its SHA-256 hash, return the plain value once as `order_token` in the response.
- In `show`, `cancel`, `modify`: allow access when the Bearer account token owns the order **or** the header `X-Order-Token` matches the order's hash. Keep the 404 answer for no access.
- SPA: store `order_token` with the order, send it in `X-Order-Token` for cancel / modify / single-order refresh, and show locally stored orders in "My orders" when there is no account token.

## 6. Out of Scope

- No OTP or SMS.
- Do not return the account token for an existing phone (that would reopen the takeover bug).
- Do not expose order lists by phone.

## 7. Repository Evidence

- `app/Models/Customer.php` (`hashToken`, pattern to copy)
- `app/Http/Middleware/ResolveCustomerByToken.php`
- `customer-spa/src/api/client.js:7-9`
- `customer-spa/src/utils/myOrders.js`
- `tests/Feature/OrderIdentityHardeningTest.php`

## 8. Implementation Requirements

- Compare hashes with `hash_equals`.
- Old orders have no token: they keep working with the account token only.
- The order token must not appear in logs or in `activity_logs`.
- The throttle for the token route group currently keys on the customer; requests with only an order token fall back to the IP bucket. Keep that.

## 9. Suggested Implementation Approach

1. Migration and model helper `Order::issueAccessToken()`.
2. A small private method in the controller: `authorizeOrderAccess($order, $request)`.
3. Tests.
4. SPA storage and header.

## 10. Acceptance Criteria

- [ ] Order placed with an existing phone and no Bearer token returns `order_token` and no `customer_token`.
- [ ] With that token: show returns 200, cancel works while pending. With a wrong token: 404.
- [ ] Existing ops-branch identity tests still pass.

## 11. Required Tests

- `tests/Feature/Orders/OrderAccessTokenTest.php`: grant, deny, old order without token, modify issues a new token for the new order.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- One additive nullable column. Reversible. No backfill.

## 13. Dependencies

- Must be completed first: `TASK-003`
- Tasks that wait for this one: None.

## 14. Risks

- Someone who orders under another person's phone can manage only the order they placed themselves. This is acceptable and intended.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
