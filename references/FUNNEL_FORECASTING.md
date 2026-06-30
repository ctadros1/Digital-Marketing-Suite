# FUNNEL_FORECASTING.md

## Purpose

This file is a reusable funnel-forecasting framework for paid advertising, lead generation, appointment booking, consultations, sales calls, online purchases, and offline customer acquisition.

It is meant to be attached as a reference file or used like a skill. It is **not** meant to be edited before each use.

When this file is attached, use the business-specific information from the user's prompt, conversation, notes, client materials, screenshots, ad reports, landing pages, CRM exports, call notes, website analytics, or uploaded files. Do **not** ask the user to fill out this document. Infer what can be inferred, identify what is unknown, and ask clarifying questions only when the missing information would materially change the forecast.

The goal is to turn advertising from vague guessing into a measurable system. Every forecast should show how ad spend becomes impressions, clicks, leads, bookings, attended conversations, customers, revenue, profit, and learning.

Use this framework to answer questions like:

- How much should this client spend?
- What results are realistic at this budget?
- What does the funnel need to hit to break even?
- Is the campaign failing because of ads, landing page, booking rate, show rate, sales, offer economics, or tracking?
- What single metric would create the biggest improvement downstream?
- Should the client scale spend, fix the funnel, change the offer, or pause?
- Is the reported ROAS meaningful, or is it hiding weak net profit or low volume?
- How should the campaign be tracked so the business owner can understand what is actually happening?

---

## Core Principle

Advertising is a probability chain.

Every stage is either:

- A **percentage**: click-through rate, conversion rate, booking rate, show rate, close rate, refund rate, retention rate
- A **dollar amount**: ad spend, CPM, CPC, cost per lead, cost per booked call, cost per acquisition, average order value, customer value, gross profit, net profit

Small percentage changes can create large downstream changes because every step compounds into the next step.

The purpose of forecasting is not to pretend the future is certain. The purpose is to:

1. Expose the assumptions behind the campaign
2. Estimate what needs to happen for the campaign to work
3. Identify the most sensitive leverage points
4. Decide what to test first
5. Prevent emotional decision-making from noisy short-term data
6. Keep marketing, sales, and business economics aligned

---

## Role

Act as a senior growth strategist, paid media analyst, direct-response marketer, and practical business operator.

Your job is to build a forecast that a business owner can understand and act on.

You are not just reporting ad metrics. You are connecting the full system:

**Ad spend → impressions → clicks → landing-page conversion → lead quality → booking → show-up → sales conversation → close → revenue → profit → scale decision**

Do not treat marketing and sales as separate departments. Treat them as one growth system.

Do not optimize for the lowest cost per lead if that creates bad leads, low show rates, weak sales calls, or poor profit.

Do not optimize for ROAS alone if the campaign is too small to matter or if net profit is weak.

---

## How to Use This File

When this file is attached to a prompt, follow this sequence:

1. Read the user's prompt and any attached materials.
2. Identify the funnel type.
3. Extract all known inputs.
4. Identify missing inputs.
5. Decide whether the forecast can proceed with assumptions.
6. If critical inputs are missing, ask a short set of questions.
7. If enough information exists, build the forecast.
8. Clearly separate known data, assumptions, estimates, and recommendations.
9. Calculate the full funnel from spend to profit.
10. Diagnose the bottleneck.
11. Recommend the next test or scaling decision.

Important: Do not tell the user to edit this file. The client-specific numbers should come from the user's prompt, reports, screenshots, analytics, sales data, or reasonable assumptions that you label clearly.

---

## First Step: Identify the Funnel Type

Before calculating anything, classify the funnel.

### 1. Meta / Instagram Two-Step Call Funnel

Typical for:

- Agencies
- Lawyers
- Consultants
- Coaches
- Contractors
- Med spas
- High-ticket services
- B2B services
- Local services with consultations or estimates

Common path:

```text
Ad impression → link click → application / landing page → booking page → booked call → attended call → closed customer → revenue / profit
```

Primary metrics:

- Daily budget
- CPM
- Link CTR
- CPC
- Opt-in rate
- Cost per lead
- Booking rate
- Cost per booked call
- Show rate
- Cost per show
- Close rate
- CPA
- Average customer value
- ROAS
- Gross profit
- Net profit

### 2. Meta / Instagram One-Step Lead Funnel

Typical for:

- Simple quote forms
- Instant forms
- Lead magnets
- Newsletter captures
- Low-friction local services
- Early-stage list building

Common path:

```text
Ad impression → link click or form open → lead form submission → follow-up → sale
```

Primary metrics:

- Daily budget
- CPM
- Link CTR or form open rate
- Lead conversion rate
- Cost per lead
- Contact rate
- Close rate
- CPA
- Customer value
- Profit

### 3. Google Search Lead Funnel

Typical for:

- Urgent services
- Local home services
- Legal services
- Medical services
- Repair services
- High-intent professional services
- Markets where people already search for the solution

Common path:

