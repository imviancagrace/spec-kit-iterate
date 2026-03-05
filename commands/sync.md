---
description: Sync spec docs to align with adhoc changes — updates documentation to match reality.
handoffs:
  - label: Analyze For Consistency
    agent: speckit.analyze
    prompt: Run a project analysis for consistency after sync
    send: true
  - label: Continue Implementation
    agent: speckit.implement
    prompt: Continue implementing tasks
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

The user may optionally describe what adhoc changes were made (e.g., "I added a loading spinner to the Agency tab" or "I moved the TPA card to a shared component"). If empty, the command will auto-detect changes via git diff.

## Outline

Goal: Detect drift between the actual codebase state and the spec documentation, then update the spec docs to reflect reality. This is a "reality → documentation" sync — it makes the docs match the code, not the other way around.

### 1. Initialize Feature Context

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from repo root **once**. Parse JSON payload fields:

- `FEATURE_DIR`
- `FEATURE_SPEC`
- (Optionally capture `IMPL_PLAN`, `TASKS` for downstream use.)

If JSON parsing fails, abort and instruct the user to run `/speckit.specify` or verify the feature branch environment.

For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot").

### 2. Load Current Artifacts

Read all available artifacts from FEATURE_DIR:

- **REQUIRED**: `spec.md`
- **IF EXISTS**: `tasks.md`
- **IF EXISTS**: `plan.md`
- **IF EXISTS**: `data-model.md`
- **IF EXISTS**: `research.md`
- **IF EXISTS**: `quickstart.md`
- **IF EXISTS**: `checklists/`

Build an internal model of what the docs currently describe.

### 3. Detect Changes (What Actually Happened)

Use a combination of sources to understand what changed:

#### A. User-described changes (if `$ARGUMENTS` is not empty)

Parse the user's description as the primary source of truth for what changed and why.

#### B. Git-based detection (supplementary or primary if no user description)

Run these commands to detect code changes since the last known sync point:

```bash
# Changed files on this branch vs its base
git diff --name-status $(git merge-base HEAD main)..HEAD

# Recent commits on this branch
git log --oneline $(git merge-base HEAD main)..HEAD

# Uncommitted changes
git diff --name-only
git diff --name-only --staged
```

From the results, build a **change inventory**:

| File | Change Type | Relevant To |
|------|-------------|-------------|
| `path/to/file.ts` | Added / Modified / Deleted | Task TXXX / Phase N / New scope |

#### C. Cross-reference with tasks.md

For each changed file, check if it maps to an existing task in tasks.md:
- **Mapped**: File appears in a task description → mark that task's status appropriately
- **Unmapped**: File was changed but no task references it → this is an adhoc change that needs doc updates

### 4. Classify Drift

Compare the change inventory against the current documentation state:

| Drift Type | Description | Example |
|------------|-------------|---------|
| **Task completion** | Code change fulfills an existing task | Task T005 adds Website row — file was modified, task still `[ ]` |
| **Task deviation** | Code change diverges from what a task describes | Task says "add Website row" but code also added a Tooltip |
| **Undocumented addition** | New behavior/file not covered by any task or requirement | Added a loading skeleton not in spec |
| **Undocumented removal** | Something described in spec/tasks was removed from code | Removed a field the spec says should exist |
| **Scope expansion** | Change introduces functionality beyond spec boundaries | Added mobile-responsive layout not in scope |
| **Architecture change** | File structure, component hierarchy, or patterns differ from plan.md | Moved component to a shared module |

### 5. Present Sync Plan

Before making any edits, present what will be updated:

