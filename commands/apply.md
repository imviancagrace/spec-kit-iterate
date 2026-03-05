---
description: Iterate on the current feature by updating spec docs based on a requested change to the whole feature or a specific subtask/phase.
handoffs:
  - label: Re-generate Tasks
    agent: speckit.tasks
    prompt: Re-generate the task list to reflect the updated spec and plan
    send: true
  - label: Analyze For Consistency
    agent: speckit.analyze
    prompt: Run a project analysis for consistency after the iteration
    send: true
  - label: Sync Docs
    agent: speckit.iterate.sync
    prompt: Sync spec docs to align with the iteration changes
    send: true
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

The text the user typed after `/speckit.iterate.apply` **is** the change request. It describes what should be added, modified, or removed from the current feature — either the whole feature or a specific phase/subtask.

## Outline

Goal: Apply a requested change to the active feature's spec documents. The change may affect the entire feature scope or target a specific phase, user story, or task. All affected artifacts are updated in place to remain internally consistent.

### 1. Initialize Feature Context

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from repo root **once**. Parse JSON payload fields:

- `FEATURE_DIR`
- `FEATURE_SPEC`
- (Optionally capture `IMPL_PLAN`, `TASKS` for downstream use.)

If JSON parsing fails, abort and instruct the user to run `/speckit.specify` or verify the feature branch environment.

For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot").

### 2. Load Current Artifacts

Read all available artifacts from FEATURE_DIR:

- **REQUIRED**: `spec.md` — requirements, user stories, edge cases, scope
- **IF EXISTS**: `plan.md` — tech stack, architecture, file structure, phases
- **IF EXISTS**: `tasks.md` — task list with IDs, phases, checkboxes, dependencies
- **IF EXISTS**: `data-model.md` — entities, attributes, relationships
- **IF EXISTS**: `research.md` — technical decisions and constraints
- **IF EXISTS**: `quickstart.md` — integration/test scenarios
- **IF EXISTS**: `checklists/` — quality checklists

Build an internal model of the feature's current state: user stories, requirements, tasks, phases, scope boundaries, and assumptions.

### 3. Analyze the Change Request

Parse the user's change request (`$ARGUMENTS`) and classify it:

**Scope classification:**

| Scope | Signal | Example |
|-------|--------|---------|
| Feature-wide | Mentions overall goal, new user story, scope boundary change, new requirement | "Add a third tab for Reports" |
| Phase-level | References a specific phase by name or number | "In Phase 2, also migrate the FAQ section" |
| Task-level | References a specific task ID or narrow file-level change | "T007 should also copy the FAQ parser" |
| Subtraction | Explicitly removes scope, user story, or requirement | "Remove the TPA Support card from the redesign" |
| Pivot | Fundamentally changes the approach or architecture | "Switch from tab removal to accordion collapse" |

**Impact assessment** — determine which artifacts need updating:

| Change affects... | Update |
|-------------------|--------|
| What the feature does (scope, requirements, stories) | spec.md |
| How it's built (architecture, file structure, tech decisions) | plan.md |
| What work items exist (new/modified/removed tasks) | tasks.md |
| Data entities or relationships | data-model.md |
| Test scenarios or integration points | quickstart.md |
| Technical decisions or constraints | research.md |

### 4. Present Change Impact Summary

Before making any edits, present a concise impact summary to the user for confirmation:

```markdown
## Iteration: Change Impact Summary

**Change request**: <1-sentence summary of what the user asked>

**Scope**: <Feature-wide | Phase N | Task TXXX | Subtraction | Pivot>

### Artifacts to update

| Artifact | Action | Details |
|----------|--------|---------|
| spec.md | Modify | <which sections and why> |
| tasks.md | Add/Modify/Remove | <which tasks affected> |
| plan.md | No change | — |

### Risk check

- [ ] No completed tasks (`[x]`) are invalidated by this change
- [ ] No scope boundary violations (change stays within feature intent)
- [ ] No downstream dependency breaks (tasks that depend on modified tasks)

**Proceed with this iteration?** (yes / no / adjust)
```

Wait for user confirmation before applying changes.

**If completed tasks are invalidated**: Warn the user explicitly — "Tasks TXXX–TYYY are already marked complete but would be affected by this change. You may need to re-implement them." Ask how to proceed (mark as incomplete, skip, or abort).

