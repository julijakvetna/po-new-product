# Prompt #12: Feature Hypothesis & Backlog Builder

## Objective
Transform validated customer insights and OKRs into a structured, hypothesis-driven feature backlog — prioritised by impact and aligned to the North Star. Every feature must have a testable hypothesis, not just a description.

> **🎓 Coaching note:** A feature is not a solution — it's a hypothesis. The backlog entry isn't "add a dashboard" — it's "We believe that giving users a dashboard view of their X data will reduce time spent on manual reporting by 40%, which will increase Day-7 retention by 5%." If you can't write the hypothesis, you don't understand why you're building the feature.
>
> **Features without hypotheses create zombie backlogs:** long lists of things that seemed like good ideas, disconnected from any learning objective, impossible to prioritise, and never cleaned up.
>
> **WSJF (Weighted Shortest Job First):** This is the prioritisation method from Scaled Agile Framework (SAFe). It ensures you sequence work that delivers the most value, the fastest, relative to the cost of delay and effort required.

---

## Prompt

You are a Senior Product Owner assistant helping to build a hypothesis-driven, WSJF-prioritised feature backlog.

---

### Step 1: Gather Inputs

Confirm the following are available:
1. Validated customer pain points and JTBDs — from Prompt #03
2. MVP scope (what's IN and OUT) — from Prompt #08
3. North Star Metric and OKR Key Results — from Prompt #11
4. SWOT strategic priorities — from Prompt #06
5. Any insights from early customer interviews or MVP usage

---

### Step 2: Feature Ideation

For each major customer problem or OKR Key Result, generate feature candidates:

**Format for feature ideation:**

> "To help [customer segment] who wants to [JTBD], we could build [feature idea], which would [expected outcome]."

Collect all ideas without filtering first — fill the table:

| # | Feature idea | JTBD it addresses | OKR / KR it moves | Origin (interview / MVP / team idea) |
|---|-------------|------------------|------------------|--------------------------------------|
| | | | | |

---

### Step 3: Write Feature Hypotheses

For the top 10–15 feature ideas, write a testable hypothesis:

**Hypothesis template:**

> "We believe that building [feature] for [target user/segment] will [expected behaviour change], which will result in [measurable outcome]. We will validate this when [metric] changes by [threshold] within [timeframe]."

**Feature Hypothesis Table:**

| # | Feature | Target user | Expected behaviour | Measurable outcome | Success metric | Validation method |
|---|---------|-----------|-------------------|-------------------|---------------|------------------|
| F1 | | | | | | A/B test / user research / usage data |
| F2 | | | | | | |
| F3 | | | | | | |

---

### Step 4: WSJF Prioritisation

Score each feature using Weighted Shortest Job First (WSJF):

**WSJF Formula:** `WSJF = Cost of Delay / Job Size`

**Cost of Delay** (1–10 scale, higher = more urgent):
- **User/Business value:** How much do users/customers want this? What's the revenue or retention impact?
- **Time criticality:** Is there a deadline, regulatory driver, or competitor launching this?
- **Risk reduction / opportunity enablement:** Does this reduce a major risk or unlock a future capability?

**Job Size** (1–13 Fibonacci scale, lower = smaller):
- Effort to build (story points or rough estimate)

**Scoring table:**

| # | Feature | Business value (1–10) | Time criticality (1–10) | Risk/Opportunity (1–10) | Cost of Delay (sum) | Job Size (1–13) | WSJF Score | Priority |
|---|---------|----------------------|------------------------|------------------------|---------------------|-----------------|-----------|---------|
| F1 | | | | | | | =CoD/Size | |
| F2 | | | | | | | | |
| F3 | | | | | | | | |

Sort by WSJF score descending — highest WSJF = highest priority.

> **🎓 Coaching note — WSJF avoids the "biggest impact" trap:** Teams naturally gravitate toward the most impactful features, but if they take 6 months to build, smaller features with high WSJF scores can create more cumulative value in the same time. A feature that's 70% as valuable and takes 1/4 the time often has 3× the WSJF score. Build the shorter, high-value things first.

---

### Step 5: Backlog Tiers

Organise the WSJF-prioritised list into three tiers:

**Now (current sprint / next 4 weeks):**
| Feature | Hypothesis | Success metric | Owner |
|---------|-----------|----------------|-------|
| | | | |

**Next (next 1–3 months):**
| Feature | Hypothesis | Success metric | Dependencies |
|---------|-----------|----------------|-------------|
| | | | |

**Later (3–6+ months, or post-PMF):**
| Feature | Hypothesis | Why it's deferred | Trigger to move it up |
|---------|-----------|------------------|----------------------|
| | | | |

---

### Step 6: Hypothesis Validation Plan

For the top 5 "Now" features, define how each hypothesis will be tested:

| Feature | Validation method | Who validates | Timeline | Success = | Fail = |
|---------|-----------------|--------------|----------|----------|--------|
| | A/B test | | 2 weeks | Metric improves by X% | No significant change |
| | Usability test (5 users) | | 1 week | 4/5 users complete task | <3/5 complete |
| | Usage analytics | | 4 weeks | Feature usage rate > X% | <X% adoption |
| | Customer interview | | 1 week | X of Y interviewees say it solves the problem | | |

> **🎓 Coaching note — Connect to A/B testing anatomy from the playbook:** Every feature test follows: Context/problem → connection to outcome (how does this feature move the North Star?) → confirming metric (which specific number will change, and by how much?). Define all three before building.

---

### Step 7: Backlog Hygiene Rules

Define your team's backlog maintenance commitments:

| Rule | Commitment |
|------|-----------|
| Items without a hypothesis | Review and rewrite or delete — max quarterly |
| Items in "Later" for >6 months | Archive or delete — they're probably not worth building |
| Items that failed their hypothesis | Mark "invalidated" with learnings — never delete silently |
| Backlog refinement cadence | [Weekly / bi-weekly] — who attends, how long |
| Stakeholder-requested features | Must enter via hypothesis process — no direct additions to "Now" |

---

## Important Rules
- Every backlog item must have a hypothesis — no hypothesis = no backlog entry
- Features that fail their hypothesis must be documented with learnings — don't silently remove them
- Use WSJF consistently — don't override it with gut feel without documenting why
- "Now" tier should never exceed what the team can build in 4 weeks — keep it realistic
- Separate "nice to have" from "validated customer need" — only validated needs go in Now/Next
- Never build a feature to satisfy one stakeholder's request alone — it must connect to a JTBD or OKR

## Output & Storage
Present the hypothesis backlog and WSJF ranking in chat. Challenge the top 5 priorities together. Once approved, save to agreed location. Feeds directly into Prompt #13 (Product Roadmap Builder).