```markdown
## Sync Plan

**Source of changes**: <user description / git diff / both>

### Changes Detected

| # | Change | Type | Artifact Impact |
|---|--------|------|-----------------|
| 1 | Website row added to Agency tab | Task completion | tasks.md (T005 → [x]) |
| 2 | Loading skeleton added | Undocumented addition | spec.md (new requirement), tasks.md (new task) |
| 3 | TPA card moved to shared module | Architecture change | plan.md (file structure) |

### Documentation Updates

| Artifact | Planned Updates |
|----------|----------------|
| tasks.md | Mark T005 complete, add TXXX for loading skeleton |
| spec.md | Add FR-XXX for loading skeleton behavior |
| plan.md | Update file structure for shared TPA component |

**Proceed with sync?** (yes / no / adjust)
```

Wait for user confirmation.

### 6. Update Spec Documents

Apply updates **in dependency order**: spec.md → data-model.md → plan.md → tasks.md → quickstart.md → research.md

#### tasks.md updates

- **Mark completed tasks**: Change `- [ ]` to `- [x]` for tasks whose corresponding code changes are verified.
- **Add new tasks**: For undocumented additions that should be tracked, add tasks with the next available Task ID, correct phase placement, and `[P]`/`[Story]` markers.
- **Modify task descriptions**: If the implementation deviated from the task description, update the description to match what was actually built.
- **Do NOT remove tasks** for undocumented removals — instead mark them with a note: `~~T00X~~ (removed during implementation — see Iteration log)`.

#### spec.md updates

- **Add requirements**: For undocumented additions that represent intentional new behavior, add new FR-XXX entries.
- **Modify requirements**: If implementation deviates from a requirement, update the requirement to match the actual behavior.
- **Update scope boundaries**: If changes expanded or contracted scope, update the In scope / Out of scope lists.
- **Update edge cases**: If new edge cases were discovered during implementation, add them.
- **Add sync log entry** under a `## Sync Log` section (create if missing, place after Iterations or Clarifications):

  ```markdown
  ### Sync YYYY-MM-DD

  **Source**: <git diff / user description>
  **Changes synced**: <count>
  **Tasks marked complete**: TXXX, TYYY
  **New tasks added**: TZZZ
  **Requirements added/modified**: FR-XXX
  ```

#### plan.md updates (if affected)

- Update file structure if files were moved, added, or removed.
- Update architecture notes if patterns changed.

#### data-model.md updates (if affected)

- Add or modify entities/attributes if the data model changed.

#### quickstart.md updates (if affected)

- Update test scenarios to reflect new behavior.

### 7. Report Completion

Output a structured summary:

```markdown
## Sync Complete

**Source**: <git diff / user description / both>
**Date**: YYYY-MM-DD

### Documentation Updates

| Artifact | Changes |
|----------|---------|
| tasks.md | Marked T005, T006 complete; added T013 |
| spec.md | Added FR-011; updated scope boundaries |
| plan.md | No changes |

### Task Status After Sync

| Phase | Total | Complete | Remaining |
|-------|-------|----------|-----------|
| Phase 1 | 2 | 2 | 0 |
| Phase 2 | 7 | 3 | 4 |
| Phase 4 | 3 | 0 | 3 |

### Consistency Notes

- <any warnings about remaining drift>
- <any undocumented changes the user should review>

### Suggested Next Steps

- `/speckit.analyze` — verify full cross-artifact consistency
- `/speckit.iterate.apply` — if you need to make further intentional changes to the spec
- `/speckit.implement` — continue implementation
```

## Behavior Rules

- **Reality wins** — when code and docs disagree, update the docs to match the code. The sync command assumes the code changes are intentional.
- **Never modify application code** — this command only updates spec documents.
- **Preserve history** — use the Sync Log section to maintain an audit trail. Never silently rewrite spec history.
- **Stable IDs** — never renumber existing Task IDs or Requirement IDs. Append new ones at the end of the sequence.
- **Minimal edits** — only touch sections affected by detected changes. Do not reformat or restructure unrelated content.
- **Confirmation required** — always present the sync plan and wait for user approval before writing changes.
- **Atomic saves** — save each artifact immediately after updating to minimize context loss.
- **Idempotent** — running sync twice with no new changes should produce no additional edits.

Context for sync: $ARGUMENTS
