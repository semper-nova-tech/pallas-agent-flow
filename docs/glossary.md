# Pallas Agent Flow glossary

One canonical name per concept. Skills, references, agents, fixtures, and run
artifacts use these names and no synonyms.

| Term | Meaning | Avoid |
| --- | --- | --- |
| Run | One execution of Pallas Agent Flow for one ticket or PRD, identified by a run-id | job, session, flow instance |
| Run root | `.pallas-agent-flow/runs/<run-id>/` in the target repository; gitignored | run folder, run dir |
| Ticket | The issue the run delivers, written as `<KEY>-<number>` | story, task |
| Feature slug | Lowercase purpose slug derived from the ticket title; used in the run-id and the domain model path | project slug, run slug |
| Domain model | `docs/features/<feature-slug>/domain-model.md`; the one planning document a human approves. Existing systems, model verdicts, the input and output map, names, and the pull request order | technical spec, design doc, plan, architecture overview |
| Existing system | A library or folder the change touches or reads from, described with its technical state, inputs, outputs, side effects, and shape | component, module (reserved for code) |
| Kind | `feature` or `shared`; every existing system and every new library is exactly one | layer, tier |
| Feature code | Code that adds net-new functionality or makes a meaningful change across systems; it has one entry point | service, controller |
| Shared code | Models, mappers, helpers, and utils; it has no side effects | common, core |
| Entry point | The one top-level function of feature code that receives all control flow and performs its side effects, each with a comment | handler, facade, orchestrator (reserved for the role) |
| Side effect | Anything other than computing a return value from arguments | I/O, impurity |
| Edge | Where side effects are allowed: the entry point of feature code and nowhere else | boundary, shell |
| Code shape | The rules in `code-shape.md`: pure functional code, one edge per feature, no invented dependency inversion | style guide, conventions |
| Shape | The type of a model, written as code | schema, structure |
| Verdict | The answer for one model: `reuse`, `map`, `change-signature`, `change-shape`, or `new` | decision (reserved), outcome |
| Mapper | A pure function from an existing output type to an existing input type | adapter, converter, transformer |
| Input and output map | The table in the domain model that follows data hop by hop from where it enters to where it leaves | data flow, pipeline |
| Seam | A hop in the map where the types on both sides are fixed by the model; pull requests are cut at seams | boundary, interface, contract |
| Pull request | The work between seams, with a verb-first name, one kind, and a place in the order | unit, work item, packet |
| Kind of pull request | One of Add, Add an entry point nobody calls, Replace, Connect; see `pull-request-kinds.md` | type, phase, layer |
| Nothing extra | The rule that a pull request holds what its kind and the model give it and nothing in the middle or around that | scope discipline |
| Write once | The rule that a pull request does not rework what an earlier pull request in the same run wrote | immutability |
| Build report | `pull-requests/<nn>-<name-slug>.md` in the run root; the builder's report, then the review | build log |
| Ponytail review | The adversarial review of one built diff against the domain model and the code shape | lint, pre-build review |
| Approval | A human's recorded `approved` for one exact hash of the domain model | sign-off, gate |
| Stale | A pull request the model changed under, not yet rebuilt or confirmed | invalidated, superseded |
| Decision | A choice about the run, known by what was decided, with its consequence | choice, answer |
| Requirements against what exists | The first table of the domain model: each functional requirement and acceptance criterion of the product spec, the existing code that bears on it, whether new code is needed, where it goes and why, and the pull request that delivers it | traceability matrix, coverage |
| Design review | The approval of the domain model, where the human reads the requirements against what exists and decides whether each piece of code needs to exist and where | sign-off, gate |
| Open question | A question the code and the product spec cannot answer, known by a short form of the question | to be decided, unknown |
| Published-pack mode | Where the domain model lives: `committed`, `local`, or `none` | docs mode |
| Preset | A named policy in `config/presets.json`: harness, checkpoints, published-pack mode, roles | profile, config |
| Role | `orchestrator`, `domain-modeler`, `builder`, or `ponytail` | agent type, worker type |
| Harness | The agent runtime executing the skills: Cursor or Claude Code | platform, client |
| Adapter | An execution backend for workers, `native` or `herdr` | runner |
| Viewer tab | A named Herdr tab the orchestrator or a human-facing skill opens so a person can read a file, diagram, or diff; see the terminal tools policy | window, popup, preview |
| Roadmap | `product/roadmap.md` in the target repository; strategic direction. Several PRDs may be current. Rewritten whole only when one PRD is completed, keeping the others | backlog, status board |
| In progress | `product/in-progress.md`; status harvested by `project-manager` and replaced every run | status log, kanban |
| Completed PRDs | `product/completed-prds.md`; append-only ledger of finished PRDs | archive, changelog |
| Product log | `product/log.md`; append-only record of distilled decisions, approvals, and open questions, one entry per approved PRD or closed run | decision log, history, journal |
| Sources | `product/sources/`; human-curated source material agents read and cite but never edit | raw, research folder, references |
| Distill | The step that copies decisions, approvals, removals, and open questions from the run root into the product log at approval or when a run closes | cleanup, archive, summarize |

## Machine identifiers

People refer to everything by name, without abbreviations; see the human-readable output
policy. These are the only identifiers, and they appear in fields, paths, and commands,
never as the subject of a sentence.

| Identifier | Where it appears |
| --- | --- |
| Run identifier, `<yyyy-mm-dd>-<ticket>-<feature-slug>` | the run root path and `run.md` |
| Feature slug | paths, branch names, viewer tab labels |
| Two-digit order | pull request file names and branch names |
| Hash | the approved version of the domain model or product spec |

## Status vocabularies

| Record | Allowed values |
| --- | --- |
| `run.md` status | `modeling`, `awaiting-approval`, `building`, `blocked`, `parked`, `completed`, `abandoned` |
| Domain model `Status:` line | `draft`, `approved`, `shipped`, `parked`, `abandoned` |
| Kind of pull request | `Add`, `Add an entry point nobody calls`, `Replace`, `Connect` |
| Model verdict | `reuse`, `map`, `change-signature`, `change-shape`, `new` |
| Code shape | `conforms`, `violates` |
| Function | `pure`, `edge` |
| Pull request state | `planned`, `building`, `in-review`, `accepted`, `merged`, `stale`, `blocked` |
| Build outcome | `ready-for-review`, `blocked`, `failed` |
| Ponytail outcome | `accepted`, `changes-required` |
| Worker status | `complete`, `blocked` |
| Stale-branch proposal | `keep`, `rebase`, `rebuild` |
| Portfolio mode | `idea`, `drafting`, `ready`, `discovery`, `building`, `blocked` — `in-progress.md` only |
