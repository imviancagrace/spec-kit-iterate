# spec-kit-iterate

A [Spec Kit](https://github.com/github/spec-kit) extension for iterating on spec documents and syncing documentation drift. Apply change requests to your specs in place, and reconcile adhoc code changes back into your documentation.

## What it does

This extension adds two commands:

| Command | Description |
|---------|-------------|
| `/speckit.iterate.apply` | Apply a change request to spec documents — update requirements, tasks, plans, and data models in place while maintaining cross-artifact consistency |
| `/speckit.iterate.sync` | Detect drift between code and spec docs and update documentation to match reality |

The workflow is:

1. **Iterate on specs** with `/speckit.iterate.apply Add a Reports tab` — classifies the change scope, presents an impact summary, and updates all affected artifacts in dependency order
2. **Sync after adhoc changes** with `/speckit.iterate.sync` — detects code changes via git diff, marks completed tasks, and adds undocumented additions to specs

## Requirements

- [Spec Kit](https://github.com/github/spec-kit) >= 0.1.0
- Core commands: `speckit.tasks`, `speckit.analyze`, `speckit.implement`

## Installation

### From the community catalog

```bash
specify extension add iterate
```

Or install from the repository directly:

```bash
specify extension add iterate --from https://github.com/imviancagrace/spec-kit-iterate/archive/refs/tags/v1.0.0.zip
```

### From a local clone

```bash
git clone https://github.com/imviancagrace/spec-kit-iterate.git
cd /path/to/your-speckit-project
specify extension add --dev /path/to/spec-kit-iterate
```

After installation, verify:

```bash
specify extension list

# Should show:
#  ✓ Iterate (v1.0.0)
#     Iterate on spec documents with change requests and sync documentation drift back to specs
#     Commands: 2 | Hooks: 0 | Status: Enabled
```

## Usage

### Iterating on spec documents

```
/speckit.iterate.apply Remove the TPA Support card from the redesign
```

The command will:
- Classify the change scope (feature-wide, phase-level, task-level, subtraction, or pivot)
- Present an impact summary with risk checks (completed tasks, scope boundaries, dependencies)
- Wait for your confirmation before making any edits
- Update artifacts in dependency order: spec.md → data-model.md → plan.md → tasks.md → quickstart.md → research.md
- Run a cross-artifact consistency validation
- Suggest next steps (`/speckit.analyze`, `/speckit.iterate.sync`, `/speckit.tasks`)

### Syncing documentation with code changes

```
/speckit.iterate.sync
```

With no arguments, the command auto-detects changes via git diff. You can also describe what changed:

```
/speckit.iterate.sync I added a loading spinner to the Agency tab
```

The command will:
- Detect drift between code and documentation (task completions, deviations, undocumented additions/removals)
- Present a sync plan for your approval
- Update spec docs to match reality
- Add a sync log entry to spec.md for audit history

## License

MIT
