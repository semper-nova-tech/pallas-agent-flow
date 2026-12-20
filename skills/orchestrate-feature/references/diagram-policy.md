# Diagram Policy

A run draws at most one diagram: the input and output map of the domain model. Draw it
when the map has more than five hops or crosses more than two libraries. Otherwise the
table is clearer than a picture; draw nothing.

- Follow the target repository's diagram convention when it has one.
- Otherwise, when the run's `tools` field records Skema, write a Skema Manifest at
  `diagrams/<feature-slug>-map.json` beside the model, render the SVG beside it with
  `skema render`, and embed it under `## Input and output map`. Open it once per
  [terminal-tools.md](terminal-tools.md).
- Without Skema, embed one Mermaid `flowchart` in the model.

Nodes are the libraries and models, with the names the model uses. Edges are the pure
functions between them. Mark the `edge` function. Show nothing the model does not list.

When the model changes, redraw only if a hop was added, removed, or renamed. A diagram
that disagrees with the table is a defect; the table wins.