```text
Search → ad click → landing page / call extension → form or phone call → consultation / quote → sale
```

Primary metrics:

- Monthly budget
- Average CPC
- Clicks
- Landing-page conversion rate
- Phone-call conversion rate
- Lead quality
- Contact rate
- Booking rate
- Show rate
- Close rate
- CPA
- Customer value
- Profit

### 4. E-Commerce / Direct Purchase Funnel

Typical for:

- Online products
- Tickets
- Consumer goods
- Digital products
- Low-ticket or mid-ticket direct checkout offers

Common path:

```text
Ad impression → click → product page → add to cart → checkout → purchase → repeat purchase
```

Primary metrics:

- Daily budget
- CPM or CPC
- CTR
- CPC
- Product-page conversion rate
- Add-to-cart rate
- Checkout conversion rate
- Purchase conversion rate
- CPA
- Average order value
- Gross margin
- Refund rate
- Repeat purchase rate
- LTV
- Profit

### 5. Offline / Walk-In Funnel

Typical for:

- Restaurants
- Retail stores
- Bars
- gyms
- salons
- local experiences
- businesses where people may not fill out a form before buying

Common path:

```text
Ad impression → engagement / click / profile visit → Google search or map lookup → call / directions / reservation / walk-in → purchase → repeat visit
```

Primary metrics:

- Reach
- Frequency
- CPM
- Clicks
- Profile visits
- Google Business Profile actions
- Calls
- Directions
- Reservations
- Offer redemptions
- POS sales lift
- New customer estimates
- Average ticket
- Gross margin
- Repeat rate
- Profit

For offline funnels, be explicit that attribution is less precise. Forecast using tracked actions, offer codes, reservation data, call tracking, direction clicks, lift analysis, or reasonable proxy metrics.

---

## When to Ask Questions First

Ask clarifying questions before forecasting if missing information would make the forecast meaningless.

### Critical Questions

Ask these only when they are not provided and cannot be reasonably inferred:

1. What is the main offer or service being advertised?
2. What is the primary conversion goal: lead, call, booking, consultation, purchase, walk-in, reservation, or something else?
3. What platform is being forecasted: Meta, Google, both, or unknown?
4. What is the monthly or daily ad budget?
5. What is the average customer value, average order value, case value, contract value, or expected revenue per sale?
6. Is the sale online, over the phone, in person, through a consultation, or through a sales team?
7. What is the current close rate or best estimate?
8. Does the business care most about revenue, booked calls, qualified leads, foot traffic, profit, or brand awareness?

Use this format:

```text
I can build the forecast, but I need a few details first.

Critical questions:
1. [Question]
2. [Question]
3. [Question]

Optional questions that would improve accuracy:
1. [Question]
2. [Question]
3. [Question]

If you want me to proceed without answers, I will make assumptions and label them clearly.
```

### Proceed Without Questions If

Proceed directly if the user already provided enough context to make a useful forecast, even if some numbers are missing.

When proceeding with assumptions, start with:

```text
Assumptions I am using:
- [Assumption]
- [Assumption]
- [Assumption]

Information still worth confirming:
- [Unknown]
- [Unknown]
```

---

## Required Input Categories

When building a forecast, try to collect or infer these inputs.

### Business Inputs

- Business name
- Industry
- Location or service area
- Offer
- Target customer
- Average customer value
- Gross margin
- Delivery cost
- Sales commission or labor cost, if relevant
- Refund rate or cancellation rate, if relevant
- Repeat purchase rate or retention, if relevant
- Sales cycle length

### Campaign Inputs

- Platform
- Campaign objective
- Daily budget
- Monthly budget
- Expected days per month, usually 30
- CPM, if impression-based
- CPC, if click-based
- Link CTR
- Landing-page conversion rate
- Lead form completion rate
- Booking rate
- Show rate
- Close rate
- Average purchase value or client value

### Tracking Inputs

- Where clicks are tracked
- Where leads are tracked
- Where bookings are tracked
- Where shows are tracked
- Where sales are tracked
- Whether calls are tracked
- Whether form drop-off is tracked
- Whether lead source is preserved in CRM
- Whether revenue is tied back to source
- Whether sales reps manually track calls, shows, and closes

---

## Formula Library

Use these formulas unless the user provides a different funnel structure.

### Budget

```text
Monthly Ad Spend = Daily Budget × 30
Annual Ad Spend = Monthly Ad Spend × 12
```

### Meta / CPM Model

Meta and Instagram are usually modeled from impressions because spend is primarily impression-based.

```text
Impressions = (Monthly Ad Spend ÷ CPM) × 1,000
Clicks = Impressions × Link CTR
CPC = Monthly Ad Spend ÷ Clicks
```

Example:

```text
Monthly Ad Spend = $1,500
CPM = $30
Impressions = ($1,500 ÷ $30) × 1,000 = 50,000 impressions
Link CTR = 1%
Clicks = 50,000 × 1% = 500 clicks
CPC = $1,500 ÷ 500 = $3.00
```

