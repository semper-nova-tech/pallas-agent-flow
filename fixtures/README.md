# Pallas Agent Flow fixtures

Compact scenarios. Each gives an input and the significant part of the expected output.
Compare relationships and states, not wording.

| Fixture | Rule exercised |
| --- | --- |
| `existing-model-mapped.md` | An existing model is reached with a pure mapper; nothing existing changes; one pull request |
| `shape-change.md` | Mapping fails for a stated reason; the shape change is its own pull request, first, with its consumers |
| `side-effects-at-the-edge.md` | One commented entry point per feature; hidden dependency injection in a helper is rejected |
| `model-change-mid-run.md` | A human changes a signature during the build; only the pull requests it reaches go stale |
| `terminal-tools.md` | Tool detection once per run, reused viewer tabs, no focus steal, fallbacks without Herdr |
| `distill.md` | The product log entry written when a PRD is approved |
