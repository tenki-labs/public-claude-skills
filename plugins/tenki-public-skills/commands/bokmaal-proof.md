---
description: "Proofread Norwegian bokmål technical or business text for register, anglicisms, sentence rhythm, særskriving, Språkrådet recommendations"
argument-hint: "<Norwegian bokmål text, or path to a Norwegian document>"
---

Invoke the `tenki-public-skills:bokmaal-proof` skill for: $ARGUMENTS

Follow the skill exactly:
1. Confirm scope (register, audience, edit mode); default to profesjonelt-nøytral, fagpublikum, in-place rewrite if user does not answer
2. Run the six passes separately (anglicisms, sentence rhythm, register drift, pronoun and tone, Språkrådet, særskriving)
3. Produce the output in the user's chosen mode (in-place rewrite or comments-only) with the Norwegian-language summary block
4. Offer the follow-up about applying to the rest of the document or adjusting the register

If the input text is in nynorsk, stop and ask the user. This skill is bokmål only.
If the input is empty, ask the user for the Norwegian text or document path.
