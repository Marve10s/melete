# Investigation sub-agents

Investigation agents are read-only unless the user also asks for a fix. Use separate agents when competing explanations would benefit from independent evidence.

## Root cause

```text
Investigate <symptom> without changing code.

Identify the strongest supported cause, competing hypotheses, and the evidence for or against each. Distinguish observation from inference. Point to the relevant code, runtime evidence, or history. State what remains unknown and the smallest next action that would resolve it.
```

Do not tell the agent the suspected cause unless its role is to test that exact hypothesis. Otherwise the prompt anchors the investigation.

## Challenge a hypothesis

```text
Assume this hypothesis may be wrong: <hypothesis>.

Find evidence that would falsify it, alternative explanations that better fit the symptom, and any repository behavior the hypothesis ignores. Conclude supported, weakened, falsified, or insufficient evidence.
```

## Architecture or design exploration

```text
Investigate how <capability> should fit this repository before implementation.

Find the closest existing patterns and boundaries. Compare the smallest viable approaches, including doing nothing or extending an existing path. Return trade-offs and a recommendation; do not implement it.
```

The primary agent should combine independent investigations by evidence, not by majority vote.
