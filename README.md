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

### AI Analysis Layer
After calculating, reps can trigger an AI analysis that produces:
- Input quality assessment (flags if a facility's numbers seem off)
- Recommended scenario based on the facility's profile
- Customer-facing ROI narrative
- Sales talking points
- Objection responses

### Conversational What-If Agent
A slide-out chat panel backed by an 11-tool Claude agent. Reps can ask natural language questions mid-conversation:
- *"What if they had 15 ORs instead of 10?"*
- *"How does their cancellation rate compare to benchmark?"*
- *"What's the biggest opportunity for this facility?"*
- *"Why is my ROI lower than expected?"*

This was the feature that changed how reps use the tool — it shifted it from a presentation artifact into a live discovery tool.

### Audience-Specific Pitch Prep
One-click generation of meeting prep tailored to the specific buyer:
- CFO → financial ROI, payback period, budget framing
- COO → operational efficiency, capacity impact
- CNO → staff workflow, overtime reduction
- OR Manager → daily operational improvements
- CEO/Chief of Staff → strategic positioning

### PDF Export
Two export formats for leaving behind after a meeting:
- **Board Summary** — 1-page executive view
- **Full Report** — multi-page with benchmarks, assumptions, tier comparisons

---

## Architecture

```
┌─────────────────────────────────────┐
│         React Frontend (Vercel)     │
│  Input Form → Results → Chat Panel  │
│  Tier Comparison → PDF Export       │
└──────────────────┬──────────────────┘
                   │
┌──────────────────▼──────────────────┐
│        FastAPI Backend (Railway)    │
│  /calculate  → pure Python math     │
│  /analyze    → 3 LLM agents         │
│  /chat       → tool-calling agent   │
│  /pitch      → audience generator   │
│  /review/*   → usage analytics      │
└──────────┬───────────────┬──────────┘
           │               │
┌──────────▼──────┐ ┌──────▼──────────┐
│  Anthropic API  │ │ Supabase Postgres│
│  Haiku: chat    │ │ Sessions, logs,  │
│  Sonnet: analysis│ │ chat history    │
└─────────────────┘ └─────────────────┘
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

---

## Outcomes

- Live in sales conversations across the team
- Improved storytelling and prospect engagement — reps can connect product capabilities to a facility's specific financial and operational situation in real time
- Shifted ROI conversations from slide-based estimates to facility-specific, defensible projections
- The conversational agent gives reps a way to handle live "what if" questions without breaking the flow of a meeting

---

## Lessons Learned

- **Build the calculation engine first, AI second.** I nearly inverted this. Getting the math right — especially edge cases like diminishing returns for high-performing facilities — took longer than expected and was more important than any AI feature.
- **Reps don't read documentation.** The tool had to be self-explanatory. Every label, tooltip, and default value is product design work, not engineering work.
- **Transparency is a feature.** Showing the assumptions behind every projection — including when they're scaled down — made the tool more credible, not less. Buyers and reps both trust it more because they can see the reasoning.
