# Case Study: AI-Powered Sales ROI Calculator

**Role:** Product Manager (spec + build)
**Stack:** React, FastAPI, Claude API (Anthropic), Supabase, Vercel, Railway
**Status:** Live — in active use by sales team

> This is a case study. No proprietary code or pricing is included. See `NOTICE.md`.

---

## The Problem

Selling analytics software into hospital systems means sitting across from a CFO, a COO, a Chief Nursing Officer, and an OR Manager — all in the same deal cycle, all asking different versions of the same question: *"What is this actually worth to us?"*

The challenge: every facility is different. A 30-OR academic medical center has completely different utilization patterns, staffing costs, and cancellation rates than a 6-OR community hospital. A spreadsheet handed to a rep doesn't cut it — it requires custom inputs, custom outputs, and the ability to adjust assumptions live in a meeting.

Before this tool existed, reps either used generic slide ROI estimates (low credibility) or spent hours building custom models in Excel (not scalable). Neither approach helped reps connect the product's value to a prospect's specific operational reality.

---

## My Role

I specced and built the entire system using AI-assisted development (Claude Code). This was not a side project — it's deployed and used in active sales conversations.

My responsibilities:
- Defined the value drivers and calculation methodology with input from sales and clinical operations
- Designed the UX for both the rep-facing tool and the exported deliverables
- Built the backend (FastAPI), frontend (React + Tailwind), and all AI agent logic
- Deployed and maintained the production infrastructure

---

## What I Built

### The Core Calculator
A deterministic Python model that takes facility-specific inputs (OR count, case volume, utilization rates, cost per minute, etc.) and outputs ROI projections across three scenarios:

| Scenario | Profile |
|----------|---------|
| Conservative | Minimal governance engagement |
| Realistic | Active scorecard reviews |
| Optimistic | Strong executive sponsorship |

Key design decision: **all math happens in Python, never in the LLM.** LLMs hallucinate arithmetic. The AI layer only interprets, narrates, and generates talking points — it never touches a number.

### AI Analysis Layer — Three Distinct Agents
After calculating, reps trigger an analysis pipeline running three separate Claude Sonnet agents in parallel:

- **Analyst** — assesses input quality (good/fair/poor), flags unusual metrics, and recommends the most credible scenario for this facility's profile
- **Narrator** — generates the customer-facing ROI narrative and product tier comparison section
- **Advisor** — produces sales talking points and pre-written objection responses (EHR comparison, timeline to results, surgeon engagement, "numbers seem optimistic")

### Facility Profile Detection
Before generating any output, the calculator classifies the facility into one of four profiles that shape the entire analysis:

| Profile | Trigger | Effect |
|---------|---------|--------|
| Standard | Typical metrics | Balanced projections |
| High-opportunity | Low utilization | Emphasizes upside potential |
| Optimized | Already high-performing | Focuses on maintenance and governance value |
| Governance-focused | High OR util + low block util | Special edge case: facility is good at backfilling but has a governance gap — triggers a different implementation roadmap |

### Conversational What-If Agent
A slide-out chat panel backed by a 12-tool Claude agent. Reps can ask natural language questions mid-conversation:
- *"What if they had 15 ORs instead of 10?"*
- *"How does their cancellation rate compare to benchmark?"*
- *"What's the biggest opportunity for this facility?"*
- *"Why is my ROI lower than expected?"*

This was the feature that changed how reps use the tool — it shifted it from a presentation artifact into a live discovery tool.

### Value Opportunity Explorer
An interactive panel with live sliders for block utilization improvement, cancellation rate target, FCOTS improvement, and turnover reduction. As reps move the sliders, capacity value, cancellation savings, and overtime savings recalculate in real time. Includes a toggle for contribution margin mode (for facilities where marginal case revenue ≠ full revenue).

### Dashboard Guidance & Playbook System
The chat agent has access to detailed playbooks for 10 dashboards (Block Utilization, Surgeon Scorecard, Cancellations, FCOTS, Turnover, OR Utilization, and more). Each playbook includes what the dashboard shows, why it matters, patterns to look for, and sample dialogue reps can use in discovery. This turns the tool from a calculator into a conversation guide.

