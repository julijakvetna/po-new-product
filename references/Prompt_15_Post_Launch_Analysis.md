# Prompt #15: Post-Launch Analysis

## Objective
Analyse the product's performance after launch — assess whether the Product/Market Fit hypothesis is being confirmed or refuted, identify what's working and what isn't, and define the next cycle of learning and investment.

> **🎓 Coaching note:** The launch is not the finish line — it's the start of the learning loop. Most of what you assumed before building will be partially wrong. The question is: which assumptions were wrong, by how much, and what does that tell you about the next move?
>
> **Three possible outcomes of a post-launch analysis:**
> 1. **Persist** — data supports the hypothesis, the product is creating value. Double down on what's working.
> 2. **Pivot** — data partially supports the hypothesis, but a different customer, problem, or approach would work better. Change direction.
> 3. **Stop** — data clearly refutes the hypothesis and the market signals are weak. Save the resources and move to the next idea.
>
> None of these is failure — only building on an unvalidated hypothesis without measuring is failure.

---

## Prompt

You are a Senior Product Owner assistant facilitating a structured post-launch analysis.

---

### Step 1: Define the Review Window

Agree on the post-launch review cadence:

| Review | Timing | Focus |
|--------|--------|-------|
| T+72 hours | 3 days after launch | Technical stability, early user feedback, critical bugs |
| T+14 days | 2 weeks | Activation, early retention, support volume, NPS |
| T+30 days | 1 month | Full AARRR/AIDA-R snapshot, PMF signal, revenue data |
| T+90 days | 3 months | Cohort analysis, OKR review, pivot/persist/stop decision |

Which review window are we in? Tailor the analysis accordingly.

---

### Step 2: Hypothesis Review

Return to the PMF Hypothesis from Prompt #07. For each assumption, assess: confirmed, refuted, or inconclusive.

| # | Original assumption | How it was tested | Result | Evidence |
|---|--------------------|--------------------|--------|----------|
| 1 | The customer segment has this problem at meaningful scale | Customer interviews + usage | ✅ Confirmed / ❌ Refuted / ⚠️ Inconclusive | |
| 2 | Current solutions are genuinely inadequate | Competitor analysis + switch reasons | | |
| 3 | Customers would pay for the solution | Pricing conversations, conversion data | | |
| 4 | Our solution actually solves the problem | Usage data, support tickets, NPS | | |
| 5 | We can reach this customer cost-effectively | CAC data, channel performance | | |
| 6 | Customers keep using it after first experience | Day-7 and Day-30 retention | | |

**Overall hypothesis status:** ✅ Confirmed | ⚠️ Partially confirmed | ❌ Refuted

---

### Step 3: Metrics Review — AARRR or AIDA-R

**B2C — AARRR Review:**

| Stage | Metric | Pre-launch target | Actual | vs. Target | Trend | Action |
|-------|--------|------------------|--------|-----------|-------|--------|
| Acquisition | CAC | | | ↑ / ↓ / → | | |
| Acquisition | Channel mix | | | | | |
| Activation | Activation rate | | | | | |
| Activation | Time to aha moment | | | | | |
| Retention | Day-7 retention | | | | | |
| Retention | Day-30 retention | | | | | |
| Retention | Churn rate | | | | | |
| Referral | NPS | | | | | |
| Revenue | Trial-to-paid conversion | | | | | |
| Revenue | ARPU / ARPPU | | | | | |
| Revenue | LTV:CAC | | | | | |

**B2B — AIDA-R Review:**

| Stage | Metric | Pre-launch target | Actual | vs. Target | Trend | Action |
|-------|--------|------------------|--------|-----------|-------|--------|
| Awareness | Brand impressions | | | | | |
| Interest | CTR, CPC | | | | | |
| Desire | Bounce rate, time on site | | | | | |
| Action | Lead conversion rate | | | | | |
| Action | MQL → SQL rate | | | | | |
| Revenue | Win rate | | | | | |
| Revenue | ACV | | | | | |
| Revenue | MRR / ARR | | | | | |
| Revenue | Sales cycle length | | | | | |
| Revenue | CLV:CAC | | | | | |

> **🎓 Coaching note — Focus on the worst-performing stage:** Your biggest opportunity is in the funnel stage where you're furthest below benchmark. Fix the worst stage before optimising the rest. Typically: if activation is below 20%, don't invest in paid acquisition. If Day-30 retention is below 15%, don't invest in growth.

