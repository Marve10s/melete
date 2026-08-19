# Implementation sub-agents

Use an implementation sub-agent for a bounded piece of work that can be reviewed independently. A sub-agent may investigate and edit code; it is not limited to mechanical changes.

## Prompt

```text
Implement <objective> in <repository/worktree>.

Scope: <paths or subsystem>.
Relevant guidance: <paths>.
Constraints: <non-obvious constraints>.
Acceptance: <observable behavior and required checks>.

Preserve unrelated work. Do not expand the task. Return the changed files, important decisions, verification performed, and anything the primary agent must still review.
```

Do not bury the actual objective under repository background. Include exact acceptance criteria when several plausible implementations would look “finished.”

## Parallel work

- Give each writable agent a separate worktree.
- Partition work by ownership, not merely by an arbitrary file count.
- Do not let two agents edit the same files unless the primary agent expects to reconcile competing implementations.
- The primary agent reviews and integrates every result. A sub-agent saying that checks passed is not verification by itself.

For a large mechanical sweep, a faster model may handle disjoint batches. Give every batch the same transformation rule and output contract, then use a stronger agent to review the combined diff.
