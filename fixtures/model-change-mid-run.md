# Model change during the build

## Input

The `shape-change` model is approved at hash `a1b2c3`. Of its four pull requests, the
first is `merged`, the second is `building`, the third is `accepted`, and the fourth is
`planned`. The human writes: "mutedOn should be a mutedUntil date;
a mute expires."

## Expected

1. The orchestrator pauses the builder of the second pull request. It does not hand the instruction to the
   builder.
2. `model-domain` edits `domain-model.md` in place: `mutedOn: string | null` becomes
   `mutedUntil: string | null`, the `selectRecipients` and `toggleMuted` rows change, and
   `## Changes` gains one line:

```markdown
- 2026-12-20 mutedOn → mutedUntil; a mute now expires (human). Stale: the first three pull requests.
```

3. `run.md`:

```markdown
- status: awaiting-approval
- model: docs/features/mute-saved-search/domain-model.md @ d4e5f6
- model-approved: a1b2c3 — "approved" — jordan — 2026-12-19T17:02:00Z

| Order | Name | Branch | Worktree | State | Pull request | Next |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Add mutedOn to the saved search | mute-01 | — | stale | #412 merged | new pull request renames the field; ask the human |
| 2 | Skip muted searches when selecting alert recipients | mute-02 | .../mute-02 | stale | — | rebuild after approval |
| 3 | Decide the muted state of a saved search | mute-03 | .../mute-03 | stale | — | propose keep, rebase, or rebuild |
```

4. The human sees only the diff of the model and is asked to approve `d4e5f6`. Nothing
   builds until `model-approved` equals `model`.
5. Each stale branch gets its own question. No worktree is deleted without one.
6. The planned fourth pull request is not listed as stale; it was never built.
7. Every built pull request went stale from one change to a shape. The orchestrator says
   that plainly; it is the signal that the model, not the build, needed more time.
