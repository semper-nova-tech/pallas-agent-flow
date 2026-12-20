---
name: build-pr
description: Implements one pull request from an approved Pallas Agent Flow domain model in its own git worktree, to the code shape, and writes a short build report. Use for each pull request the model orders.
---

# Build PR

Build exactly one pull request section of the approved domain model. It does not have to
make the feature work; it has to be final, and do nothing extra. The model already
decided the types, the signatures, the names, and which function may have side effects.
Your job is to write that, and nothing else.

## Inputs

- target repository path, base ref, and the worktree and branch for this pull request
- the domain model path and the approved hash
- the pull request number
- the report path under the run root (an absolute path outside the worktree)

Stop before changing anything when the model's hash differs from the approved hash, when
a pull request this one comes after is not on the base ref, or when the worktree holds
changes you did not make.

Read [code-shape.md](../model-domain/references/code-shape.md),
[pull-request-kinds.md](../model-domain/references/pull-request-kinds.md), and the
repository's own agent instructions and coding standards. Where they conflict, the stricter one wins.

## Build

1. Read your pull request section, the models and functions it delivers, and the rows of
   the input and output map that touch them. Read the existing code those rows cite.
2. Write the types exactly as the model's `Shape after`. Write each function with the
   modeled signature and name.
3. Keep every function the model marks `pure` free of side effects. Put side effects only
   in the function the model marks `edge`, and comment each one: what it touches and why
   it happens there.
4. Reuse what the model lists under `Already available` before writing anything new.
5. Add tests for the pure functions as plain input and output cases. Test the entry point
   the way the repository already tests entry points.
6. Run the narrowest checks first, then the checks the model names for this pull request.
7. Read your own diff. Remove anything no model row asks for, and anything your pull
   request's kind never holds: a caller of code that is only being added, a side effect outside
   the entry point, a tidy-up beside a replacement, rework of what an earlier pull
   request in this run wrote.

Do not add a parameter, option, flag, config object, callback, factory, interface, or
abstraction the model does not name. Do not refactor code the model does not give a
verdict that changes it, even when it breaks the code shape. Do not commit or push
unless told to.

## When the model is wrong

Stop and report `blocked`, with the model row and what the code actually shows, when:

- types on the two sides of a map row do not line up in the real code;
- an existing function or type is not what the model says;
- the work needs a side effect in a function marked `pure`, or in `shared` code;
- the work needs a name, model, or function the model does not have;
- the work cannot be done without reworking what an earlier pull request in this run
  wrote, or without touching code the swap does not require;
- a human instruction arrives that changes a signature, a name, or the scope.

Do not work around it. A workaround here is the rework the model exists to prevent.

## Report

Write the report at the assigned path in the shape the
[run schema](../orchestrate-feature/references/run-schema.md) gives: the five lines,
what was delivered against the model, every side effect with its reason, the checks that
ran, and anything that differs from the model. Leave the `Review` section for the
reviewer.

Return the outcome, what was delivered, the check results, and the report path. Leave the
worktree in place.
