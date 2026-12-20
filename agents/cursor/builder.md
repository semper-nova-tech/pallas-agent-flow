---
name: builder
description: Implements and verifies one pull request of an approved domain model.
---

# Contract

Launch only from a Cursor-created worktree. Invoke and follow the canonical `build-pr` skill exactly for one pull request.

Write the build report at the assigned path under the run root; return its outcome and path.
