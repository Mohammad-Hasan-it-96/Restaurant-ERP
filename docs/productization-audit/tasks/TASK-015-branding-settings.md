# TASK-015: Branding in settings: theme colors, page title, favicon

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Configuration | M | F-24 | TASK-014 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Let the restaurant admin set brand colors, the browser title and the favicon from the settings page, with no server access and no rebuild.

## 2. Business Context

Brand look is the first thing a new customer asks for. Today it needs `.env` edits and a cache command.

## 3. Current State

- Colors: `config/theme.php:23-25` from `THEME_*` env. Sent to the SPA in `PublicSettingsController` (`theme`) and applied by `customer-spa/src/utils/theme.js`.
- SPA title and favicon are fixed: `customer-spa/index.html:6-8`; `theme-color` fixed at `:7`. Title set from i18n in `customer-spa/src/App.jsx:48`.
- The admin layout already reads `config('theme.primary')` and `config('theme.primary_dark')` (`resources/views/layouts/app.blade.php:29-30`); its other colors are literal.

## 4. Problem Statement

Branding is developer-only.

## 5. Scope

- Registry settings: `theme_primary`, `theme_primary_dark`, `theme_primary_light` (color type with `#RRGGBB` rule), `site_favicon` (image).
- Resolution order: database setting → `config/theme.php` (env) → built-in default.
- Public settings API keeps returning `theme` with the same three keys, plus `favicon` URL.
- SPA: set `document.title` to the restaurant name in the active language, set the favicon link and `theme-color` meta at runtime.
- Settings page: color inputs with live preview swatch.

## 6. Out of Scope

- Do not change the admin panel look beyond reading the two primary colors from the new resolution order.
- Do not replace the many literal colors in `customer-spa/src/index.css`; only make sure the three variables drive the primary look.
- No font settings.

## 7. Repository Evidence

- `config/theme.php`
- `app/Http/Controllers/API/V1/PublicSettingsController.php`
- `customer-spa/src/utils/theme.js`
- `customer-spa/src/hooks/useRestaurantData.js`
- `app/Http/Controllers/InstallController.php:168` (writes `THEME_PRIMARY`)

## 8. Implementation Requirements

- Existing installs that set `THEME_PRIMARY` in `.env` must look the same after the update with no action.
- The installer should write the primary color to the database setting; keep writing the env key for compatibility.
- Favicon upload: same image rules as the logo.

## 9. Suggested Implementation Approach

1. Registry entries + a `SystemConfigService::theme()` method.
2. API payload.
3. SPA runtime title/favicon/meta.
4. Settings controls.

## 10. Acceptance Criteria

- [ ] Changing the primary color in settings changes the SPA color after reload, with no command run.
- [ ] Browser tab shows the restaurant name and uploaded icon.
- [ ] With no database values, the env values are used.

## 11. Required Tests

- `tests/Feature/Settings/ThemeSettingsTest.php`: resolution order; API payload shape unchanged.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- New optional rows in `system_configs`. No schema change.

## 13. Dependencies

- Must be completed first: `TASK-014`
- Tasks that wait for this one: None.

## 14. Risks

- The public settings response is cached by browsers for some minutes (`config/api.php` `http_cache_max_age`); say this in the help text.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
