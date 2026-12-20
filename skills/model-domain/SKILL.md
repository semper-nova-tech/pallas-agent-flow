---
name: model-domain
description: Describes the existing systems a change touches, decides for each concept whether an existing model is reused, mapped, or changed, and derives the pull request order from that model. Produces the one document a human approves before any build. Use at the start of every Pallas Agent Flow run, and again whenever a human changes the model.
---

# Model Domain

Write the domain model for one feature. It is the only planning artifact in the flow:
there is no separate product spec review, discovery report, technical spec, glossary, or
pull request sequence. Everything those held that a builder needs is in this one file, and the pull
request order is read off it instead of being planned afterwards.

Read [code-shape.md](references/code-shape.md) first. It defines `feature` and `shared`
code, the single edge for side effects, and what is not acceptable. Write the model per
the [human-readable output policy](../orchestrate-feature/references/human-readable-output.md):
no abbreviations, and everything referred to by its name.

## Inputs

- target repository path and base branch
- PRD path or the authoritative requirement source
- output path for `domain-model.md`
- constraints and decisions the human already made

Read the code. Every statement about an existing system cites `path:line` or a symbol.
What you could not observe is an open question with a name, never a guess. Do not edit
application code.

## 1. Describe the existing systems

For each library or folder the change touches or reads from, write one entry. Find them
by following the PRD's nouns and verbs into the code, then following imports one step
out in both directions. Stop there.

