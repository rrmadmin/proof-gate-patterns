# Operator discipline: a four-step process for designing a gate-set

The operator who adds proof gates to an existing agent's skill or prompt follows four steps.

## 1. Enumerate the work-product classes the agent produces

A fix, a paragraph, a database write, a multi-step plan, a generated image-prompt, a code-review summary. Each work-product class is a candidate trigger point for one or more gates.

Examples:
- A code-review agent: each *applied fix*; each *mutation site touched*; each *cross-file pattern revision*.
- A clinical-voice copywriter agent: each *produced paragraph*; each *finished commentary*; each *post-revision draft*.
- A planning agent: each *decomposed subtask*; each *handoff to a sub-agent*.

## 2. For each work-product class, list the domain rules that bind on it

What must be true about each instance of this work-product class? Be precise. Examples:
- *No leaked exception messages in production error-handling code.*
- *No IVF promotion in passages about reproductive medicine.*
- *No insert without ON CONFLICT in multi-row writes to D1.*
- *No plan step that skips a stated required dependency.*

The rule list is reactive: it grows as incidents reveal unenforced rules. Do not try to enumerate completely up front. The discipline trades completeness for *necessary-vs-sufficient* coverage per identified rule.

## 3. For each rule, choose the gate-class that fits

- **Grep** when the rule reduces to pattern presence or absence (use Pattern 01).
- **Quote** when the rule reduces to a specific sentence or value being present in the work product (use Pattern 02).
- **Read** when the rule reduces to proving a prerequisite was consulted (use Pattern 03).

For rules that require subjective judgment (tone, clarity, architectural elegance), proof gates are not the right tool; consider an LLM-as-judge gate or operator review instead. See `docs/necessary-vs-sufficient.md`.

## 4. Encode the trigger and the response-shape contract

In the skill or system prompt, specify:
- *When the gate must fire* — tied to work-product class, not to turn count.
- *What proof artifact must travel with the workflow artifact* — the verbatim format per pattern.
- *What happens on FAIL or N/A* — fix-before-pass-through, with the failure-escalation choice (halt / ask / justified N/A).

Once the rule list is known, a skill author can produce a gate-set for a new agent in a single sitting. The discipline is mechanical; the domain expertise lives in steps 2 and 3 (which rules matter, which gate-class fits each).

## A note on the order

Steps 1 and 2 are interleaved in practice. Often you discover a new work-product class because an incident reveals a rule that binds on it and you didn't have a category for that work. Treat the four steps as a checklist, not a strict sequence.

## Related

See [`design-principles.md`](design-principles.md) for the five invariants your gate-set must satisfy (the *properties* of a good gate-set). The four steps here are the *process* for building one; the five principles are the *invariants* the result must hold. They are two framings of the same activity.
