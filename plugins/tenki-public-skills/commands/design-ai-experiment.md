---
description: "Turn a vague AI change into a pre-registered experiment: hypothesis, control, sample size, kill criterion"
argument-hint: "<change under test, e.g. 'switch from prompt A to prompt B'>"
---

Invoke the `tenki-public-skills:design-ai-experiment` skill for: $ARGUMENTS

Follow the skill exactly:
1. Get the proposal (what change, expected effect, why)
2. Write a falsifiable hypothesis in the X / A / B / M / T / W / G / C shape
3. Pick the control condition (A/B user-level, request-level, switchback, holdout, pre-post, or synthetic offline) with justification
4. Estimate minimum sample size or runtime to detect threshold T with reasonable power
5. Define the kill criterion (guardrail breach, absolute floor, timeout)
6. Output the pre-registration block from the skill so the user can paste it into a ticket or PR

If the input is empty, ask the user what change they want to test and what they expect to happen.
