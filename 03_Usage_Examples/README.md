# Verified CodeZero Usage Examples (4 Evidence-Based Examples)

## Example 1: Repository Indexing & Completeness Verification
- **Objective:** Check whether CodeZero accurately indexes a large monorepo (`cal.com`) and communicates indexing freshness and completeness clearly.
- **What CodeZero Helped With:** Connected cleanly to the local `cal.com` clone on branch `main`, reported Indexing status: `Up to date`, displayed `5,226` indexed items, and confirmed `Up to date` via `Code Zero: Show Indexing Status`.
- **Independent Verification:** Ran `git status`, `git branch --show-current`, and `(git ls-files | Measure-Object).Count` in PowerShell, returning a clean working tree on `main` and **7,712** Git-tracked files (surfacing a 2,486-item difference).

## Example 2: Dependency Identification in Code Graph
- **Objective:** Understand which shared packages act as core dependencies across `cal.com` without reading hundreds of files manually.
- **What CodeZero Helped With:** Visualized the top 400 nodes and 2,215 edges with clear color coding (apps in blue, packages in green) and node sizing by connection count. Zooming into the upper cluster surfaced `packages/dayjs` as one of the largest dependency hubs.
- **Independent Verification:** Ran `git grep -l "dayjs" | Measure-Object | Select-Object -ExpandProperty Count` in PowerShell, returning **286 files** referencing `dayjs`.

## Example 3: Feature & Route Tracing in Functions View
- **Objective:** Trace the structure of `cal.com`'s NestJS API v2 entry point using CodeZero's automatic feature mapping.
- **What CodeZero Helped With:** Detected `513 FEATURES · NESTJS`. Selecting `apps/api/v2/src` (`2 routes`) rendered a horizontal `GOES THROUGH` flow showing connected modules and files, including `app.module.ts` and `main.ts`, along with a legend distinguishing source imports from inferred links.
- **Independent Verification:** Ran `Test-Path "apps\api\v2\src\app.module.ts"; Test-Path "apps\api\v2\src\main.ts"` in PowerShell. Both returned **True**.

## Example 4: Git History Verification in Git Tree
- **Objective:** Inspect the repository's current branch, working-tree changes, and latest commit history inside CodeZero.
- **What CodeZero Helped With:** Displayed branch `main`, `origin/main`, 0 uncommitted changes, 0 stashes, and latest commit `ae027bb` (`chore: remove ...`, `1mo ago`, `Anshika`).
- **Independent Verification:** Ran `git log -n 5 --oneline` in PowerShell, returning:
  `ae027bb (grafted, HEAD -> main, origin/main, origin/HEAD) chore: remove unused support chat env vars from .env.example (#30478)`.
