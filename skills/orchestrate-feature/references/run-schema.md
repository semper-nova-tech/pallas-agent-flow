# Pallas Agent Flow Run Schema

A run keeps one state file and one file per pull request. Names and status words come
from the plugin [glossary](../../../docs/glossary.md).

## Files

```text
docs/features/<feature-slug>/
└── domain-model.md                # the approved plan; see model-domain

.pallas-agent-flow/runs/<run-id>/  # gitignored
├── run.md                         # this schema
└── pull-requests/<nn>-<name-slug>.md   # build report, then review, per pull request
```

- `run-id` is `<yyyy-mm-dd>-<ticket>-<feature-slug>`. Without a ticket, leave it out.
- These, the two-digit order in a file name, branch names, and hashes are the only
  machine identifiers. Everything else is referred to by its name.
- `feature-slug` is lowercase, hyphenated, at most four words.
- The domain model follows the preset's published-pack mode: `committed` to the target
  repository, `local` (present but git-excluded), or `none` (written at the run root).
- A diagram, when one is drawn, sits beside the model in `diagrams/`.

Nothing else is written. There is no artifact index, alias file, invalidation log,
packet, guidance manifest, or review-record folder. Git history, or the file hash when
the model is not committed, is the version history of the model.

## run.md

```md
# Run: <feature name>

- run-id:
- status: modeling | awaiting-approval | building | blocked | parked | completed | abandoned
- target-repository: <absolute path>
- base-branch:
- source: <PRD path>@<commit or hash>
- preset: <key> — <resolved roles and models, checkpoints, published-pack mode>
- adapter: native | herdr
- tools: herdr yes; glow yes; skema 0.3.4; hunk no; ttt yes
- model: <path> @ <git blob hash or sha256>
- model-approved: <hash> — "<the human's words>" — <who> — <ISO-8601 time>
- updated-at:

## Pull requests
| Order | Name | Branch | Worktree | State | Pull request | Next |
| --- | --- | --- | --- | --- | --- | --- |

## Constraints
- <one line> (source: user | repository file | preset)

## Decisions
1. <name of the decision> — <one sentence>. Consequence: <one sentence>.

## Blockers
- <what> — <who clears it> — <smallest action>
```

Rules:

- The pull request table is rewritten, not appended to, at every state change. A reader
  learns where every pull request stands from this table alone.
- `State` is `planned`, `building`, `in-review`, `accepted`, `merged`, `stale`, or
  `blocked`. `stale` means the model changed under it and it has not been rebuilt or
  confirmed.
- `model-approved` names the hash that was approved. When `model` and `model-approved`
  differ, nothing builds.
- A decision that changes a model, a signature, a name, or the order belongs in the
  domain model, not here. `run.md` decisions are about the run: the preset, the adapter,
  what to do with a stale branch.
- A replaced decision stays, struck through, with the one that replaced it.
- No secrets, transcripts, or command logs.

## pull-requests/<nn>-<name-slug>.md

One file per pull request. The builder writes the report; the reviewer's findings are
appended under it by the orchestrator. A second build attempt replaces the report and
keeps one line about the first under `Earlier attempts`.

```md
# <name of the pull request>
Outcome: ready-for-review | blocked | failed

Before:
After:
See it:
Files:
Checks:

## Delivered
- <model or function from the domain model> — <path:symbol> — as modeled | differs (how)

## Side effects
- <path:symbol> — <what it touches> — <why here>

## Checks run
- <command> — pass | fail | not run (<reason>)

## Differs from the model
## Earlier attempts

## Review
Outcome: accepted | changes-required
- <name of the finding> — blocking | non-blocking — <path:line> — <smallest fix>
```

## Evidence

Cite a repository-relative path with a line or symbol, or a command with its result.
Say `observed`, `inferred`, or `not checked`. Never report a check that did not run.
