# Review sub-agents

## Default PR review

“Review this PR” means one sub-agent covering the relevant review lenses below. It should always check correctness and try to falsify the change. Add scope, architecture, or evidence work when the diff calls for it.

More reviewers can help when a diff is unusually large, spans unrelated systems, or contains several substantial bug fixes. Before starting more than one, tell the user how many reviewers you recommend and how the work will be divided, then wait for approval unless the user already requested that number. Split them by meaningful scope or perspective rather than sending the same broad prompt several times.

A workflow that fans out several finder, verifier, or synthesis agents counts as multiple reviewers. Do not use that fan-out to bypass the approval requirement.

Review agents are read-only. When several run, keep their prompts and conclusions independent.

## Review cycle

Do not restrict reviewers to findings that fit the current scope. A reviewer may uncover a valuable problem elsewhere, and should report it when the evidence is strong.

A finding is a claim to evaluate, not an instruction to implement. The primary agent compares every finding with the user's original goal and classifies it before changing code:

- **Address now:** proven, material, and in scope or necessary for the requested change to be correct.
- **Out of scope:** valid and potentially valuable, but belongs in separate work.
- **Reject:** incorrect, unsupported, immaterial, or not worth changing.

Do not change code for out-of-scope or rejected findings. When an out-of-scope finding is worth preserving, report it under a separate **Out of scope** heading. State plainly that it was not addressed and why it does not belong in the current work; do not bury it among fixed findings or general review notes.

After the initial review, make at most one remediation pass for accepted findings. If that pass changes code, the terminal review has two independent roles:

1. The original reviewer checks whether the accepted findings were fixed correctly and whether the fixes introduced regressions.
2. A scope judge compares the user's original goal, the review feedback, and the final diff. It decides whether each remediation was necessary, appropriately scoped, and free of unrelated changes.

The terminal review is read-only. Do not automatically address new findings, rerun reviewers, or begin another remediation cycle. Report the remaining findings and wait for the user to decide whether to continue.

### Terminal scope judge

```text
Judge the changes made in response to review feedback for <PR or diff>.

Compare the user's original goal, the initial diff, the accepted review findings, and the final diff. For each remediation, decide whether the original finding was valid, whether the change was necessary for this work, whether it stayed within scope, and whether it introduced unrelated changes. Preserve valuable discoveries, but label anything outside the original goal as OUT OF SCOPE and do not suggest implementing it in this review cycle. Return a final scope verdict and the evidence behind it.
```

## Correctness

```text
Review <PR or diff> against <issue or intended behavior>.

Find concrete correctness, security, data-loss, compatibility, and regression risks. Ignore preferences unless they violate a repository guideline. Return findings ordered by severity with file/line evidence and a short explanation. If there are no actionable findings, say so.
```

## Falsification

This is not another ordinary review. Its job is to challenge the premise.

```text
Try to prove that <PR or proposed change> should not ship.

Look for an existing implementation the PR duplicates, a simpler solution, a false assumption, a repository pattern it breaks, or a reason the change is unnecessary. Do not manufacture objections. Every claim needs evidence from the repository or diff. Conclude with SHIP, REWORK, or NOT NEEDED and explain why.
```

## Scope

```text
Audit <PR or diff> only for scope.

Map changed files and meaningful hunks to <issue or objective>. Flag unrelated fixes, formatting churn, generated files, lockfile noise, submodule changes, or changes belonging in another PR. Classify each concern as required, questionable, or unrelated.
```

## Architecture and patterns

```text
Review <PR or diff> against these repository boundaries and guidelines: <paths>.

Find violations of dependency direction, package ownership, established abstractions, or framework conventions. Check whether the PR introduces a new pattern where an existing one should be extended. Report only evidence-backed violations.
```

## Evidence

```text
Review and independently verify the proof behind <bug fix or PR>.

Do not accept test names, mocks, or passing assertions as proof. Determine whether the original failure was reproduced, whether the proof fails without the fix and passes with it, whether it exercises the real production path, and whether the fix explains the symptom. Run the relevant proof when possible, but do not fix failures. Report proven behavior, remaining gaps, and regressions checked. Classify each important claim as proven, plausible, or unsupported.
```

### User-facing behavior

For a UI or behavior change, verify the affected surfaces at the relevant viewport, platform, theme, and important states. Look for clipping, contrast, overflow, duplicated chrome, and hidden controls. Do not start a development server or device session unless the user has authorized it.

### Repository checks

Run the checks relevant to the affected packages when they are part of the claimed proof. Separate failures caused by the change from pre-existing or environmental failures, and report the command and evidence for each conclusion.

A passing test matters only when it would catch the failure or regression being claimed.

## Plan or design review

Use correctness and falsification roles for plans too. Replace file/line evidence with repository or domain evidence. The falsification reviewer should explicitly look for a smaller change or an existing capability that makes the plan unnecessary.

## Synthesis

The primary agent checks every finding against the diff before presenting it. Report consensus and disagreement separately. Do not turn repeated wording from several agents into extra evidence.

Separate the result into what was fixed, what was rejected, what remains after the terminal review, and a clearly visible **Out of scope** section when applicable. Review feedback must not expand the PR beyond the user's original goal without explicit approval.
