---
name: orchestrate-feature
description: Runs or resumes Pallas Agent Flow: one approved domain model, then the pull requests that model orders, each built and reviewed against it.
---

# Orchestrate Feature

A run has three steps: model the domain, get the model approved, build the pull requests
the model orders. The model is the only planning artifact. There is no separate PRD
review, discovery, technical spec, sequencing, or realignment step.

## Inputs

Require the target repository path, the PRD path or requirement source, and a preset
name. Accept a base branch, constraints, decisions already made, a published-pack mode
override, and an execution adapter (`native` or `herdr`).

Resolve the preset once with `jq --arg p NAME '.presets[$p]' config/presets.json` from
the Pallas Agent Flow installation and record it in `run.md`. If the preset name is
missing, ask for it with the available names. If a role's models are unavailable, stop
and say which; never substitute silently.

Read [run-schema.md](references/run-schema.md),
[code-shape.md](../model-domain/references/code-shape.md),
[terminal-tools.md](references/terminal-tools.md), and
[human-readable-output.md](references/human-readable-output.md) before delegating.

## Rules that hold for the whole run

- Only the orchestrator talks to the human and opens viewer tabs. Workers return a
  status, a path, and at most ten lines.
- Give a worker the model path, the one pull request section it owns, the code
  shape, and the pull request kinds. Never forward transcripts or command output.
- State lives in `run.md` and Git, never in chat. On resume, read `run.md`, then check
  it against branches, worktrees, and commits before doing anything. If they disagree,
  say so and stop.
- No commit, push, or pull request unless the human or a recorded constraint allows it.
- No claim without evidence. What was not checked is reported as not checked.

## 1. Intake

1. Derive the feature slug and run-id `<yyyy-mm-dd>-<ticket>-<feature-slug>`.
2. Create `.pallas-agent-flow/runs/<run-id>/` and write `run.md` per the run schema.
   If the target repository does not ignore `.pallas-agent-flow/`, add
   `templates/gitignore`.
3. Detect terminal tools once and record them.

## 2. Model the domain

Delegate `model-domain` to the `domain-modeler` role with the PRD, the constraints, and
the output path `docs/features/<feature-slug>/domain-model.md` (the run root when the
published-pack mode is `none`).

When it returns, check the file yourself before showing it to anyone:

- every existing-system entry cites code, and has a kind and a code-shape verdict;
- every model has a verdict, and every `change-shape` or `new` verdict says why the
  earlier steps fail;
- every row of the input and output map has matching types on both sides;
- a feature has one `edge` function and `shared` code has none;
- every pull request holds something in the map, and nothing in the map is left out;
- every pull request has one kind from
  [pull-request-kinds.md](../model-domain/references/pull-request-kinds.md), and none
  reworks what an earlier pull request wrote;
- every functional requirement and acceptance criterion in the product spec has a row
  in "Requirements against what exists", by name, citing the existing code, saying
  whether new code is needed, and giving a reason for where it goes;
- nothing is abbreviated, and nothing is referred to by a code instead of its name.

Send a failed check back once with the exact lines. If it fails again, show the human
the model and the failing lines rather than looping.

Draw one diagram of the input and output map when it has more than five hops or crosses
more than two libraries, per the terminal tools policy. Otherwise draw none.

## 3. Approval

This is the design review. Open the model for the human and walk through it in this
order, in plain spoken sentences:

1. **What needs no new code.** Each requirement the existing code already meets, and
   each one met by a mapping alone. Say what existing code carries it.
2. **What needs code, and where it goes.** Each requirement that needs a change or
   something new: what exists today, why that is not enough, which library it goes in,
   and why that library. Name every changed shape and every new model.
3. **The order of the pull requests** that follows from that, with each one's kind.
   Say which pull request is the first a user could notice.
4. **Each open question** that blocks a pull request, with your recommended answer.

Then ask for approval of those four parts. Expect the human to push back on the second
part; that is what this step is for. "This should not exist" or "this belongs somewhere
else" is a change to the model, not an objection to argue with.

On `approved`, change the model's `Status:` line to `approved`, then record the reply in
`run.md` with the hash of the file as it now stands. That starts the build. Any other
reply is a change to the model: go to "When the human changes course". Do not build from
an unapproved hash.

## 4. Build

For each pull request whose `Comes after` pull requests are `accepted` or `merged`:

1. If the preset has `each-pr` on, ask the human to start it.
2. Dispatch `build-pr` to the `builder` role in its own git worktree. Pull requests with
   no path between them run at the same time, up to the role's concurrency.
3. When the builder returns `ready-for-review`, dispatch `ponytail` on that diff.
4. `changes-required` goes back to the same builder once, with the findings. A second
   rejection stops that pull request and goes to the human with both reviews.
5. `accepted`: open the diff for the human, update the table in `run.md`.

With the `herdr` adapter, create one workspace for the run, write each worker's prompt
(the skill to follow, the model path and hash, the pull request number, and the report
path) to a file, and run it through
`adapters/herdr/pallas-agent-flow-herdr.sh worker`; see
[adapters/herdr/README.md](../../adapters/herdr/README.md). A non-zero exit is a failed
build, never a success. Keep a failed worktree until the human decides what to do.

A builder that reports the model is wrong (a type does not line up, an existing function
is not what the model says) stops. That is a model change, not a build problem.

## When the human changes course

Any instruction that changes a model, a signature, a name, the map, or the order:

1. Pause the builders it reaches.
2. Delegate `model-domain` with the change and the current file. It edits the model in
   place, adds a `## Changes` line, and returns the pull requests the change reaches.
3. Mark those pull requests `stale` in `run.md`. Leave the others as they are.
4. Ask the human to approve the new hash, showing only the diff of the model.
5. For each stale pull request that already has a branch, propose `keep`, `rebase`, or
   `rebuild`, and wait for the answer before touching it.

When the same pull request goes stale a second time, say so plainly: the model is still
moving, and building further is likely wasted. Ask whether to keep building or go back to
modeling.

## 5. Close

A run closes when every pull request is `merged` or the human parks or abandons it. Set
the status, make sure the table says where each pull request stands, and append the log
entry per the [distill policy](references/distill.md). Change the model's `Status:` line
to `shipped`, `parked`, or `abandoned`.
