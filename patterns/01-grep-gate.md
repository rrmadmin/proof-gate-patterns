# Pattern 01: Grep gate

A grep gate asserts that a pattern does or does not appear in a file, directory, or response body. The agent writes the specific regex per task; the skill specifies that a grep gate must fire and what the gate-class is, but does not specify the exact regex.

## When to use

When the rule reduces to *pattern presence* or *pattern absence*. Examples:
- *No banned phrase appears in output* (PG-G2 in deployment)
- *No em-dash characters in prose body* (PG-G1)
- *No leaked exception messages in error-handling code*
- *Every sibling file with a fixed pattern has been revised* (PG-G1 / G1-style cross-file)

## Skill specification

In the operator-authored skill, add something like:

```
After producing the work product, for every applicable grep gate:
1. Write a grep regex that matches the rule's violation form (or its compliance form, for absence-style rules).
2. Run the grep against the file or directory the rule binds on.
3. Quote the matches inline in your response as:
     GATE-NAME: PASS|FIXED|N/A (count, sample matches if any)
4. On FAIL, revise the work product until the grep returns the expected result.
   Do not complete the task until the gate passes or you produce a justified N/A.
```

## Proof artifact format

The proof artifact for a grep gate is the count and (optionally) the matched lines. Examples:

- `PG-X1: PASS (0 matches in 487-word draft)`
- `PG-X2: FIXED (3 matches → revised; final scan 0)`
- `PG-X3: N/A (rule does not apply: no IVF reference in this passage; verified by grep returning empty for `IVF\\|in vitro`)`

The N/A form must contain its own grep-evidence of inapplicability; ungrounded N/A is treated as failure.

## What this gate does NOT do

- Does not catch violations the regex does not anticipate (the *too-narrow regex* failure mode; see `docs/failure-modes.md`).
- Does not verify *content quality* — only pattern presence/absence.
- Does not work for rules that require semantic judgment.

## Worked example

See `examples/01-grep-gate-example.md`.
