# Three Detailed Feature Proposals

## Proposal 1: Zero-Friction Agent Setup & Pre-Flight Health Check
- **Problem Statement:** On Windows, auto-detected `.bat`/`.cmd` CLI launchers fail with `EINVAL`, and CodeZero caches the failing path even after a user installs GitHub Copilot CLI `1.0.128`. This single setup fault cascades across Chat, Functions naming, and Tasks. Meanwhile, Functions truncates the error (`Could not name this — spawn ...`) and Chat refers to the "chat header" when the selector is at the bottom of the input box.
- **Target Users:** Developers setting up CodeZero on Windows or switching between coding agent CLIs (Copilot, OpenRouter, Claude Code).
- **Current Experience:** Users discover broken CLI configuration only after sending a prompt or running feature naming, receive inconsistent error detail across tabs, and must manually locate a CLI executable.
- **Proposed Solution:** Add a unified Windows-safe launcher helper (`cmd.exe /c` or proper shell escaping), automatic `PATH` re-detection on retry, a lightweight pre-flight health badge (`Connected` / `Needs Setup`) in the shared toolbar, and standardized expandable error cards with copyable diagnostics across Chat, Functions, and Tasks.
- **Detailed User Workflow:** Open CodeZero → Health badge runs a non-blocking version check (`copilot --version`) → If broken, badge shows amber `Needs Setup` → Clicking opens a compact drawer with the exact path tested, error cause, and one-click `Re-scan PATH` or `Locate CLI…` button.
- **Developer Value:** Removes a major activation blocker on Windows and turns silent/truncated failures into a quick self-serve fix.
- **Technical Feasibility:** High (Node.js process spawn fix + shared React error/status component).
- **Risks & Trade-offs:** Shell spawning on Windows requires strict argument quoting to avoid command injection risks; pre-flight checks must be cached with a short TTL and run asynchronously so startup stays fast.
- **Success Metrics:** Reduction in `EINVAL` / spawn failure rate on Windows; increase in % of new Windows users completing their first Chat turn within 5 minutes of install.
- **Priority Rationale:** P0 — unblocks three core tabs simultaneously.

---

## Proposal 2: Smart Navigation & Readability for Large Monorepos (Selected for PRD)
- **Problem Statement:** On large repositories like `cal.com` (`5,226` indexed items, `400` graphed nodes, `2,215` edges, `513` detected NestJS features), developers face heavy discovery friction: the Graph view shows a commit-message search bar (`Search commit messages...`) instead of a module search bar, labels overlap and clip at the top edge (`packages/dayjs`), and the Functions sidebar has no search or filter box across 513 raw paths.
- **Target Users:** Software engineers onboarding to large monorepos or assessing the blast radius of a code change.
- **Current Experience:** Users must manually scroll through 513 unsearchable paths in Functions, zoom blindly into a dense 400-node graph cluster, and guess truncated filenames on trace cards.
- **Proposed Solution:** Introduce context-aware **Node/Module Search** in the Graph view, **Focus Mode** (hover/click dims unrelated edges and centers the selected node cleanly), **Functions Search & Filter Pills** (`Has routes`, `Named`, `Un-named`), and hover tooltips/click-to-open for truncated trace cards.
- **Detailed User Workflow:** Open Graph → Type `dayjs` in the Graph search bar → Select `packages/dayjs` → Viewport smoothly pans/centers with padding so nothing clips → Unrelated edges dim to ~15% opacity while direct incoming/outgoing dependencies remain highlighted → Click Open in Editor or jump to Functions filtered to related routes.
- **Developer Value:** Cuts time-to-find for modules and features in large monorepos from minutes of squinting/scrolling to seconds.
- **Technical Feasibility:** High to Medium (client-side filtering over existing graph/feature data, canvas viewport math, and CSS/tooltip polish).
- **Risks & Trade-offs:** Heavy edge dimming animations could hurt frame rate on older laptops if not batched; search indexing should stay lightweight to avoid increasing memory footprint.
- **Success Metrics:** Time from opening Graph/Functions to selecting a target module/feature; % of Graph sessions using node search or focus mode; reduction in immediate back-out rate from Functions.
- **Priority Rationale:** P1 — directly drives CodeZero's core "Understand" value proposition and scores highest on Innovation and Developer Usefulness.

---

## Proposal 3: Indexing Transparency & Shallow-Clone Diagnostics
- **Problem Statement:** Developers onboarding to a large repo cannot tell why CodeZero indexed `5,226` items out of `7,712` Git-tracked files in `cal.com`, and shallow clones (`grafted`) display only 1 commit in Git Tree without explaining why older history is missing.
- **Target Users:** Developers evaluating CodeZero on unfamiliar or large open-source/enterprise monorepos.
- **Current Experience:** Raw status text (`Up to date · 5,226 items`) hides inclusion/exclusion rules, and Git Tree displays 1 commit with no shallow-clone notice.
- **Proposed Solution:** Add an expandable **Index Breakdown** popover (`Indexed: 5,226`, `Excluded: 2,486`, top excluded folders/extensions, and a `Re-index` button) plus automatic shallow-clone detection in Git Tree with an informational banner and one-click `Fetch Full History` option.
- **Developer Value:** Builds trust in CodeZero's completeness and helps prevent beginners from misdiagnosing shallow clones or ignored files as extension bugs.
- **Technical Feasibility:** High (file-count aggregation during existing index pass + `git rev-parse --is-shallow-repository`).
- **Risks & Trade-offs:** Fetching full history on massive repos like `cal.com` can be slow/large, so the banner should warn before fetching full history or offer a bounded fetch (e.g., last 100 commits).
- **Success Metrics:** Fewer "missing files / missing commits" confusion events; increased usage of the Index Breakdown popover during first-day onboarding.
- **Priority Rationale:** P1/P2 — low effort, high trust boost during onboarding.
