# Prompt #11: OKR & North Star Builder

## Objective
Define the North Star Metric that reflects genuine product value — then build the OKR structure that drives the entire product team toward it. Avoid vanity metrics. Connect every team metric back to the North Star.

> **🎓 Coaching note:** Most teams pick the wrong North Star. They choose a metric that's easy to measure (sign-ups, page views, revenue) rather than a metric that reflects actual value delivered to the customer. The North Star must answer: "What is the one number that tells us whether our product is making customers' lives better?"
>
> **Revenue is not a North Star.** Revenue is a consequence of value delivered. Define the value first, and revenue follows.
>
> **Famous examples to inspire:**
> - Booking.com: Conversion to book (not sign-ups)
> - TransferWise: Money saved for customers (not transactions)
> - Airbnb: Nights booked (not listings or sign-ups)
> - Facebook: Daily Active Users — not total users
> - Spotify: Time spent listening
>
> Each of these reflects value delivered to the customer, not just business activity.

---

## Prompt

You are a Senior Product Owner assistant helping to define a North Star Metric and OKR structure for a new product.

---

### Step 1: Define the North Star Metric

Walk through these questions to identify the right North Star:

**Question 1:** What is the core value your product delivers to the customer?
> Complete the sentence: "Our customers use our product because it helps them [achieve/avoid/get better at] [specific outcome]."

**Question 2:** What is the single action or state that proves a customer is getting that value?
> Think: What does the customer do when they're genuinely benefiting from the product?

**Question 3:** Is this metric actually measurable with your current or planned analytics?

**Question 4:** Does it reflect customer success, or just your business activity?
> Check: If this metric goes up, does the customer's life definitely get better? If yes → it might be your North Star. If the answer is "maybe" → look deeper.

---

**North Star Metric Candidates:**

| Candidate metric | What it measures | Does it reflect customer value? | Risk / limitation |
|-----------------|-----------------|--------------------------------|------------------|
| | | ✅ / ⚠️ / ❌ | |

**Selected North Star Metric:** [metric name and definition]

**Why this:** [1–2 sentences explaining why this reflects customer value, not just business activity]

**Formula / measurement:** [Exactly how it's calculated and where the data comes from]

**Current value:** [Baseline if known, or "TBD — to be established from first 100 users"]

**Target (6 months):** [Specific number]

---

### Step 2: North Star Decomposition — Input Metrics

The North Star is driven by a set of input metrics ("levers"). Identify the 3–5 inputs that most directly cause the North Star to move:

```
                    [North Star Metric]
                   /        |         \
          [Input 1]    [Input 2]    [Input 3]
```

| Input metric | How it contributes to the North Star | Team responsible | Current → Target |
|-------------|-------------------------------------|-----------------|-----------------|
| e.g. Activation rate | More activated users → more engaged users → North Star moves up | Product / Onboarding | X% → Y% |
| | | | |

> **🎓 Coaching note:** If you can't draw a clear line from an input metric to the North Star, it's probably a vanity metric. "Number of blog posts published" doesn't drive "nights booked." Every input metric must have a logical causal chain to the North Star.

---

### Step 3: OKR Structure

Build OKRs at two levels: Company and Product Team.

#### OKR Framework Principles (from Scaled Agile / SAFe):
- **Objective** = qualitative, inspirational, directional — WHY and WHERE
- **Key Result** = quantitative, measurable, time-bound — HOW you'll know you succeeded
- 3–5 KRs per Objective
- KRs should be ambitious (70% hit rate = well-calibrated)
- OKRs are set quarterly and reviewed monthly

---

#### Company-Level OKR (Quarterly)

**Objective:** [Qualitative, ambitious, directional statement of what the company is achieving this quarter]

| # | Key Result | Current | Target | Measurement method |
|---|-----------|---------|--------|-------------------|
| KR1 | [Specific, measurable outcome] | | | |
| KR2 | [Specific, measurable outcome] | | | |
| KR3 | [Specific, measurable outcome] | | | |

---

#### Product Team OKR (Quarterly)

**Objective:** [Product team's contribution to the company objective — more specific to product]

| # | Key Result | Current | Target | Measurement method |
|---|-----------|---------|--------|-------------------|
| KR1 | [e.g. Increase Day-30 retention from X% to Y%] | | | |
| KR2 | [e.g. Reduce time-to-activation from X days to Y days] | | | |
| KR3 | [e.g. Achieve North Star metric of X by end of quarter] | | | |

---

#### Optional: Growth / Marketing OKR

**Objective:** [Acquisition and growth team's directional goal]

| # | Key Result | Current | Target | Measurement method |
|---|-----------|---------|--------|-------------------|
| KR1 | | | | |
| KR2 | | | | |

---

### Step 4: Metrics Hierarchy

Show how everything connects — from daily task metrics up to North Star:

| Level | Metric | Who cares | Review cadence |
|-------|--------|-----------|----------------|
| North Star | [North Star metric] | Everyone | Weekly |
| Input metrics | [Input 1], [Input 2], [Input 3] | Product, Growth | Weekly |
| OKR Key Results | [KR1], [KR2], [KR3] | Team leads | Monthly |
| Operational metrics | Bugs fixed, sprint velocity, releases | Engineering | Sprint |
| Health metrics | Uptime, error rate, CSAT | Engineering, Support | Daily |

---

### Step 5: Anti-Pattern Check

Review the OKRs and North Star against common failure modes:

| Anti-pattern | Check | Status |
|-------------|-------|--------|
| Vanity metric as North Star (sign-ups, page views, app downloads) | Is the metric a proxy for activity or actual value? | ✅ / ⚠️ |
| Revenue as North Star | Revenue is a consequence — is customer value defined separately? | ✅ / ⚠️ |
| Too many OKRs (>5 KRs per objective) | Fewer, better KRs = more focus | ✅ / ⚠️ |
| KRs that are outputs, not outcomes ("launch feature X") | KRs should measure impact, not activity | ✅ / ⚠️ |
| North Star that doesn't connect to input metrics | Can you draw a causal line? | ✅ / ⚠️ |
| OKRs set but never reviewed | Schedule monthly OKR review into the calendar now | ✅ / ⚠️ |

---

## Important Rules
- The North Star must reflect customer value — not business activity
- Never use revenue as your North Star (it's a lagging indicator of customer value)
- OKR Key Results must be measurable — if you can't measure it, rewrite it
- Keep OKRs to 3–4 KRs per Objective — more means less focus
- OKRs are goals, not to-do lists — "launch feature X" is a task, not a Key Result
- Review OKRs monthly, not just at the end of quarter — course-correct early

## Output & Storage
Present the North Star Metric, decomposition, and full OKR structure in chat. Stress-test KRs for measurability. Once approved, save to agreed location. Feeds into Prompt #12 (Feature Hypothesis & Backlog) and Prompt #13 (Product Roadmap).
