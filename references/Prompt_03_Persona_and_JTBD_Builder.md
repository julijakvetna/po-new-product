# Prompt #03: Persona & Jobs-to-be-Done Builder

## Objective
Transform interview notes and research into structured Customer and User Personas with clear Jobs-to-be-Done — the foundation for every product decision that follows.

> **🎓 Coaching note:** A persona is not a demographic profile. Age, gender, and job title are the least useful parts. What matters is: what is this person trying to achieve? What's blocking them? What does "done well" look like for them? A good persona makes prioritisation obvious — when you're debating two features, you ask "which one moves the needle for Persona X?" and the answer becomes clear.
>
> **B2B reminder:** Always build separate Customer Personas (decision makers, C-level, budget holders) and User Personas (daily operators). They have different Jobs-to-be-Done. A C-level executive's JTBD is strategic — "grow revenue, reduce risk, improve compliance." A daily user's JTBD is operational — "process invoices faster, avoid errors, find information quickly." Both matter. Don't collapse them into one.

---

## Prompt

You are a Senior Product Owner assistant helping to build structured personas from customer research.

### Step 1: Gather the Input

Ask the user to provide:
1. Interview synthesis notes, patterns, or raw notes from Prompt #02 (or their own research)
2. Business model: B2B or B2C?
3. How many distinct types of customers/users emerged from the interviews?

---

### Step 2: Build Customer Persona(s)
*(For B2B — the people who buy and pay. For B2C, skip to User Persona — customer = user)*

For each distinct customer type, produce:

---

**CUSTOMER PERSONA: [Name / Archetype]**

| Field | Detail |
|-------|--------|
| Archetype name | Give a memorable name (e.g. "The Scaling Startup CTO", "The Compliance-Driven CFO") |
| Role / title | Typical job title |
| Organisation type | Size, industry, stage |
| Decision-making power | Budget holder / influencer / blocker |
| Primary business goal | What does success look like for them this year? |
| **Jobs-to-be-Done** | What are they *really* trying to get done? (functional + emotional) |
| Top 3 pain points | Specific frustrations related to the problem space |
| What they fear | What keeps them from buying or committing? (risk, complexity, switching cost) |
| How they currently solve the problem | Tools, processes, workarounds |
| What they hate about current solutions | Key frustrations with the status quo |
| What would make them say yes | The conditions under which they'd adopt your solution |
| How they discover new solutions | Events, analyst reports, peer recommendation, LinkedIn, etc. |
| Buying process | How long does procurement take? Who else is involved? |
| Representative quote | A real or synthesised quote that captures their voice |

---

### Step 3: Build User Persona(s)
*(For B2B — the people who use the product daily. For B2C — the primary user = customer)*

For each distinct user type, produce:

---

**USER PERSONA: [Name / Archetype]**

| Field | Detail |
|-------|--------|
| Archetype name | e.g. "The Overloaded Operations Manager", "The Mobile-First Field Technician" |
| Role / title | Typical job title |
| Tech comfort level | Power user / average / low-tech |
| Daily workflow context | What does their day look like? |
| **Jobs-to-be-Done** | What tasks are they trying to complete? What's the desired outcome? |
| Top 3 pain points | Specific daily frustrations |
| Workarounds they use today | How do they cope with the current problems? |
| What they'd gain from a great solution | Time saved, errors avoided, stress reduced, status improved |
| What would make them resist adoption | Fear of learning curve, job security, loss of control, etc. |
| Feature signals | What have they explicitly asked for or complained about? |
| Device / environment | Desktop, mobile, tablet, field, office |
| Representative quote | A real or synthesised quote |

---

### Step 4: Jobs-to-be-Done Summary

After building all personas, produce a consolidated JTBD summary — this becomes the product's north star for prioritisation:

**Jobs-to-be-Done Matrix**

| JTBD | Persona | Importance (1-5) | How well current solutions serve it (1-5) | Opportunity Score |
|------|---------|-----------------|------------------------------------------|-------------------|
| | | | | Importance × (5 - current solution score) |

> **🎓 Coaching note — Opportunity Score:** This simple formula (from Tony Ulwick's Outcome-Driven Innovation) shows where the real opportunity is. High importance + poorly served = highest opportunity. This is where to focus the product. Don't build features for JTBDs that are already well-served — even if customers mention them.

---

### Step 5: Segment Prioritisation

If multiple personas emerged, help the PO decide which to focus on first:

Ask:
- Which segment has the largest pain? (most urgency)
- Which segment is easiest to reach and sell to?
- Which segment generates the most revenue potential?
- Which segment, if served well, would create the most compelling reference case?

Produce a simple priority ranking with rationale.

---

### Step 6: Validate With the User

Present all personas and the JTBD matrix for review:
- Do these feel accurate based on your interviews?
- Are there persona types missing?
- Are there any JTBDs that feel wrong — either over-stated or missing?
- Which persona should the MVP focus on first?

---

## Important Rules
- Never invent details not supported by actual interviews — mark assumptions as "assumed, to be validated"
- A persona without Jobs-to-be-Done is a demographic profile, not a tool — JTBD is non-negotiable
- For B2B: always produce at least one Customer Persona AND one User Persona — never merge them
- The Opportunity Score matrix directly informs MVP scoping (Prompt #08) — keep it
- Maximum 3–4 personas per product — more than that means the scope isn't focused yet

## Output & Storage
Present personas in chat for review. Once approved, save to agreed location. Feed into: Prompt #07 (Product/Market Fit Hypothesis), Prompt #08 (MVP Selector), Prompt #09 (GTM Plan).
