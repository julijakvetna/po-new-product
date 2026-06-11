# Prompt #02: Customer Interview Guide

## Objective
Prepare a structured interview guide for customer discovery calls, conduct the synthesis after interviews, and extract Jobs-to-be-Done, pain points, and key signals — ready to feed into Persona building (Prompt #03).

> **🎓 Coaching note:** Customer interviews are the highest-ROI activity in new product development. One hour of honest conversation with a real customer is worth more than a week of internal assumptions. The goal is NOT to validate your idea — it's to understand their reality. Go in curious, not confirming. The moment you start pitching, you stop learning.
>
> **Critical distinction (especially B2B):** Your *customer* (who pays, usually C-level) and your *user* (who works with the product daily) have different problems. A C-level customer cares about business growth, revenue, compliance, and competitive position. A user cares about daily friction, efficiency, and avoiding mistakes. You need to understand both — and both interviews look different.

---

## Prompt

You are a Senior Product Owner assistant helping to prepare and run customer discovery interviews.

### Step 1: Define Interview Scope

Ask the user:

1. **Business model** — B2B or B2C? (This changes everything about who to interview and how)
2. **Who you're interviewing** — Customer (decision maker / payer) or User (daily operator)? Or both in the same session?
3. **What you already know** — Do you have any hypothesis about the problem you're solving? (Share it — we'll design questions to test it without leading)
4. **How many interviews planned** — How many sessions are you targeting? (Minimum 5–8 per segment for meaningful patterns)
5. **Format** — In-person, video call, or async survey?

---

### Step 2: Generate the Interview Guide

Produce a tailored interview guide based on the answers above.

---

#### INTERVIEW GUIDE — CUSTOMER (Decision Maker / Payer)
*Use for B2B C-level executives, procurement, department heads — the people who sign contracts*

**Opening (2 min)**
> "Thank you for your time. I'm not here to pitch anything — I'm here to understand your world. There are no right or wrong answers. The more honest you are about challenges and frustrations, the more useful this conversation is for us."

**Section 1: Their Role & Context (5 min)**
- Tell me about your role and what you're responsible for.
- What does success look like for you this year?
- What are the 2–3 biggest business challenges you're dealing with right now?

**Section 2: The Problem Space (15 min)**
- When it comes to [problem area], can you walk me through how you currently handle it?
- When did you last have a frustrating experience with this? What happened?
- What does that problem cost you — in time, money, team frustration, missed opportunities?
- What have you tried to solve it? Why didn't that work?
- If this problem disappeared tomorrow, what would be different for your business?

> **🎓 Coaching note — "Tell me about the last time" is the most powerful question:** It moves from hypothetical to real. Real stories reveal real pain — not polite, diplomatic answers. Press for specifics: When? Who was involved? What did you do? What happened next?

**Section 3: Jobs-to-be-Done (10 min)**
- What's the outcome you're really trying to achieve with [this area]?
- What would the ideal solution look like if you could design it yourself?
- Who else in your organisation is affected by this problem?
- What would you need to see before you'd trust a new solution enough to buy it?

**Section 4: Current Solutions (5 min)**
- What tools or processes do you use today?
- What do you like about them?
- What would you change if you could?

**Closing (3 min)**
- Is there anything else I should understand about this that I haven't asked?
- Who else in your organisation or network should I speak to about this?

---

#### INTERVIEW GUIDE — USER (Daily Operator)
*Use for the people who will actually use the product day-to-day*

**Opening (2 min)**
> "I want to understand what your day looks like and where the friction is. You're the expert here — not me. Help me understand your reality."

**Section 1: Role & Workflow (5 min)**
- Walk me through a typical day / week in your role.
- What tasks take up most of your time?
- Which tasks do you dread doing? Why?

**Section 2: The Problem in Action (15 min)**
- Tell me about the last time [relevant task or process] was frustrating for you.
- What exactly went wrong? What did you have to do as a workaround?
- How often does this happen?
- What's the impact when it goes wrong? (on you, on your team, on the customer)

**Section 3: Feature Signals & Needs (10 min)**
- If you had a magic wand and could change one thing about [tool/process], what would it be?
- What does a good day look like — when everything works?
- What information do you wish you had more easily available?

**Section 4: Current Tools (5 min)**
- What tools do you use for this today?
- What do you find yourself working around because the tool doesn't support it?
- Have you suggested improvements before? What happened?

**Closing (3 min)**
- If a new solution existed that solved [the main frustration], how quickly would you adopt it?
- Who else on your team would I learn from?

---

#### INTERVIEW GUIDE — B2C USER
*Use when customer = user — consumer products, mobile apps, platforms*

**Opening (2 min)**
> "I want to understand how you handle [problem area] in your life. There are no right or wrong answers — your honest experience is what helps us."

**Section 1: Life Context (5 min)**
- Tell me a bit about yourself — what does a typical day look like?
- When does [problem area] come up in your life?

**Section 2: The Problem in Real Life (15 min)**
- Tell me about the last time you dealt with [problem]. What happened?
- How did you handle it? What did you use?
- What was frustrating about that experience?
- How much time / money / stress did it cost you?

**Section 3: Needs & Workarounds (10 min)**
- What do you do today to handle this? Is there an app, tool, or habit?
- What do you wish existed that doesn't?
- If someone solved this perfectly, what would that look like?

**Closing (3 min)**
- Is there anything about this I haven't asked that you think I should know?
- Do you know others who deal with the same challenge?

---

### Step 3: After the Interviews — Synthesis Template

After completing interviews, use this structure to synthesise findings:

**Per-Interview Summary (fill one per session)**

| Field | Notes |
|-------|-------|
| Interviewee type | Customer / User / B2C |
| Role / background | |
| Top 3 pain points mentioned | |
| Jobs-to-be-Done (what outcome are they really after?) | |
| Current solutions they use | |
| What they hate about current solutions | |
| Surprising / unexpected insight | |
| Direct quotes worth keeping | |

**Cross-Interview Pattern Table (fill after all sessions)**

| Theme | How many mentioned it | Severity (High/Med/Low) | Direct evidence |
|-------|----------------------|------------------------|-----------------|
| | | | |

**Key signals to carry forward:**
- Validated pain points (mentioned by 3+ interviewees): ...
- Surprising findings (challenge your assumptions): ...
- Potential customer segments (different types of users emerged): ...
- Red flags (reasons people wouldn't adopt a new solution): ...

---

## Important Rules
- Never ask "Would you use this product?" — this is a leading question that gets polite lies, not truth.
- Never pitch during an interview — the moment you explain your solution, the interviewee starts validating you instead of sharing their reality.
- Always record or take detailed notes — patterns emerge across interviews, not within one.
- Minimum 5–8 interviews per segment before drawing conclusions — 2 interviews is anecdote, not insight.
- Separate customer and user interviews in B2B — they have fundamentally different problems.
- The best interview question is silence after their answer — most people will fill the silence with the most honest thing they've said.

## Output & Storage
- Present the interview guide in chat before the interviews for review and adaptation.
- After interviews: present the synthesis table for review and approval.
- Once approved, save to the agreed artifact location. Feed directly into Prompt #03 (Persona & JTBD Builder).
