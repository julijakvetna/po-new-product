# Prompt #13: Product Roadmap Builder

## Objective
Build a time-phased product roadmap that communicates direction without over-committing to exact delivery dates — structured around outcomes, not features. Include the strategic Horizon framework to show near-term execution alongside longer-term bets.

> **🎓 Coaching note:** A roadmap is a communication tool, not a commitment. The biggest mistake POs make with roadmaps is building a Gantt chart of features and dates — then spending the next 6 months defending why they missed dates. A good roadmap shows *direction and priorities*, not a delivery schedule.
>
> **The Now/Next/Later format** works better than quarterly dates because it's honest: we know what we're building now, we have strong signal on what's next, and we have a directional view on later. Dates in the "Later" column are aspirational, not contractual.
>
> **The Horizon Framework** is essential for balancing short-term wins with long-term bets:
> - **H1 (Now):** Optimize and extend the current business/product
> - **H2 (Emerging):** Build the next business model or technology platform
> - **H3 (New):** Explore the future of the product in a different space or segment

---

## Prompt

You are a Senior Product Owner assistant helping to build a product roadmap aligned to OKRs and the North Star Metric.

---

### Step 1: Gather Inputs

Confirm the following are ready:
1. WSJF-prioritised backlog — from Prompt #12
2. OKRs and North Star Metric — from Prompt #11
3. MVP scope — from Prompt #08
4. GTM plan and launch timing — from Prompt #09
5. Team capacity (number of developers, sprint velocity, known unavailability)

---

### Step 2: Define Roadmap Timeframes

Agree on the roadmap horizon with the team:

| Horizon | Timeframe | Confidence level | Format |
|---------|-----------|-----------------|--------|
| Now | Next 4–8 weeks | High — committed | Feature-level detail |
| Next | 2–4 months out | Medium — directional | Theme / outcome level |
| Later | 4–12 months | Low — exploratory | Strategic bet level |

> **🎓 Coaching note — Why not use specific dates for "Later"?** Because your product will learn. You'll discover new customer needs, features will take different amounts of time than planned, and the market will shift. Committing to "feature X by Q4" in the "Later" column just creates expectations you'll miss. Use themes and outcomes instead.

---

### Step 3: Now / Next / Later Roadmap

#### NOW — Committed Work (Next 4–8 Weeks)

| Theme / Outcome | Feature(s) included | OKR / KR aligned to | Success metric | Owner |
|-----------------|--------------------|--------------------|---------------|-------|
| | | | | |

#### NEXT — Directional (2–4 Months)

| Theme / Outcome | What problem this solves | OKR / KR aligned to | Dependencies | Confidence |
|-----------------|-------------------------|--------------------|-----------|----|
| | | | | High / Medium |

#### LATER — Strategic Bets (4–12 Months)

| Theme / Strategic bet | Why it matters | What we need to learn first | Horizon |
|----------------------|----------------|---------------------------|---------|
| | | | H2 / H3 |

---

### Step 4: Horizon Framework Map

For the full product strategy, classify all roadmap themes by Horizon:

**H1 — Optimize Current Product (Now → Near term)**
Focus: Make the existing product better. Improve retention, conversion, and key OKR metrics.

| Initiative | Goal | Timeframe | Success metric |
|-----------|------|-----------|---------------|
| e.g. Onboarding redesign | Increase activation rate from X% to Y% | Q1 | Activation rate |
| | | | |

**H2 — Emerging Capabilities (Near term → Mid term)**
Focus: New features, new integrations, or a new model that expands the product's value.

| Initiative | Strategic intent | Timeframe | Trigger to invest |
|-----------|----------------|-----------|------------------|
| e.g. API / integrations layer | Allow enterprise customers to embed product in their workflow | Q2–Q3 | >5 enterprise customers requesting it |
| | | | |

**H3 — Future Bets (Mid → Long term)**
Focus: New product areas, new markets, or technology shifts. High uncertainty — small bets, not big builds.

| Initiative | Opportunity | Why we're exploring | Investment level |
|-----------|------------|---------------------|-----------------|
| e.g. ML-powered recommendations | Personalise the core product at scale | Market moving toward AI-powered tools | Small research spike only |
| | | | |

> **🎓 Coaching note — H3 is exploration, not planning:** H3 items should be funded with small time-boxed "spikes" (1–2 weeks of investigation), not full development cycles. Don't staff up for H3 until H2 is validated. H3 moves to H2 when you have evidence; H2 moves to H1 when it's ready to scale.

---

### Step 5: Roadmap Stakeholder View

Different audiences need different roadmap formats:

**For engineering team:** Feature-level Now tier + outcome-level Next tier. They need to know what to build and in what order.

**For leadership/investors:** OKR alignment view — show which roadmap themes drive which KRs. Focus on strategic bets, not feature lists.

**For customers:** Problem-focused language — what problems are you solving, not what features you're adding. Example: "Better reporting" not "Dashboard v2."

**For sales:** "When will X be ready?" — be honest. Give a range for Next tier, directional for Later.

Produce the version appropriate for the immediate audience. Ask: "Who is this roadmap for, and what decision are they making with it?"

---

### Step 6: Roadmap Risks & Dependencies

Document known risks that could shift the roadmap:

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|-----------|
| Technical dependency on [X] | Delays Next tier feature | High | Spike in week 1 to validate feasibility |
| Key hire not yet made | Capacity risk for H2 | Medium | Adjust Next tier scope |
| PMF not yet confirmed | H2 investment premature | High | H2 investment gated on PMF signal |
| Competitor launches [X] | Changes prioritisation | Low | Monthly competitive review |

---

### Step 7: Roadmap Review Cadence

| Cadence | Review type | Participants | Output |
|---------|------------|-------------|--------|
| Weekly | Execution check — are Now items on track? | PO + Engineering | Blocker log |
| Monthly | Direction check — does Next still reflect priorities? | PO + Leadership | Adjusted Next tier |
| Quarterly | Strategic review — does the roadmap still serve the North Star? | Leadership + PO | Horizon rebalance |
| Event-driven | PMF confirmation, major competitor move, major customer feedback | PO + Stakeholders | Potential major re-prioritisation |

---

## Important Rules
- "Now" should only contain what the team can genuinely complete in the defined timeframe
- "Later" is not a promise — use outcome language, not feature language
- Every roadmap item must trace back to an OKR or the North Star Metric — if it doesn't, remove it
- Don't use the roadmap to manage stakeholder expectations by saying yes to everything — it must reflect genuine priorities
- Update the roadmap when reality changes — a stale roadmap is worse than no roadmap

## Output & Storage
Present the full roadmap in Now/Next/Later format with Horizon annotations. Walk through the logic for sequencing with the team. Once approved, save to agreed location. Feeds into Prompt #14 (Launch Readiness Checklist).