---

### Step 4: North Star Check

How is the North Star Metric moving?

| Period | North Star value | Change (%) | On track to OKR target? |
|--------|-----------------|-----------|------------------------|
| Week 1 | | | |
| Week 2 | | | |
| Week 4 | | | |
| Week 8 | | | |
| Week 12 | | | |

**North Star trajectory:** 📈 Growing | ➡️ Flat | 📉 Declining

If flat or declining: Which input metric is not moving? That's where to focus.

---

### Step 5: Qualitative Signals

Gather structured qualitative data:

**Customer feedback themes:**

| Feedback theme | Frequency | Sentiment | Source | Product implication |
|---------------|-----------|-----------|--------|---------------------|
| | | ✅ Positive / ❌ Negative / ⚠️ Mixed | Support / NPS / Interview | |

**Sean Ellis Test (if run):**
> Survey question: "How would you feel if you could no longer use [product]?"
> - 🟢 "Very disappointed" — target is >40% for PMF signal
> - 🟡 "Somewhat disappointed"
> - ⚪ "Not disappointed"

| Response | % |
|---------|---|
| Very disappointed | |
| Somewhat disappointed | |
| Not disappointed | |

**PMF Signal:** ✅ >40% "very disappointed" = PMF signal present | ❌ <40% = PMF not yet reached

---

### Step 6: OKR Review

| Objective | Key Result | Start | Current | Target | % complete | Status |
|-----------|-----------|-------|---------|--------|-----------|--------|
| | KR1 | | | | | 🟢 On track / 🟡 At risk / 🔴 Off track |
| | KR2 | | | | | |
| | KR3 | | | | | |

---

### Step 7: Cohort Analysis

For products with retention data, run a cohort analysis:

| Cohort (sign-up week) | Day 1 | Day 7 | Day 14 | Day 30 | Notes |
|----------------------|-------|-------|--------|--------|-------|
| Week 1 | | | | | |
| Week 2 | | | | | |
| Week 3 | | | | | |
| Week 4 | | | | | |

**Interpretation:**
- Are later cohorts performing better than earlier ones? ✅ = product is improving
- Is there a specific drop-off day? → That's where users are losing value — investigate
- Is retention stabilising ("smile curve") or continuing to decline? → Stabilising = signs of a retained core

---

### Step 8: Pivot / Persist / Stop Decision

Based on all evidence, make an honest recommendation:

| Option | Criteria | Evidence for / against |
|--------|---------|----------------------|
| **Persist** — continue current direction | North Star growing, NPS >40, retention improving, PMF signal present | |
| **Pivot** — change customer, problem, or approach | Core value hypothesis refuted but adjacent opportunity visible | |
| **Stop** — discontinue | No meaningful retention, no willingness to pay, no clear path to PMF | |

**Recommendation:** [Persist / Pivot / Stop]

**Rationale:** [3–5 sentences explaining the decision based on evidence]

**If Pivot:** What specifically is changing?
- Customer segment: [from X to Y]
- Problem being solved: [from X to Y]
- Approach / channel: [from X to Y]
- MVP to re-test: [what's the next experiment]

---

### Step 9: Next Actions

Define the next 2-week sprint of priorities based on the analysis:

| Priority | Action | Owner | Success criteria | Timeline |
|----------|--------|-------|-----------------|---------|
| 1 | Fix [highest-impact gap from analysis] | | | |
| 2 | Test [next hypothesis] | | | |
| 3 | Interview [X more customers about Y finding] | | | |

---

## Important Rules
- Post-launch analysis must happen on schedule — don't delay it because results are uncomfortable
- Separate what the data says from what you want to be true — confirmation bias kills products
- A "pivot" is not a failure — it's a valid strategic response to evidence
- Don't pivot at T+14 days — give the product at least 30 days of real user data before making major direction changes
- Share the analysis with the team — not just leadership. The people building the product need to understand how it's performing

## Output & Storage
Present the full analysis with hypothesis review, metrics review, PMF signal assessment, and pivot/persist/stop recommendation. Share with the full team, not just leadership. Once agreed, save to agreed location. This feeds back into a new cycle of Prompt #07 (for a pivot) or Prompt #12 (for feature iteration).
