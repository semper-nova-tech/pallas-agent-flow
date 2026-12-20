# Human-Readable Output Policy

Everything a person reads from this flow is written to be read aloud. The domain model,
build reports, reviews, questions, and status lines should sound right when spoken in a
conversation. Vocabulary and status words come from the plugin
[glossary](../../../docs/glossary.md).

## No abbreviations

- Never abbreviate in anything a person reads. Write "pull request", "product spec",
  "functional requirement", "acceptance criterion", "input and output".
- The only exceptions are names that are spelled that way where they live: a symbol in
  the code, a file name, a command, or a product or protocol name the team says aloud.
- No single-letter symbols, and no shorthand invented for one document.

## Names, not identifiers

- Refer to everything by its name: a pull request, a decision, a finding, a question, a
  requirement. "Skip muted searches when selecting alert recipients", not a code for it.
- Do not mint identifier prefixes or numbered codes for people to quote. A person should
  never have to look something up to know what a sentence is about.
- Order is plain: "the first pull request", or a number in a list or table.
- Machine identifiers exist only where a machine needs one: the run identifier, the
  feature slug, file and branch names, and hashes. Use them sparingly, in fields and
  paths, never as the subject of a sentence.

## How names read

- One name per concept, taken from the `Names` table of the domain model, which starts
  from the product spec's own terms. Prose, headings, diagrams, branch names, and pull
  request titles use it verbatim.
- Functions and pull requests are verb-first and read without context:
  `resolveCompSearchAnchor`, "Resolve the page's place before delegating". Models are
  nouns: `CompSearchAnchor`.
- A name says what the thing does, not which step produced it.
- A question is named by a short form of the question itself: "Where dismissals are
  stored". A decision is named by what was decided: "Keep dismissals in the browser".

## Today, after, and what changed

Anything that describes a change says what is true today and what will be true after.
The domain model opens with `Today:` and `After:`. Each pull request section and build
report opens with five lines:

```md
Before: the market agent validates places with validate_location against OpenSearch.
After: both agents call resolve_place_representations through the data platform server.
See it: ask "comps near 123 Main St" in the sales chat; the tool card names the resolved place.
Files: 7 changed in libs/crexi-ai/backend/feature/market-context-agent
Checks: pnpm nx test market-context-agent — pass
```

A change to the model is one line under its `## Changes` heading. Omit a line or section
with nothing in it rather than printing "none".

## Talking to the human

- Say where things stand in plain words, then what you need.
- Ask for approval as a short numbered list of named things, each with its consequence.
- Put a destructive action (deleting a worktree or branch, discarding a build) in its
  own question, naming the exact path and what is lost. Never bundle it.
- Keep open questions in their own list, each with your recommended answer.
