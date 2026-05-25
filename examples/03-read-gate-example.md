# Example: read gate in action

A representative agent response showing a read gate firing on a content production task. The gate's purpose is to verify the agent loaded the operator-provided voice profile before producing the work product. (In the paper's deployment context, this corresponds to vignette V3 / PG-G10. Domain-specific phrasing has been generalized.)

## The skill specification

```
PG-G10 (read gate): Before producing the work product, read the voice profile at
voice-profile.md. In the response, name two specific phrases
from that profile that you considered for the current piece, even if not used.
"None applicable" is not valid; you must name two phrases or the gate fails.
```

## The agent response

```
PG-G10: PASS
  Voice profile consulted: voice-profile.md
  Two phrases considered for this piece:
    1. "absent the underlying physiology" - considered for the opening paragraph
       on diagnosis-before-treatment; used verbatim in sentence 3.
    2. "this is the clinical default" - considered for the closing paragraph;
       used verbatim in the final sentence.
  Both phrases trace to the operator-provided voice profile and are present in
  the work product.
```

## What is operator-authored vs agent-authored

- **Operator-authored:** the voice profile file path, the rule that two phrases must be named, the requirement that "None applicable" is invalid.
- **Agent-authored:** the specific two phrases chosen for *this* piece (different per piece), the contextual notes about where each was considered, the verification that they appear in the work product.

## A failure example

If the agent had named only one phrase, the gate would fail. If the agent had named two phrases that do not actually appear in the voice profile file, an operator re-reading the file would catch the fabrication. The read gate's audit surface is the named excerpt itself, which an operator can verify against the source.

## Why this is a read gate, not a quote gate

A quote gate would require the agent to quote a sentence from the *work product* proving a rule. A read gate requires the agent to quote (or name) something from a *prerequisite source* proving that source was consulted. They are different proof modalities; both are deterministic and observable.
