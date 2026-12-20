# Review output

Write everything a person reads in full words, with no abbreviations, so it can be read
aloud. Refer to a finding by what it says, never by its number.

## Domain read

A few lines before the table, one per library or folder the change touches:

```markdown
## AI review: domain

- `src/orders/` is feature code. Its entry point is `submitOrder`. Side effects are at the edge, except one: `priceOrder` reads the clock.
- `src/pricing/` is shared code. It has no side effects.
```

When everything is in the right place, say so in one line. That is a finding too.

## Table

One table. Domain findings first, then the rest ranked by impact. `Now` and `Suggest`
hold code, names, or paths, not prose. Each `Suggest` is the smallest change that fixes
the finding.

```markdown
## AI review: suggested changes

| # | Kind | Where | Now | Suggest | Why |
| --- | --- | --- | --- | --- | --- |
| 1 | edge | `src/orders/price-order.ts:18` | `const now = Date.now()` inside `priceOrder` | read the clock in `submitOrder` and pass `now` in | A side effect below the entry point; `priceOrder` stops being pure |
| 2 | dependency | `src/orders/price-order.ts:9` | `createPricer({ taxClient })` | `priceOrder(order, taxRate)`; fetch the rate in `submitOrder` | A factory closed over a client hides what the function reaches |
| 3 | home | `src/orders/tax-rate.ts` | new file in `src/orders/` | `src/pricing/tax-rate.ts` | `src/pricing/` already owns `TaxRate` |
| 4 | rename | `src/orders/load.ts:42` | `get(id)` | `fetchOrder(id)` | Says what it loads; 3 callers |
| 5 | simplify | `src/orders/order-service.ts:10` | `OrderService` wrapping `fetchOrder` | call `fetchOrder` directly | Forwards one call, one caller |
| 6 | organize | `src/orders/` | 6 flat files | `src/orders/pricing/` for the 3 pricing files | Groups one role |
```

`Kind` is one of:

| Kind | Meaning |
| --- | --- |
| `home` | The code is in a library that does not own what it works on |
| `model` | A new type or function beside an existing one that means the same thing, or where a mapper would do |
| `edge` | A side effect away from the feature's entry point, in shared code, or with no comment saying why |
| `dependency` | Hidden dependency injection: a steering config object or callback, a factory closed over clients or state, a collaborator passed into a pure function, module-level state |
| `boundary` | Inputs and outputs that do not line up across a library boundary |
| `simplify` | A layer, option, or loop that a plainer form replaces |
| `rename` | A name that does not say what the thing is or does |
| `organize` | A file or folder move |

A rename of an export says its caller count in `Why`.

## Line comments

One entry per finding, grouped by file and in line order:

```markdown
`src/orders/load.ts:42`
Now: `const d = await get(id)`
Suggest: `const order = await fetchOrder(id)`
Why: `d` and `get` say nothing without the code around them.
```

Mark a finding on deleted code `old:` before the line number. Mark one on a line
outside the diff `(outside diff)`.

## Post

Write each payload to the scratch folder, then run `gh` from the worktree so
`{owner}/{repo}` resolve to its remote.

**Root-level**, one comment holding the domain read, the table, then the line comments:

```bash
gh pr comment <number> --body-file <scratch>/review-comment.md
```

**Line-by-line**, one review with `event` set to `COMMENT`, never `APPROVE` or
`REQUEST_CHANGES`:

```bash
gh api repos/{owner}/{repo}/pulls/<number>/reviews --method POST --input <scratch>/review.json
```

```json
{
  "commit_id": "<head sha>",
  "event": "COMMENT",
  "body": "<the domain read and the table, plus every finding outside the diff>",
  "comments": [
    { "path": "src/orders/load.ts", "line": 42, "side": "RIGHT",
      "body": "`d` and `get` say nothing without the code around them.\n\n```suggestion\n  const order = await fetchOrder(id)\n```" }
  ]
}
```

- `side` is `RIGHT` for added or unchanged lines and `LEFT` for an `old:` line. A span
  adds `start_line` and `start_side`.
- Use a `suggestion` block only when it replaces exactly the commented lines, with
  their indentation. Otherwise give `Suggest:` as text.
- A `422` names a line GitHub cannot place. Move those findings into `body` and send once
  more; report anything that still fails.
