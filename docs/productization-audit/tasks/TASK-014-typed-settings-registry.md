# TASK-014: Typed settings registry and a validated settings page

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Configuration | L | F-09 | TASK-003 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Replace the raw key/value editor with a settings page built from one registry in code that knows each setting's type, default, validation and label.

## 2. Business Context

This is the core of "configure, do not develop". A restaurant owner must be able to change hours, texts and rules safely, without JSON and without support.

## 3. Current State

- `/admin/configs` loops over database rows (`resources/views/admin/configs/group.blade.php:107`).
- Validation: two numeric keys and a length limit (`app/Http/Controllers/Admin/ConfigController.php:13-19`).
- Opening hours and rejection reasons are raw JSON; invalid JSON means "open 24 hours" (`app/Models/SystemConfig.php:54-65`, `app/Services/SystemConfigService.php:248`).
- Any key can be added or deleted (`ConfigController.php` `store`, `destroy`).
- Labels come from `Helpers::translate($config->key, …)` called with 4 arguments while the helper takes 3 (`group.blade.php:110-111`, `app/Helpers/Helpers.php:36`).

## 4. Problem Statement

No schema for settings. Unsafe editing.

## 5. Scope

- `config/settings_registry.php`: for each known key: `group`, `type` (`text`, `textarea`, `bool`, `int`, `decimal`, `select`, `image`, `opening_hours`, `string_list`), `default`, `rules`, `label` and `help` translation keys, `public` (exposed to the SPA or not).
- Register every key that exists today: names, phone, WhatsApp, logo, currency (4 keys), `is_accepting_orders`, `customer_cancel_before_minutes`, `order_closed_message`, `delivery_note`, `opening_hours`, `rejection_reasons`. Register `phone_country_code` (text, digits only, default empty); if `TASK-030` already created that row, reuse it.
- New settings page grouped by tabs (Identity, Ordering, Hours, Texts, Currency), rendered from the registry, validated on save with the registry rules.
- Opening hours control: one row per weekday with open switch and two time inputs; saved as the same JSON shape as today.
- Rejection reasons control: add/remove text rows; saved as the same JSON list.
- `SystemConfigService` typed getters fall back to the registry default when the row is missing.
- Keys in the database that are not in the registry stay visible on an "Advanced" tab (read and edit as text, admin only). Registered keys cannot be deleted.
- Invalid stored `opening_hours` must be treated as "closed" and logged as an error, not as "open".

## 6. Out of Scope

- Do not move feature flags or theme to the database here (TASK-015 handles theme; flags stay in env on purpose).
- Do not rename existing keys.
- Do not change the public settings API shape.

## 7. Repository Evidence

- `app/Http/Controllers/Admin/ConfigController.php`
- `resources/views/admin/configs/index.blade.php`, `group.blade.php`
- `app/Services/SystemConfigService.php`
- `database/seeders/SystemConfigSeeder.php`
- `app/Http/Controllers/API/V1/PublicSettingsController.php`

## 8. Implementation Requirements

- Stored formats must not change: existing rows must load into the new controls without conversion.
- Every save goes through the model so cache invalidation (model events) keeps working.
- Log changes with `activity()->log('settings.updated', …)` as today.
- All labels and help texts in both `resources/lang/ar/app.php` and `resources/lang/en/app.php`.
- Week start day must not be hardcoded to Saturday in the view; order days from a registry value.

## 9. Suggested Implementation Approach

1. Registry file and a small `App\Support\Settings` class (`definition($key)`, `groups()`, `rulesFor($group)`).
2. Getter fallback to defaults + tests.
3. New controller actions and views; keep old routes working by redirecting to the new page.
4. The "closed on invalid hours" rule with tests.

## 10. Acceptance Criteria

- [ ] Saving `currency_decimals = abc` or a closing time in a wrong format is rejected with a field error.
- [ ] Opening hours can be changed without seeing JSON; the stored JSON has the same shape as before.
- [ ] Deleting `opening_hours` is not possible from the UI.
- [ ] With the `opening_hours` row set to `{bad json`, ordering is refused and an error is logged.
- [ ] Old unknown keys remain editable on the Advanced tab.

## 11. Required Tests

- `tests/Feature/Settings/SettingsPageTest.php` (render, validation per type, save, role check).
- `tests/Unit/SettingsRegistryTest.php` (every seeded key is registered; defaults valid against own rules).
- Opening-hours fallback test.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- No schema change. No data conversion.
- Behaviour change: invalid opening-hours JSON now means closed. Mention in `CHANGELOG.md` as an upgrade note.

## 13. Dependencies

- Must be completed first: `TASK-003`
- Tasks that wait for this one: `TASK-015`, `TASK-017`, `TASK-019`, `TASK-023`, `TASK-029`

## 14. Risks

- The largest task. If it grows, deliver registry + getters + validation first and the new controls second, and say so in the report.
- The customer's current JSON may contain keys the new control does not show; preserve unknown keys when saving.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
