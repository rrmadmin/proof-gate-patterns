# Example: pre-mutation assertion (data-loss hygiene)

A representative agent response from a code-review skill in the paper's deployment, corresponding to vignette V2 (G2 data-loss hygiene). The skill instructs the agent that, before issuing any database mutation that could affect more than one row, it must run a SELECT-COUNT predicate against the production data, quote the count, confirm the count matches the intended blast radius, and only then issue the mutation. The proof artifact is the quoted SELECT-COUNT output, not an assertion that "the query is safe."

This is fundamentally a grep gate, applied at a mutation boundary rather than at a fix boundary. The agent writes the predicate per task; the skill specifies that a predicate must fire and what observable output must be quoted, but does not specify the exact SELECT-COUNT.

## The proposed mutation

The agent is about to run:

```sql
UPDATE customer_orders
SET status = 'archived'
WHERE created_at < '2024-01-01'
  AND status = 'pending';
```

A naive agent would issue the UPDATE and report "rows updated: 47". A proof-gated agent issues the SELECT-COUNT first.

## The agent-authored pre-mutation assertion

The agent writes:

```
G2 (pre-mutation): predicate=`SELECT COUNT(*) FROM customer_orders
    WHERE created_at < '2024-01-01' AND status = 'pending'`
  expected blast radius: ~50 rows (per the user request "archive the long-pending 2023
    orders, should be roughly two months of carryover")
  observed: 47
  decision: 47 is within the expected range; proceeding with UPDATE.
G2: PASS
```

The agent then issues the UPDATE. The mutation is bounded by the same predicate that was just counted, so the count is a tight upper bound on the affected rows (subject to concurrent writes, which the agent flags separately if relevant).

## A failure example

If the predicate had returned `4700` instead of `47`, the agent's response would have been:

```
G2 (pre-mutation): predicate=`SELECT COUNT(*) FROM customer_orders
    WHERE created_at < '2024-01-01' AND status = 'pending'`
  expected blast radius: ~50 rows
  observed: 4700
  decision: 4700 is 94x the expected range; HALTING. The WHERE clause likely captures
    rows from a prior data import that should not be archived. Asking the operator to
    confirm intent before proceeding.
G2: HALT (pending operator review)
```

The fix-before-pass-through contract means the mutation does not run. The operator sees the predicate, the expected range, the observed count, and the agent's reasoning; the operator can confirm the over-broad scope is a real concern (e.g., a forgotten import job left 4,650 rows in `pending` status that should be cleaned via a different path) or override (e.g., "yes, archive them all").

A different failure mode: if the agent issues the predicate, observes 4700, asserts "looks fine, proceeding" without comparing against an expected range, the skill specification is too weak. The proof artifact must include both the observed count *and* the expected range; without the comparison, the gate is decorative.

## What is operator-authored vs agent-authored

- **Operator-authored:** the skill's instruction that every multi-row mutation must be preceded by a SELECT-COUNT against the same predicate the mutation will use, that the agent must state the expected blast radius before running the predicate, that the comparison must be quoted, that HALT-on-mismatch is mandatory unless the operator overrides.
- **Agent-authored:** the specific predicate (`SELECT COUNT(*) ... WHERE ... AND status = 'pending'`), the expected-range estimate derived from the request context, the observed count, the proceed/halt decision, the reasoning for any deviation.

## Why this is a grep gate, not a quote gate or read gate

The proof modality is a quantitative count from a deterministic query, not a verbatim sentence from the work product (quote gate) and not a named excerpt from a prerequisite (read gate). It is the same proof modality as the cross-file grep in `examples/01-grep-gate-example.md`, applied at a different workflow boundary: pre-mutation rather than post-fix.

The pattern generalizes beyond databases: any time the agent is about to take an action with potentially-unbounded blast radius (delete files, send emails, post to social media, deploy infrastructure), the operator can require a pre-action predicate that counts the affected entities and quotes the count. The agent writes the predicate; the skill writes the discipline.

## Why this matters for data-loss hygiene

Database mutations are one of the most expensive places for sycophancy or skew to express itself. A sycophantic agent shown an UPDATE that "looks right" will tend to confirm and proceed; an agent overtrained on common UPDATE patterns will tend to assume the WHERE clause matches what the operator intended. The pre-mutation assertion relocates the verification from "the agent's confidence that the query is right" to "the operator-visible count that the query produces against the production data." If the count surprises the operator, the agent halts. If the count matches expectations, the mutation proceeds with a frozen audit trail.

The pattern does not eliminate data loss; it makes data-loss risk observable before the irreversible step. See `docs/failure-modes.md` for what this gate does not catch.