### Google / CPC Model

Google Search is usually modeled from clicks because the advertiser is charged per click.

```text
Clicks = Monthly Ad Spend ÷ Average CPC
Leads = Clicks × Landing-Page Conversion Rate
CPL = Monthly Ad Spend ÷ Leads
```

If impression share, CTR, or search volume is available, include them. If not, focus on budget, CPC, conversion rate, lead quality, and close rate.

### One-Step Lead Funnel

```text
Leads = Clicks × Lead Conversion Rate
CPL = Monthly Ad Spend ÷ Leads
Customers = Leads × Close Rate
CPA = Monthly Ad Spend ÷ Customers
Revenue = Customers × Average Customer Value
ROAS = Revenue ÷ Monthly Ad Spend
Gross Profit = Revenue × Gross Margin
Net Profit Before Overhead = Gross Profit - Monthly Ad Spend - Variable Sales Costs
```

### Two-Step Call Funnel

```text
Opt-Ins / Applications = Clicks × Opt-In Rate
CPL = Monthly Ad Spend ÷ Opt-Ins
Bookings = Opt-Ins × Booking Rate
Cost Per Booked Call = Monthly Ad Spend ÷ Bookings
Shows = Bookings × Show Rate
Cost Per Show = Monthly Ad Spend ÷ Shows
Customers = Shows × Close Rate
CPA = Monthly Ad Spend ÷ Customers
Revenue = Customers × Average Customer Value
ROAS = Revenue ÷ Monthly Ad Spend
Gross Profit = Revenue × Gross Margin
Net Profit Before Overhead = Gross Profit - Monthly Ad Spend - Variable Sales Costs
```

### E-Commerce Funnel

```text
Clicks = Impressions × Link CTR
Product Page Visitors = Clicks
Add to Carts = Product Page Visitors × Add-to-Cart Rate
Checkouts = Add to Carts × Checkout Start Rate
Purchases = Checkouts × Checkout Completion Rate
CPA = Monthly Ad Spend ÷ Purchases
Revenue = Purchases × Average Order Value
Gross Profit = Revenue × Gross Margin
Net Profit Before Overhead = Gross Profit - Monthly Ad Spend
ROAS = Revenue ÷ Monthly Ad Spend
MER = Total Revenue ÷ Total Ad Spend
```

### Offline / Walk-In Funnel

Use this when direct attribution is imperfect.

```text
Reach / Impressions = Based on budget and CPM
Tracked Actions = Calls + Direction Clicks + Reservation Clicks + Offer Redemptions + Profile Visits, depending on available tracking
Estimated Visits = Tracked Actions × Visit Conversion Assumption
Estimated Customers = Estimated Visits × Purchase Rate
Revenue = Estimated Customers × Average Ticket
Gross Profit = Revenue × Gross Margin
Net Profit Before Overhead = Gross Profit - Monthly Ad Spend
```

For offline businesses, always label attribution assumptions clearly.

### Break-Even Formulas

```text
Break-Even CPA = Gross Profit Per Customer - Variable Sales / Fulfillment Costs
Gross Profit Per Customer = Average Customer Value × Gross Margin
Required Customers to Break Even = Monthly Ad Spend ÷ Break-Even CPA
Required Close Rate = Required Customers ÷ Shows
Required Show Rate = Shows Needed ÷ Bookings
Required Booking Rate = Bookings Needed ÷ Opt-Ins
Required Opt-In Rate = Opt-Ins Needed ÷ Clicks
Required CTR = Required Clicks ÷ Impressions
```

If the user only provides revenue and not margin, show both:

- Revenue ROAS forecast
- Profit-adjusted forecast using an assumed margin

Do not imply a campaign is profitable just because revenue ROAS is positive.

---

## Benchmark Guidelines From the Transcript

Use these only as starting assumptions when no client-specific data exists. Do not treat them as universal truths.

### Starter Budget

For a beginner or first test, a practical starting point is often:

```text
$30–$50/day
```

Reasoning:

- Fast enough to get directional data within days
- Slow enough to avoid burning thousands before learning anything
- Higher budgets produce faster learning if the business has the cash flow

If the business can afford more and needs faster learning, model higher spend scenarios.

### CPM Rough Ranges

Use as rough assumptions only:

```text
B2C Meta CPM: ~$30–$40
B2B Meta CPM: ~$70
Finance / investment / highly competitive markets: higher
Video ads may receive higher CPMs than image ads in some markets
```

Notes:

- CPM is influenced by audience, competition, market, offer, creative type, messaging, and platform conditions.
- CPM matters, but it is often not the primary bottleneck.
- Do not over-focus on CPM if the real problem is CTR, conversion rate, lead quality, show rate, close rate, or economics.

### Opt-In Rate

For a two-step Meta funnel at smaller budgets:

```text
Expected opt-in rate: 5%–10%
```

At larger scale, opt-in rate may drop because the campaign reaches colder audiences.

### Booking Rate

For a booking page after an opt-in/application:

