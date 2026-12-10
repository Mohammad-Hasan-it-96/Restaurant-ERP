# TASK-025: Release process and repository cleanup

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Release | M | F-26 | TASK-001 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Define how a release is produced, and remove files that do not belong in a product repository.

## 2. Business Context

Customers must receive a known, built, versioned package. Today a `git pull` serves an old customer app because the committed build is stale.

## 3. Current State

- `public/spa/` (built app) is committed and older than `customer-spa/src`.
- After the merge, `.gitignore` lists `/.idea/`, `/ngrok.exe` and `/.rnd`, and `ngrok.exe` and `.rnd` are no longer tracked. `.idea/` files are still tracked (10 files).
- `CHANGELOG.md` exists (one entry). No tags, no release script.
- Development tooling in the repo: `AGENTS.md`, `TASKS.md`, `stacks/`. (`.agent/` is not tracked.)

## 4. Problem Statement

No release definition; repository clutter.

## 5. Scope

- Decide with the owner (ask first): **A** keep committing `public/spa/` but rebuild it as a required release step, or **B** stop tracking it and build on the server. Recommended: A for now (shared hosting without Node is common).
- A script `scripts/release.sh` (and a documented manual equivalent for Windows): check clean tree → run tests → build SPA → update `config/version.php` and `CHANGELOG.md` → commit → tag.
- Stop tracking `.idea/` (`git rm -r --cached .idea`). Add `/.agent/` to `.gitignore`. Confirm `ngrok.exe` and `.rnd` are untracked.
- Add a `VERSIONING.md` section in `docs/UPGRADE.md` or a short `docs/RELEASE.md`: semantic versioning rules, what counts as breaking (API field removal, setting rename, migration that needs action).
- Make the SPA cache-safe: ensure `public/spa/index.html` is served with `no-cache` (document the web server rule or add a header in `HomeController`).

## 6. Out of Scope

- Do not rewrite git history to remove the old `ngrok.exe` blob that stays in past commits (needs the owner's decision and coordination).
- No CI service setup.
- Do not delete `AGENTS.md` / `TASKS.md` without the owner's decision; propose moving them to a `tools/` folder.

## 7. Repository Evidence

- `customer-spa/vite.config.js:6,15`
- `app/Http/Controllers/Public/HomeController.php`
- `.gitignore`
- `config/version.php`

## 8. Implementation Requirements

- `git rm --cached` keeps the files on disk. Never delete the owner's local files.
- The release script must refuse to run with uncommitted changes and must not push.

## 9. Suggested Implementation Approach

1. Ask the A/B question.
2. Cleanup commit.
3. Script + doc.
4. Header for `index.html`.

## 10. Acceptance Criteria

- [ ] `git ls-files` lists nothing under `.idea/`, and no `ngrok.exe`, `.rnd` or `.agent/`.
- [ ] Running the release script on a test branch produces a commit and a tag and a fresh build.
- [ ] `/` and `/spa/` responses for `index.html` carry `Cache-Control: no-cache`.

## 11. Required Tests

- Feature test for the `Cache-Control` header on `/`.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None.

## 13. Dependencies

- Must be completed first: `TASK-001`
- Tasks that wait for this one: None.

## 14. Risks

- Other clones will see the removed tracked files disappear on pull; local copies of ignored files stay only on the machine that ran the command.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
