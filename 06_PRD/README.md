# Product Requirements Document (PRD): Smart Navigation & Readability for Large Monorepos

**Title:** CodeZero Smart Navigation & Readability for Large Monorepos  
**Version:** v1.0 (Draft for Assessment Review)  
**Target Release:** Q1 2027 (Proposed)  
**Status:** Proposed — Based on Hands-On Exploration of `cal.com`

## 1. Executive Summary
This PRD specifies a focused upgrade to CodeZero's **Graph** and **Functions** views so developers working in large monorepos (such as `cal.com` with 7,712 tracked files, 400 graphed nodes, 2,215 edges, and 513 detected NestJS features) can locate modules, trace dependencies, and inspect request flows without visual clutter, clipped nodes, or unsearchable lists.

## 2. Problem Statement
During hands-on testing on `cal.com`, three navigation bottlenecks slowed codebase comprehension:
1. The **Graph** view displayed a commit-message search bar (`Message | Search commit messages...`) carried over from Git Tree instead of a module/node search control.
2. In the **Graph** view (`400 nodes · 2,215 edges`), dense edge lines overlapped labels and zooming in clipped large top-edge nodes such as `packages/dayjs`.
3. In the **Functions** view (`513 FEATURES · NESTJS`), the left sidebar listed raw/truncated folder paths with no search bar or filter pills, and trace cards truncated long filenames without a visible tooltip.

## 3. Goals & Non-Goals
- **Goals:**
  - Replace the mismatched search bar in Graph view with instant module/node search and auto-centering.
  - Introduce Focus Mode in Graph view to dim unrelated edges and highlight direct dependencies.
  - Add instant search and quick filter pills (`Has routes`, `Named`, `Un-named`) to the Functions sidebar.
  - Show full filenames on hover and support click-to-open on Functions trace cards.
- **Non-Goals:**
  - Changing CodeZero's underlying indexing algorithm or increasing the 400-node default graph cap in v1.
  - Re-designing the AI agent chat execution pipeline (covered separately in Proposal 1).

## 4. User Personas
- **Persona A — Onboarding Developer (Riya, SWE Intern / New Hire):** Just cloned a large monorepo like `cal.com`. Wants to quickly find where bookings or `dayjs` lives without reading hundreds of files.
- **Persona B — Impact Analyst (Arjun, Senior Engineer):** Needs to check what depends on `packages/dayjs` or `apps/api/v2/src` before making a breaking change.

## 5. User Stories
1. As a developer in **Graph**, I want to type `dayjs` into the search bar and jump directly to `packages/dayjs` centered cleanly in view so I don't have to zoom and pan blindly.
2. As a developer in **Graph**, I want clicking or hovering a node to dim unrelated edges so I can clearly read its incoming and outgoing dependencies.
3. As a developer in **Functions**, I want to search and filter the 513 detected features by name, folder, or route presence so I can find booking or auth endpoints in seconds.
4. As a developer inspecting a **Functions** trace, I want to hover over a truncated card (like `event-types-private-link...`) to read the full filename and click to open it in VS Code.

## 6. Functional Requirements
- **FR-1 (Graph Search Bar):** When the Graph tab is active, render a node/module search input (`Search modules or files...`) with fuzzy matching and dropdown suggestions (up to 10 results).
- **FR-2 (Auto-Center & Viewport Padding):** Selecting a search result smoothly pans/zooms to center the node with a minimum 48px viewport margin on all sides so top nodes do not clip.
- **FR-3 (Focus Mode Edge Dimming):** Hovering or clicking a node dims non-connected nodes and edges (to ~15–20% opacity) while highlighting direct 1-hop neighbors and preserving arrow direction clarity. Pressing `Esc` or clicking blank canvas clears focus.
- **FR-4 (Functions Search & Filters):** Add a sticky search input at the top of the Functions sidebar and filter pills: `All (513)`, `Has routes`, `Named`, `Un-named`.
- **FR-5 (Trace Card Tooltips & Click-to-Open):** Hovering a truncated card displays its full repository-relative path after 300ms; clicking opens the file in VS Code editor (if present locally).

## 7. Non-Functional Requirements
- **Performance:** Search filtering across 400 graph nodes or 513 feature entries should return results in under 100ms on typical developer laptops.
- **Accessibility:** Keyboard navigation (`ArrowUp`/`ArrowDown`/`Enter`/`Esc`) supported inside both search dropdowns.
- **Reliability:** Zero regression to existing Git Tree search when switching back from Graph to Git Tree.

