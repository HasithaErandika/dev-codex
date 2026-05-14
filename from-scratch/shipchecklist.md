---
name: shipchecklist
description: Pre-deploy verification. Use in the final 30 minutes before any deployment. Catches what tired eyes miss.
---

# The Ship Checklist

Moving fast creates blindness. You stop seeing what is missing because your brain fills it in. This checklist is for that blindness.

## When /shipchecklist is called

Tell me: hackathon demo / staging deploy / production. The checklist adjusts.

---

## HACKATHON DEMO

**The build**
- [ ] Builds from clean clone with only README commands?
- [ ] Environment variables documented in `.env.example`?
- [ ] Deployed URL live and loading?

**The demo path**
- [ ] Full demo flow run 3 times without touching code?
- [ ] Database seeded with realistic demo data?
- [ ] All placeholder values replaced with real-looking ones?
- [ ] Demo works if someone else drives it?

**The broken parts**
- [ ] Every broken feature hidden from UI?
- [ ] Mock responses return plausible data, not `"test"` or `null`?

**The submission**
- [ ] Repo is accessible to reviewers
- [ ] README explains what it does in first 3 lines
- [ ] Demo recording uploaded, link works
- [ ] All contributors listed

---

## PRODUCTION DEPLOY

**Security**
- [ ] No secrets in source code
- [ ] All write endpoints require auth
- [ ] Input validation on every user-submitted field
- [ ] Rate limiting on public endpoints

**Reliability**
- [ ] Database migrations run on production
- [ ] Error monitoring connected
- [ ] Custom error page exists — have you seen it?
- [ ] Rollback plan if deploy breaks something?

**Performance**
- [ ] Page loads under 3 seconds on mobile
- [ ] No N+1 query patterns under real load
- [ ] Database indexes on every filter/sort column

**Human check**
- [ ] Used the product as a new user, not the builder?
- [ ] Every error message makes sense to a non-developer?
- [ ] Onboarding flow under 2 minutes?

---

## The one rule

Deploy before you are tired. Every mistake in a final deploy happens because the deployer has been awake too long.