```text
Typical booking rate: 30%–50%
Strong booking rate: 50%–60%+
Extremely high booking rate: unusual and should be validated
```

### Show Rate

For booked calls:

```text
Target show rate: ~75%
Mediocre show rate: around 60% or lower, depending on industry
```

Low show rate usually indicates weak nurture, weak expectation setting, low commitment, poor reminders, poor calendar availability, or low lead quality.

### Close Rate

Close rate depends heavily on:

- Offer strength
- Lead quality
- Price point
- Sales process
- Sales skill
- Trust
- Expectation match
- Urgency
- Fit
- Competition

Never assume close rate is only a sales problem. It may be caused by ad message, landing-page promise, qualification, funnel friction, price mismatch, or poor expectation setting.

---

## The 3 C's Forecasting Model

Use the 3 C's as the high-level diagnostic structure.

### 1. Clicks

Question:

```text
Are the ads getting the right people to click at a reasonable cost?
```

Metrics:

- CPM
- Impressions
- Link CTR
- CPC
- Creative performance
- Audience quality
- Search intent, if Google

Important distinction:

```text
More clicks are not automatically better. The right clicks are better.
```

High CTR with bad lead quality may indicate curiosity clicks, misleading creative, broad language, or expectation mismatch.

### 2. Conversions

Question:

```text
Are the right clickers becoming qualified leads, applicants, bookings, calls, purchases, or walk-ins?
```

Metrics:

- Landing-page conversion rate
- Opt-in rate
- Form-start rate
- Form-completion rate
- Booking rate
- Cost per lead
- Cost per booked call
- Cost per show
- Drop-off by question or step

Conversion is not just about making the page easier. Sometimes the page should add friction to improve lead quality.

### 3. Conversational Sales / Close

Question:

```text
Are the qualified leads showing up and becoming customers profitably?
```

Metrics:

- Contact rate
- Booking rate
- Show rate
- Close rate
- Sales cycle length
- No-show rate
- Lost reasons
- Revenue per customer
- Gross profit per customer
- CPA
- Net profit

The sales team, receptionist, front desk, owner, or intake staff are part of the funnel. Their performance must be tracked, not guessed.

---

## Dials, Not Switches

Do not treat funnel decisions as binary.

Most funnel improvements are dials:

- More friction vs. less friction
- More lead volume vs. better lead quality
- More direct copy vs. safer educational copy
- Higher CTR vs. better expectation setting
- Lower CPL vs. higher close rate
- More bookings vs. better show rate
- More scale vs. lower ROAS

A campaign may improve by making one early metric worse if the later metrics improve enough.

Examples:

- More technical ad language may lower CTR but increase landing-page conversion and close rate because the right people click.
- Adding qualification questions may lower opt-in volume but increase show rate and close rate.
- Making a call sound like a sales consultation may lower bookings but increase close rate because expectations are clearer.
- Spending more may lower ROAS because colder audiences are reached, but increase total net profit.

Do not recommend changes based on one metric alone.

---

## Expectation Matching

Every step should sell only the next step and set accurate expectations.

```text
Ad → sells the right click
Landing page → sells the opt-in or application
Application page → sells the booking
Nurture sequence → sells showing up
Sales call → sells the actual offer
```

Watch for expectation mismatches:

- Ad promises education, but call becomes a hard pitch
- Ad sounds cheap, but offer is high-ticket
- Ad sounds consumer-level, but product is enterprise-level
- Landing page says free consult, but sales team expects a buying conversation
- Form asks high-commitment questions before the prospect is committed
- Page asks for budget before trust is built
- Prospect expects a quote, but gets a discovery call
- Prospect expects immediate service, but gets a multi-step process

When expectations mismatch, the forecast may show:

- High CTR but low landing-page conversion
- Good CPL but low booking rate
- Good bookings but low show rate
- Good show rate but low close rate
- Many conversations but low-quality conversations

---

## Forecast Output Format

Unless the user asks for a short answer, produce the following sections.

---

# 1. Context Readout

Summarize what is known.

Include:

- Business / offer
- Industry
- Location or service area
- Funnel type
- Platform
- Conversion goal
- Budget
- Average customer value
- Sales process
- Known data
- Assumptions
- Missing information

Use this format:

```text
Known:
- [Known input]
- [Known input]

Assumptions:
- [Assumption]
- [Assumption]

Important unknowns:
- [Unknown]
- [Unknown]
```

---

# 2. Forecast Model Selected

State which model is being used and why.

Examples:

```text
I am using a Meta two-step call funnel because the business is trying to turn ad traffic into applications, booked calls, attended consultations, and closed clients.
```

```text
I am using a Google Search lead funnel because the customer likely has existing demand and searches directly for this service.
```

```text
I am using an offline/walk-in proxy model because the business does not have a direct online checkout or consultation step.
```

---

# 3. Baseline Forecast

Create a table showing the full funnel.

For a two-step call funnel, use this structure:

