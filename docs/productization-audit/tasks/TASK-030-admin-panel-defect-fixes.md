# TASK-030: Admin panel defect fixes

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Admin panel | M | F-30, F-23 | TASK-002 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Fix the confirmed defects in the admin panel that affect daily use or leak data.

## 2. Business Context

Staff use this panel all day. Missing feedback messages and broken buttons make the product look unreliable in a demo.

## 3. Current State

- Flash messages printed into JavaScript with HTML escaping: `resources/views/layouts/app.blade.php:1050,1053`. The toast writes with `innerHTML` (`:1041`).
- Controllers build HTML into flash messages: `app/Http/Controllers/Admin/ConfigController.php:149`, product import errors in `app/Http/Controllers/Admin/ProductController.php`.
- Language delete posts `_method=DELETE` (`resources/views/admin/languages/index.blade.php:178`) but the route is POST `languages/destroy/{id}`.
- WhatsApp link assumes one country code and uses the profile phone: `resources/views/admin/orders/partials/whatsapp-notify.blade.php:9-24`; raw JSON output at `:132`.
- `window.features = @json(Feature::all())` is sent to guests: `resources/views/layouts/app.blade.php:272`.
- `manifest.json` linked but missing (`:119`); `public/favicon.ico` is empty.
- Config delete modal can never open (`resources/views/admin/configs/group.blade.php:403-446`).

## 4. Problem Statement

Several small confirmed defects.

## 5. Scope

- Flash toasts: output with `@json(...)`, and make `showToast` insert text safely (text node, with an explicit option for a list of lines). Controllers pass arrays of lines instead of `<br>` strings.
- First verify in a browser whether toasts show today; record the result in the report.
- Fix the language delete form (action URL and method match the route).
- WhatsApp link: use the phone stored on the order; build the international number from the `phone_country_code` setting, read through `SystemConfigService` with an empty default. The registry entry for this key belongs to `TASK-014`; here only read it (and create the row with an empty value if it is missing). Use `@json` for the messages.
- Send `window.features` only to authenticated users, and only the flags the admin UI needs.
- Remove the manifest link or add a minimal manifest; use the uploaded favicon setting if present, else remove the empty file reference.
- Remove the dead config delete modal.

## 6. Out of Scope

- No visual redesign.
- No move from CDN to local assets.
- Role checks in views are TASK-026. Currency is TASK-016. Texts are TASK-020.

## 7. Repository Evidence

- `resources/views/layouts/app.blade.php:1024-1060`
- `routes/web.php` (languages group)
- `app/Services/SystemConfigService.php`

## 8. Implementation Requirements

- Any message that contains file or user content must be escaped.
- Keep the duplicate-submit guard in the same script block working.
- If the country code setting is empty, show the number as stored and still build a link from digits only.

## 9. Suggested Implementation Approach

1. Reproduce each defect on the test database in a browser.
2. Fix one by one, smallest diff.
3. Add tests for what can be tested on the server (rendered HTML).

## 10. Acceptance Criteria

- [ ] After saving a product, a success toast is visible.
- [ ] Import with a bad row shows the error lines as text; a product name containing `<b>` is shown literally.
- [ ] Deleting a non-default language works.
- [ ] The login page HTML does not contain `permissions_system`.
- [ ] WhatsApp link uses the order phone and the configured country code.

## 11. Required Tests

- `tests/Feature/Admin/FlashMessageRenderingTest.php`, `LanguageDeleteTest.php`, `WhatsappLinkTest.php`, `GuestLayoutTest.php`.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- One optional settings row (`phone_country_code`) if not present.

## 13. Dependencies

- Must be completed first: `TASK-002`
- Tasks that wait for this one: None.

## 14. Risks

- The layout script is long; a syntax error breaks every admin page. Check the browser console on three different pages after the change.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
