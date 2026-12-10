# Productization Audit — How to Use These Documents

Audit date: 2026-12-10. Phase: audit and planning only. No application code was changed.

## What this folder is

This folder holds a technical and product audit of the Restaurant ERP project.
The goal is to turn the project into a product that can be sold to many restaurants
with configuration only, and no new development for each customer.

## Important: which code was audited

The project exists in three different versions. This is the most important finding (see `F-01`).

| Name used in these docs | Where it is | What it is |
|---|---|---|
| **main** | this folder, branch `main` | The checked-out code. |
| **ops branch** | GitHub branch `origin/feature/ops-systems` | 17 commits that are not in `main`: installer wizard, version system, role checks, hashed customer tokens, currency, theme, backups, activity log. It merges into `main` with no conflicts. |
| **customer fork** | separate repo `D:\work\Laravel\AL-ghadeer-Restaurant` | The version delivered to the first customer. It has newer work (until August 2026) but does not have the ops branch work. |

**The audit baseline is "main + ops branch"** (called the **merged tree**).
The owner confirmed this base on 2026-12-10.

`git fetch` was not run. The ops branch was read from the local copy of the remote branch (last commit dated 2026-07-01).
Newer commits may exist on GitHub.

Nothing was merged. The merged tree was only read from a temporary copy outside the repository
(git merge tree `96e8882b`).

### How to read file references

- `path:line` means the line in the **merged tree**. After `TASK-001` is done, this is what `main` contains.
- For files that the ops branch did not change, the line is the same in `main` today.
- `[main]` after a reference means "this is how `main` looks today, before the merge".
- Customer-specific values (phone numbers, logins) are cited by file and line only. The values are not copied here.

## Documents

| File | Content |
|---|---|
| `01_EXECUTIVE_SUMMARY.md` | Short overall result, readiness, biggest risks, direction. Read this first. |
| `02_SYSTEM_MAP.md` | How the system really works: parts, flows, data, dependencies. |
| `03_COMPREHENSIVE_AUDIT.md` | All findings (`F-01` … `F-30`) with evidence, impact and priority. |
| `04_PRODUCTIZATION_STRATEGY.md` | The target product: core, settings, optional modules, integrations, custom work. Deployment model decision. |
| `05_IMPLEMENTATION_ROADMAP.md` | Phases, order of work, what can run in parallel. |
| `06_TASK_INDEX.md` | Table of all tasks with priority, size and dependencies. |
| `OPUS_MASTER_PROMPT.md` | Reusable prompt for implementing one task in a new conversation. |
| `tasks/TASK-0NN-*.md` | One file per implementation task. |

## Words used for findings

| Word | Meaning |
|---|---|
| **Confirmed defect** | The code was read and the wrong behaviour follows directly from it. |
| **Missing capability** | The feature does not exist. This is not a bug. |
| **Weakness** | Works today, but makes the product expensive to maintain or sell. |
| **Risk** | Could fail under some conditions. Not reproduced. |
| **Needs investigation** | Could not be verified in this audit. |

"Confirmed" means confirmed **by reading the code**. No finding was reproduced by running the app,
because the test setup is not isolated from the real database (`F-02`).

## Priorities

- **P0** — blocker: data loss, security, or something that stops all other safe work.
- **P1** — needed before the product can be sold as reusable.
- **P2** — important improvement.
- **P3** — optional or later.

## How to implement a task with Opus

1. Open `06_TASK_INDEX.md`. Pick a task whose dependencies are all done.
2. Open a **new** conversation in the repository folder.
3. Copy the full content of `OPUS_MASTER_PROMPT.md`.
4. Replace `REPLACE_WITH_TASK_FILE_PATH` with the task file path, for example
   `docs/productization-audit/tasks/TASK-002-isolated-test-database.md`.
5. Send it. Review the completion report and the git diff.
6. Mark the task done in `06_TASK_INDEX.md` (add the date in the Status column).

One conversation per task. Do not run two tasks at the same time in the same working folder.

## What was not inspected

- The app was not run. No tests were run (they would wipe the local database, see `F-02`).
- `vendor/`, `node_modules/`, and the built SPA bundle content (only checked for a few strings).
- The customer fork was only compared at the level of commits, migrations and folder lists.
- The old root reports (`PROJECT_AUDIT.md`, `PROJECT_STATUS.md`, `TESTING_*.md`, `TECHNICAL_FIXES.md`,
  `IMPLEMENTATION_SUMMARY.md`, `CUSTOMER_FLOW_REPORT.md`, `DEBUGGING_GUIDE.md`, `README_DOCUMENTATION.md`):
  only headings were read. They describe older states of the code.
- Each of the 96 dependency advisories was not read. Only counts are reported.
- `config/backup.php`, `config/alerts.php`, `config/health.php`, the Telegram alert classes and
  `HealthService`: only skimmed.
