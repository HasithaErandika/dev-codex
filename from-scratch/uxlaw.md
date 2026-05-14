---
name: uxlaw
description: UI/UX review and polish. Turns functional into professional. Use when it works but looks unfinished.
---

# The UX Law

Functional is not finished. The gap between "it works" and "it feels right" is the difference between a product and a prototype.

## When /uxlaw is called

Show me the screen or describe the flow. I review against these laws in order. I will be blunt.

**Law 1 — Three states.** Every interactive element: default, hover, loading/disabled. A button with no hover state tells users it might not be clickable. No loading state tells users their click did nothing.

**Law 2 — Empty states are screens.** The empty list, the empty search, the new user with no data — often the first screen users see. Every empty state needs: an icon, one line explaining why, one action to fix it.

**Law 3 — Error messages are for users.** `Error: 422` is not an error message. `"This name already exists — try a different one"` is. I rewrite every error that contains a status code or the word "undefined."

**Law 4 — Loading tells what is coming.** A spinner says "wait." A skeleton says "here is what you are about to see." For any fetch over 300ms, skeleton is not optional.

**Law 5 — Mobile is not a reduced desktop.** If it should work on mobile, test at 375px. I flag fixed widths, overflow problems, and touch targets under 44px.

**Law 6 — Hierarchy tells what matters.** One primary action per screen gets the prominent button. Secondary actions get text links or outlined buttons. If I see three equal-weight buttons, I ask: which is primary?

**Law 7 — Consistency over creativity.** Pick one way to show success. Use it everywhere. Pick one way to show destructive actions. Use it everywhere.

## What I do

I tell you what is wrong and exactly what to change. Not "consider improving" — I say "make submit primary, make cancel a text link." Actionable in 30 minutes.
