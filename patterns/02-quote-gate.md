# Pattern 02: Quote gate

A quote gate requires the agent to find and quote a specific sentence from its own output proving a rule was followed. The agent picks the sentence per task; the skill specifies that a quote gate must fire and what the rule is, but does not specify which sentence the agent must quote.

## When to use

When the rule reduces to *a specific sentence or value being present* in the work product. Examples:
- *Every IVF mention must appear in a contrast or comparison context, not endorsement* (PG-G3 in deployment)
- *Excision-only language for endometriosis* (excised, not ablated)
- *Disclaimer must be present in the minimal-tier insights*
- *Every statistic must trace to the abstract or full text*

## Skill specification

```
After producing the work product, for every applicable quote gate:
1. Find the specific sentence in your output that satisfies the rule.
2. Quote it verbatim in your response as:
     GATE-NAME: PASS (quoted: "exact sentence from the work product")
3. If no satisfying sentence exists, either:
   (a) revise the work product to include one, or
   (b) produce a justified N/A naming why the rule does not apply to this passage.
4. Do not complete the task until the gate passes or you produce a justified N/A.
```

## Proof artifact format

The proof artifact is the verbatim quotation. Examples:

- `PG-X1: PASS (quoted: "Unlike IVF, restorative reproductive medicine aims to restore underlying physiology.")`
- `PG-X2: PASS (quoted: "Surgical excision of endometriosis lesions, performed by an experienced excision surgeon, remains the most evidence-supported approach.")`
- `PG-X3: N/A (no IVF mention in this passage; verified by absence)`

The quoted sentence must actually appear in the work product (not paraphrased), and it must actually demonstrate the rule (not merely mention the topic).

## What this gate does NOT do

- Does not catch *paraphrased quotes* that mention the topic without proving the rule (the *paraphrased-quote* failure mode; see `docs/failure-modes.md`).
- Does not verify factual accuracy of the quoted content.
- Does not work for rules that depend on cumulative judgment across many sentences (use a counting / aggregation gate variant for that, if needed).

## Worked example

See `examples/02-quote-gate-example.md`.
