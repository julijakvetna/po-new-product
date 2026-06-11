# Prompt #10: Acquisition Funnel Design

## Objective
Design the full acquisition funnel from first awareness to paying customer — with metrics defined at each stage, conversion benchmarks set, and experiments planned to improve the weakest stages.

> **🎓 Coaching note:** An acquisition funnel is not a marketing diagram — it's a diagnostic tool. Each stage has a conversion rate. The job is to find the stage where conversion is worst relative to benchmarks, and fix that stage first. Don't drive more traffic into a broken funnel.
>
> **B2B and B2C funnels look very different:**
> - B2C uses **AARRR** (Acquisition → Activation → Retention → Referral → Revenue). It's high-volume, automated, and data-driven.
> - B2B uses a more sales-motion-driven funnel: Awareness → Interest → Consideration → Intent → Evaluation → Purchase. It involves human touchpoints, multi-stakeholder decisions, and much longer timelines.
>
> Pick the right model first — then define stages.

---

## Prompt

You are a Senior Product Owner assistant helping to design and measure an acquisition funnel for a new product.

### Step 1: Confirm Funnel Model

Ask the user:
1. B2B or B2C? (This determines the funnel model)
2. What's the primary acquisition channel from Prompt #09?
3. What's the pricing model? (Freemium, trial, direct purchase, demo-to-close)
4. What does "activation" look like — what's the first "aha moment" for a new user?
5. Do you have any existing data on conversion rates, or are these baseline targets?

---

### Step 2A: B2C Funnel — AARRR Framework

If B2C, build the AARRR funnel:

#### Acquisition
Getting people to first hear about and visit your product.

| Metric | Definition | Benchmark | Your target | Tracking tool |
|--------|-----------|-----------|-------------|--------------|
| Impressions / Reach | How many people see your content/ads | — | | |
| Click-through rate (CTR) | % who click from ad/post to landing page | 2–5% (display), 5–15% (search) | | |
| Cost per click (CPC) | $ per click | Varies by channel | | |
| Sessions / Unique visitors | How many arrive at your site/app | — | | |
| Acquisition channel mix | % of traffic from each source | — | | |

> **🎓 Coaching note:** High traffic with low activation = wrong audience or broken landing page. Low traffic = acquisition problem. Diagnose the stage before optimising it.

#### Activation
The user experiences the core value for the first time — their "aha moment."

| Metric | Definition | Benchmark | Your target | Tracking tool |
|--------|-----------|-----------|-------------|--------------|
| Sign-up / Registration rate | % of visitors who register | 2–5% (consumer) | | |
| Onboarding completion rate | % who finish key onboarding steps | 40–60% | | |
| Time to first core action | Time from sign-up to first meaningful action | Product-specific | | |
| Activation rate | % who reach the "aha moment" within 7 days | Varies; >30% is good | | |

> **Defining the "aha moment":** What specific action indicates a user has understood the core value? Examples: "sends first invoice" (invoicing app), "connects first data source" (analytics tool), "completes first workout" (fitness app). Define this before you can measure activation.

#### Retention
Users coming back and using the product regularly.

| Metric | Definition | Benchmark | Your target | Tracking tool |
|--------|-----------|-----------|-------------|--------------|
| Day 1 retention | % of users who return the day after signing up | 25–40% consumer | | |
| Day 7 retention | % who return 7 days later | 15–25% consumer | | |
| Day 30 retention | % who return 30 days later | 10–20% consumer | | |
| DAU / MAU ratio | Daily active ÷ Monthly active | >20% is healthy | | |
| Churn rate (monthly) | % who stop using each month | <5% is good | | |

> **🎓 Coaching note — Retention is the most important metric:** Everything else feeds into retention. If Day-30 retention is below 10%, fix the product before spending on acquisition. Retention is the only metric that tells you whether the product is creating real value.

#### Referral
Users bringing other users.

| Metric | Definition | Benchmark | Your target | Tracking tool |
|--------|-----------|-----------|-------------|--------------|
| NPS (Net Promoter Score) | Would you recommend? (0–10 scale) | >40 = good, >70 = excellent | | |
| Referral rate | % of users who refer at least 1 person | >5% if referral program exists | | |
| Viral coefficient (K) | Avg. new users each existing user generates | >1 = viral growth | | |

#### Revenue
Converting users to paying customers.

| Metric | Definition | Benchmark | Your target | Tracking tool |
|--------|-----------|-----------|-------------|--------------|
| Trial-to-paid conversion | % of trial users who become paying | 2–5% freemium, 15–25% trial | | |
| ARPU (Average Revenue Per User) | Total revenue ÷ total paying users | Product-specific | | |
| ARPPU (Avg Revenue Per Paying User) | Total revenue ÷ paying users only | Product-specific | | |
| LTV (Lifetime Value) | ARPU × average customer lifetime | Should be 3–5× CAC | | |
| CAC (Customer Acquisition Cost) | Total acquisition spend ÷ new customers | LTV/CAC > 3 is healthy | | |
| LTV:CAC ratio | LTV ÷ CAC | >3:1 = sustainable | | |
| Payback period | Months to recover CAC | <12 months preferred | | |