## 8. User Flow
1. User clicks **Graph** → Sees `Search modules or files...` instead of `Search commit messages...`.
2. User types `dayjs` → Dropdown displays `packages/dayjs` (with connection count).
3. User presses `Enter` → Camera smoothly centers `packages/dayjs` with padding; Focus Mode highlights its direct edges and dims background clutter.
4. User switches to **Functions** → Types `api/v2` and clicks `Has routes` → Sidebar narrows from 513 items to matching routes → User clicks `apps/api/v2/src` → Hovers truncated card to read full path → Clicks card to open file in VS Code.

## 9. Low-Fidelity Wireframe (Text Layout)

```text
+---------------------------------------------------------------------------------+
| [Git Tree] [Chat] [Functions] [Tasks] [Graph*]                                   |
| [Search modules or files...                  ] [Clear] [Reset view]              |
+---------------------------------------------------------------------------------+
|                                  |  Graph Canvas (400 nodes · 2,215 edges)       |
|  Functions Left Sidebar          |  +-------------------------------------------+|
|  513 FEATURES · NESTJS           |  |           (packages/dayjs)                 |
|  [Search features or paths...]   |  |          /       |       \                 |
|  [All] [Has routes]              |  |     (bookings) (auth)  (app-store)         |
|  [Named] [Un-named]              |  |       [dimmed background nodes/edges]      |
|                                  |  +-------------------------------------------+|
|  > apps/api/v2/src  (2 routes)   |  GOES THROUGH:                                |
|    - app.module.ts               |  [main.ts] -> [app.module.ts] -> [route...]   |
|    - main.ts (hover: full path)  |  (Hover = full path · Click = open in VS Code)|
+---------------------------------------------------------------------------------+
```

## 10. Edge Cases
- **No search matches:** Show clean inline empty state (`No matching modules in top 400 graphed nodes`) with a hint when the node may be excluded by truncation.
- **File deleted locally since last index:** Clicking a trace card shows a non-blocking toast (`File not found locally — repository may need re-indexing`).
- **Multiple similarly named files:** Display parent folder suffix in search dropdown results to disambiguate.

## 11. Dependencies
- **Graph Data Structures:** Existing CodeZero graph node and edge payload (top 400 nodes and 2,215 edges).
- **Functions Sidebar State:** The collection of 513 detected NestJS features and route metadata.
- **VS Code Integration:** VS Code editor API (`vscode.open` / `showTextDocument`) for opening files from trace cards.
- **Search State Isolation:** Git Tree state isolation so Graph search does not leak into or overwrite Git Tree search state.

## 12. Technical Considerations
- **Client-Side Filtering & Debouncing:** Perform client-side fuzzy filtering with debouncing (<100ms target on 400 nodes / 513 items) to prevent UI stalls.
- **Batch Canvas Rendering:** Batch edge opacity updates in the graph canvas renderer to maintain smooth frame rates on developer laptops.
- **Scoped Search State:** Keep search state explicitly scoped per tab (`graphSearchQuery`, `gitTreeSearchQuery`, `functionsSearchQuery`).

## 13. Milestones & Roadmap
- **Milestone 1 (Week 1–2):** Context-aware Graph search bar, viewport padding fix, and Git Tree state isolation.
- **Milestone 2 (Week 3–4):** Graph Focus Mode (1-hop dimming + `Esc` reset) and Functions sidebar search/filter pills.
- **Milestone 3 (Week 5):** Trace card hover tooltips, click-to-open integration, QA on large monorepos (`cal.com` benchmark), and rollout.

## 14. Success Metrics
- Median time from opening **Graph** or **Functions** to clicking a relevant module/file decreases by ~40%.
- ~35% or more of active Graph sessions on repos >1,000 files use node search or Focus Mode.
- Decrease in user-reported Graph readability / navigation friction feedback.

## 15. Acceptance Criteria
1. Opening **Graph** no longer shows `Search commit messages...`; typing a module name filters matching nodes in <100ms.
2. Selecting `packages/dayjs` centers the node with ≥48px top margin (no viewport clipping).
3. Clicking a node dims unrelated edges and pressing `Esc` restores the full graph cleanly.
4. Typing in the **Functions** search bar filters the 513-item list instantaneously; filter pills accurately count matching items.
5. Hovering any truncated trace card reveals the full file path; clicking opens the file in VS Code.

## 16. Risks, Mitigations & Open Questions
- **Risk:** Search only covers the 400 truncated nodes in Graph. *Mitigation:* Explicitly label the empty state and allow searching all indexed nodes to surface a "not currently drawn" notice in v1.1.
- **Open Question:** Should clicking a module in Graph offer a direct `"View related features in Functions"` button in v1.1?
