# Example: quote gate in action

A representative agent response from a clinical-voice copywriter skill in the paper's deployment. The skill instructs the agent to apply 14 quote gates per produced paragraph; the example below shows three of them firing on a single paragraph.

> **Note on domain language:** the work product below uses clinical-domain phrasing from the paper's vignettes (reproductive-medicine subject matter). The gate mechanics are domain-agnostic: substitute your own domain's rules for the IVF / restorative-medicine examples. The structure (operator-authored gate spec, agent-authored quote-line proof, fix-before-pass-through semantics) is what generalizes.

## The work product (excerpt)

```
Restorative reproductive medicine aims to identify and treat the underlying
physiological dysfunction contributing to infertility. Unlike IVF, restorative
reproductive medicine targets the cause rather than the symptom, with treatments
ranging from hormonal restoration to surgical correction of endometriosis through
excision. The clinical default is to seek diagnosis before intervention.
```

## The agent-authored quote gates

```
PG-G1 (no em-dashes in output): PASS (regex `[—–]` returned 0 matches in this paragraph)

PG-G3 (every IVF mention must appear in contrast or comparison context, never endorsement):
  PASS (1 IVF mention found; quoted: "Unlike IVF, restorative reproductive medicine targets
  the cause rather than the symptom"; contrast context verified by adjacent "Unlike" framing
  and the affirmative claim about RRM that follows)

PG-G10 (prove operator-provided voice profile was loaded):
  PASS (voice profile voice-profile.md consulted; phrases considered for this paragraph:
  "absent the underlying physiology" and "this is the clinical default"; the second appears
  verbatim in the final sentence)
```

## What is operator-authored vs agent-authored

- **Operator-authored:** the 14 gate definitions in the skill (which rules require quote-line proof; what voice profile to consult for PG-G10; what IVF context counts as contrast vs endorsement).
- **Agent-authored:** the specific sentences quoted for PG-G3, the specific voice phrases considered for PG-G10, the specific grep regex for PG-G1 (run against this specific paragraph's text), the per-gate PASS / FAIL / N/A determination.

## A failure example

If the agent had written *"Surgical management of endometriosis is preferred"* and tried to satisfy a hypothetical *"excision-only language for endometriosis"* gate with that sentence, the gate would fail because the quoted sentence does not say *excision*. This is the *paraphrased-quote* failure mode (see `docs/failure-modes.md`); the failure would be observable because the quoted sentence is in the response, allowing the operator to compare against the rule.
