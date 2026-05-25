# Design principles for proof gates

Five principles distilled from the paper. The operator-authored skill or system prompt must satisfy all five for the agent's gate behavior to qualify as proof-gate discipline.

## 1. Every gate maps to a specific domain rule the operator wants enforced

Rules without gates are not gated. Generic test-and-lint passing is not a gate of a domain rule; a gate of *"no fabricated middle initial in any reference to person P"* is. The mapping from rule to gate is one-to-one, and the gate's purpose statement should name the rule explicitly.

## 2. Every gate-class has a deterministic verification mechanism, but the specific verification code is agent-authored per task

The skill specifies the gate-class (grep, quote, or read) and the schema for the proof artifact. The agent writes the specific regex, the specific quoted sentence, or the specific named reference for the work in front of it. Operator-authored = the discipline; agent-authored = the per-task instance.

## 3. Gates produce a deterministic proof artifact

A count, an exit code, a percentage, a verbatim quotation, a named reference. The artifact is observable and re-runnable. PASS, FAIL, and N/A are the only states; FAIL blocks pass-through; N/A requires explicit operator-justification grounded in the same proof modality (e.g., "no IVF reference in this passage; verified by grep returning empty for `IVF\\|in vitro`").

## 4. Failed gates block pass-through at the workflow boundary where the gate fires

Fix-before-return is the user-facing case. Fix-before-next-stage is the intra-pipeline case. Fix-before-handoff is the inter-agent case. The mechanism is identical; only the boundary differs. The contract is on what data shapes may pass through the boundary; data that does not satisfy the gate does not pass.

## 5. Ungrounded N/A is treated as failure

The agent must produce a justification for N/A that itself satisfies the proof properties (observable, deterministic, specific). *"Not applicable"* without explanation is not a satisfying proof. *"No IVF reference in this passage; verified by grep returning empty for `IVF\\|in vitro`"* is.

## Related: failure escalation

When the agent cannot satisfy the gate after revision, the contract-level choice is: halt with diagnostic, ask the operator for help, or skip with explicit justified N/A. The discipline does not mandate one of these, but requires the choice be specified in the skill so the agent knows what to do.
