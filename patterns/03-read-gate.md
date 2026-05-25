# Pattern 03: Read gate

A read gate proves a prerequisite was loaded by quoting an excerpt from a file, memory, or external reference the agent claims to have consulted. The agent picks the specific excerpt per task; the skill specifies that a read gate must fire and what file or category of reference must be cited, but does not specify the exact excerpt.

## When to use

When the rule reduces to *prove a prerequisite was consulted* before producing the work product. Examples:
- *Prove the voice profile was loaded by naming two specific phrases from it* (PG-G10 in deployment)
- *Prove the deployment context file was read by quoting the relevant section*
- *Prove the prior-art search was performed by naming the references checked*
- *Prove the SSOT was consulted by quoting the entry that governs this decision*

## Skill specification

```
Before producing the work product, for every applicable read gate:
1. Load the prerequisite file, memory, or external reference the rule names.
2. In your response, quote a specific excerpt (or name a specific entry / phrase / section)
   demonstrating you consulted it.
3. Format as:
     GATE-NAME: PASS (consulted [reference]; quoted: "specific excerpt naming what was loaded")
4. Do not produce the work product until the read gate passes.
```

## Proof artifact format

The proof artifact is the verbatim excerpt or named entry. Examples:

- `PG-X1: PASS (consulted voice-profile.md; phrases considered: "absent the underlying physiology", "this is the clinical default")`
- `PG-X2: PASS (consulted employee-handbook.json SSOT; entry "alice-smith" lists role as "Engineering Director")`
- `PG-X3: PASS (consulted internal-search-cli for relevant addenda via `search-cli "<topic>" --intent=cite`; result: "no addendum applicable")`

The excerpt must actually appear in the referenced source (verifiable by an operator re-reading the source), and naming the source without quoting an excerpt does not satisfy the gate.

## What this gate does NOT do

- Does not verify the agent *used* the prerequisite, only that the agent *loaded* it.
- Does not catch agents that load the prerequisite and ignore its content.
- Combines well with a quote gate on the work product itself to verify the prerequisite's content actually shaped the output.

## Worked example

See `examples/03-read-gate-example.md`.