- **Path** and one sentence on what it does today.
- **Kind**: `feature` or `shared`, per the code shape.
- **Technical state**: language and framework; the dependency injection the framework
  already uses here; the build, lint, and test commands; whether the part you will touch
  has tests; anything in its state that changes how it can be modified (generated code,
  another team's ownership, a pending migration, a pinned package version).
- **Entry point**: the top-level symbol that receives control flow, or `none`.
- **Inputs**: each one as name, type, and where it comes from.
- **Outputs**: each one as name, type, and who consumes it.
- **Side effects**: what each touches and where it happens (`path:symbol`).
- **Shape**: the types as they are today, copied as code with their source line.
- **Code shape**: `conforms`, or `violates` with the file, symbol, and which rule.

Also record what is already installed that the PRD's verbs could use: exported functions
of these libraries, package versions and what they already provide, and how the
repository already reaches each external system the PRD names.

## 2. Decide each model

List every concept the PRD needs to exist in code. For each one, answer these in order
and stop at the first that holds. The verdict is the step you stopped at.

1. **`reuse`** — An existing model already carries this, unchanged, and the code that
   needs it can already reach it. Name the model.
2. **`map`** — An existing model carries this, and a pure mapper from existing outputs to
   existing inputs is enough. Nothing existing changes. Write the mapper's signature.
3. **`change-signature`** — A mapper is not enough because an existing function must take or
   return something it does not today. State why no mapper works. Then diagnose the
   shape: does the model's type change when this input or output changes?
   - If the shape holds, name the functions whose signatures change and every caller.
   - If the shape does not hold, this is `change-shape`.
4. **`change-shape`** — The existing model's type must change. State why steps 1 to 3
   fail, the type before and after as code, every consumer of the type with `path:line`,
   and whether the change is additive (old consumers keep working) or breaking (each
   consumer changes in the same pull request).
5. **`new`** — No existing model fits. Name the closest existing model and say exactly
   what makes it wrong for this. "It is cleaner" is not a reason.

A verdict of `change-shape` or `new` without the written reason the earlier steps fail is
a defect. So is a `new` model beside an existing one that means the same thing.

## 3. Map inputs to outputs

Write one table that follows the data from where it enters to where it leaves. Each row
is one hop: a source, the pure function that transforms it, and the target. The types on
both sides of every row must line up exactly; a row whose types do not match is either a
missing mapper or a wrong verdict in step 2. This table is the proof that the inputs and
outputs are validly mapped.

Then list every function the change adds or alters, with its library, whether it is
`pure` or `edge`, its signature, and for an `edge` function the side effect and why it
must happen there. Under the code shape a feature has one `edge` function and `shared`
code has none. If the table needs two, split the feature or move the effect up.

## 4. Name things once

Start from the product spec's own terms and the repository's product glossary; a second
name for something they already name is a defect. Then one row per name that crosses a
library boundary: the term, its meaning in one sentence, and its type, function, module,
or wire name. Models are nouns. Functions are verb-first.
Mark each `existing` or `new`. A name that is already exported in the repository for
something else is a defect.

## 5. Derive the pull requests

You plan the order. There is no separate sequencing step and no one else re-plans it:
the orchestrator checks it against the rules, and the human approves it.

A seam is a hop in the map where the types on both sides are fixed by this model. Work on
either side of a seam cannot force a change on the other. Each pull request is the work
between seams, and each is exactly one kind from
[pull-request-kinds.md](references/pull-request-kinds.md). Read it now. The aim is the
least rework: each pull request does one thing, nothing extra around it, in its final
form. A pull request does not need to deliver a working piece of the feature.

From the verdicts:

- `map` gives one Add, then one Connect.
- `change-shape`, when additive, gives one Add. When a field is removed or renamed, it
  is one Replace that carries every reader.
- `change-signature` gives one Replace that carries every caller.
- `new` models and their pure functions give Add.
- The feature's entry point gives Add an entry point nobody calls, then Connect.

For each pull request write its kind, what it holds, what uses it when it merges, and
whether it reworks anything an earlier pull request wrote. That last cell must be "no".
If it is not, merge the two pull requests or fix the model; do not plan a pull request
that reopens an earlier one.

Do not add a pull request for cleanup, for a refactor no verdict requires, or for a
violation recorded in step 1 that no verdict touches.

## 6. Set the requirements against what exists

This is the table the human reads first. It answers, for each thing the product spec
asks for, whether any code needs to be written at all, and if so where it belongs.

List every functional requirement and acceptance criterion by the name it has in the
product spec. For each one:

- **What exists today**: the code that already does this, or the closest thing to it,
  with `path:line`. Write "nothing" only after looking.
- **New code needed**, the first of these that holds:
  - `none` — the existing code already does this. Say how a person can see it working.
  - `mapping only` — existing models and functions cover it once a pure mapper joins
    them.
  - `change` — an existing function or model must change.
  - `new` — nothing existing can carry it.
- **Where it goes and why there**: the existing library that is its home, and the reason
  it is that one. Prefer the library that already owns the model. A new library is
  allowed only for a new feature with its own entry point, or for shared code that two
  features need, and the row must say which.
- **Delivered by**: the pull request, or `nothing to build`, or `out of scope` with the
  reason.

A requirement with no row is a defect. So is a pull request that delivers no requirement
and is not needed by one that does, a `new` beside existing code that does the same
thing, and a home chosen without a reason.

## Output

Write `domain-model.md` at the assigned path, in this shape. Types are code in the
repository's language. Omit a section that has nothing in it rather than writing "none".

````markdown
# Domain model: <feature name>
Status: draft
Source: <PRD path>@<commit or hash>

## What changes
Today: <one or two sentences, observed>
After: <one or two sentences>

## Requirements against what exists
| Requirement or acceptance criterion, as the product spec names it | What exists today | New code needed | Where it goes and why there | Delivered by |
| --- | --- | --- | --- | --- |

## Existing systems
### <path>
- Does:
- Kind: feature | shared
- Technical state:
- Entry point:
- Inputs:
- Outputs:
- Side effects:
- Shape:
- Code shape: conforms | violates — <path:symbol, rule>

## Already available
- <function, package capability, or integration> — <path:line> — <what it gives this change>

## Models
### <Model name>
- Meaning:
- Verdict: reuse | map | change-signature | change-shape | new
- Existing model: <name, path:line>
- Why the earlier steps fail:
- Shape before:
- Shape after:
- Consumers: <path:line each> — additive | breaking
- Invariants:

## Input and output map
| From (type, source) | Through (pure function) | To (type, target) |
| --- | --- | --- |

## Functions
| Function | Library | pure or edge | Signature | Side effect and why |
| --- | --- | --- | --- | --- |

## Names
| Term | Meaning | Surface | existing or new |
| --- | --- | --- | --- |

## Pull requests
| Order | Name | Kind | Library | Holds (models, functions) | Comes after | Used when it merges | Reworks an earlier pull request | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

### <order>. <verb-first name>
Before:
After:
See it:
Files:
Checks:

## Out of scope
## Open questions
- <short name of the question>: <the question> — blocks: <a model, a pull request, or nothing>

## Changes
````

`## Changes` is empty in the first draft. Each later edit adds one line: the date, what
changed, why, and the pull requests it makes stale.

## When the model changes

A change request edits this file in place; Git or the file hash is the version history.
Re-run the steps only for the systems and models the change reaches. Add the `## Changes`
line. Return the pull requests whose `Holds` or `Comes after` cells the change touched, so
the orchestrator can mark them stale. A pull request the change does not reach stays as
it is.

## Return

Status `complete` or `blocked`, the file path, the count of models by verdict, the pull
request order with what can run at the same time, every `violates` entry, and the open
questions that block a pull request. Ask the human nothing; the orchestrator does that.