**If the change is a Pivot**: Warn that this is a significant direction change and recommend running `/speckit.specify` with an updated description instead, unless the user explicitly wants an in-place iteration.

### 5. Apply Changes to Artifacts

Update each affected artifact **in order of dependency** to maintain consistency:

**Order**: spec.md → data-model.md → plan.md → tasks.md → quickstart.md → research.md

For each artifact:

#### spec.md updates

- Add, modify, or remove requirements (FR-XXX) preserving the existing numbering scheme. When adding, use the next available number.
- Add, modify, or remove user stories. Preserve priority labels (P1, P2, etc.).
- Update edge cases if the change introduces new boundary conditions.
- Update scope boundaries (In scope / Out of scope) if the change adjusts what's included.
- Update assumptions if the change invalidates or adds new ones.
- Update success criteria if measurable outcomes change.
- **Add an iteration log entry** under a `## Iterations` section (create if missing, place after Clarifications):

  ```markdown
  ### Iteration YYYY-MM-DD: <short title>

  **Change**: <1-sentence description>
  **Scope**: <scope classification>
  **Sections updated**: <list of spec sections touched>
  ```

#### data-model.md updates (if affected)

- Add, modify, or remove entities/attributes/relationships.
- Preserve existing formatting and structure.

#### plan.md updates (if affected)

- Update architecture, file structure, or phase descriptions.
- If new files or components are introduced, add them to the project structure.
- Update phase descriptions if the change shifts work between phases.

#### tasks.md updates (if affected)

- **Adding tasks**: Assign the next available Task ID (TXXX). Place in the correct phase. Add `[P]` and `[Story]` markers following existing conventions. Use checkbox format: `- [ ] TXXX ...`
- **Modifying tasks**: Update the description in place. Preserve the Task ID and checkbox state.
- **Removing tasks**: Remove the task line entirely. Do NOT leave gaps in task flow (but do NOT renumber — IDs are stable references).
- **Re-scoping phases**: If tasks move between phases, update both the source and target phase sections.
- Update the Dependencies & Execution Order section if task relationships change.
- Update the Implementation Strategy summary table if phase composition changes.

#### quickstart.md updates (if affected)

- Add or modify test/integration scenarios to cover the new scope.

#### research.md updates (if affected)

- Document any new technical decisions or constraints introduced by the change.

### 6. Cross-Artifact Consistency Validation

After all updates, perform a quick consistency scan:

- Every requirement in spec.md should have at least one task in tasks.md that addresses it (warn if not — don't auto-generate tasks; suggest `/speckit.tasks`).
- Every task in tasks.md should reference files/components that exist in plan.md's structure (warn on orphans).
- No contradictory statements across artifacts (e.g., spec says "remove tab" but tasks still reference building it).
- Task dependency graph has no cycles and respects phase ordering.

### 7. Report Completion

Output a structured summary:

```markdown
## Iteration Complete

**Change applied**: <1-sentence summary>
**Scope**: <scope classification>

### Artifacts Updated

| Artifact | Sections Changed |
|----------|-----------------|
| spec.md | <list> |
| tasks.md | <list> |

### Task Changes

| Action | Task IDs | Details |
|--------|----------|---------|
| Added | TXXX, TYYY | <brief description> |
| Modified | TZZZ | <what changed> |
| Removed | — | — |

### Consistency Warnings (if any)

- <warning 1>
- <warning 2>

### Suggested Next Steps

- `/speckit.analyze` — verify cross-artifact consistency
- `/speckit.iterate.sync` — sync spec docs if adhoc code changes were made
- `/speckit.tasks` — regenerate full task list (if phase structure changed significantly)
- `/speckit.implement` — continue implementation
```

## Behavior Rules

- **Never create new artifacts** — only update existing ones. If spec.md is missing, abort and instruct the user to run `/speckit.specify`.
- **Preserve completed work** — never silently remove or modify completed tasks (`[x]`). Always warn and ask.
- **Stable IDs** — never renumber existing Task IDs or Requirement IDs. Append new ones at the end of the sequence.
- **Minimal edits** — only touch sections directly affected by the change. Do not reformat or restructure unrelated content.
- **No implementation** — this command updates documentation only. It does not write application code.
- **Respect user intent** — if the change request is ambiguous, ask one clarifying question before proceeding (do not guess on high-impact decisions).
- **Atomic saves** — save each artifact immediately after updating it to minimize context loss.

Context for iteration: $ARGUMENTS
