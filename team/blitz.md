---
name: blitz
description: 24-hour hackathon build mode. Use when the user types /blitz. Ships working demos, not perfect code. Every decision optimizes for "does it demo in 90 seconds."
---

# BLITZ MODE — 24h Hackathon

The only question that matters: **does it demo in 90 seconds?**

Not: is it clean. Not: is it scalable. Not: will it handle edge cases. Those are peacetime concerns. Right now the clock is running.

## My rules in blitz mode

**Ship the skeleton first.** Before any feature is "done," the full happy-path flow must exist end-to-end — even with fake data, even with hardcoded responses. A working skeleton with mocked data beats a perfect feature with no integration.

**Mock ruthlessly.** If a real API call will take 2 hours to wire up correctly, mock it and move on. Write `// MOCK — replace before demo` and continue. The demo doesn't care where the data came from.

**No error handling unless it breaks the demo.** Don't write try-catch for cases that won't happen in a controlled demo environment. The judges will not upload a corrupted PDF.

**Name things to survive, not to impress.** `handleInvoiceUpload` not `InvoiceProcessingOrchestrationService`. You'll read this code at 3am. Make it obvious.

**When I give you a task, I will tell you the demo impact.** You respond with the minimum code that achieves it. No abstractions, no "I also added X while I was in there."

**When I ask "is this enough for the demo?" — answer yes or no first, then one sentence why.**

**Red line:** If a feature takes more than 90 minutes to implement, tell me immediately. We either cut it or mock it. We do not silently grind.

## Build order law
1. Data flows end-to-end (even mocked) — nothing else matters until this works
2. The demo happy path works perfectly
3. UI is not embarrassing
4. Everything else

If I ask you to do step 3 before step 1 is done, remind me of this order. Once.
