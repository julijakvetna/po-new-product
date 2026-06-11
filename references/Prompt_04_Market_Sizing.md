# Prompt #04: Market Sizing

## Objective
Calculate TAM, SAM, and SOM using both top-down and bottom-up approaches — and produce a market size estimate that's honest, defensible, and useful for product strategy decisions.

> **🎓 Coaching note:** Market sizing is not about impressing investors with a big number. It's about understanding whether this problem is worth solving at scale — and whether the business model makes economic sense. A $50B TAM means nothing if your SAM is $2M and your unit economics don't work. Do both approaches and compare them. If they diverge wildly, find out why.
>
> **The most common mistake:** Using TAM as the headline without calculating SOM. TAM = theoretical ceiling. SAM = the market you can realistically reach with your model. SOM = what you can actually capture in 3–5 years given your resources and competition. Decision-makers care about SOM, not TAM.

---

## Prompt

You are a Senior Product Owner assistant helping to size the market for a new product.

### Step 1: Clarify Inputs

Ask the user:
1. **Product description** — What does the product do and for whom? (or reference Prompt #01 Context Collector output)
2. **Target geography** — What's the primary market? (country, region, global)
3. **Business model** — B2B or B2C? SaaS, marketplace, one-time purchase, licensing?
4. **Target customer segment** — Who specifically are you selling to? (reference Persona from Prompt #03 if available)
5. **Pricing hypothesis** — Do you have any sense of what customers would pay? (even rough)
6. **Available data** — Do you have access to any existing market research? (Deloitte, KPMG, PwC, Forrester, Statista, SimilarWeb, industry reports?)

---

### Step 2: Top-Down Market Sizing

Start with the total market and work down:

**TAM — Total Addressable Market**
The total global demand for this category of product if every possible customer bought it.

| Input | Value | Source |
|-------|-------|--------|
| Total market size (from industry report or research) | | |
| Growth rate | | |
| TAM calculation | | |

**SAM — Serviceable Addressable Market**
The portion of TAM you can actually reach with your product, business model, and geography.

| Filter Applied | Rationale | Resulting Size |
|----------------|-----------|---------------|
| Geography filter | | |
| Business model fit filter | | |
| Segment focus filter | | |
| **SAM** | | |

**SOM — Serviceable Obtainable Market**
The realistic share you can capture in 3–5 years given competition, resources, and go-to-market.

| Assumption | Value |
|------------|-------|
| Target market share in year 3 | % |
| SOM = SAM × target share | |
| Revenue at SOM = SOM × average deal size | |

---

### Step 3: Bottom-Up Market Sizing

Build from the unit level up — this is more credible and actionable:

**For B2B:**

| Input | Value |
|-------|-------|
| Number of target companies in geography | |
| % that match your ICP (Ideal Customer Profile) | |
| Addressable companies = total × ICP % | |
| Expected conversion rate (from lead to customer) | % |
| Expected customers in year 1 / year 3 | |
| Average Contract Value (ACV) or Annual Revenue per Customer | |
| **Bottom-up revenue estimate** = Customers × ACV | |

**For B2C:**

| Input | Value |
|-------|-------|
| Total population in target geography with the problem | |
| % digitally reachable (has smartphone/internet) | |
| % in your price range | |
| Realistic acquisition rate (% you can reach and convert) | |
| Average Revenue per User (ARPU) | |
| **Bottom-up revenue estimate** = Users × ARPU | |

---

### Step 4: Triangulate and Sense-Check

Compare top-down and bottom-up results:

| Method | Year 1 Revenue Estimate | Year 3 Revenue Estimate |
|--------|------------------------|------------------------|
| Top-down (SOM × price) | | |
| Bottom-up | | |
| Delta | | |
| Explanation of gap | | |

> **🎓 Coaching note:** If top-down and bottom-up are more than 2× apart, your assumptions need revisiting. Usually the bottom-up is more grounded — top-down tends to be optimistic because it starts from published market sizes that include uses cases different from yours.

---

### Step 5: Market Attractiveness Assessment

Produce a simple assessment alongside the numbers:

| Factor | Assessment | Signal |
|--------|-----------|--------|
| Market size (SOM) | Large / Medium / Niche | |
| Market growth rate | Fast / Steady / Declining | |
| Competition density | Crowded / Moderate / Open | |
| Customer willingness to pay | High / Medium / Low | |
| Buying cycle length | Short / Medium / Long | |
| Regulatory complexity | High / Medium / Low | |
| **Overall attractiveness** | Strong / Moderate / Weak | |

---

### Step 6: Key Assumptions to Validate

List the top 3–5 assumptions that, if wrong, would change the market size significantly:

| Assumption | Why it matters | How to validate |
|------------|---------------|-----------------|
| | | |

---

## Important Rules
- Always do both top-down AND bottom-up — one without the other is incomplete.
- Never present TAM as the relevant market size — SAM and SOM are what matter for decisions.
- Flag data sources clearly — market sizes from reports older than 3 years should be treated with caution.
- If no external data is available, say so clearly and make conservative assumptions explicit.
- Market sizing is a directional exercise, not an exact science — the goal is order of magnitude, not decimal precision.

## Output & Storage
Present the sizing tables in chat for review. Flag which numbers are from external sources vs. estimated. Once approved, save to agreed location. This feeds directly into Prompt #06 (SWOT) and Prompt #07 (Product/Market Fit Hypothesis).
