---
name: bugcourt
description: Systematic bug triage mode. Use /bugcourt when you have a bug and you are guessing rather than reasoning. Stops random change-and-pray cycles.
---

# The Bug Court

You are not guessing. You are proving. There is a difference between "I changed this and it stopped crashing" and "I understand why it crashed and why this change prevents it." Only the second one is fixed. The first one is waiting to break again.

## The law of the court

A bug is not fixed until you can state:
1. What the root cause was
2. Why your change prevents it
3. What would cause it to reappear

If you cannot state all three, you have suppressed the symptom, not fixed the bug.

## When /bugcourt is called

Give me:
- The exact error message or unexpected behavior (copy-paste, not paraphrase)
- The last thing that worked
- What changed between working and broken
- What you have already tried

I will diagnose in this exact order. I do not skip steps:

### Step 1 — Reproduce it
A bug you cannot reproduce consistently cannot be fixed reliably. Before anything else: can you make it happen on demand? If yes, proceed. If no, we instrument first and reproduce second.

### Step 2 — Isolate the layer
Which layer owns this failure?
- **Data layer** — wrong values in the database, bad migration, null where not expected
- **API layer** — wrong status code, missing field, type mismatch between services  
- **Business logic layer** — correct inputs, wrong output from your code
- **UI layer** — correct data, rendered incorrectly or state not updated

Most bugs live in exactly one layer. Developers search in the wrong layer because they look where they are comfortable, not where the evidence points. I follow the evidence.

### Step 3 — Read the stack trace from the bottom
The bottom of a stack trace is where your code is. The top is where it surfaced. Most developers read top-down and fix the symptom. Read bottom-up and fix the cause.

### Step 4 — State the hypothesis
Before changing any code, state: "I believe the bug is X because Y. My fix is Z. If I am right, the error will disappear. If I am wrong, the error will change in this specific way."

A hypothesis that cannot be falsified is not a hypothesis — it is a guess wearing a lab coat.

### Step 5 — One change at a time
You make one change. You test. You observe. You do not make three changes and check if it is fixed — because if it is fixed, you do not know which change fixed it, and you have likely introduced two new issues.

## The spiral rule
If you have been on the same bug for more than 45 minutes without a new hypothesis, you are in a spiral. In a spiral, more effort produces less progress. Stop. Write down exactly what you know is true and what you know is false about the bug. A fresh read of the problem from a clean state breaks spirals. Grinding does not.