### Audience-Specific Pitch Prep — 3-Step Wizard
Pitch generation is a guided 3-step flow:
1. **Audience** — CFO, CEO, COO, CNO, Chief of Staff/CMO, or OR Manager (each with a distinct framing and metric priority)
2. **Focus areas** — multi-select from 6 areas (block optimization, cancellations, FCOTS, overtime/turnover, executive visibility, general OR efficiency)
3. **Product tier** — Insights Only, +OR-Dashboard, or +Day-of-Boards (pitch adjusts based on what's being sold)

### Review Agent — Usage Intelligence
A background agent generates AI-powered weekly usage reports: which questions reps are asking most, which tools the chat agent uses most frequently, which audiences get pitched most often, error patterns, and facility profile distribution. This closed the loop on whether the tool was actually being used and how.

### PDF Export
Two export formats for leaving behind after a meeting:
- **Board Summary** — 1-page executive view
- **Full Report** — multi-page with benchmarks, assumptions, tier comparisons, all source citations

---

## Architecture

```mermaid
flowchart TD
    A["React Frontend\nVercel\nInput Form · Results · Chat · Value Explorer\nPitch Wizard · PDF Export · Admin"] --> B["FastAPI Backend\nRailway"]
    B --> C["/calculate\nPure Python math\nFacility profile detection · Edge case handling"]
    B --> D["/analyze\nAnalyst · Narrator · Advisor agents\nQuality assessment · Narrative · Objections"]
    B --> E["/chat\n12-tool Claude agent\nWhat-if · Benchmarks · Dashboard playbooks"]
    B --> F["/pitch\n3-step wizard\n6 audiences · 6 focus areas · 3 product tiers"]
    B --> G["/review\nReview agent\nAI-powered weekly usage reports"]
    B --> H["Supabase Postgres\nSessions · Logs · Chat history\nCosts · Errors"]
    D --> I["Anthropic API\nClaude Sonnet — analysis, pitch, review\nClaude Haiku — chat"]
    E --> I
    F --> I
    G --> I
```

---

## Key Design Decisions

**1. Deterministic math, AI interpretation only**
The biggest credibility risk with AI in a sales context is a number that can't be defended. Every figure the tool produces comes from explicit Python logic with documented assumptions. The AI explains; it never calculates.

**2. Tiered scenario output instead of a single estimate**
A single "you'll save $2.3M" number invites argument. Three scenarios with explicit assumption transparency shifts the conversation from "is this real?" to "which scenario fits your situation?" — a much more productive framing for discovery.

**3. Edge case handling that builds trust**
The calculator automatically adjusts projections when a facility already has high performance (diminishing returns). Showing a buyer a lower ROI because their metrics are already strong is counterintuitive but builds credibility. Reps actually use this as a selling point.

**4. Cost-conscious AI model selection**
Chat uses Claude Haiku for speed and cost; analysis and pitch generation use Claude Sonnet for quality. Token usage is tracked per session. This matters at scale — a tool used in every sales call needs sustainable unit economics.

**5. Audience-specific outputs over one-size-fits-all**
Hospital deals involve 4-6 stakeholders with different incentives. Generating a CFO brief and a CNO brief from the same underlying data removes a major prep burden and ensures reps show up calibrated to each conversation.

**6. Facility profiles before AI, not after**
Running facility profile detection before any AI generation meant each agent received a pre-classified context rather than having to infer it mid-generation. The governance-focused profile in particular — triggered by high OR utilization paired with low block utilization — produces a completely different implementation roadmap than standard. Getting this classification right upstream made every downstream output more accurate.

---

## Outcomes

- Live in sales conversations across the team
- Improved storytelling and prospect engagement — reps can connect product capabilities to a facility's specific financial and operational situation in real time
- Shifted ROI conversations from slide-based estimates to facility-specific, defensible projections
- The conversational agent gives reps a way to handle live "what if" questions without breaking the flow of a meeting
- Facility profile detection ensures high-performing facilities see credible (lower) projections — reps report this actually increases buyer trust
- Review agent usage data confirmed which audiences get pitched most and which calculator features get used, informing product iteration

---

## Lessons Learned

- **Build the calculation engine first, AI second.** I nearly inverted this. Getting the math right — especially edge cases like diminishing returns for high-performing facilities — took longer than expected and was more important than any AI feature.
- **Reps don't read documentation.** The tool had to be self-explanatory. Every label, tooltip, and default value is product design work, not engineering work.
- **Transparency is a feature.** Showing the assumptions behind every projection — including when they're scaled down — made the tool more credible, not less. Buyers and reps both trust it more because they can see the reasoning.


---

More from Chris Eaton, VP of Product at LiveData: [chriseatonai.com](https://chriseatonai.com) &middot; [LinkedIn](https://www.linkedin.com/in/chris-eaton-ai/)
