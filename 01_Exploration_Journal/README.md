# Exploration Journal — CodeZero (Code0) on `calcom/cal.com`

**Author:** Hema Sudabathula  
**Test Repository:** `calcom/cal.com` (branch: `main`, shallow clone `ae027bb`, 7,712 Git-tracked files, 5,226 CodeZero indexed items)  
**Environment:** VS Code on Windows (PowerShell 5.1)  
**Date:** 18 December 2026

---

## Experiment 1: Repository Onboarding & Indexing
- **Objective:** Check whether repository indexing status, item counts, and freshness are clear and verifiable for a developer opening a large monorepo (`cal.com`) on `main`.
- **Steps Performed:**
  1. Opened `cal.com` (clean working tree on branch `main`, up to date with `origin/main`) in VS Code with CodeZero connected.
  2. Checked CodeZero indexing status (`Up to date`, `5,226` indexed items, ~13 minutes ago) and ran `Code Zero: Show Indexing Status` (returned `Up to date`).
  3. Ran `(git ls-files | Measure-Object).Count` in PowerShell to count Git-tracked files.
- **Actual Observations:**
  - CodeZero reports `Up to date` and `5,226` indexed items, while Git has `7,712` tracked files.
  - The raw item count (`5,226`) does not immediately show which files or file types are included or excluded.
- **Independent Verification:** Verified clean Git state (`git status`, `git branch --show-current`) and counted `7,712` tracked files via `git ls-files`.
- **Candidate Observation:** Developers inspecting a large repo may wonder why `5,226` items are indexed out of `7,712` tracked files—unclear inclusion/exclusion visibility can make indexing progress or completeness harder to judge when first onboarding.

---

## Experiment 2: Code Graph
- **Objective:** Check whether CodeZero's Code Graph helps a developer understand module relationships in a large monorepo (`cal.com`) and verify a key dependency independently.
- **Steps Performed:**
  1. Opened the **Graph** view inside the CodeZero tab in VS Code.
  2. Inspected the overview graph, legend, and top toolbar controls.
  3. Zoomed into the upper cluster to read module names (`packages/dayjs`, `constants`, `features/bookings`, `modules/bookings/com`, `app-store`, `features/di`).
  4. Verified `dayjs` usage across the repository in PowerShell with `git grep -l "dayjs" | Measure-Object | Select-Object -ExpandProperty Count`.
- **Actual Observations:**
  - Overview graph displays `400 nodes · 2215 edges · 14% internal to a single node (not drawn) · truncated to the most-connected`.
  - Legend clearly distinguishes **apps (blue)** and **packages (green)**, arrow direction (**arrow points at what is depended on**), and **size = connections**.
  - Zooming in reveals real module labels, though dense edge lines and overlapping labels reduce readability at a glance, and the largest green node near the top gets clipped at the viewport edge.
  - The top search bar in the **Graph** view still displays `Message` and `Search commit messages...` instead of a module/node search control.
- **Independent Verification:** `git grep -l "dayjs"` returned **286 files** referencing `dayjs`, matching Code Graph's depiction of `packages/dayjs` as a heavily depended-on core module.
- **Product Opportunities Spotted:**
  1. Context-aware Graph Search (replace/adapt `Search commit messages...` with module/node search).
  2. Graph Readability on Large Monorepos (label placement, edge dimming/filtering, viewport padding).
  3. Truncation Transparency (show which nodes were excluded when truncated to 400 most-connected).

---

## Experiment 3: Functions (Feature Mapping)
- **Objective:** Evaluate whether CodeZero's Functions view helps a developer discover and trace a real feature in `cal.com`, and verify that traced files exist in the repository.
- **Steps Performed:**
  1. Opened the **Functions** tab in the CodeZero panel.
  2. Inspected the left sidebar (`513 FEATURES · NESTJS`) and selected **`apps/api/v2/src` (`2 routes`)**.
  3. Verified two files from the displayed **GOES THROUGH** flow using PowerShell (`Test-Path`).
- **Actual Observations:**
  - CodeZero lists `513 FEATURES · NESTJS` with a `Name all 513 features` button that runs on the user's coding agent (`Copilot`, `OpenRouter`).
  - Without running the naming agent, the sidebar shows raw and sometimes truncated folder paths (`__checks__`, `apps/api/v2/src/filte...`) with no visible search or filter box.
  - Clicking `apps/api/v2/src` displays a horizontal **GOES THROUGH** flow with a helpful legend (`where requests arrive`, `collection`, `another repository`, solid `import`, dashed `inferred`) and notes `490 least-connected files not drawn`.
  - Many filenames inside the flow cards are truncated with `...`.
  - Under the selected item in the left sidebar, a truncated orange error message appeared: `Could not name this — spawn ...`.
- **Independent Verification:** `Test-Path "apps\api\v2\src\app.module.ts"` and `Test-Path "apps\api\v2\src\main.ts"` both returned **`True`**.
- **Product Opportunities Spotted:**
  1. Search & Filter in Functions (513 items).
  2. Actionable, Non-Truncated Error Messages.
  3. Full Filename Visibility on Trace Cards.

