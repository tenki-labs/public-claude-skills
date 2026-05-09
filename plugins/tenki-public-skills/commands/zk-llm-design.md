---
description: "Design a zero-knowledge LLM system: threat model, proof statement, scheme selection, feasibility check"
argument-hint: "<system description, model size, or trust requirement>"
---

Invoke the `tenki-public-skills:zk-llm-design` skill for: $ARGUMENTS

Follow the skill exactly:
1. Build the threat model (who is verifier, who is prover, what they distrust)
2. Define what is being proved (model integrity, input integrity, weight privacy, output property, training provenance)
3. Pick the scheme (Halo2, Plonk, STARKs, FHE, TEE) using the table in the skill
4. Run the feasibility check against the user's model size
5. Produce the one-page design doc and end with a "smallest viable v0" recommendation

If the input is empty, ask the user for the system they are designing and what trust requirement is driving the ZK choice.
