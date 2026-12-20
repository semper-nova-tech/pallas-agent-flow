# Terminal tools fixture

## Input

Run `order-submission` with `claude.normal`. Session A runs inside Herdr with glow,
Skema 0.3.4 and the `pallas.skema` plugin, and Hunk; TTT is not installed. Session B
resumes the same run outside Herdr. The human already has a tab labelled
`order-submission model` open from an earlier approval request.

## Expected in session A

`run.md` header at intake:

```md
- tools: herdr yes; glow yes; skema 0.3.4; hunk yes; ttt no
```

One line, once, at intake: `TTT is not installed; code is named as path:line instead.`

Domain model approval, with a map of seven hops:

- `docs/features/order-submission/diagrams/order-submission-map.json` and its `.svg`
  exist; `domain-model.md` embeds the SVG under `## Input and output map`.
- The orchestrator reuses the `order-submission model` tab and reruns glow there, and
  opens `order-submission map` with the Skema Editor, with `--no-focus`.
- The domain-modeler worker opened no tab; it returned the path.

An accepted review of the second pull request opens
`order-submission pull-request-02 diff` running
`hunk diff main...order-submission-backend` in that pull request's worktree.

## Expected in session B

On resume, `tools` becomes `herdr no; glow yes; skema 0.3.4; hunk yes; ttt no`. One line
names Herdr as missing. Approval requests print each path with `glow -t <abs-path>`, and the
PR diff with `hunk diff main...order-submission-backend`. No tab is closed, no tool is
installed, and every approval and check proceeds as in session A.

## Explicit no-tools case

With none of the tools present, the diagram is one Mermaid block per the diagram policy,
PR diffs are a `git diff --stat` summary with the hunks that matter, and the run asks
for the same approvals.