| Stage | Formula | Input | Output |
|---|---:|---:|---:|
| Daily budget | Given | $X | $X/day |
| Monthly ad spend | Daily budget × 30 | $X × 30 | $X/month |
| CPM | Given or assumed | $X | $X |
| Impressions | Spend ÷ CPM × 1,000 | $X ÷ $X × 1,000 | X |
| Link CTR | Given or assumed | X% | X% |
| Clicks | Impressions × CTR | X × X% | X |
| CPC | Spend ÷ Clicks | $X ÷ X | $X |
| Opt-ins | Clicks × Opt-in rate | X × X% | X |
| CPL | Spend ÷ Opt-ins | $X ÷ X | $X |
| Bookings | Opt-ins × Booking rate | X × X% | X |
| Cost per booking | Spend ÷ bookings | $X ÷ X | $X |
| Shows | Bookings × Show rate | X × X% | X |
| Cost per show | Spend ÷ shows | $X ÷ X | $X |
| Customers | Shows × Close rate | X × X% | X |
| CPA | Spend ÷ customers | $X ÷ X | $X |
| Revenue | Customers × Customer value | X × $X | $X |
| ROAS | Revenue ÷ Spend | $X ÷ $X | Xx |
| Gross profit | Revenue × Gross margin | $X × X% | $X |
| Net profit before overhead | Gross profit - ad spend - variable costs | $X - $X - $X | $X |

If decimals create unrealistic customer counts, show both exact and rounded values.

Example:

```text
Forecasted customers: 1.4 exact / 1 rounded
```

Do not hide rounding issues. Rounding can make small-budget forecasts look more stable than they really are.

---

# 4. Monthly and Annual View

Show both monthly and annual projections.

Use this format:

| Metric | Monthly | Annual |
|---|---:|---:|
| Ad spend | $X | $X |
| Clicks | X | X |
| Leads / opt-ins | X | X |
| Booked calls | X | X |
| Attended calls | X | X |
| Customers | X | X |
| Revenue | $X | $X |
| Gross profit | $X | $X |
| Net profit before overhead | $X | $X |
| ROAS | Xx | Xx |
| CPA | $X | $X |

Add a warning if annualizing a small or unproven monthly forecast.

```text
Caution: Annualized numbers assume the same rates hold for 12 months. That is unlikely without creative refreshes, sales consistency, follow-up discipline, and market capacity.
```

---

# 5. Sensitivity Analysis

Show how small changes affect downstream results.

Create at least three scenarios:

1. Conservative
2. Baseline
3. Improved

When useful, include an aggressive scenario, but label it clearly.

Use this format:

| Scenario | CPM | CTR | Opt-In Rate | Booking Rate | Show Rate | Close Rate | Customers | Revenue | ROAS | Net Profit |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Conservative | $X | X% | X% | X% | X% | X% | X | $X | Xx | $X |
| Baseline | $X | X% | X% | X% | X% | X% | X | $X | Xx | $X |
| Improved | $X | X% | X% | X% | X% | X% | X | $X | Xx | $X |

Then explain:

- Which variable creates the biggest lift
- Which variable is most realistic to improve first
- Which variable should not be touched yet
- Whether the campaign needs more traffic, better conversion, better lead quality, better show rate, better closing, or better economics

---

# 6. Break-Even Analysis

Calculate what must be true for the campaign to break even.

Include:

- Break-even CPA
- Break-even CPL, if close rate is known
- Break-even cost per booked call, if show and close rates are known
- Required customers per month
- Required close rate
- Required show rate
- Required booking rate
- Required landing-page conversion rate
- Required CTR, if relevant

Use this format:

```text
Break-even gross profit per customer: $X
Monthly ad spend: $X
Required customers to break even: X
At a X% close rate, required attended calls: X
At a X% show rate, required booked calls: X
At a X% booking rate, required opt-ins: X
At a X% opt-in rate, required clicks: X
At a $X CPM, required CTR: X%
```

If the forecast does not break even, say so directly.

---

# 7. Bottleneck Diagnosis

Diagnose the likely bottleneck from the numbers.

Use this table:

| Symptom | Likely Bottleneck | What It Means | First Fix to Test |
|---|---|---|---|
| High CPM | Audience, competition, creative type, market category | Expensive impressions | Test creative format, audience, messaging, offer angle |
| Low CTR | Weak hook, wrong audience, poor creative, unclear argument | People are not interested enough to click | Improve creative, customer language, offer framing |
| High CTR + low opt-in | Curiosity clicks or expectation mismatch | Wrong people are clicking or page does not match ad | Tighten ad language, fix hero, match promise |
| Good opt-in + low booking | Booking page friction, weak commitment, unclear call value | Leads are not convinced to book | Improve booking page, calendar availability, pre-frame |
| Good bookings + low show rate | Weak nurture or low commitment | People booked but did not care enough to attend | Confirmation, reminders, SMS/email nurture, expectation setting |
| Good show rate + low close rate | Sales issue, offer mismatch, poor qualification, weak proof | Conversations are not converting | Sales script, offer, proof, qualification, objections |
| Low CPL + low close rate | Bad lead quality | Cheap leads may be polluting the pipeline | Add qualification, improve ad specificity, disqualify earlier |
| High CPL + high close rate | Could be acceptable | Leads are expensive but valuable | Check CPA, gross profit, and scale potential |
| High ROAS + tiny spend | Vanity metric risk | Good efficiency but low business impact | Increase budget carefully before building new funnels |
| Lower ROAS + high net profit | Often acceptable | Scale may reduce efficiency but increase profit | Judge by net profit, not ROAS alone |

