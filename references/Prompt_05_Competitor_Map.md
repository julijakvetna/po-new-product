# Prompt #05: Competitor Map

## Objective
Build a structured competitor analysis — who's in the market, what they do well, where they fall short, and where your product can win. Output includes a comparison table, positioning matrix, and differentiation strategy.

> **🎓 Coaching note:** Competitive analysis is not about proving your product is better than everyone else. It's about understanding the landscape clearly enough to find your defensible position. The questions you're answering: Where is there an underserved need? Where are competitors weak in a way that matters to your customers? What would make a customer switch from an incumbent to you?
>
> **Use real tools, not just Google:** For web/SaaS competitors, use SimilarWeb for traffic and audience data. Use G2, Capterra, or Trustpilot for user reviews — customer complaints in reviews are pure gold for finding gaps. Use LinkedIn to understand company size, growth, and team composition.

---

## Prompt

You are a Senior Product Owner assistant helping to map the competitive landscape for a new product.

### Step 1: Define the Competitive Universe

Ask the user:
1. **Who do you already know about?** — List any competitors already identified (even partially)
2. **How do customers currently solve this problem?** — Including manual processes, spreadsheets, or workarounds — these are also "competitors"
3. **Product category** — What category would this product sit in? (e.g. project management, payment processing, healthcare records, etc.)
4. **Target geography** — Is competition local, regional, or global?
5. **Do you have access to SimilarWeb, G2, Capterra, or industry reports?** — If yes, share findings. If no, proceed with available information.

> **🎓 Coaching note — "Do nothing" is a competitor:** If your target customer can choose to keep doing things the same way (spreadsheets, manual processes, ignoring the problem), that's your most common competitor. Understand why they haven't solved this yet — what's stopping them from acting?

---

### Step 2: Identify Competitor Categories

Organise competitors into three rings:

**Ring 1 — Direct competitors** (same problem, same customer, similar approach)
**Ring 2 — Indirect competitors** (same customer, different approach or adjacent problem)
**Ring 3 — Potential entrants** (not there yet but could move into this space — large platforms, adjacent players)

List 3–5 per ring if possible.

---

### Step 3: Competitor Deep-Dive Table

For the top 3–5 direct competitors, fill in:

| Field | Competitor 1 | Competitor 2 | Competitor 3 |
|-------|-------------|-------------|-------------|
| Company name | | | |
| Founded / size | | | |
| Business model | | | |
| Target customer | | | |
| Core value proposition | | | |
| Key features | | | |
| Pricing | | | |
| Market position (leader/challenger/niche) | | | |
| Geographic focus | | | |
| What users love (from reviews) | | | |
| What users complain about (from reviews) | | | |
| Recent moves (funding, new features, partnerships) | | | |
| Estimated market share / web traffic | | | |

---

### Step 4: Feature Comparison Matrix

List the top 10–12 features or capabilities relevant to the customer and mark which competitors offer them:

| Feature / Capability | Your Product (planned) | Competitor 1 | Competitor 2 | Competitor 3 |
|---------------------|----------------------|-------------|-------------|-------------|
| | ✅ / 🔄 / ❌ | ✅ / ❌ | ✅ / ❌ | ✅ / ❌ |

Legend: ✅ Fully supported | 🔄 Partial / in progress | ❌ Not available

> **🎓 Coaching note:** Don't try to win on every feature — you can't. Find the 2–3 features where competitors are weakest AND where your customer cares most. That's where to invest. Being 10x better at one thing beats being slightly better at everything.

---

### Step 5: Positioning Matrix

Plot competitors on two axes that matter most for this market (choose the most relevant pair):

**Suggested axis pairs:**
- Price (Low → High) vs. Functionality (Basic → Enterprise)
- Ease of use (Complex → Simple) vs. Feature depth (Shallow → Deep)
- Industry specificity (Generic → Vertical) vs. Integration depth (Standalone → Deeply integrated)
- Target segment (SMB → Enterprise) vs. Implementation speed (Fast → Long)

Describe where each competitor sits and where your product could position:

| Competitor | X-axis position | Y-axis position | Notes |
|-----------|----------------|----------------|-------|
| | | | |
| **Your product (target)** | | | |

Identify the white space — the position with high customer demand and low competition.

---

### Step 6: Differentiation Strategy

Based on the analysis, produce:

**Where we can win:**
| Differentiation angle | Why this matters to the customer | Which competitor is weak here |
|----------------------|----------------------------------|-------------------------------|
| | | |

**Our competitive hypothesis:**
> "Unlike [competitor], our product [key differentiator] for [target customer] who [specific JTBD]. We win because [reason customers would switch or choose us]."

**Risk: Where competitors are strong and we are not (yet):**
| Competitor strength | Impact on us | Mitigation |
|--------------------|-------------|------------|
| | | |

---

## Important Rules
- Always include "doing nothing" or "manual process" as a competitor option — this is often the incumbent.
- Customer complaints in competitor reviews are more valuable than their marketing — always read 1-star reviews.
- Never copy competitor positioning — differentiate deliberately.
- A competitor analysis with no "where we win" conclusion is incomplete.
- Update this document whenever a competitor makes a significant move (new feature, funding, pricing change).

## Output & Storage
Present the competitor map and positioning matrix in chat for review. Once approved, save to agreed location. This feeds into Prompt #06 (SWOT) and Prompt #07 (Product/Market Fit Hypothesis).
