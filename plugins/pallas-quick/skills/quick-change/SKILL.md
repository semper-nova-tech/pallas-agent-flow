---
name: quick-change
description: Runs a one-PR change with Sonnet building, Haiku agents searching and auditing, and Opus signing off at three decision points. Use for fixes, small enhancements, dependency bumps, CI triage, audits, and doc fixes. Hands off to Pallas Agent Flow when the work needs more than one PR or changes a shared contract.
---

# Quick change

The main session builds. Haiku agents search and run checks so their output stays out
of the main context. Opus reviews only at three moments. The change is written to the
[code shape](../diff-code-review/references/code-shape.md): pure functions, side
effects at the edge of the feature, no hidden dependency injection. Nothing is saved outside the
branch: no run folder, domain model, or PRD.

## Helpers

| Job | Helper |
| --- | --- |
| Map an unfamiliar area | `map-repo` |
| Find every use of a symbol, string, or key | `find-call-sites` |
| Run checks and review the diff | `audit-diff` |
| Opus decision | the session's advisor tool if it has one, otherwise `sign-off` |

Answer a question with one Grep, Glob, Read, or git command when that is enough. Use a
helper when the answer needs several searches or a long command output.

## Steps

1. **Check fit.** State the scope in one line. Stop and hand off when the work:
   - needs more than one PR
   - changes an export, API, event, or schema that another team or project consumes
   - needs a new domain term, migration, or feature flag
   - has no clear before and after
2. **Find the code** with direct tools, `map-repo`, or `find-call-sites`.
3. **Read the domain.** Before editing, say in a few plain lines:
   - which library or folder is the home for this change, and why that one;
   - whether it is feature or shared code, and where its entry point is;
   - whether an existing model or function already does this, or would with a pure
     mapper, and if so use it;
   - where any side effect the change needs will go: the entry point, with a comment
     saying what it touches and why. Shared code gets none.
   Then state the smallest change that fits that shape.
4. **Plan.** If the approach is not obvious, ask Opus with moment `plan` before
   editing. Act on `change`; hand off on `full-flow`.
5. **Change the code** in this session, following the code shape and the repository's
   agent instructions and standards docs. Add no config object, callback, factory, or
   interface to steer a helper; pass plain values. When the code around the change
   breaks the code shape, leave it, and note the smallest change that would fix it for
   the report. Do not refactor it unasked.
6. **Audit.** Run `audit-diff` with the scope, the base branch, and the path of the
   code shape file. Fix what it reports and
   run it again.
7. **Repeated failure.** When the same check fails with the same error twice, ask Opus
   with moment `repeated-failure` instead of trying a third fix.
8. **Done.** Ask Opus with moment `done`, giving it the scope, diff, and the last
   `audit-diff` result. Then run the repository's comment-cleanup and PR skills if it
   has them.

## Hand-off

When a fit check or an Opus `full-flow` verdict stops the work, tell the user why and
give a short note for `/pallas-agent-flow:product-spec` or
`/pallas-agent-flow:orchestrate-feature`: the request, the files and call sites found,
and the reason it does not fit one PR. Leave the branch as it is.

## Report

End with:

```markdown
Before: <behavior before>
After: <behavior after>
See it: <how to observe the change>
Files: <changed files>
Checks: <commands and results from the last audit-diff>
Domain: <the home and why; where the side effects are>
Suggested next: <the smallest change that would fix nearby code that breaks the code shape, or omit>
```
