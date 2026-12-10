# Task Index

Total tasks: **30**. By priority: P0: 3, P1: 13, P2: 11, P3: 3.

Size: S = up to half a day, M = about one day, L = two to three days (for a focused coding session with review).

"Independent" means: can start with no other task finished. Only `TASK-001` is fully independent, because every task needs the merged code,
and almost every task needs the safe test setup from `TASK-002`.

| ID | Title | Priority | Category | Depends on | Size | Independent | File | Status |
|---|---|---|---|---|---|---|---|---|
| TASK-001 | Merge the ops branch into main and tag the baseline | P0 | Release | — | M | Yes | `tasks/TASK-001-merge-ops-branch.md` | done 2026-12-10 |
| TASK-002 | Isolated test database and working model factories | P0 | QA | TASK-001 | M | After deps | `tasks/TASK-002-isolated-test-database.md` | |
| TASK-003 | Baseline tests for the ordering workflow | P1 | QA | TASK-002 | M | After deps | `tasks/TASK-003-baseline-order-workflow-tests.md` | |
| TASK-004 | Customer fork reconciliation report | P0 | Release | TASK-001 | M | After deps | `tasks/TASK-004-customer-fork-reconciliation-report.md` | |
| TASK-005 | Stop product loss when a staff user is deleted; protect the last admin | P1 | Data | TASK-002 | S | After deps | `tasks/TASK-005-protect-products-on-user-delete.md` | |
| TASK-006 | Fix push notification configuration and retry behaviour | P1 | Integration | TASK-002 | S | After deps | `tasks/TASK-006-fix-push-notification-config.md` | |
| TASK-007 | Product options: admin picker, server validation, API fields | P1 | Business | TASK-003 | M | After deps | `tasks/TASK-007-product-options-complete.md` | |
| TASK-008 | Customer app: fix cart key for non-Latin options and the modify-order flow | P1 | Customer app | TASK-007 | S | After deps | `tasks/TASK-008-spa-cart-key-and-modify-flow.md` | |
| TASK-009 | Per-order access token for customers without an account token | P1 | Security | TASK-003 | M | After deps | `tasks/TASK-009-per-order-access-token.md` | |
| TASK-010 | Protect order status changes against simultaneous actions | P2 | Data | TASK-003 | S | After deps | `tasks/TASK-010-lock-order-status-changes.md` | |
| TASK-011 | Schema hardening migration | P2 | Data | TASK-002 | S | After deps | `tasks/TASK-011-schema-hardening.md` | |
| TASK-012 | Dependency security update and removal of unused packages | P1 | Security | TASK-003 | M | After deps | `tasks/TASK-012-dependency-security-update.md` | |
| TASK-013 | Trusted proxies and safe redirects | P2 | Security | TASK-002 | S | After deps | `tasks/TASK-013-trusted-proxies-and-safe-redirects.md` | |
| TASK-014 | Typed settings registry and a validated settings page | P1 | Configuration | TASK-003 | L | After deps | `tasks/TASK-014-typed-settings-registry.md` | |
| TASK-015 | Branding in settings: theme colors, page title, favicon | P2 | Configuration | TASK-014 | M | After deps | `tasks/TASK-015-branding-settings.md` | |
| TASK-016 | Use the currency setting in every admin view and the invoice | P1 | Configuration | TASK-002 | S | After deps | `tasks/TASK-016-currency-formatting-in-admin.md` | |
| TASK-017 | Delivery fee modes and delivery zone selection | P1 | Business | TASK-003, TASK-014 | L | After deps | `tasks/TASK-017-delivery-fee-modes.md` | |
| TASK-018 | Order totals calculator with minimum order, tax and service charge settings | P2 | Business | TASK-017 | M | After deps | `tasks/TASK-018-order-totals-calculator.md` | |
| TASK-019 | Configurable offline payment methods | P2 | Business | TASK-014 | M | After deps | `tasks/TASK-019-configurable-payment-methods.md` | |
| TASK-020 | Move hardcoded Arabic and English texts to translation files | P2 | Configuration | TASK-002 | M | After deps | `tasks/TASK-020-localize-hardcoded-texts.md` | |
| TASK-021 | Customer app: closed state, overnight hours and order status refresh | P2 | Customer app | TASK-008 | M | After deps | `tasks/TASK-021-spa-opening-hours-and-order-refresh.md` | |
| TASK-022 | Customer app: table ordering with a table link | P2 | Customer app | TASK-008 | M | After deps | `tasks/TASK-022-spa-table-ordering.md` | |
| TASK-023 | `app:upgrade` command for existing installations | P1 | Operations | TASK-014 | M | After deps | `tasks/TASK-023-upgrade-command.md` | |
| TASK-024 | Installation, deployment, upgrade and restore documentation | P1 | Operations | TASK-023 | M | After deps | `tasks/TASK-024-install-deploy-upgrade-docs.md` | |
| TASK-025 | Release process and repository cleanup | P2 | Release | TASK-001 | M | After deps | `tasks/TASK-025-release-process-and-repo-cleanup.md` | |
| TASK-026 | Role matrix cleanup | P2 | Security | TASK-003 | S | After deps | `tasks/TASK-026-role-matrix-cleanup.md` | |
| TASK-027 | Reduce per-request queries for languages and settings | P3 | Performance | TASK-003 | S | After deps | `tasks/TASK-027-cache-languages-and-settings.md` | |
| TASK-028 | Remove dead code and the unused fallback storefront | P3 | Maintainability | TASK-003, TASK-008 | S | After deps | `tasks/TASK-028-remove-dead-code.md` | |
| TASK-029 | Customer app: web push client (port from the customer fork) | P3 | Integration | TASK-004, TASK-006, TASK-014 | M | After deps | `tasks/TASK-029-spa-web-push-client.md` | |
| TASK-030 | Admin panel defect fixes | P1 | Admin panel | TASK-002 | M | After deps | `tasks/TASK-030-admin-panel-defect-fixes.md` | |

## Dependency rules

- There are no circular dependencies (checked by script when these files were generated).
- "Depends on" lists direct dependencies only. A task also needs everything its dependencies need.
- Update the Status column by hand when a task is finished (for example `done 2026-12-20`).
