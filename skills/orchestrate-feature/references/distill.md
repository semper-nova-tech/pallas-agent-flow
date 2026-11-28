# Distill Policy

The run root is local, gitignored evidence. Decisions, approvals, and what is still open
must outlive it. Distill copies only those into the committed product log at
`product/log.md`, so another machine, a later run, or a person reading the repository can
resolve every `D-` and `Q-` a PRD or published pack cites.

## When

- `product-spec`: once, right after the human approves a PRD version.
- `orchestrate-feature`: at every terminal state, after `final-report` returns its log
  entry. That includes `parked`, `pivoted`, `abandoned`, and `failed`.

A run that ends without a log entry has not finished.

## Where

Append to `product/log.md`. Create it from `templates/product/LOG.md` when it is missing.
The log is append-only: never edit or reorder an earlier entry. A correction is a new
entry that names the entry it corrects.

Commit the entry on the branch that carries the PRD or the published pack, so it lands on
the default branch together with them. For `product-spec`, use a separate commit after
the approved commit (`prd(<feature-slug>): log v<n> approval`), so the approved PRD
commit stays byte-for-byte what was approved.

## Entry shape

```markdown
## [<yyyy-mm-dd>] <event> | <feature-slug> v<n> @ <short-commit>

Approval: "<the human's exact words>" (<artifact path> v<n> @ <commit>)

Decisions:
- D-<id> <one-line decision, in the human's words when a human made it> → <section or artifact it changed>

Removed:
- <requirement, story, or criterion dropped> (D-<id>)

Open:
- Q-<slug> <question> (blocks product behavior: yes | no)
- Risk: <one line>

Evidence: <PRD path@commit>, <published pack path>, <pull request links>
```

`<event>` is `prd-approved` for `product-spec`. For a run, it is the final-report
outcome: `completed`, `partially-completed`, `parked`, `pivoted`, `abandoned`,
`blocked`, or `failed`. Omit an empty section rather than writing "none", except Removed
when the shape rules of `product-spec` require it.

The heading keeps the `## [` prefix so `grep "^## \[" product/log.md` lists every entry.

## Decision IDs

`D-` and `Q-` IDs are scoped to their feature slug. Inside its own PRD or pack, cite
`D-1.3`. Anywhere else, cite `<feature-slug> D-1.3`. Distill copies IDs unchanged and
never renumbers them.

## Keep and drop

| Keep | Drop |
| --- | --- |
| Every decision a human made, and every decision that changed scope or a requirement | Tool detection, machine names, and absolute or run-root paths |
| The human's exact approval text and the approved version and commit | Review findings that were resolved without a decision |
| Requirements, stories, or criteria removed, with their decision | Draft-by-draft notes, packets, transcripts, and invalidation logs |
| Open questions and risks that are still unresolved | Anything the human marked private |

The log is committed and may be public. Never copy secrets, credentials, or customer data
into it.

## Sources stay read-only

Distill never writes `product/sources/`. That folder holds human-curated source material
(see its `README.md`). A log entry may cite a source file by path.
