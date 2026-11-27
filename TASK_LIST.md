# TASK LIST

Format and rules: CLAUDE.md, Tasks.

---

# STANDING

---

# OPEN

## [REF] Controller responsibilities - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** Controllers are mixing concerns

**TODOS:**

- [TD1] [CLAUDE] [OPEN] Refactor controller responsibilities — LogController
  mixing UI, SearchController state unclear, MainController orchestrating
  too much
- [TD2] [CLAUDE] [OPEN] Extract UI concerns (showing LogForm) from
  LogController
- [TD3] [CLAUDE] [OPEN] Each controller should have one clear job

**WORK DONE:**

**PROBLEMS:**

- [P1] [OPEN] **LogController** doesn't really manage logs - it just stores
  them. UI decisions (showing forms) shouldn't be there
- [P2] [OPEN] **SearchController** handles filtering but StartDelayTimer is
  called from MainController
- [P3] [OPEN] **MainController** orchestrates but also directly manipulates
  UI and Settings

**LESSON:**

When refactoring, audit each controller's public methods and ensure they all
relate to one domain. Flag methods that cross boundaries (e.g., a Settings
controller showing UI, or a Logger creating forms).

## [SRCH] Search both titles - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** Search matches both titles

**TODOS:**

- [TD1] [CLAUDE] [OPEN] Fix search to check both Clean Title and original
  Title (currently checks only one or the other)

**WORK DONE:**

## [LOGF] Log form timing - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** Log form appears before main form

**TODOS:**

- [TD1] [CLAUDE] [OPEN] Should defer log display until MainForm is visible.

**WORK DONE:**

**PROBLEMS:**

- [P1] [OPEN] When startup validation errors are found, LogForm pops up as
  modal before MainForm is fully shown, causing visual confusion.

## [TVS] TreeView selection bug - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** TreeView selection bug with specific shows

**TODOS:**

- [TD1] [CLAUDE] [OPEN] Needs investigation into TreeView structure or node
  reference handling.

**WORK DONE:**

**PROBLEMS:**

- [P1] [OPEN] When ignoring episodes, the selection sometimes jumps to a
  specific show (e.g., show ID 393159 "Dark Matter 2024") instead of staying
  nearby. The ignore functionality itself works perfectly (episodes are
  removed, saved, and can be un-ignored); only the post-removal selection is
  affected. Does not occur if that show is removed from XML.

## [CLT] Clean Title auto-update - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** Update Clean Title when the show title changes

**TODOS:**

- [TD1] [CLAUDE] [OPEN] Auto-update cleanTitle on load: check if title
  changed; if so, generate new cleanTitle by stripping special chars (e.g.,
  "(2024)" from "Show Name (2024)"). If new cleanTitle differs from current,
  prompt user to choose between old and new cleanTitle.

**WORK DONE:**

## [COPY] Copy shortcut variants - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** Copy with or without the episode name

**TODOS:**

- [TD1] [CLAUDE] [OPEN] Add shortcut key combo for copy with/without episode
  name (maybe Ctrl+Shift+C vs Ctrl+C, or separate keys)

**WORK DONE:**

## [KEYS] KeyboardController - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** Organize keyboard shortcuts into a controller class

**TODOS:**

- [TD1] [CLAUDE] [OPEN] Refactor keyboard shortcuts: create
  KeyboardController to centralize key bindings (separate TODO, not urgent)

**WORK DONE:**

## [IGN] Ignore a whole show - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** Ignore a whole show

**TODOS:**

- [TD1] [CLAUDE] [OPEN] Add ignoring a whole show
  - Open question: how should ignoring a whole show be stored? Options: one
    show-level flag in the JSON, or mark every episode as ignored. Decide
    together next session; the CHARTER line stays `[ ]` until then.

**WORK DONE:**

## [SAVE] Startup save check - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** Possible unneeded settings save on startup

**TODOS:**

- [TD1] [USER] [OPEN] Check if settings.json is being saved unnecessarily on
  startup (DetectSettingsChanged returning true when nothing actually
  changed)

**WORK DONE:**

## [NULL] Null serialization test - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** Null handling in settings serialization

**TODOS:**

- [TD1] [USER] [OPEN] Test OmitNullsInJson with maximum nulls in settings to
  verify serialization works correctly

**WORK DONE:**

## [BTN] Load XML button text - OPEN

- **STARTED:** unknown
- **LAST WORKED:** 2026-11-26
- **WHAT:** MainForm button text

**TODOS:**

- [TD1] [USER] [OPEN] Change MainForm "Load File" button Text to "Load XML"
  in the WinForms Designer (Visual Studio, not hand-edited .Designer.cs)

**WORK DONE:**
