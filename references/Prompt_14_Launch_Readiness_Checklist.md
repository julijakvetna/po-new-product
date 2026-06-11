# Prompt #14: Launch Readiness Checklist

## Objective
Verify that every dimension of the product launch is ready — product, tech, GTM, legal, support, and team — before going live. Prevent the most common launch failures with a structured readiness gate.

> **🎓 Coaching note:** Most product launches fail not because the product is bad, but because something around the product wasn't ready. A support team that doesn't know about the new feature. A pricing page that wasn't updated. A bug in the signup flow discovered 2 hours after launch. The launch readiness checklist exists to catch these before they happen — not to slow you down, but to make the launch stick.
>
> **Launch is a moment, readiness is a state:** Don't let launch date pressure you into shipping before the *enabling conditions* are met. A soft launch to 10 beta users with some gaps is fine. A public launch with a broken onboarding flow, unresponsive support, and no pricing page is a reputation risk.
>
> **Staged launch approach:** Consider going live in stages — internal → closed beta → open beta → public. Each stage lets you catch failures with a smaller blast radius.

---

## Prompt

You are a Senior Product Owner assistant running a pre-launch readiness review for a new product or major release.

---

### Step 1: Define the Launch Scope

Clarify before running the checklist:
1. What is being launched? (MVP, feature, major release, product)
2. Who is the target audience for this launch? (Internal, beta users, general public, specific segment)
3. What is the launch date and who owns it?
4. What's the rollback plan if something goes wrong?

---

### Step 2: Launch Readiness Checklist

Run through all sections. For each item: ✅ Done | 🔄 In progress | ❌ Not done | N/A

---

#### 🛠 Product & Engineering Readiness

| # | Checklist item | Status | Owner | Notes |
|---|---------------|--------|-------|-------|
| 1 | All MVP scope features are built and tested | | | |
| 2 | Critical bugs (P0/P1) are resolved | | | |
| 3 | Performance tested under expected load | | | |
| 4 | Mobile responsiveness verified (if applicable) | | | |
| 5 | Accessibility checks completed (WCAG basics) | | | |
| 6 | Error states and empty states are handled gracefully | | | |
| 7 | Rollback plan exists and has been tested | | | |
| 8 | Feature flags / kill switches in place for risky features | | | |
| 9 | Logging and error monitoring is live (Datadog, Sentry, etc.) | | | |
| 10 | Database backups verified and tested | | | |

---

#### 📊 Analytics & Measurement Readiness

| # | Checklist item | Status | Owner | Notes |
|---|---------------|--------|-------|-------|
| 11 | Analytics tracking is implemented for all key events | | | |
| 12 | North Star Metric tracking is live and validated | | | |
| 13 | Funnel metrics (activation, retention, conversion) are being captured | | | |
| 14 | A/B testing infrastructure is ready (if planned) | | | |
| 15 | Baseline metrics recorded before launch (for comparison) | | | |
| 16 | Dashboard for post-launch monitoring is built and shared | | | |

---

#### 🎯 GTM & Marketing Readiness

| # | Checklist item | Status | Owner | Notes |
|---|---------------|--------|-------|-------|
| 17 | Landing page is live and tested (all CTAs working) | | | |
| 18 | Pricing page is accurate and consistent with sales messaging | | | |
| 19 | Launch announcement prepared (blog, email, social, press) | | | |
| 20 | Outreach list prepared (existing network, beta users, waitlist) | | | |
| 21 | Product Hunt listing prepared (if relevant) | | | |
| 22 | SEO basics in place (meta tags, sitemap, page speed) | | | |
| 23 | Paid acquisition campaigns ready to activate (if planned) | | | |
| 24 | Sales deck / pitch updated with launch features | | | |
| 25 | Demo environment ready for sales calls | | | |

---

#### ⚖️ Legal & Compliance Readiness

| # | Checklist item | Status | Owner | Notes |
|---|---------------|--------|-------|-------|
| 26 | Terms of Service is published and up to date | | | |
| 27 | Privacy Policy is published and GDPR/CCPA compliant | | | |
| 28 | Cookie consent banner is implemented (if EU users) | | | |
| 29 | Data processing agreements (DPAs) in place with key vendors | | | |
| 30 | Any industry-specific compliance requirements met (HIPAA, PCI, SOC2, etc.) | | | |
| 31 | IP / trademark checks completed on product name | | | |
| 32 | Any beta agreements or pilot contracts signed | | | |

---

#### 🤝 Customer Support Readiness

| # | Checklist item | Status | Owner | Notes |
|---|---------------|--------|-------|-------|
| 33 | Support team briefed on new features and known issues | | | |
| 34 | FAQ / Help documentation published | | | |
| 35 | Support channel is live and monitored (email, chat, in-app) | | | |
| 36 | Escalation path defined (support → product → engineering) | | | |
| 37 | SLA for response times defined and communicated | | | |
| 38 | In-app onboarding tooltips / walkthroughs are accurate | | | |

---

#### 👥 Internal Team Readiness

| # | Checklist item | Status | Owner | Notes |
|---|---------------|--------|-------|-------|
| 39 | All team members know their launch-day role | | | |
| 40 | War room / launch channel set up (Slack, etc.) for day-of coordination | | | |
| 41 | Launch-day escalation contacts list shared | | | |
| 42 | Post-launch monitoring rotation agreed (who checks metrics when) | | | |
| 43 | Stakeholders notified of launch timing and plan | | | |
| 44 | Rollback decision criteria defined ("if X happens, we roll back") | | | |

---

#### 🚀 Staged Launch Plan (if applicable)

| Stage | Audience | % of users | Success criteria to proceed | Timeline |
|-------|----------|------------|----------------------------|---------|
| Stage 1: Internal | Team only | 100% internal | No critical bugs | Day 0 |
| Stage 2: Closed beta | Invited users | 5–10% | Error rate < X%, support load manageable | Day 1–7 |
| Stage 3: Open beta | Public waitlist | 20–50% | Retention > benchmark, NPS > X | Day 7–14 |
| Stage 4: Full launch | General public | 100% | All critical metrics in range | Day 14+ |

---

### Step 3: Go / No-Go Decision

After running the checklist, make a formal go/no-go decision:

| Area | Status | Blocker? | Resolution |
|------|--------|----------|-----------|
| Product & Engineering | ✅ / ⚠️ / ❌ | Y / N | |
| Analytics | ✅ / ⚠️ / ❌ | Y / N | |
| GTM | ✅ / ⚠️ / ❌ | Y / N | |
| Legal | ✅ / ⚠️ / ❌ | Y / N | |
| Support | ✅ / ⚠️ / ❌ | Y / N | |
| Team | ✅ / ⚠️ / ❌ | Y / N | |

**Decision:** ✅ GO | ⚠️ GO with conditions | ❌ NO-GO — delay until [items] resolved

**Sign-off:** [PO name] | [Engineering Lead] | [Date]

---

## Important Rules
- A single ❌ blocker item in Product/Engineering, Legal, or Analytics is enough to delay launch — fix it first
- "Good enough" is acceptable for GTM and support — ⚠️ items can be resolved in the first week
- Always have a rollback plan — know exactly what "roll back" means technically before you launch
- Run the checklist at T-7 days, T-3 days, and T-0 (day of launch) — not just once
- Launch day is not the end — define the post-launch monitoring window (first 72 hours is critical)

## Output & Storage
Present the completed checklist with all items reviewed and go/no-go decision documented. Assign owners to ❌ items with resolution dates. Once approved, save to agreed location. Feeds into Prompt #15 (Post-Launch Analysis).
