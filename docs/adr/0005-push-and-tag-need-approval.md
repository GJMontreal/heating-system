# 0005. Every push and tag needs the user's approval

Status: Accepted
Date: 2026-12-20

## Context

Subagents and the coordinating session commit in several repos, and a push is public and hard to undo.

## Decision

The coordinator asks the user before every push, in any repo including the parent, and before every tag. Subagents commit locally and never push, tag, deploy or message anyone. The coordinator asks again for each deploy run.

## Consequences

The rule is in the parent `CLAUDE.md` and in each submodule's `CLAUDE.md`. A parent pointer to an unpushed submodule commit breaks a fresh clone, so submodules are pushed before the parent.
