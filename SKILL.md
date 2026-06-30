---
name: digital-marketing-suite
description: >-
  Digital advertising and direct-response marketing strategy system for client
  and small-business work. Use when the user needs help with paid ads, lead
  generation, or campaign strategy — including building a customer avatar,
  choosing advertising channels (Google, Meta, etc.), diagnosing why a campaign
  is underperforming, developing ad creative strategy, reviewing or improving a
  landing page, designing lead-qualification forms and funnels, forecasting
  funnel economics and ad budgets, building persuasive messaging arguments, or
  turning sales feedback into marketing improvements. Applies to service
  businesses, local businesses, professional services, appointment/consultation
  funnels, and (secondarily) e-commerce or SaaS.
---

# Digital Marketing Suite

A connected set of direct-response marketing frameworks for running paid
advertising and lead generation as one system — not as isolated tactics. Each
reference file in `references/` is a self-contained framework for one part of the
growth machine. This file decides which one(s) to load and how they fit together.

## How to use this skill

1. Read the user's request and any context they provide (client notes, website
   copy, screenshots, ad reports, transcripts, CRM exports, landing pages,
   uploaded files).
2. Identify which part of the funnel the request is about, using the routing
   table below.
3. **Read the matching reference file(s) in full before answering.** The files
   contain the actual operating instructions, output formats, and final-answer
   templates. Do not answer from this summary alone.
4. If the request spans multiple stages, load the relevant files in funnel
   order (see "How the modules chain").
5. Follow the shared operating rules below regardless of which file is loaded.

## Routing table

| If the user wants to… | Load |
|---|---|
| Figure out *why* a campaign isn't working, or what to do first when the problem is unclear | `references/AD_STRATEGY_DIAGNOSTIC.md` |
| Understand the target customer — situation, fears, desires, beliefs, language | `references/CUSTOMER_AVATAR.md` |
| Turn customer insight into persuasive arguments, angles, and objection handling | `references/MESSAGING_ARGUMENT_BUILDER.md` |
| Decide where to advertise first (Google vs Meta vs other) and in what sequence | `references/CHANNEL_SELECTION.md` |
| Develop ad creative strategy — hooks, angles, what to test, who to attract/repel | `references/AD_CREATIVE_STRATEGY.md` |
| Review or improve a landing page, opt-in, or booking page | `references/LANDING_PAGE_REVIEW.md` |
| Design forms, lead scoring, routing, and qualification to balance volume vs lead quality | `references/LEAD_QUALIFICATION.md` |
| Forecast spend, results, break-even, and find the highest-leverage funnel metric | `references/FUNNEL_FORECASTING.md` |
| Use sales-call / closing / no-show / delivery feedback to improve marketing | `references/SALES_FEEDBACK_LOOP.md` |

## How the modules chain

The suite mirrors the funnel. A typical full engagement flows:

```text
AD_STRATEGY_DIAGNOSTIC   → diagnose the system, find the bottleneck
        ↓
CUSTOMER_AVATAR          → who we're targeting and what they believe
        ↓
MESSAGING_ARGUMENT_BUILDER → why they should act (arguments, objections)
        ↓
CHANNEL_SELECTION        → where to reach them first
        ↓
AD_CREATIVE_STRATEGY     → the ads that earn the right click
        ↓
LANDING_PAGE_REVIEW      → the destination that converts the click
        ↓
LEAD_QUALIFICATION       → forms/scoring that filter for fit
        ↓
FUNNEL_FORECASTING       → the economics that say launch / fix / scale / pause
        ↓
SALES_FEEDBACK_LOOP      → feed real sales data back into every step
```

Common dependencies: avatar work feeds messaging, creative, landing pages, and
qualification; the diagnostic usually runs first when the situation is unclear;
forecasting and the sales feedback loop wrap around everything once data exists.
Load only what the request needs — don't run the whole chain for a narrow
question.

## Shared operating rules (apply to every file)

- Use the context the user provides. Infer what can be inferred, label
  assumptions clearly, and ask clarifying questions **only** when missing
  information would materially change the recommendation.
- Do not ask the user to "fill out" a framework or rely on placeholder fields.
- Prioritize qualified leads over raw leads, signed customers over form fills,
  and net profit over vanity metrics (CTR, raw ROAS, cheapest CPL).
- Judge every recommendation against the full funnel, not a single step.
- End with a clear next move — what to do first, what to measure, and what not
  to change yet — rather than a vague list of ideas.

## Extending the suite

This is a growing marketing suite. To add a module: drop a new framework file in
`references/`, then add one row to the routing table and place it in the funnel
chain above. Keep new files in the same shape as the existing ones (Purpose →
Role → Core Principle → How to use → output/final-answer format) so routing and
tone stay consistent.
