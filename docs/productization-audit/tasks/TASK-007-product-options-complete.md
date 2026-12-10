# TASK-007: Product options: admin picker, server validation, API fields

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Business | M | F-06, F-30 | TASK-003 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Make product options a complete standard feature: attach them to any product in the admin form, validate the customer's choice on the server, and return the chosen option and weight in the order API.

## 2. Business Context

Options (size, spice level, cutting type) are needed by most restaurants. Today they only half exist and are tied to the first customer's butchery use.

## 3. Current State

- Options and values are managed at `/admin/options`.
- The controller saves option values only for weight products: `app/Http/Controllers/Admin/ProductController.php:138,224`.
- The product forms have no field for options (`resources/views/admin/products/create.blade.php`, `edit.blade.php`).
- The order request accepts `items.*.option_name` as free text: `app/Http/Requests/StoreOrderRequest.php:45-47`; stored as-is: `app/Services/OrderService.php:488`.
- `app/Http/Resources/V1/OrderItemResource.php:17-27` returns neither `option_name` nor `weight_id`.
- `app/Http/Resources/V1/ProductResource.php:52` reads `category->display_name`, which does not exist on `Category` (it has `name`).

## 4. Problem Statement

Options cannot be assigned in the UI, are not validated, and are lost when an order is modified.

## 5. Scope

- Admin product create/edit: add a multi-select of option values grouped by option, inside `@feature('products.options')`.
- Controller: sync option values for every product, not only weight products.
- Server validation in `OrderService::buildItemsData`: when the product has options, each part of the submitted `option_name` must be a value that belongs to that product; a product without options must not receive one. Error message through a translation key.
- `OrderItemResource`: add `option_name`. Add `weight_id` by matching `weight_name` and `weight_value_kg` to the product's current weights, or null when no match.
- `ProductResource`: use `category->name`.

## 6. Out of Scope

- No price per option value.
- No required/optional or multi-choice rules per option.
- No bilingual option names.
- No SPA change (TASK-008).

## 7. Repository Evidence

- `app/Models/Product.php` (`optionValues()`)
- `customer-spa/src/components/ProductModal.jsx:52` (joins chosen values with `, `)
- `customer-spa/src/hooks/useCart.js:143-144`
- `tests/Feature/FeatureEnforcementTest.php`

## 8. Implementation Requirements

- The SPA sends one string with the chosen values joined by `", "`. The server must split on `,`, trim, and check each part. Keep this wire format; do not change the request shape.
- Existing orders keep their stored `option_name`; do not validate history.
- When `products.options` is off, behaviour stays as today (field prohibited / ignored).
- Adding fields to a JSON response is backward compatible. Do not rename or remove fields.

## 9. Suggested Implementation Approach

1. Controller and views first; check by saving a normal product with options.
2. Then validation in the service with tests.
3. Then the resources.

## 10. Acceptance Criteria

- [ ] A non-weight product can be saved with option values and the API product list returns them.
- [ ] An order with an option value that does not belong to the product is rejected with 422.
- [ ] `GET /api/v1/customer/orders` items include `option_name` and `weight_id`.
- [ ] `category.name` in the product API is no longer null.

## 11. Required Tests

- Extend `tests/Feature/Orders/PlaceOrderTest.php`: valid option, foreign option, option on product without options.
- Resource test for the new fields.
- Admin test: store and update product with options.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- No migration. Pivot table `product_option_values` already exists.

## 13. Dependencies

- Must be completed first: `TASK-003`
- Tasks that wait for this one: `TASK-008`

## 14. Risks

- The customer fork may already have an option picker with different field names. Check TASK-004 report if it exists; otherwise note it in the completion report.
- If a restaurant renamed an option value after the SPA cached the menu, a valid-looking order is rejected. The message must tell the customer to refresh the menu.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
