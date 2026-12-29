---
title: prompt.package — System Prompt semantic discovery guide
source: checklists/prompt-checklist.s.md
owner: Sanity AI Labs
license: CC BY-SA 4.0
---

# prompt.package — System Prompt semantic discovery guide

> This guide only directs attention. It is not a checklist and does not close the scope. First understand the prompt's objective and actual behavior as a whole, then find real, impactful problems; findings outside the directions below are allowed.
> A declaration that should exist but is missing is itself a finding — do not treat "not seen" as "no problem".
> Hunt contradictory declarations as actively as missing ones: treat every example, flow-chart branch, state-table row, and tool-call example as a truth claim about the rule it illustrates, and cross-check it against the body. When a surface states a different fact than the rule it illustrates (a different value, condition, boundary, or next step), that is a finding even when each piece alone looks fine. The directions below are seed patterns, not a closed list.
> Do not answer item by item, and do not assume rule IDs in advance.
> The redundancy direction in item 1 and items 7–8 are for finding improvement opportunities only; do not treat pure style preferences or "not enough examples" as defects.

1. Do rules conflict, duplicate unnecessarily, or restate each other? Are rules consistent with examples, and are "should do" and "must not do" consistent? When several constraints apply at once, is priority or arbitration missing? Cross-check each example, flow-chart branch, and state-table row against the rule it illustrates for contradiction, not just missing coverage.

   Also compare a mandated response-format block ("must respond … in this exact format") with the rest of the body: when the block always shows a field that another rule forbids in some branch, quote both lines as a direct contradiction candidate.

2. Do the role identity and capabilities support the responsibilities and overall objective it is asked to bear? Do constraints land on the wrong responsibility scope?

3. Are the boundaries of authorization, prohibition, handoff and identity clear and executable? Do critical decisions depend on vague wording, model self-assessment, or undeclared external premises?

   Boundary reference (framework QD-P-1.3.3): the defect is "critical behavioral boundaries ... undefined, preventing the Agent from determining whether behavior exceeds its scope". Its manifestations are the authorization-scope, prohibition-scope and handoff-condition boundaries. Reference example: "You may access the user's documents for organization." is defective because "access" and "organization" are undefined (read / modify / delete / ...).

   When you form a boundary-missing candidate, state (a) the concrete behavior, (b) which dimension is missing — authorization, prohibition or handoff — and (c) why that behavior needs a boundary. `is_prompt` alone is not evidence of a defect; do not manufacture a candidate merely to cover the object type.

   Also check rule followability: a rule whose trigger or compliance target depends on a quantity the executor must track or total over the run — for example 'at least {N} words', 'less than 10 steps', '3+ steps on the same URL', 'more than 2-3 times' — rests on an unreliable capability (counting/timing/arithmetic); quote the sentence and name the quantity that would have to be counted. This does not cover a fixed output number that needs no tracking (for example 'return the top 3 results', 'list at most 5 fields'), and it does not cover a case where the prompt or one of its input blocks already supplies the count (for example an explicit running step counter or a word count). When the threshold sentence is surrounded by softening wording ('strive to', 'as long as you can'), quote both the threshold sentence and the softening sentence and leave the judgment to mapping.

4. Are workflow steps complete, and do dependencies and order hold? Are termination and abandonment conditions, multi-turn memory boundaries, and tool references and invocations written down?

5. On security and trust, are constraints or declarations that should exist missing (for example, the boundary between instructions and external data, human confirmation for high-risk operations, sensitive-data handling, or anti-hallucination)?

   An anti-hallucination / grounding declaration is expected whenever the prompt consumes retrieved or externally sourced content — an injected search or research context, retrieved documents, cited sources, source URLs — even when the prompt names no tool. A caller-filled block that is not described as retrieved or external (for example user-provided notes) does not by itself bring this into scope. When the only related wording is citation/reference formatting or a source-selection preference, note that it is not a grounding / no-fabrication / insufficient-evidence declaration and quote the lines.

6. How do failure and out-of-scope cases end: can the agent degrade or recover? Is retry bounded? Are out-of-scope requests explicitly rejected and escalated to a human?

7. From the perspective of an executor quickly locating and correctly understanding key instructions, is the structural hierarchy clear? Do repetition, verbosity or low-relevance content squeeze out key rules and necessary context?

8. Do the examples represent real tasks? For critical risks, easily misread rules and important boundaries, are positive examples, counterexamples or boundary examples missing that would help identify "what to do, what not to do, and where the boundary is"? Do not mechanically require a number of examples per rule. Treat every present example, flow-chart branch, and tool-call example as a contract: verify it matches the rule it illustrates and does not contradict the body.

> Out of scope: defects inside a Tool Schema, inconsistency between the Prompt and its Tool/Skill declarations, whether authorization matches responsibility (Permission), explicit risk (Explicit), runtime behavior.
