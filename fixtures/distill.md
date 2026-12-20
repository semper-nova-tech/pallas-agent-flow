# Distill

## Input

A `product-spec` run for `checkout-retry` ends with the human writing
"approve checkout-retry v3 @ 5a1c2d9". Its run root holds:

```text
.pallas-agent-flow/product-specs/2026-11-02-checkout-retry/
├── interview-decisions.md   # each decision by name, with sections changed
├── review-findings.md       # three drafts reviewed; one Map glossary gap fixed
└── approval-record.md       # tools detected, /home/alex/... paths, approved v3
```

Draft v2 dropped the story "An admin replays a failed payment" by the decision "Admin
replay is out of this product spec". The question "Product name" is
still open and does not change product behavior.

## Expected product log entry

Committed alone as `prd(checkout-retry): log v3 approval`, after `5a1c2d9`, on the PRD
branch:

```markdown
## [2026-11-02] prd-approved | checkout-retry v3 @ 5a1c2d9

Approval: "approve checkout-retry v3 @ 5a1c2d9" (product/prds/checkout-retry.md v3 @ 5a1c2d9)

Decisions:
- Shape is user journeys → User stories
- Admin replay is out of this product spec → User stories, Out of scope
- Retry three times, then show a contact link → Functional requirements, Acceptance criteria

Removed:
- Story "An admin replays a failed payment" (by the decision "Admin replay is out of this product spec")

Open:
- Product name: what the feature is called in the interface (blocks product behavior: no)

Evidence: product/prds/checkout-retry.md@5a1c2d9
```

`project-manager` on another machine sees the PRD and its log entry on the default branch
and reports no missing distill step.

## Explicit exclusion

The entry carries no tool detection, no absolute or run-root paths, and no resolved
review finding (the Map glossary gap). The run root stays gitignored. Nothing under
`product/sources/` is created or edited. Earlier log entries are unchanged.