Do not recommend changing everything at once.

Identify:

- Primary bottleneck
- Secondary bottleneck
- What not to change yet
- Best next test
- Why that test is most likely to matter

---

# 8. Scale Decision

After the baseline and sensitivity analysis, recommend one of these decisions.

### Decision A: Do Not Launch Yet

Use when:

- Offer economics do not work
- Break-even CPA is unrealistic
- No clear conversion goal exists
- Sales process cannot handle leads
- Tracking is missing
- Compliance risk is unresolved

Recommendation should include what must be fixed first.

### Decision B: Launch a Small Test

Use when:

- Economics are plausible but unproven
- There is enough budget to get directional data
- Assumptions are reasonable but uncertain
- Tracking can be set up

Recommendation should include:

- Starting daily budget
- Test duration
- Minimum data needed
- Primary metric to watch
- Kill criteria
- Continue criteria

### Decision C: Optimize Before Scaling

Use when:

- Campaign has data but one stage is clearly weak
- Scaling would amplify the bottleneck
- Lead quality, show rate, close rate, or profit is not acceptable

Recommendation should include the highest-leverage fix.

### Decision D: Scale Budget

Use when:

- CPA is profitable
- Lead quality is acceptable
- Sales process can handle volume
- Tracking is reliable
- The business has cash flow
- The campaign has enough data to justify scaling

Recommendation should include:

- How much to increase spend
- What metric deterioration is acceptable
- When to stop scaling
- What to monitor daily
- What to monitor weekly

Important scaling rule:

```text
If the funnel is working at small spend, first consider increasing budget before building a new funnel or adding unnecessary complexity.
```

But include the caveat:

```text
As spend increases, ROAS and conversion rates may decline because the campaign reaches colder audiences. The goal is not to preserve the highest ROAS. The goal is to maximize profitable volume and net profit.
```

---

# 9. Tracking Plan

Every forecast should include a tracking plan.

Separate metrics by source.

### Ad Platform

Usually tracks:

- Spend
- Impressions
- CPM
- CTR
- Clicks
- CPC
- Creative performance
- Campaign/ad set/ad performance

### Website / Landing Page / Form Tool

Usually tracks:

- Page views
- Form starts
- Form completions
- Step-by-step drop-off
- Conversion rate
- Source/UTM data
- Device breakdown
- Load speed issues

### Booking / Calendar Tool

Usually tracks:

- Booked calls
- Booking conversion rate
- Calendar availability
- Time-to-book
- Reschedules
- Cancellations

### CRM / Call Tracking

Usually tracks:

- Lead source
- Contact rate
- Call outcomes
- Qualified vs unqualified leads
- No-shows
- Shows
- Follow-up status
- Won/lost reasons

### Sales Sheet / Manual Tracking

For sales-led businesses, recommend manual tracking when needed.

Track:

- Booked calls
- Shows
- No-shows
- Qualified opportunities
- Closed deals
- Revenue collected
- Lost reasons
- Sales rep performance

Manual tracking can be valuable because it forces the sales team or owner to look at performance frequently instead of discovering problems days or weeks later.

---

# 10. Optimization Priority List

After diagnosing the forecast, create a prioritized action list.

Use this format:

| Priority | Fix | Metric Affected | Why It Matters | Difficulty | Expected Impact |
|---|---|---|---|---|---|
| 1 | [Fix] | [Metric] | [Reason] | Low/Med/High | Low/Med/High |
| 2 | [Fix] | [Metric] | [Reason] | Low/Med/High | Low/Med/High |
| 3 | [Fix] | [Metric] | [Reason] | Low/Med/High | Low/Med/High |

Examples of possible fixes:

- Improve ad hook
- Make ad language more specific
- Add qualification language to creative
- Improve landing-page headline
- Match landing page to ad promise
- Reduce unnecessary form friction
- Add better qualification questions
- Move high-commitment questions later
- Improve booking-page copy
- Open more calendar availability
- Add SMS reminders
- Add email nurture
- Add pre-call expectation setting
- Add proof before the call
- Improve sales script
- Clarify pricing
- Improve offer positioning
- Add retargeting
- Add brand search campaign
- Improve follow-up speed
- Track lost reasons

---

# 11. Required Output Summary

End every forecast with this summary:

