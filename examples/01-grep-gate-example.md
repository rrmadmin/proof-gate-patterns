# Example: grep gate in action

A representative agent response from a code-review skill in our deployment. The skill instructs the agent to fix an error-handling bug and then write a sibling-scan grep gate for the specific pattern it just fixed. The grep regex did not exist in any file before the agent wrote it.

## The fix

```
Fixed billing endpoint to wrap throw in try/catch:

functions/api/billing/create-checkout.js:88
- throw err;
+ try { throw err; } catch (e) { return errorResponse(e); }
```

## The agent-authored grep gate

The agent then writes:

```
G1: pattern=`throw err;` dir=`functions/api/billing/` matches=3
  files=[create-checkout.js:88, stripe-webhook.js:142, portal.js:67]
  (Note: create-checkout.js:88 is the file I just fixed; verifying surrounding context to confirm
  the wrap is in place. stripe-webhook.js:142 and portal.js:67 contain the same pre-fix pattern
  and need revision.)
```

The agent then revises the two sibling files, re-runs the grep:

```
G1: post-revision grep=`throw err;` dir=`functions/api/billing/` matches=1
  (create-checkout.js:88; verified by reading: line 88 is inside try block at line 87, wrapped
  per the fix above)
G1: PASS
```

## What is operator-authored vs agent-authored

- **Operator-authored:** the skill's instruction that says "after every fix, write a sibling-scan grep for the pattern you just fixed, run it across the surrounding directory, quote the matches, revise siblings before declaring complete."
- **Agent-authored:** the specific regex `throw err;`, the specific directory `functions/api/billing/`, the specific list of matching files, the specific revisions to each match.

The skill does not specify the regex; the agent picks it based on what it just fixed.
