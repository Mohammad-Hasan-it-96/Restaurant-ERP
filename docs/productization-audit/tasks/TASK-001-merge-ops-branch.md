# TASK-001: Merge the ops branch into main and tag the baseline

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P0 | Release | M | F-01 | — |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Bring the 17 commits of `origin/feature/ops-systems` into `main`, so that `main` becomes the single base of the product. Tag the result `v1.0.0`.

## 2. Business Context

`main` today has open registration, missing role checks and a customer-account takeover bug. The fixes already exist on the ops branch. Until they are merged, the product has no safe base and every other task would be written against the wrong code.

## 3. Current State

- `main` and `origin/feature/ops-systems` split at commit `d0eb8ce`.
- `main` has 6 newer commits (workflow files only: `AGENTS.md`, `TASKS.md`, `stacks/`, `.agent/`).
- The ops branch has 17 newer commits (171 files).
- A read-only merge test (`git merge-tree --write-tree main origin/feature/ops-systems`) reported no conflicts on 2026-12-10.

## 4. Problem Statement

The secure and configurable version of the code is not in `main`.

## 5. Scope

- Create a local branch from `main` (for example `merge/ops-systems`).
- Merge `origin/feature/ops-systems` into it with a merge commit (no squash, keep history).
- Run `composer install` (the branch adds `spatie/laravel-backup`).
- Check that the app boots: `php artisan route:list` and `php artisan config:show version` run without error.
- Check that `CHANGELOG.md` (added by the ops branch) exists after the merge and has the `1.0.0` entry.
- Create the annotated tag `v1.0.0` locally.

## 6. Out of Scope

- Do not push, and do not merge into `main`, without the owner saying so. Stop and ask.
- Do not run `php artisan migrate` or `php artisan test` (see TASK-002).
- Do not fix anything found during the merge. Write it in the completion report.
- Do not touch the customer fork.

## 7. Repository Evidence

- `git log main..origin/feature/ops-systems --oneline` (17 commits)
- `routes/web.php:25-26` [main] (open registration)
- `app/Services/OrderService.php:82-86` [main] (token returned for any existing phone)
- `docs/productization-audit/03_COMPREHENSIVE_AUDIT.md` section 1

## 8. Implementation Requirements

- Known state on 2026-12-10: `CLAUDE.md` has an uncommitted edit and `docs/` is untracked. The ops branch also changes `CLAUDE.md`. The owner must commit these first (or tell you to). Never discard them. The no-conflict test used committed files only, so a conflict in `CLAUDE.md` is possible.
- Run `git fetch origin` first. The audit used the local copy of the remote branch (last commit dated 2026-07-01); newer commits may exist.
- This task is allowed to create a local branch, a merge commit and a local tag. Pushing needs the owner.
- Use a normal merge. If git reports a conflict, stop and report the files; do not resolve by guessing.
- After the merge, `git diff origin/feature/ops-systems -- app routes config database` must show no differences.
- The files `AGENTS.md`, `TASKS.md`, `stacks/`, `.agent/`, `docs/` from `main` must still exist.

## 9. Suggested Implementation Approach

1. `git status` → confirm clean. `git fetch origin`.
2. `git switch -c merge/ops-systems main` then `git merge --no-ff origin/feature/ops-systems`.
3. `composer install`, then the boot checks.
4. If `CLAUDE.md` conflicts, keep both: the ops branch text plus the sections that only `main` has (test warning, overnight task runner). Show the result to the owner.
5. Ask the owner before: fast-forwarding `main`, creating the tag, pushing.

## 10. Acceptance Criteria

- [ ] Branch `merge/ops-systems` contains every commit of both parents.
- [ ] `php artisan route:list` lists `install.index` and does not list `auth.register`.
- [ ] `CHANGELOG.md` exists with a `1.0.0` entry.
- [ ] No file was edited by hand, except to resolve a conflict in `CLAUDE.md` if one appears.

## 11. Required Tests

- No database tests in this task. Only: `php artisan route:list`, `php artisan about`, `composer validate`.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- The merge adds 3 migrations: `2026_06_28_000000_create_activity_logs_table`, `2026_06_28_120000_add_performance_indexes`, `2026_06_30_120000_hash_existing_customer_tokens`. They are **not run** in this task.
- `hash_existing_customer_tokens` cannot be rolled back. Before it runs on any real database, a backup is required.
- After token hashing, existing customers keep working: the app hashes the token they send and compares.

## 13. Dependencies

- Must be completed first: None.
- Tasks that wait for this one: Every other task.

## 14. Risks

- The owner confirmed this base version on 2026-12-10. Pushing the merge still needs the owner's approval.
- The local `.env` may lack new keys; the app must still boot with defaults.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