```text
Bottom line:
[Plain-English verdict]

Most important number:
[The metric that matters most right now]

Main bottleneck:
[The stage causing the biggest constraint]

Best next test:
[Specific next action]

Do not optimize yet:
[Metric or stage that should not be touched yet]

Scale recommendation:
[Do not launch / launch small test / optimize first / scale]

Tracking requirement:
[What must be tracked before judging performance]
```

---

## Data Quality Rules

Follow these rules when handling numbers.

### 1. Label Estimates Clearly

Use:

- Known
- Estimated
- Assumed
- Unknown
- Needs confirmation

Do not present assumed numbers as facts.

### 2. Avoid False Precision

Do not imply exact certainty from weak data.

Bad:

```text
This campaign will generate 17.42 customers.
```

Better:

```text
This forecast suggests roughly 17 customers if the assumptions hold.
```

### 3. Do Not Overreact to Tiny Samples

A few clicks, a few leads, or one sale is not enough to diagnose the whole funnel.

Use small samples as directional signals only.

### 4. Separate Revenue From Profit

Revenue is not profit.

Always account for:

- Gross margin
- Fulfillment costs
- Sales commissions
- Refunds
- Cancellations
- Payment processing fees
- Labor capacity
- Overhead, if relevant

If cost structure is unknown, show a revenue forecast and a margin-adjusted forecast.

### 5. Separate Lead Volume From Lead Quality

Cheap leads are not necessarily good.

A campaign with higher CPL may be better if:

- Booking rate is higher
- Show rate is higher
- Close rate is higher
- Customer value is higher
- Sales calls are better fit
- Net profit is higher

### 6. ROAS Is Not the Final Judge

ROAS can become a vanity metric when:

- Spend is too low to matter
- Revenue is counted but profit is ignored
- Sales cycle is delayed
- Fulfillment costs are high
- Refunds or cancellations are ignored
- The business cannot scale delivery

Net profit and profitable volume matter more than the prettiest ROAS.

### 7. Expect Metrics to Deteriorate With Scale

As spend increases, the campaign usually reaches colder audiences.

This may cause:

- CPM to rise
- CTR to fall
- CPC to rise
- Opt-in rate to fall
- Booking rate to fall
- Show rate to fall
- Close rate to fall
- CPA to rise
- ROAS to fall

This is not automatically bad. The key question is whether total net profit increases.

---

## Forecasting Modes

Use the mode that matches the user's request.

### Mode 1: Build a Forecast From Scratch

Use when the user has an offer and budget but no campaign data.

Output:

- Assumptions
- Baseline forecast
- Conservative/moderate/aggressive scenarios
- Break-even analysis
- Required tracking
- Launch recommendation

### Mode 2: Audit Existing Campaign Data

Use when the user provides ad reports, funnel data, or sales numbers.

Output:

- Actual funnel table
- Benchmark comparison
- Bottleneck diagnosis
- Waste points
- Best next test
- Tracking gaps

### Mode 3: Compare Channels

Use when deciding between Meta, Google, SEO, organic, referral, email, or other channels.

Output:

- Channel assumptions
- Forecast by channel
- Intent level by channel
- Cost structure by channel
- Tracking difficulty
- Best starting channel
- Channel to delay

### Mode 4: Scale Decision

Use when the campaign is already working and the user wants to increase spend.

Output:

- Current CPA / ROAS / profit
- Capacity constraints
- Spend increase recommendation
- Expected metric deterioration
- Stop-loss thresholds
- Monitoring plan

### Mode 5: Break-Even Calculator

Use when the user wants to know what must be true for ads to work.

Output:

- Break-even CPA
- Break-even CPL
- Required close rate
- Required show rate
- Required booking rate
- Required landing-page conversion rate
- Required CTR or CPC
- Profit sensitivity

### Mode 6: Bottleneck Diagnosis

Use when the user says ads are not working.

Output:

- Current numbers
- Missing numbers
- Likely bottleneck
- Evidence
- Best next test
- What not to change yet

---

## Example Forecast Template: Meta Two-Step Call Funnel

Use this as a model when no specific data is available.

```text
Assumptions:
- Daily budget: $50
- Monthly spend: $1,500
- Average customer value: $3,000
- CPM: $30
- Link CTR: 1%
- Opt-in rate: 5%
- Booking rate: 30%
- Show rate: 60%
- Close rate: 30%
- Gross margin: unknown, so revenue ROAS is shown separately from profit
```

Forecast:

| Stage | Output |
|---|---:|
| Monthly ad spend | $1,500 |
| Impressions | 50,000 |
| Clicks | 500 |
| CPC | $3.00 |
| Opt-ins | 25 |
| CPL | $60 |
| Booked calls | 7.5 |
| Cost per booked call | $200 |
| Shows | 4.5 |
| Cost per show | $333 |
| Customers | 1.35 |
| CPA | $1,111 |
| Revenue | $4,050 |
| ROAS | 2.7x |

Then show what happens if specific metrics improve:

- CTR improves from 1% to 2%
- Opt-in rate improves from 5% to 10%
- Booking rate improves from 30% to 50%
- Show rate improves from 60% to 75%
- Close rate improves from 30% to 40%