---

### Step 2B: B2B Funnel — AIDA-R Framework

If B2B, build the AIDA-R funnel:

#### Awareness
Target buyers become aware that you exist and that you address their problem.

| Metric | Definition | Your target |
|--------|-----------|-------------|
| Brand impressions | Content/ad reach in ICP segment | |
| Inbound inquiry rate | Leads who come to you vs. outbound | |
| Share of voice (if measurable) | % of category conversations featuring your product | |

#### Interest (AIDA-R Metrics: Acquisition Layer)

| Metric | Definition | Benchmark | Your target |
|--------|-----------|-----------|-------------|
| CPM (Cost per 1000 impressions) | Brand awareness cost efficiency | Varies by channel | |
| CTR (Click-through rate) | % who click from content/ad | 0.5–3% LinkedIn/B2B | |
| CPC (Cost per click) | $ per click from paid channels | Higher in B2B (can be $5–50) | |
| Website sessions from ICP | Targeted traffic, not all traffic | | |

#### Desire (Consideration)

| Metric | Definition | Benchmark | Your target |
|--------|-----------|-----------|-------------|
| Bounce rate | % who leave immediately | <60% is acceptable | |
| Time on site | Avg. time spent | >2 min signals real interest | |
| Returning visitors | % who come back | >20% signals warm interest | |
| Content downloads / Demo requests | Mid-funnel engagement | Product-specific | |

#### Action (Lead Generation)

| Metric | Definition | Benchmark | Your target |
|--------|-----------|-----------|-------------|
| Lead conversion rate | % of visitors who become leads | 2–5% B2B | |
| MQL (Marketing Qualified Lead) rate | % of leads ready for sales contact | 20–30% of leads | |
| SQL (Sales Qualified Lead) rate | % of MQLs confirmed by sales | 30–50% of MQLs | |
| CAC | Total spend ÷ new customers | LTV/CAC > 3 | |

#### Revenue (B2B-specific)

| Metric | Definition | Benchmark | Your target |
|--------|-----------|-----------|-------------|
| MRR (Monthly Recurring Revenue) | Predictable monthly revenue | — | |
| ARR (Annual Recurring Revenue) | MRR × 12 | — | |
| ACV (Annual Contract Value) | Average deal size per year | — | |
| CLV (Customer Lifetime Value) | ACV × avg. contract length | Should be 3–5× CAC | |
| LVR (Lead Velocity Rate) | Month-over-month growth in qualified leads | >20% MoM = healthy | |
| Sales cycle length | Days from first contact to close | 30–180+ days in B2B | |
| Win rate | % of qualified opportunities closed | 20–30% is typical | |

---

### Step 3: Identify the Weakest Stage

For each funnel stage, compare current/expected conversion rate against benchmark:

| Stage | Current/Expected rate | Benchmark | Gap | Priority to fix |
|-------|----------------------|-----------|-----|----------------|
| | | | | |

**Diagnosis:** Which is the biggest gap? That's where to focus first.

> **🎓 Coaching note:** Most teams optimise the top of the funnel (traffic, ads) because it's visible and feels productive. But fixing a middle-funnel problem (e.g. low activation) often has 5–10× the impact. Find the stage with the worst conversion vs. benchmark — that's your highest-leverage investment.

---

### Step 4: Experiments to Improve Each Stage

For the 2–3 weakest stages, plan improvement experiments:

| Stage | Hypothesis | Experiment | Metric | Success threshold |
|-------|-----------|------------|--------|------------------|
| e.g. Activation | Reducing onboarding steps will increase aha moment rate | A/B test: 3-step vs. 7-step onboarding | Activation rate Day 7 | +10% vs. control |
| | | | | |

---

### Step 5: Funnel Dashboard

Define what you'll monitor weekly:

| Metric | Current | Target | Trend |
|--------|---------|--------|-------|
| | | | ↑ / ↓ / → |

---

## Important Rules
- Always define the "aha moment" before designing the activation stage — without it, you can't measure activation
- Don't optimise acquisition until activation is above benchmark — you're pouring water into a broken bucket
- LTV:CAC > 3 is the minimum viability threshold for a scalable business — calculate this early
- Retention cohort analysis (Day 1/7/30) should start from your first 100 users — never wait until you have "enough data"
- In B2B, the funnel has human steps — track sales activity (meetings, follow-ups, proposals) alongside automated metrics

## Output & Storage
Present the funnel with all stages and metrics defined. Identify the weakest stage and first experiments. Once approved, save to agreed location. Feed into Prompt #11 (OKR & North Star Builder).
