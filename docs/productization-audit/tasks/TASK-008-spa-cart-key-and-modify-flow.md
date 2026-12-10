# TASK-008: Customer app: fix cart key for non-Latin options and the modify-order flow

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Customer app | S | F-07, F-17 | TASK-007 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Two different options must always be two cart lines. Leaving "modify order" must not leave a cart that creates a duplicate order.

## 2. Business Context

Wrong items reach the kitchen today when option names are Arabic. Duplicate orders cost food and trust.

## 3. Current State

- `customer-spa/src/hooks/useCart.js:13`: `optionName.replace(/[^\w]/g, '_')` turns every Arabic letter into `_`.
- `customer-spa/src/App.jsx:148`: modify replaces the cart with the old order's items. `App.jsx:268`: closing checkout clears modify mode but keeps that cart.
- `useCart.js:143-144` expects `weight_id` and `option_name` on order items (available after TASK-007).

## 4. Problem Statement

Cart key collision; modify state leaks into a normal order.

## 5. Scope

- Build the cart key from the exact option string (for example `encodeURIComponent(optionName)`), not from a stripped version.
- When modify mode starts, keep the previous cart in memory; when modify is cancelled or finished, restore it.
- While in modify mode, show a clear banner with the order number and a "cancel modification" button.
- Bump the localStorage cart key version (`restaurant_cart_v1` → `v2`) so old keys do not mix.

## 6. Out of Scope

- No redesign.
- No change to the API.
- Do not commit a new build of `public/spa/` unless the owner asks (see TASK-025).

## 7. Repository Evidence

- `customer-spa/src/hooks/useCart.js:3,8-16,90-94,139-161`
- `customer-spa/src/App.jsx:144-152,264-270`
- `customer-spa/src/components/CheckoutModal.jsx:213-217`

## 8. Implementation Requirements

- Texts for the banner go into `customer-spa/src/i18n.js` in both languages.
- An item loaded from an order without `weight_id` for a weight product must be shown as "needs re-selection" instead of being sent.

## 9. Suggested Implementation Approach

1. Fix `makeCartKey`.
2. Add saved-cart state to `useCart` (`beginModify(items)`, `endModify()`).
3. Wire `App.jsx`.
4. Manual check in `npm run dev` with two Arabic options of equal length.

## 10. Acceptance Criteria

- [ ] Adding the same product with options `ناعم` and `خشن` gives two lines.
- [ ] Start modify → close checkout → the cart shows the items from before modify, and a new checkout posts to `/orders` with those items only.
- [ ] `npm run build` succeeds.

## 11. Required Tests

- The SPA has no test runner. Add a tiny pure function test only if a runner is added by the owner; otherwise list the manual checks performed in the completion report.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None. Old carts in customers' browsers are dropped once (new storage key).

## 13. Dependencies

- Must be completed first: `TASK-007`
- Tasks that wait for this one: `TASK-021`, `TASK-022`, `TASK-028`

## 14. Risks

- Customers lose a saved cart once after the update. Acceptable.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
