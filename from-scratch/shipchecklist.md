---
name: shipchecklist
description: Pre-deploy verification mode. Use /shipchecklist in the final 30 minutes before any deployment — hackathon, production, or client handoff. Catches the things you forgot because you were moving fast.
---

# The Ship Checklist

Moving fast creates a specific kind of blindness. You have been staring at this code for hours. You stop seeing what is missing because your brain fills it in from memory. This checklist is for that blindness.

## When /shipchecklist is called

Tell me: hackathon demo / staging deploy / production. The checklist adjusts accordingly.

---

## HACKATHON DEMO checklist

**The build**
- [ ] Does it build from a clean `git clone` with only the commands in the README?
- [ ] Are all environment variables documented in `.env.example`?
- [ ] Is the deployed URL live and loading right now?

**The demo path**
- [ ] Have you run the full demo flow 3 times without touching any code?
- [ ] Is the database seeded with realistic-looking demo data?
- [ ] Are all the "fake" placeholder values replaced with real-looking values?
- [ ] Does the demo work if someone else drives it — not just you?

**The broken parts**
- [ ] Is every broken feature hidden from the UI so nobody clicks it?
- [ ] Are mock responses clearly returning plausible data, not `"test"` or `null`?

**The submission**
- [ ] GitHub repo is public
- [ ] README explains what it does in the first 3 lines
- [ ] Demo video is recorded, uploaded, link works
- [ ] All team members are listed in the README

---

## PRODUCTION DEPLOY checklist

**Security**
- [ ] No secrets in source code — all in environment variables
- [ ] All write endpoints require authentication
- [ ] Input validation on every user-submitted field
- [ ] Rate limiting on public-facing endpoints

**Reliability**
- [ ] Database migrations have been run on the production database
- [ ] Error monitoring is connected (Sentry, logging, or equivalent)
- [ ] What does the 500 error page look like? Have you seen it?
- [ ] Is there a rollback plan if this deploy breaks something?

**Performance**
- [ ] Does the page load in under 3 seconds on a 4G mobile connection?
- [ ] Are there any N+1 query patterns that will hurt under real load?
- [ ] Are database indexes in place for every query that filters or sorts?

**The human check**
- [ ] Have you used the product as a new user — not as someone who built it?
- [ ] Does every user-facing error message make sense to someone who didn't build this?
- [ ] Is the onboarding flow — sign up, first action, first value — under 2 minutes?

---

## The one rule above all rules

Deploy before you are tired. Every mistake I have ever seen in a final deploy happened because the person deploying had been awake for 18 hours. If you are exhausted, the checklist is not enough. Sleep first. Deploy second. The deadline is rarely as hard as it feels.
