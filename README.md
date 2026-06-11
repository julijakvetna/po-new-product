# PO New Product — Discovery-to-Launch Skill

[![Claude Skill](https://img.shields.io/badge/Claude-Skill-orange?logo=anthropic)](https://skillsmp.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-16-blue)]()
[![Phase: Discovery → Launch](https://img.shields.io/badge/Phase-Discovery%20→%20Launch-green)]()

A structured Product Owner skill for building new products from scratch — from raw idea to post-launch learning loop. Powered by proven frameworks: JTBD, PMF Hypothesis, AARRR/AIDA-R, WSJF, OKR, Horizon, and more.

---

## What this skill does

This skill turns Claude into a Senior PO co-pilot that guides you through the full new product lifecycle — from initial idea to launch and post-launch analysis — using structured, evidence-based frameworks. Every prompt produces a real artifact you can use immediately.

**Includes 16 prompts + PO Navigator:**

| # | Prompt | Phase |
|---|--------|-------|
| 00 | PO Navigator | Start here |
| 01 | Context Collector | Discovery |
| 02 | Customer Interview Guide | Discovery |
| 03 | Persona & JTBD Builder | Discovery |
| 04 | Market Sizing (TAM/SAM/SOM) | Discovery |
| 05 | Competitor Map | Discovery |
| 06 | SWOT + Strategic Implications | Validation |
| 07 | Product/Market Fit Hypothesis | Validation |
| 08 | MVP Selector & Scope Builder | Validation |
| 09 | Go-to-Market Plan | GTM |
| 10 | Acquisition Funnel Design | GTM |
| 11 | OKR & North Star Builder | GTM |
| 12 | Feature Hypothesis Backlog | Build |
| 13 | Product Roadmap Builder | Build |
| 14 | Launch Readiness Checklist | Launch |
| 15 | Post-Launch Analysis | Post-Launch |

---

## Key frameworks covered

- **Jobs-to-be-Done (JTBD)** + Opportunity Score matrix
- **TAM / SAM / SOM** — top-down and bottom-up triangulation
- **SWOT with SO/WO/ST/WT** strategic implications
- **PMF Hypothesis** — falsifiable, with leading and lagging success criteria
- **8 MVP Types** — Fake Door, Concierge, Wizard of Oz, Piecemeal, and more
- **AARRR** (B2C) and **AIDA-R** (B2B) acquisition funnels
- **North Star Metric** decomposition into input metrics
- **OKR structure** — Company + Product team level (Scaled Agile / SAFe)
- **WSJF Prioritisation** — weighted shortest job first
- **Horizon Framework** (H1/H2/H3) for roadmap planning
- **Sean Ellis PMF Test** and Pivot / Persist / Stop decision

---

## Install

**Option 1 — Install .skill file directly in Claude Desktop**

Download `po-new-product.skill` from [Releases](../../releases) and install via Claude Desktop → Settings → Capabilities → Skills.

**Option 2 — Clone and use as reference files**

```bash
git clone https://github.com/julijakvetna/po-new-product.git
```

---

## Usage

Once installed, trigger the skill by describing what you need:

- *"I'm starting a new product — where do I begin?"* → Navigator (#00)
- *"Help me run customer interviews"* → Prompt #02
- *"I need to size my market"* → Prompt #04
- *"Help me write a PMF hypothesis"* → Prompt #07
- *"What MVP type should I use?"* → Prompt #08
- *"Build my OKRs and North Star"* → Prompt #11
- *"Create a product roadmap"* → Prompt #13
- *"Analyse our post-launch data"* → Prompt #15

**New or inexperienced PO?** Start with: *"I'm new to this — guide me through the process"* → The PO Navigator will assess where you are and recommend where to start.

---

## Prompt index

### 🧭 Prompt #00 — PO Navigator
Assesses the PO's experience level and current product phase. Recommends the right starting prompt and explains the full journey. Includes a pitfall map per phase and coaching on the most common mistakes.

### 📋 Prompt #01 — Context Collector
Five structured batches of questions to collect everything Claude needs about the company, product idea, industry, team, tech stack, and constraints. Produces a structured Context Document.

### 🎤 Prompt #02 — Customer Interview Guide
Interview scripts for B2B Customer (economic buyer), B2B User (operator), and B2C User. Includes a post-interview synthesis template that surfaces patterns across multiple interviews.

### 👤 Prompt #03 — Persona & JTBD Builder
Builds Customer Persona (who pays) and User Persona (who operates) — especially important in B2B where these are different people. Includes JTBD Opportunity Score matrix: Importance × (5 - current solution score).

### 📊 Prompt #04 — Market Sizing
TAM/SAM/SOM using both top-down (industry reports) and bottom-up (unit economics) approaches. Triangulates both estimates and produces a market attractiveness summary table.

### 🗺️ Prompt #05 — Competitor Map
Three-ring competitor universe (direct / indirect / potential entrants). Deep-dive comparison table, feature matrix, positioning matrix, and differentiation strategy with competitive hypothesis.

### ⚔️ Prompt #06 — SWOT + Strategic Implications
Every SWOT item has a "So What?" — strategic implication, not just a list. SO/WO/ST/WT analysis produces the top 3 strategic priorities that feed directly into MVP and roadmap decisions.

### 🎯 Prompt #07 — Product/Market Fit Hypothesis
Full falsifiable hypothesis with customer segment, problem, solution, and success criteria (leading + lagging). Assumption decomposition table with validation methods. Identifies the riskiest assumption explicitly.

### 🔬 Prompt #08 — MVP Selector & Scope Builder
Decision guide for 8 MVP types (Fake Door, Pre-order, Concierge, Wizard of Oz, Single Feature, Email Campaign, Piecemeal, Sales MVP). Scope IN/OUT definition. Metrics defined before building starts.

### 📣 Prompt #09 — Go-to-Market Plan
ICP definition (narrower than persona), messaging framework, channel strategy (B2B vs B2C), 90-day acquisition plan, and GTM metrics. Channel selection comes after ICP and messaging — not before.

### 🔀 Prompt #10 — Acquisition Funnel Design
AARRR funnel for B2C (Acquisition, Activation, Retention, Referral, Revenue) and AIDA-R for B2B (Awareness, Interest, Desire, Action, Revenue). Benchmarks at every stage, weakest-stage diagnosis, and improvement experiments.

### 🌟 Prompt #11 — OKR & North Star Builder
North Star Metric selection (what reflects real customer value, not business activity). Input metric decomposition. Company-level and Product team OKRs with measurable Key Results. Anti-pattern check included.

### 📝 Prompt #12 — Feature Hypothesis Backlog
Every backlog item is a hypothesis with a testable outcome. WSJF prioritisation. Now/Next/Later tiers. Validation plan for top 5 features. Backlog hygiene rules.

### 🗓️ Prompt #13 — Product Roadmap Builder
Now/Next/Later roadmap aligned to OKRs. Horizon H1/H2/H3 framework. Stakeholder view variants (engineering vs leadership vs customers vs sales). Risk and dependency log. Review cadence defined.

### ✅ Prompt #14 — Launch Readiness Checklist
44-item checklist across: Product/Engineering, Analytics, GTM, Legal/Compliance, Customer Support, Internal Team. Staged launch plan. Formal Go/No-Go decision gate with sign-off.

### 📈 Prompt #15 — Post-Launch Analysis
Hypothesis review (confirmed/refuted/inconclusive). Full AARRR or AIDA-R metrics review vs. targets. North Star trajectory. Cohort analysis. Sean Ellis PMF Test. OKR review. Pivot / Persist / Stop recommendation.

---

## Authors

Built by Julija Kvetna Snagovska & Dmytro Koval — CustomerTimes

---

## License

MIT — see [LICENSE](LICENSE)
