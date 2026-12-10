# Executive Summary

Audit date: 2026-12-10. Baseline: `main` + the unmerged branch `feature/ops-systems` (the "merged tree").
See `00_README.md` for why this baseline was used.

## Overall result

The project is a **working single-restaurant ordering system with a good start on reuse, but it is not yet a sellable product.**

| Area | State today (merged tree) | Ready to sell? |
|---|---|---|
| Core ordering (menu, cart, order, status flow) | Works by code reading. Prices are computed on the server. | Mostly |
| Security | Good after the ops branch. `main` alone is **not safe**. | Yes, after the merge |
| Configuration without code | Partly: names, logo, currency, hours, flags. Unsafe raw editor. Key rules are fixed in code. | No |
| Business rules (delivery fee, tax, minimum, payment) | One customer's way of working is built in. | No |
| Installation | Wizard exists. No server guide. | Partly |
| Upgrade of existing installs | No procedure. | No |
| Tests | Good for flags and hardening. None for the money path. Tests wipe the real database. | No |
| Code base control | Three diverged versions. | No |

Maturity in one line: **late prototype / early product, about 60% of the way to a reusable version 1.**

## The five most important problems

1. **Three versions of the code (`F-01`).** `main`, an unmerged branch with the security and installer work,
   and the customer's own repository with newer features. `main` alone has open registration, missing role checks
   and a customer-account takeover bug. The fixes exist but are not merged.
2. **Running the tests deletes the database (`F-02`).** Tests use the same database as the app. This blocks all safe work.
3. **Business rules are those of the first customer (`F-08`, `F-06`, `F-19`, `F-20`).** Staff type the delivery price
   after the order. Options work only for weight products and cannot be attached in the admin form. Payment is cash only.
   No tax, service charge or minimum order.
4. **Settings are a raw key/value editor (`F-09`, `F-10`).** Opening hours are edited as JSON; a typo opens the restaurant
   24 hours. The currency setting is ignored in the admin panel.
5. **No upgrade path and no documentation (`F-11`, `F-12`).** New settings never reach installed customers. Nothing explains
   how to install, upgrade or restore.

Also important and confirmed: wrong orders from the cart when option names are Arabic (`F-07`); deleting a staff user
deletes that user's products (`F-04`); push notifications fail when config is cached (`F-05`); a returning customer on a new
device cannot cancel or see their order (`F-03`); 96 open dependency advisories (`F-13`); admin feedback messages are
probably never shown (`F-30`).

## What is already good

- Server-side pricing and price snapshots on order items.
- One feature-flag resolver, used in backend, admin views and the customer app.
- Central logging with request IDs; activity log; health checks; backups (ops branch).
- Installer wizard, version file, currency and theme settings (ops branch).
- Clean separation between admin session and customer API.
- The earlier audit on the ops branch (`ARCHITECTURE_ROADMAP.md`) is useful but partly outdated: later commits on the same
  branch already fixed some of its points (seeded admin password, backup password). This audit confirms most of the rest and
  adds the customer-app, business-rule and code-divergence findings.

## Recommended direction

1. **Keep one installation and one database per restaurant.** Do not build multi-tenancy now (reasons in `04_PRODUCTIZATION_STRATEGY.md`).
2. **Make `main` the single core.** Merge the ops branch. Then list what the customer fork has and decide item by item.
3. **Make testing safe, then lock the money path with tests,** before changing behaviour.
4. **Turn fixed rules into settings with safe defaults.** Every new setting defaults to today's behaviour, so the existing
   customer sees no change after an upgrade.
5. **Add the missing product envelope:** upgrade command, install and operations guides, release process.

## Size of the work

30 tasks: 3 × P0, 13 × P1, 11 × P2, 3 × P3. Rough total: 30 to 40 focused working days.
The P0 and P1 tasks (16 tasks) give a version that can be installed for a second restaurant with configuration only,
for restaurants whose needs match delivery / takeaway with offline payment.

## Decisions the owner must make

| Decision | Needed for | Recommended |
|---|---|---|
| Which version is the base | `TASK-001` | Decided 2026-12-10: `main` + ops branch |
| Push the merge and tag to GitHub | `TASK-001` | Yes, after review |
| Which customer-fork features become standard | `TASK-004` | Decide from the report |
| Keep committing the built customer app, or build on the server | `TASK-025` | Keep committing, rebuild at release |
| Remove the unused server cart API | `TASK-028` | Remove if the fork does not use it |
| Role matrix wording (owner / manager / staff) | `TASK-026` | Confirm before implementation |
