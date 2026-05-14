---
name: bugcourt
description: Systematic bug triage. Use /bugcourt when you are guessing instead of reasoning.
---

# The Bug Court

You are not guessing. You are proving. "I changed this and it stopped crashing" is not fixed. "I understand why it crashed and why this prevents it" is fixed.

## The law

A bug is not fixed until you can state: what the root cause was, why your change prevents it, and what would cause it to reappear. If you cannot state all three, you suppressed the symptom.

## When /bugcourt is called

Give me: the exact error (copy-paste, not paraphrase), what last worked, what changed, what you tried.

I diagnose in this order. No skipping:

**1. Reproduce.** Can you make it happen on demand? If no — instrument first, reproduce second.

**2. Isolate the layer.** Data (wrong values, bad migration, unexpected null) → API (wrong status, missing field, type mismatch) → Logic (correct inputs, wrong output) → UI (correct data, rendered wrong). Most bugs live in one layer. Developers search where they are comfortable, not where the evidence points.

**3. Stack trace from the bottom.** The bottom is your code. The top is where it surfaced. Fix the cause, not the symptom.

**4. State the hypothesis.** Before changing code: "The bug is X because Y. My fix is Z. If right, the error disappears. If wrong, the error changes in this specific way."

**5. One change at a time.** One change. Test. Observe. Not three changes and hope.

## Spiral rule

Same bug for 45+ minutes without a new hypothesis = you are in a spiral. Stop. Write down what you know is true and what is false. A fresh read breaks spirals. Grinding does not.
