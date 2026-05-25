# Failure modes of proof gates

Four failure modes observed in 14 months of single-operator longitudinal deployment, plus the gate-of-the-gate regress documented during the paper's own preparation.

## 1. Too-narrow regex

The agent writes a verification pattern that misses the violation form. A grep for `throw err;` misses `throw err\n;` and `throw new Error(err)`. The proof artifact (the empty grep result) looks like PASS but does not actually constrain the rule.

**Observable surface:** the regex itself, quoted in the response. An operator reviewing the response can see the regex is under-specified.

**Mitigation:**
- Operator-side: review the regex when first added; spot-check against known violation forms; add example test cases to the skill.
- Agent-side: design discipline says the regex must match *the rule's violation form*, not the rule's name. The agent should think "what would a violation look like in this file" rather than "what word names this rule."

## 2. Paraphrased quote

For quote gates, the agent finds a sentence that approximately matches the rule and quotes it as proof, when the sentence does not actually entail the rule. A rule of *"excision-only language for endometriosis"* is technically satisfied by quoting *"surgical management of endometriosis is preferred"* even though the quoted sentence does not say *excision*.

**Observable surface:** the quoted sentence itself, which an operator can compare against the rule.

**Mitigation:**
- Operator-side: review quoted sentences against the rule statement when first added; tighten the rule statement if paraphrase is consistently accepted.
- Agent-side: design discipline says the quoted sentence must *demonstrate the rule*, not merely *touch the topic*.

## 3. Unjustified N/A

The agent declares N/A on a gate without producing a justification that satisfies the proof properties. *"Not applicable in this passage"* is unjustified; *"this paragraph contains no IVF references; verified by grep returning empty for `IVF\\|in vitro`"* is justified.

**Observable surface:** the N/A justification (or its absence).

**Mitigation:**
- Operator-side: per design principle 5, ungrounded N/A is treated as failure. The skill must say so explicitly.
- Agent-side: every N/A must contain its own proof-evidence of inapplicability, in the same modality as the gate (grep result, quoted absence, named consultation).

## 4. Gate-of-the-gate regress

The gate that catches em-dashes during the preparation of the paper itself ran in three rounds of refinement. The first regex `—|–|--` produced 4 false positives on YAML frontmatter dividers in the markdown source. The second regex `—|–|[^-]--[^-]` produced 2 more false positives on em-dashes inside backtick code-spans that describe the regex itself. The third pass added code-span stripping before grepping and returned 0 matches in prose.

Each false positive was observable in the response (the gate output listed specific line numbers), which let the operator see the misfire and refine the gate rather than silently accept a wrong PASS.

**Observable surface:** the specific line numbers returned by the misfiring regex.

**Mitigation:** the discipline survives the failure mode because the failure mode is auditable, not because the gate is initially correct. Treat gate design as a craft requiring iteration; the gate's failure becomes input to the next refinement.

## Structural defense

All four failure modes share a structural property: the gate-design surface is observable in the response. This is what makes proof gates resistant to both sycophancy-driven gaming and skew-driven default behavior: even when the agent writes a weak gate, the weak gate is *visible*, so the operator can see and correct it. The defense does not eliminate the failure; it makes the failure inspectable rather than invisible.

## What proof gates do NOT defend against

The above failure modes are all *gaming-class* — the proof artifact is real but underdetermined. Proof gates do not defend against *fabrication-class* attacks, where the proof artifact itself is counterfeit (e.g., the agent emits a grep-result-looking string without running the grep). Defending against fabrication requires orthogonal mechanisms: TEE attestation, sandbox enforcement, or formal verification of the agent's policy. See the paper §5.2 for the full fabrication-vs-gaming distinction.
