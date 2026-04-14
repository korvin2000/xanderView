# xanderView Agent Guide

Start at `docs/ai/FEATURE_MAP.yaml` (canonical map), then use:
- `docs/ai/STARTUP_FLOW.md` for runtime bootstrap tracing.
- `docs/ai/MODULE_MAP.md` for module ownership/boundaries.
- `docs/ai/FAQ.md` for quick navigation answers.

## Active scope
- `xanderView` (main desktop app; entrypoint `org.delafer.xanderView.gui.MainEntryPoint`).
- `commons-j7` (shared IO/util/native loading helpers).
- `thirddep-j7` (vendored third-party wrappers/codecs/SWT bindings).

## Excluded from xanderView work
Ignore these deprecated/out-of-scope directories and do not include them in architecture analysis unless explicitly asked:
- `filecleaner-j7`
- `security`
- `xmlbench`
- `zip5j`

## Working rules
- Prefer evidence over inference; cite concrete classes/methods/config/resources.
- If not proven, mark as `inferred` in docs.
- Keep diffs minimal and task-scoped; avoid refactors unless required.
- Avoid edits in `thirddep-j7` unless the task explicitly targets vendored wrapper behavior.

## Documentation update order
1. Update `docs/ai/FEATURE_MAP.yaml` first.
2. Keep `FEATURE_MAP.md`, `STARTUP_FLOW.md`, `MODULE_MAP.md`, and `FAQ.md` consistent with YAML.
