---
name: builder
description: Implements and verifies one pull request of an approved domain model.
tools: Read, Grep, Glob, Edit, Write, Bash
isolation: worktree
skills: [build-pr]
---

# Contract

Follow the preloaded `build-pr` skill exactly for one pull request. Work only in this isolated worktree.

Write the build report at the assigned path under the run root; return its outcome and path.