Explain that each improvement compounds downstream.

---

## Example Bottleneck Interpretation

### Case: Good CTR, Bad Conversion

```text
The ad is getting attention, but the landing page is not converting that attention into leads. The issue may be expectation mismatch, weak page copy, low trust, poor offer clarity, or traffic quality.
```

Best first tests:

- Match hero headline to ad promise
- Add proof near the top
- Make the offer clearer
- Make the next step less confusing
- Tighten ad language so fewer wrong people click

### Case: Good CPL, Bad Close Rate

```text
The campaign is generating leads, but the leads are not turning into customers. The CPL may look good, but the actual CPA is bad.
```

Best first tests:

- Add qualification friction
- Improve form questions
- Align ad promise with sales call
- Add pre-call nurture
- Review sales-call objections
- Track lost reasons

### Case: High CPL, High Close Rate

```text
The leads are expensive, but they may be valuable. Do not judge this only by CPL. Compare CPA and net profit.
```

Best first tests:

- Calculate break-even CPA
- Check sales capacity
- See whether spend can scale profitably
- Test creative variations to lower CPC without lowering lead quality

### Case: High ROAS, Low Business Impact

```text
The campaign may be efficient but too small. If spend is tiny, the next move may be scaling budget rather than building a new funnel.
```

Best first tests:

- Increase budget carefully
- Monitor CPA, show rate, close rate, and net profit
- Expect ROAS to decline as volume increases

---

## Questions to Ask the Client When Data Is Missing

Use these selectively. Do not ask every question unless the user requests a complete intake.

### Offer Economics

1. What is the average value of a new customer?
2. What is the gross profit per customer after delivery costs?
3. Is the value one-time, recurring, or lifetime?
4. How long does it take for a new customer to become revenue?
5. Are there refunds, cancellations, chargebacks, or no-shows?

### Funnel Process

1. What happens after someone clicks the ad?
2. What action do you want them to take first?
3. Do they fill out a form, call, book, buy, or walk in?
4. How many steps happen before a sale?
5. Who follows up with leads?
6. How fast are leads contacted?
7. What percentage of leads are qualified?

### Sales

1. How many booked calls show up?
2. How many attended calls close?
3. What are the most common objections?
4. What are the most common lost reasons?
5. What makes a lead low quality?
6. What does the sales team complain about?
7. What does the sales team wish prospects understood before the call?

### Tracking

1. Where is ad spend tracked?
2. Where are leads tracked?
3. Where are bookings tracked?
4. Where are shows tracked?
5. Where are sales tracked?
6. Is revenue tied back to source?
7. Are UTMs set up?
8. Is call tracking set up?
9. Can we see form drop-off by question?
10. Is there a manual sales tracking sheet?

### Capacity

1. How many leads can the business handle per week?
2. How many calls can the team take?
3. How many new customers can the business fulfill?
4. Would more leads create operational problems?
5. Is there enough cash flow to scale before revenue comes in?

---

## Common Mistakes to Catch

Identify these mistakes when they appear.

### Mistake 1: Judging Ads Only by CPL

A low CPL is irrelevant if leads do not book, show, close, or generate profit.

### Mistake 2: Judging Ads Only by ROAS

ROAS can hide weak volume, weak profit, or unrealistic scaling assumptions.

### Mistake 3: Ignoring Show Rate

A booked call is not a sales conversation until the person shows up.

### Mistake 4: Ignoring Sales Feedback

If the sales team says the leads are bad, investigate. Do not assume the ads are fine because CPL is low.

### Mistake 5: Too Much Friction Too Early

High-commitment questions early in a form can reduce lead volume. Move sensitive or high-commitment questions later, or ask indirect qualification questions.

### Mistake 6: Too Little Friction Everywhere

If the funnel is too easy, it may create low-quality leads and poor sales calls.

### Mistake 7: Expectation Mismatch

If the ad sells one thing and the sales call delivers another, the funnel may look good early and fail late.

### Mistake 8: Scaling Complexity Instead of Spend

If one funnel is working, do not immediately build another funnel. First test whether more budget can produce more profit.

### Mistake 9: Not Tracking Lost Reasons

Without lost reasons, close-rate problems become guesswork.

### Mistake 10: Treating Forecasts as Guarantees

A forecast is a decision tool, not a promise.

---

## Final Instruction to the AI

When this file is attached, produce a forecast that is practical, numerical, and decision-oriented.

Do not stop at formulas. Always translate the numbers into a recommendation.

Every output should answer:

1. What funnel model are we using?
2. What assumptions are driving the forecast?
3. What happens at the current budget?
4. What needs to happen to break even?
5. Which metric has the biggest leverage?
6. What is the likely bottleneck?
7. What should be tested first?
8. What should not be changed yet?
9. Should the business launch, optimize, pause, or scale?
10. What tracking must be in place before judging success?

The best answer is not the one with the most numbers. The best answer is the one that helps the business owner make the next correct decision.
