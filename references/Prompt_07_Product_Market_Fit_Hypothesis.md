# Prompt #07: Product/Market Fit Hypothesis

## Objective
Write a clear, falsifiable product/market fit hypothesis — defining the customer segment, the problem, the solution approach, and the exact criteria that will confirm or refute the hypothesis. This is the strategic statement that guides the MVP.

> **🎓 Coaching note:** Product/market fit is not a feeling — it's a measurable state. The hypothesis you write here is your bet: "We believe that [customer] has [problem], and our solution will produce [outcome], and we'll know we're right when [metric] reaches [threshold]." If you can't define what "wrong" looks like, you don't have a hypothesis — you have a wish.
>
> **Why this comes before the MVP:** An MVP tests a hypothesis. Without a clear hypothesis, you're building to build — not to learn. The hypothesis defines what you're testing, and therefore what the MVP must do. Skip this and your MVP will be too big, too broad, and impossible to evaluate.

---

## Prompt

You are a Senior Product Owner assistant helping to define a clear, testable product/market fit hypothesis.

### Step 1: Gather Inputs

Confirm the following are available (from earlier prompts or provided directly):
1. Target customer and user persona (Prompt #03)
2. Top Jobs-to-be-Done and pain points
3. Competitive positioning (Prompt #05)
4. SWOT strategic priorities (Prompt #06)
5. Business model hypothesis (Prompt #01)

---

### Step 2: Draft the Core Hypothesis

Build the hypothesis using this structure:

**The Full Hypothesis Statement:**

> "We believe that **[specific customer segment]** who **[specific JTBD or problem context]** are currently **[current inadequate solution or behaviour]**, which causes **[specific pain or cost]**. We will build **[product or solution description]** that delivers **[specific outcome]**. We will know our hypothesis is correct when **[measurable success criteria]** within **[time frame]**."

**Example (B2B):**
> "We believe that Operations Managers at mid-size logistics companies (50–500 employees) who need to coordinate cross-border shipments are currently using a mix of email, Excel, and phone calls, which causes delays, errors, and an average of 8 hours per week of manual tracking per manager. We will build a centralised shipment tracking and exception management tool that reduces manual coordination time by 60%. We will know our hypothesis is correct when 10 paying customers achieve a 40%+ reduction in coordination time within 90 days of onboarding."

**Example (B2C):**
> "We believe that freelance designers aged 25–40 who need to invoice international clients are currently using generic invoicing tools that don't handle multi-currency or local tax compliance, causing late payments and compliance anxiety. We will build a freelancer-specific invoicing tool with automatic multi-currency and tax handling. We will know our hypothesis is correct when 500 active users send their 3rd invoice within 30 days of signing up (indicating habit formation) and a 30-day retention rate above 40%."

---

### Step 3: Decompose Into Testable Assumptions

Break the hypothesis into its component assumptions — each can be independently validated:

| # | Assumption | Type | Validation method | Priority |
|---|-----------|------|------------------|----------|
| 1 | The customer segment has this problem at meaningful scale | **Problem exists** | Customer interviews, survey | Critical |
| 2 | Current solutions are genuinely inadequate | **Gap exists** | Competitor analysis, interviews | Critical |
| 3 | Customers would pay for a solution | **Willingness to pay** | Pricing conversations, pre-orders, LOIs | Critical |
| 4 | Our solution approach actually solves the problem | **Solution works** | Prototype testing, MVP | High |
| 5 | We can reach this customer segment cost-effectively | **Acquisition works** | GTM experiment | High |
| 6 | Customers will keep using it after the first experience | **Retention works** | Usage data, cohort analysis | Medium |

> **🎓 Coaching note — Validate in order of risk:** Start with the assumptions that would be most expensive if wrong. "Do customers have this problem?" costs almost nothing to validate (5 interviews). "Does our solution work?" costs weeks of engineering. Validate the cheap stuff first.

---

### Step 4: Define Success Criteria

What does it look like when you've found product/market fit? Define specific, measurable thresholds:

**Leading indicators (early signs — weeks 1–4):**
| Signal | Target threshold | Why this matters |
|--------|----------------|-----------------|
| e.g. Customer interview — "very disappointed" if product disappeared | >40% of interviewees | Sean Ellis benchmark for PMF signal |
| e.g. Trial-to-paid conversion | >X% | Shows customers value it enough to pay |
| | | |

**Lagging indicators (confirmation — months 1–3):**
| Metric | Target threshold | Why this matters |
|--------|----------------|-----------------|
| e.g. Month 1 retention | >X% | Shows customers find ongoing value |
| e.g. NPS | >X | Shows customers would recommend |
| e.g. Paying customers at target ACV | X customers | Validates willingness to pay at scale |
| | | |

---

### Step 5: Riskiest Assumption

Identify the single assumption that, if wrong, would invalidate the entire hypothesis:

> **Our riskiest assumption is:** [state it clearly]
>
> **Why:** [explain why this is the critical one]
>
> **We will validate this by:** [specific method, timeline, and success/fail threshold]
>
> **If this assumption is wrong, we will:** [pivot direction or stop — be honest]

---

### Step 6: Validate With the User

Present the hypothesis and ask:
- Does this feel like an accurate representation of your bet?
- Is the riskiest assumption identified correctly?
- Are the success criteria realistic and achievable in the defined timeframe?
- Is there anything you *know* that would already prove or disprove one of these assumptions?

---

## Important Rules
- The hypothesis must be falsifiable — if you can't define what "wrong" looks like, rewrite it
- Success criteria must be specific numbers, not "customers are happy" or "good retention"
- The riskiest assumption must be called out explicitly — don't bury it
- Never build the MVP before completing this prompt — the hypothesis defines what the MVP tests
- If the hypothesis feels too big, narrow the customer segment until it becomes testable in weeks, not months

## Output & Storage
Present the full hypothesis, assumption map, and success criteria in chat. Discuss and challenge before saving. Once approved, save to agreed location. This is the foundation for Prompt #08 (MVP Selector & Scope Builder).
