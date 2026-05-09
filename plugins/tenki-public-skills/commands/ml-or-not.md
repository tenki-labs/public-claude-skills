---
description: "Decide whether ML is the right tool for a problem: 7-gate pre-check returning yes / no / not yet with a defended verdict"
argument-hint: "<problem description, feature, or 'should we use ML for X'>"
---

Invoke the `tenki-public-skills:ml-or-not` skill for: $ARGUMENTS

Follow the skill exactly:
1. Restate the problem (input, output, who acts on it, cost of being wrong)
2. Run the seven gates (rules, stability, data, volume, tolerance, drift, economics)
3. Render the verdict as YES / NO / NOT YET, defended in 2 to 4 sentences
4. If NO or NOT YET, propose the cheaper alternative concretely (not just "use a rules engine")
5. Output the structured verdict block from the skill

If the input is empty, ask the user what problem they are scoping and where ML is being considered.
