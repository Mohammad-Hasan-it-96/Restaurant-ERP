# TASK-028: Remove dead code and the unused fallback storefront

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P3 | Maintainability | S | F-29, F-30 | TASK-003, TASK-008 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Delete code that no page or client uses, so future work does not have to consider it.

## 2. Business Context

Less code to maintain and audit. Removes a second storefront that ignores feature flags.

## 3. Current State

- Server cart API (`routes/api.php` cart group, `app/Http/Controllers/API/V1/CartController.php`, `app/Services/CartService.php`) is not called by the SPA.
- `resources/views/public/home.blade.php` (about 1,600 lines) and `public/css/customer-home.css` are shown only when the SPA build is missing (`app/Http/Controllers/Public/HomeController.php`).
- Unused: `resources/views/welcome.blade.php`, `customer-spa/src/components/OrderHistory.jsx`, `app/Helpers/ConfigHelper.php`, `BaseController::sendResponse/sendError`, `SystemConfigService::getPublicSettings`, unused icons and i18n keys in the SPA, the `auth:api` token guard in `config/auth.php`.
- Unused front-end tooling for the admin: `resources/js`, `resources/css`, root `vite.config.js`, root `package.json` (only `welcome.blade.php` uses `@vite`).

## 4. Problem Statement

Dead code and a duplicate storefront.

## 5. Scope

- Before each removal: `grep` the whole repo for references and list the result in the report.
- Remove the items above that have no references.
- Replace the fallback storefront with a small page: "The customer app is not built. Run the build step." (translated).
- For the cart API: **ask the owner first.** It is a public API; the customer fork or another client may use it. If kept, add one line to `CLAUDE.md` saying it is unused by the SPA.

## 6. Out of Scope

- Do not remove legacy product columns (`name`, `details`, `quantity`, `user_id`).
- Do not remove any migration.
- Do not touch `composer.json` scripts or the `dev` script unless the root Vite setup is removed with the owner's agreement.

## 7. Repository Evidence

- `docs/productization-audit/02_SYSTEM_MAP.md` section 11
- `customer-spa/src` (no `cart/` call)

## 8. Implementation Requirements

- One commit per removed area, so each can be reverted alone.
- Full test suite and an SPA build must pass after the removals.

## 9. Suggested Implementation Approach

1. Reference check → remove → run tests, per area.

## 10. Acceptance Criteria

- [ ] Every removed file is listed with the grep that proved it unused.
- [ ] Tests pass; `npm run build` in `customer-spa/` passes.
- [ ] `/` without an SPA build shows the short notice page.

## 11. Required Tests

- Feature test: `/` returns the notice when `public/spa/index.html` is absent (use a temporary public path in the test).

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None.

## 13. Dependencies

- Must be completed first: `TASK-003`, `TASK-008`
- Why more than one: `TASK-003` gives the tests that show nothing in the order path used the removed code. `TASK-008` changes the customer app cart and modify code; removing unused SPA files before it would create merge conflicts.
- Tasks that wait for this one: None.

## 14. Risks

- Removing the root Vite setup breaks `composer run dev` (it starts `npm run dev`). Adjust the script in the same commit or leave the setup.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
