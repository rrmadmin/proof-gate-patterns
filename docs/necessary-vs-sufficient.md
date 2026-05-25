# Necessary vs sufficient gating

The discipline does not promise *complete* gate-set coverage. The rule set is not closeable: rules emerge as incidents reveal them, edge cases appear, and the operator's understanding evolves. Asking "when is the gate-set complete?" presupposes a closed rule set, which is false in practice. The right question is necessary-vs-sufficient.

## Necessary gate

A gate is **necessary** for a rule when the rule cannot be claimed enforced without it.

For a rule of *"no fabricated middle initial in any reference to person P"*, the necessary gate is at minimum a pattern-match against the canonical form (or against the known-wrong forms). Without that minimum gate, no claim of enforcement can be made; the rule is unenforced regardless of any other gates that fire.

## Sufficient gate-set

A gate-set is **sufficient** for a rule when it establishes enforcement to the depth the operator requires for the rule's stakes.

For the same fabricated-initial rule, defense-in-depth (the necessary gate, plus a pre-commit hook, plus a worker `/ingest` gate, plus a weekly live scan) is sufficient under the operator's stakes assessment. Sufficiency is a calibration to consequence; necessary is a minimum.

## Three implications

1. **Gate-set evolution is reactive.** New rules are added when incidents expose them, not when an a-priori enumeration concludes. The G-IDENTITY gate in deployment was added after a real fabricated-middle-initial incident; the rule existed before, the gate did not.

2. **The discipline does not promise no rule will slip through.** It promises that for the rules the operator has identified, the necessary minimum exists and the sufficient depth is calibrated to stakes.

3. **The gate-set is auditable.** An operator can review which rules are gated and at what depth, even when the universe of possible rules is unbounded. The discipline trades the impossible goal of completeness for the achievable goal of explicit gate-coverage per identified rule.

## Practical consequence for skill design

When adding a new rule to the gate-set:

- **Always** add at least one necessary gate (the minimum). Without it, you cannot claim the rule is enforced at all.
- **Sometimes** add additional gates for defense-in-depth. The number depends on rule stakes. A rule whose violation produces a public retraction warrants 3-4 layers; a rule whose violation is reader-visible-and-easily-corrected may need only the necessary minimum.
- **Always** review the gate-set audit log after each significant content production cycle. The audit log is the gate-firing record; review surfaces gates that did not fire when they should have, and gates that fire too often without catching real violations.
