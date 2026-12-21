## Experiment 1: Onboarding & Indexing
- `exp1_shallow_clone_setup.png` — Shallow clone (`git clone --depth 1`, `7712/7712` files) and initial Chat tab.
- `exp1_git_status_ls_files.png` — PowerShell `git status` (`main`, clean working tree) and `git ls-files` count (`7712`).
- `exp1_indexed_status_5226.png` — CodeZero Files panel showing `5226 indexed` vs. `7712` Git-tracked files.
- `exp1_indexing_up_to_date.png` — Repository check showing `cal.com Up to date at ae027bb`.

## Experiment 2: Code Graph
- `exp2_graph_overview.webp` — Code Graph overview (`400 nodes · 2215 edges`, `packages/dayjs` hub clipped at top, shared `Search commit messages...` bar).
- `exp2_graph_overview_sidebar.webp` — Code Graph overview paired with the Files sidebar.
- `exp2_graph_dayjs_details.webp` — `packages/dayjs` node details panel (`204 in · 1 out · 1 symbols`).
- `exp2_dayjs_grep_verification.png` — PowerShell `git grep -l "dayjs"` count (`286`).

## Experiment 3: Functions (Feature Mapping)
- `exp3_functions_overview.png` — Functions sidebar (`513 FEATURES · NESTJS`) and empty trace pane.
- `exp3_functions_api_v2_trace.png` — `apps/api/v2/src` horizontal `GOES THROUGH` trace and truncated `Could not name this — spawn ...` error.
- `exp3_path_verification.png` — PowerShell `Test-Path` verification for `app.module.ts` and `main.ts` (`True`, `True`).

## Experiment 4: Context-Aware AI Assistance (Chat) & Experiment 5: Tasks
- `exp4_chat_empty_openrouter.png` — Initial Chat screen (`OpenRouter` selected, no repo connected).
- `exp4_chat_copilot_ready.png` — Chat connected to `cal.com` with `Copilot` selected.
- `exp4_chat_einval_and_tasks.png` — Chat `copilot.bat` `EINVAL` error alongside the `Tasks` side-panel empty state (`No work yet`).
- `exp4_copilot_cli_install.png` — PowerShell installation and verification of `GitHub Copilot CLI 1.0.128`.
- `exp4_chat_copilot_einval_retest.png` — Repeat `EINVAL` error after installing Copilot CLI `1.0.128`.

## Experiment 6: Git Tree & Code History
- `exp6_git_tree_overview.png` — Git Tree view (`ae027bb`, `GRAPHCOMMIT MESSAGE` spacing, truncated tip).
- `exp6_git_log_verification.png` — PowerShell `git log -n 5 --oneline` confirming the `grafted` shallow clone.