---

## Experiment 4: Context-Aware AI Assistance (Chat)
- **Objective:** Test whether CodeZero Chat can answer an architecture question about Cal.com's NestJS API v2 entry point and root module with exact file path citations.
- **Steps Performed:**
  1. Opened the **Chat** tab in CodeZero with `Copilot` selected as the AI Provider.
  2. Sent the prompt: *"Where is the NestJS API v2 app entry point and root module in this repo, and what do those two files do? Please cite the exact file paths."*
  3. Observed the failure message and followed CodeZero's troubleshooting advice by running `copilot --version` in PowerShell.
  4. Installed GitHub Copilot CLI when prompted (`1.0.128`) and re-sent the exact same prompt in CodeZero Chat.
- **Actual Observations:**
  - On the first attempt, CodeZero failed with `EINVAL`: Copilot was found at `c:\Users\S HEMA\AppData\Roaming\Code\User\globalStorage\github.copilot-chat\copilotCli\copilot.bat`, and Windows refused to execute it directly because a `.cmd` launcher must run through `cmd.exe`.
  - Chat's error message was much clearer and more actionable than the truncated error in Functions (`Could not name this — spawn ...`).
  - Minor UI copy mismatch: the error told users to open the provider menu in the "chat header", whereas the AI Provider dropdown is actually at the bottom of the chat input box.
  - On the second attempt (after installing `GitHub Copilot CLI 1.0.128`), CodeZero still produced the exact same `EINVAL` error pointing to the same `copilot.bat` file, showing it did not re-detect the newly installed CLI in `PATH`.
- **Independent Verification:** `copilot --version` initially returned `Cannot find GitHub Copilot CLI`. After installing it, `copilot --version` returned `GitHub Copilot CLI 1.0.128`.
- **Screenshots:** `exp4_chat_copilot_einval.png`, `exp4_chat_copilot_einval_retest.png`.

---

## Experiment 5: Plans and Tasks
- **Objective:** Evaluate whether CodeZero's Tasks view helps a developer convert a product requirement into an actionable implementation plan with clear dependencies and approval steps.
- **Steps Performed:**
  1. Clicked the **Tasks** icon in the top bar of the CodeZero tab (between `Functions` and `Graph`).
  2. Observed how the Tasks panel opened and read its empty-state instructions.
  3. Checked whether tasks or plans could be created while Copilot CLI was blocked by the Windows `EINVAL` error from Experiment 4.
- **Actual Observations:**
  - Clicking **Tasks** opens a dedicated side panel on the right while keeping **Chat** open on the left.
  - Displays `"No work yet"` with beginner-friendly onboarding copy: *"Ask the agent to build something. It will interview you, write a plan, and bring it here for your approval before touching any files."*
  - Because Tasks depends on the AI agent running first, the Experiment 4 `EINVAL` bug completely blocked generating or testing a real plan (cascading impact across Chat, Functions naming, and Tasks).
- **Independent Verification:** Cross-checked the empty state against the Chat tab error from Experiment 4, confirming no task artifacts could be created without a working agent CLI.
- **Screenshots:** `exp5_tasks_empty_state.png`.

---

## Experiment 6: Git Tree and Code History
- **Objective:** Evaluate whether CodeZero's Git Tree view clearly presents repository history, branches, and changes, and verify its accuracy against Git commands.
- **Steps Performed:**
  1. Opened the **Git Tree** tab in CodeZero (top-left icon beside `Chat`).
  2. Inspected the top toolbar, left sidebar (`Branches`, `Changes`, `Stashes`), commit list, and search bar.
  3. Independently verified the displayed commit in PowerShell using `git log -n 5 --oneline`.
- **Actual Observations:**
  - Clean Git workspace showing repo (`cal.com`), current branch (`main`), action buttons (`Refresh`, `Fetch`, `Pull`, `Push`, `Branch`, `Compare`, `Blame`), and counts for `Branches (2)`, `Changes (0)`, and `Stashes (0)`.
  - Commit list accurately displayed commit `ae027bb` (`"chore: remove ..."`, `1mo ago`, `Anshika`).
  - Minor UI layout issues: table headers `"GRAPH"` and `"COMMIT MESSAGE"` ran together (`GRAPHCOMMIT MESSAGE`), and the left-sidebar tip text was truncated (`"Tip: drag a branch onto anoth..."`).
  - Search bar (`"Message"` dropdown with `"Search commit messages..."`) matched the exact bar that also appeared in the Graph view during Experiment 2.
  - Only 1 commit was displayed because the local repository is a shallow clone, with no shallow-clone notice in the UI.
- **Independent Verification:** `git log -n 5 --oneline` returned:
  `ae027bb (grafted, HEAD -> main, origin/main, origin/HEAD) chore: remove unused support chat env vars from .env.example (#30478)`
- **Screenshots:** `exp6_git_tree_overview.png`, `exp6_git_log_verification.png`.
