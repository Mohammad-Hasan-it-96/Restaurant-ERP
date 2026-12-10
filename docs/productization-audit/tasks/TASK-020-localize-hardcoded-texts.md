# TASK-020: Move hardcoded Arabic and English texts to translation files

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Configuration | M | F-15, F-30 | TASK-002 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

No user-visible text in PHP code or Blade views is hardcoded in one language.

## 2. Business Context

The panel and API mix Arabic and English regardless of the chosen language. That looks unfinished to a buyer and blocks any non-Arabic market.

## 3. Current State

- `app/Http/Requests/StoreOrderRequest.php:89-110`: Arabic validation messages for all locales.
- `app/Http/Controllers/Admin/OptionController.php:56,113,121`: Arabic flash texts.
- English-only flash texts in `app/Http/Controllers/API/UserController.php`, `API/LanguageController.php`, `AuthController.php`, `AdminMiddleware.php`, `ModeratorMiddleware.php`, `API/V1/CustomerController.php`.
- About 80 hardcoded Arabic lines in views, mostly `resources/views/admin/options/*.blade.php`, `admin/configs/group.blade.php`, `layouts/app.blade.php`, `admin/orders/index.blade.php:35-42`.
- Keys used but missing in both languages: `update`, `english`, `Login`, `Admin`, `Moderator`, `User`.
- `resources/lang/ar/validation.php` is mostly English text.

## 4. Problem Statement

Texts bypass the translation system.

## 5. Scope

- Replace the listed hardcoded strings with `__('app.key')` and add the keys to `resources/lang/ar/app.php` and `resources/lang/en/app.php`.
- Add the missing keys. Make both language files have the same key set.
- Translate `resources/lang/ar/validation.php` messages that the order and settings forms can produce.
- Units: add keys for `kg` and use them in views.

## 6. Out of Scope

- Do not convert existing `Helpers::translate()` calls to `__()` (too large, no benefit).
- Do not touch `customer-spa/src/i18n.js`.
- Push notification texts are handled in TASK-006.
- Do not add a translation editor UI.

## 7. Repository Evidence

- `app/Helpers/Helpers.php` (`translate`)
- `resources/lang/ar/app.php`, `resources/lang/en/app.php`

## 8. Implementation Requirements

- Keep the Arabic wording that exists today as the Arabic translation.
- Key names: lowercase snake case.
- Add a test that compares the key sets of both `app.php` files.

## 9. Suggested Implementation Approach

1. `grep -rnP "[\x{0600}-\x{06FF}]" app resources/views` to list Arabic literals.
2. Work file by file.
3. Add the key-parity test last.

## 10. Acceptance Criteria

- [ ] The grep above returns no line in `app/` and only non-text lines (if any) in views, each listed in the report.
- [ ] Key-parity test passes.
- [ ] Order validation errors appear in English when `Accept-Language: en`.

## 11. Required Tests

- `tests/Unit/TranslationParityTest.php`; one feature test for an English validation message.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None.

## 13. Dependencies

- Must be completed first: `TASK-002`
- Tasks that wait for this one: None.

## 14. Risks

- Views are large; a mistyped key shows the raw key. The `translation.missing` log warning helps to find them.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
