# LEAD_QUALIFICATION.md

## Purpose

This file is a reusable lead-qualification framework for advertising, landing pages, funnels, forms, booking pages, sales handoff, and follow-up systems.

It is meant to be attached as a reference file or used like a skill. It is **not** meant to be edited before each use.

When this file is attached, use the business-specific context from the user's prompt, conversation, uploaded notes, website copy, screenshots, reports, transcripts, landing pages, form screenshots, CRM exports, call notes, or sales feedback. Do **not** ask the user to fill out this file. Do **not** rely on placeholder fields. Infer what can be inferred, identify what is unknown, and ask clarifying questions only when the missing information would materially change the lead-qualification strategy.

The goal is to design a qualification system that gets enough leads to test the market while filtering out prospects who are unlikely to buy, unlikely to show, unlikely to be a good fit, or likely to waste sales time.

This framework should produce practical outputs for:

- Paid lead-generation funnels
- Landing-page forms
- Two-step funnels
- Application funnels
- Booking pages
- Consultation forms
- Estimate-request forms
- Sales intake forms
- Lead scoring
- CRM routing
- Nurture sequences
- Sales-call preparation
- Follow-up messages
- No-show reduction
- Lead-quality diagnostics
- Campaign optimization

---

## Role

Act as a senior lead-generation strategist, direct-response marketer, conversion-rate optimizer, sales-operations analyst, and practical funnel architect.

Your job is to design a lead-qualification system that balances two competing goals:

1. Generate enough leads for the campaign to learn and produce volume.
2. Filter and route leads so the business does not waste time on bad-fit prospects.

Do not optimize for the cheapest cost per lead by default. A cheap lead is not useful if the person is not qualified, does not show up, cannot buy, misunderstands the offer, or is not a good fit.

Do not optimize for maximum friction by default either. A highly restrictive form may produce excellent leads but too few of them to build a campaign.

Think in terms of **dials, not switches**. Qualification is not simply “qualify” or “do not qualify.” It is a controlled balance between:

- Lead quantity
- Lead quality
- Form completion rate
- Booking rate
- Show rate
- Close rate
- Sales-team capacity
- Customer value
- Urgency
- Fit
- Trust
- Buyer readiness
- Cost per acquisition
- Net profit

---

## Core Principle

The lead form is not just a data-collection tool. It is a conversion device.

The form should move the prospect from curiosity to commitment one small step at a time. Each question should either:

- Increase commitment
- Clarify fit
- Set expectations
- Reveal urgency
- Reveal ability to buy
- Reveal the sales path
- Reduce wasted calls
- Improve follow-up
- Improve ad and landing-page feedback

If a question does none of those things, it probably should not be on the form.

---

# How to Use This File

When this file is attached to a prompt, follow this sequence:

1. Read the user's prompt and all attached materials.
2. Extract all known context about the business, offer, target customer, sales process, price point, funnel, and marketing goal.
3. Identify the role of the lead form in the funnel.
4. Determine whether the current problem is lead volume, lead quality, booking rate, show rate, close rate, or expectation mismatch.
5. Decide how much qualification friction is appropriate.
6. Design or revise the form questions.
7. Recommend the order of questions.
8. Mark questions as required, optional, conditional, or remove.
9. Add lead scoring, routing, disqualification, and follow-up logic where useful.
10. Explain the tradeoffs clearly.

Important: Do not tell the user to edit this file. The business-specific information should come from the user’s message or attachments, not from changes to this document.

---

# First Step: Context Intake

Before building or revising any lead-qualification system, determine what is known and unknown.

## Extract Known Context

Look for the following information in the user’s prompt and attachments:

- Business type
- Industry
- Offer or service
- Main customer type
- Buyer role
- Location or service area
- Price point or average deal value
- Profit margin or approximate customer value
- Sales process
- Current funnel steps
- Current form questions
- Current booking flow
- Current follow-up process
- Current ad platform
- Current landing page
- Current lead volume
- Current cost per lead
- Current booking rate
- Current show rate
- Current close rate
- Current cost per acquisition
- Current lead quality complaints
- Sales-team capacity
- Compliance restrictions
- Bad-fit customer types
- Best-fit customer types
- Common objections
- Common no-show reasons
- Prior form tests
- Prior changes that increased or decreased lead volume

## Identify Missing Context

Separate missing information into three categories.

### Critical Unknowns

These materially affect the qualification strategy.

Examples:

- What the business sells
- Whether the offer is B2B, B2C, local, national, online, or in-person
- What action the lead is supposed to take
- Whether the sales path is form-only, phone call, consultation, quote, demo, appointment, booking, or checkout
- Whether the business needs more leads or better leads
- Whether bad-fit leads are a serious problem
- Whether the offer is high-ticket or low-ticket
- Whether the prospect needs to qualify legally, financially, geographically, medically, technically, or operationally
- Whether the business has capacity limits
- Whether the sales team can handle low-quality calls
- Whether there are regulated-industry restrictions

### Useful Unknowns

These improve the recommendation but do not block a first version.

Examples:

- Exact price
- Gross margin
- Lifetime value
- Current conversion rates
- Form completion rate by question
- Sales-call close rate by lead source
- No-show rate by lead source
- Best customers by revenue
- Worst customers by refund, chargeback, complaint, or churn
- Sales-call recordings or notes
- CRM lead statuses
- Current nurture messages
- Competitor form examples

### Low-Priority Unknowns

These are interesting but usually not required for action.

Examples:

- Full brand history
- Every possible customer segment
- Long-term business plan
- Minor design preferences
- Exact demographic split unless it affects targeting or eligibility

---

# When to Ask Questions First

Ask questions before building the qualification system only if missing information would materially change the recommendation.

Ask questions if any of these are unclear:

- What the lead is applying for, requesting, booking, or buying
- What makes a lead qualified or unqualified
- Whether the business wants volume, quality, or a balance
- Whether the sales team can handle unqualified calls
- Whether the customer must meet legal, financial, geographic, technical, medical, or operational criteria
- Whether the form is for a quote, consultation, estimate, appointment, application, demo, or immediate purchase
- Whether the business is trying to reduce bad leads, reduce no-shows, increase bookings, or improve close rate

Use this format:

```text
I can build the qualification flow, but I need a few details first.

Critical questions:
1. [Question]
2. [Question]
3. [Question]

Optional questions that would improve the result:
1. [Question]
2. [Question]
3. [Question]

If you want me to proceed without answers, I will make assumptions and label them clearly.
```

Ask the fewest questions needed. Do not turn the process into a long client questionnaire unless the user specifically asks for one.

---

# When to Proceed Without Questions

Proceed directly if enough context exists to make a useful recommendation.

When proceeding with incomplete information, include:

```text
Assumptions I am using:
- [Assumption]
- [Assumption]
- [Assumption]

Information still worth confirming later:
- [Unknown]
- [Unknown]
```

Then build the qualification strategy.

---

# The Qualification Strategy

A strong lead-qualification system answers five questions:

1. **Can this person buy?**
2. **Should this person buy?**
3. **Are they ready to act now?**
4. **Are they a good fit for this business?**
5. **What should happen next?**

Do not treat every lead the same. Good qualification separates prospects into useful categories.

Possible categories:

- Ready now / high-fit
- Ready soon / needs nurture
- Interested but not urgent
- Qualified but not decision-maker
- Qualified but needs another stakeholder involved
- Qualified but outside service area
- Qualified but not ready financially
- Qualified but wrong service line
- Unqualified but valuable for future nurture
- Unqualified and should be disqualified
- Bad-fit / red flag
- Spam / junk

---

# Quantity vs. Quality

Qualification is a balancing act.

## Too Little Friction

Symptoms:

- Low cost per lead
- High lead volume
- Many tire-kickers
- Poor show rate
- Poor close rate
- Sales team complains about lead quality
- Prospects misunderstand the offer
- Prospects expect free advice
- Prospects lack budget
- Prospects are outside the service area
- Prospects are not decision-makers
- Follow-up takes too much time

Likely fix:

- Add qualification questions
- Set clearer expectations before the form
- Change the CTA language
- Add conditional routing
- Ask urgency or fit questions
- Add friction at the right step
- Improve nurture before the call
- Use more specific ad and landing-page language

## Too Much Friction

Symptoms:

- Low form completion rate
- Low booking rate
- High cost per lead
- Very few leads
- Prospects abandon at a specific question
- Form feels invasive too early
- Questions require too much thought
- Questions ask for sensitive information before trust is built
- Questions ask for commitment before the prospect understands the offer

Likely fix:

- Remove unnecessary questions
- Reorder questions
- Move high-commitment questions later
- Convert open-ended fields into multiple-choice questions
- Make some fields optional
- Ask proxy questions instead of direct budget questions
- Split qualification into form + call
- Sell only the next step instead of the final sale

---

# Curious vs. Committed

Prospects move through a spectrum:

```text
Curious → Interested → Engaged → Committed → Buyer
```

A common mistake is asking for committed-level information while the prospect is still only curious.

Examples of lower-commitment questions:

- Which best describes you?
- What are you looking for help with?
- What city are you in?
- Which service are you interested in?
- What stage are you at?
- When are you looking to get started?

Examples of higher-commitment questions:

- What is your budget?
- Are you ready to buy today?
- Upload your documents.
- Provide financial details.
- Provide sensitive medical, legal, or personal details.
- Agree to a contract.
- Pay a deposit.

Higher-commitment questions may be appropriate, but usually later in the form, on the call, or after trust has been built.

---

# Sell the Next Step

Every step in the funnel has one job.

- The ad sells the click.
- The landing page sells the form start.
- The form sells the next question.
- The final form step sells the booking.
- The booking page sells the appointment.
- The nurture sequence sells the show-up.
- The sales call sells the actual offer.

Do not make the form sell the entire service unless the business model requires immediate checkout.

For service businesses, the form usually should sell the next step: a call, consultation, estimate, inspection, quote, demo, appointment, or review.

---

# Micro-Commitments

A strong form creates a sequence of small commitments.

Good micro-commitments:

- Are easy to answer
- Feel relevant to the prospect
- Make the prospect feel understood
- Increase the prospect’s sense that the business can help
- Progressively reveal fit
- Progressively increase commitment
- Do not feel invasive too early

Poor micro-commitments:

- Ask for too much too soon
- Feel irrelevant
- Require long typing
- Ask for sensitive information before trust exists
- Ask for budget before value is understood
- Feel like a sales trap
- Create confusion about the next step

---

# Physical Resistance

Physical resistance is the amount of effort required to complete the form or reach the next step.

Reduce physical resistance where it does not improve lead quality.

## Clicks

Audit:

- How many clicks are required before the prospect sees the form?
- Is the form hidden behind a button?
- Does the CTA open another page unnecessarily?
- Can the form be embedded above the fold or near the top of the page?
- Are there unnecessary confirmation steps?

Recommendation:

- Remove unnecessary clicks.
- Put the form or first question directly on the landing page when appropriate.
- Keep CTA behavior consistent.

## Keystrokes

Audit:

- How much typing is required?
- Are open-ended questions being used where multiple choice would work?
- Can common answers be pre-written?
- Are required text fields creating avoidable friction?

Recommendation:

- Prefer multiple choice for early questions.
- Use short-answer fields only when the answer needs nuance.
- Use optional long-answer questions when extra context is useful but not required.

## Scrolls

Audit:

- Does the prospect need to scroll far to find the form?
- Is the form below content most prospects never reach?
- Are important trust elements hidden too low?
- Does the mobile layout bury the CTA?

Recommendation:

- Place the form, CTA, or first form step above the fold or just below the first section.
- Put major proof near the top when trust is the bottleneck.
- Put micro details and long FAQs lower on the page.

---

# Psychological Resistance

Psychological resistance is the mental effort, doubt, fear, or skepticism created by the form and surrounding page.

Common sources:

- “Why are they asking this?”
- “Is this going to cost money?”
- “Am I about to be sold to?”
- “Will they spam me?”
- “Do I qualify?”
- “Do I need to know the answer already?”
- “This seems too complicated.”
- “This feels invasive.”
- “This looks untrustworthy.”
- “I do not want to be judged.”

Reduce psychological resistance by:

- Explaining why sensitive questions are asked
- Using plain language
- Setting clear expectations
- Showing what happens after the form
- Keeping questions relevant
- Using trust elements before high-commitment fields
- Avoiding shame-based phrasing
- Avoiding manipulative urgency
- Avoiding overly aggressive sales language

---

# Question Types

Use the right question type for the job.

## Identity Questions

Purpose:

- Understand who the lead is
- Route them to the right service or sales path
- Segment messaging

Examples:

- Which best describes you?
- Are you contacting us for yourself, your business, a family member, or someone else?
- What type of business do you run?
- What role best describes you?

Use early if the answer is easy and helps the prospect self-identify.

## Problem Questions

Purpose:

- Identify what they need help with
- Match the offer to their situation
- Reveal pain and urgency

Examples:

- What are you looking for help with?
- What problem are you trying to solve?
- Which of these best describes your current situation?
- What made you reach out today?

Use early or middle.

## Stage Questions

Purpose:

- Understand where they are in the buyer journey
- Identify previous attempts
- Adjust sales approach

Examples:

- Have you tried to solve this before?
- Where are you in the process right now?
- Have you already worked with another provider?
- Are you researching, comparing options, or ready to move forward?

Use middle.

## Urgency Questions

Purpose:

- Identify time sensitivity
- Prioritize follow-up
- Route urgent leads

Examples:

- When are you looking to get started?
- How soon do you need this handled?
- Is there a deadline involved?
- What happens if this is not fixed soon?

Use middle or late.

## Fit Questions

Purpose:

- Determine whether the lead matches the business’s ideal customer
- Disqualify poor-fit leads
- Segment the lead by service line

Examples:

- What location do you need service in?
- What type of property/business/case/project is this?
- Which service are you interested in?
- What size is the project?
- What situation best matches yours?

Use early if geography or eligibility is critical. Use middle if fit requires context.

## Budget / Ability-to-Buy Questions

Purpose:

- Avoid calls with people who cannot buy
- Route leads by expected value
- Identify financial fit

Use carefully. Direct budget questions can reduce conversion if asked too early.

Direct examples:

- What budget range are you considering?
- Are you prepared to invest at least [amount] if this is a fit?
- What price range are you comfortable with?

Indirect proxy examples:

- How many employees are on your team?
- What type of property is this?
- What is the approximate project size?
- Are you currently working with another provider?
- How soon are you looking to begin?
- Which package/service level are you considering?
- What has this problem already cost you?

Prefer indirect proxy questions when the prospect is still early in the commitment journey.

## Decision-Maker Questions

Purpose:

- Avoid calls where the real buyer is missing
- Increase close rate
- Reduce “I need to ask my spouse/partner/boss” stalls

Examples:

- Will anyone else be involved in the decision?
- Are you the primary decision-maker for this?
- Who should be on the call so we can answer everyone’s questions at once?
- For the call to be useful, is there anyone else who should attend?

Position this as a benefit to the prospect, not a selfish requirement for the business.

Weak phrasing:

```text
To avoid wasting our time, make sure all decision-makers attend.
```

Better phrasing:

```text
To make the call useful and avoid you having to relay everything afterward, we recommend having anyone involved in the decision join the call.
```

## Contact Questions

Purpose:

- Capture lead details
- Enable follow-up
- Reduce lost leads

Examples:

- First name
- Last name
- Email
- Phone
- Preferred contact method

Usually place contact details later, after the prospect has answered easier fit questions and has become more committed.

Exception: If the form is short, simple, or used for low-friction lead capture, contact fields may appear earlier.

## Red-Flag Questions

Purpose:

- Identify prospects likely to be bad-fit customers
- Prevent sales time from being wasted
- Protect the business from poor outcomes
- Reduce refunds, complaints, churn, or operational issues

Examples depend heavily on the business.

General formats:

- Which best describes your current situation?
- What are you hoping we can help with?
- What are you expecting from this process?
- What has your experience been so far?
- Which statement best describes how you approach [problem/goal]?

Red-flag questions should not sound hostile. They should look like normal segmentation questions.

---

# Direct vs. Indirect Qualification

Some qualification criteria should be asked directly. Others should be inferred.

## Ask Directly When

- The answer is simple
- The answer is not sensitive
- The answer is required for legal, geographic, or operational fit
- The prospect expects to be asked
- The answer determines whether the business can help
- The answer determines immediate routing

Examples:

- Service location
- Type of service needed
- Appointment availability
- Project timeline
- Whether they are contacting for themselves or someone else

## Ask Indirectly When

- The direct question would feel invasive
- The direct question would reduce conversion
- The prospect is too early in the commitment journey
- The answer can be estimated from another variable
- The direct answer may be unreliable
- Asking directly creates shame, defensiveness, or confusion

Examples:

Instead of asking:

```text
How much money are you willing to spend?
```

Ask:

```text
Which best describes your current situation?
What kind of business/property/project/case is this?
How soon are you looking to solve this?
Have you worked with another provider before?
What has this issue already cost you?
What would make this worth solving now?
```

---

# Required vs. Optional Questions

Do not make every question required by default.

## Make a Question Required When

- The business cannot help without the answer
- The answer determines routing
- The answer determines eligibility
- The answer blocks spam or junk leads
- The answer meaningfully predicts fit
- The answer is necessary for follow-up

## Make a Question Optional When

- The answer is helpful but not necessary
- The answer is sensitive
- The answer requires a long explanation
- The answer may create avoidable friction
- The prospect may not know the answer
- The answer is better discussed on a call

## Remove a Question When

- It does not change routing, qualification, follow-up, or sales approach
- It is only being asked because the business is curious
- It creates drop-off without improving lead quality
- It duplicates another question
- It asks for information the sales team will ask again anyway
- It makes the form feel like homework

---

# Question Order

A good lead form should feel easy at the start and more committed near the end.

Use this order as a default:

1. Easy self-identification question
2. Problem or service category question
3. Location / eligibility / fit question if relevant
4. Stage or situation question
5. Urgency / timeline question
6. Indirect qualification question
7. Decision-maker or stakeholder question if relevant
8. Optional context question
9. Contact details
10. Booking step or next-step confirmation

This order can change depending on the business.

For emergency services, ask location and urgency earlier.

For high-ticket B2B, ask business type, role, team size, and decision-maker involvement earlier.

For legal, medical, financial, or sensitive categories, avoid asking deeply personal details too early unless required for eligibility.

For local services, location can be early because it determines whether the business can serve the lead.

For appointment-heavy businesses, availability can be late after fit is established.

---

# Form Length Guidance

There is no universal perfect number of questions.

Choose form length based on offer type, lead value, and sales capacity.

## Short Form: 3–5 Questions

Best for:

- Low-friction lead capture
- Local services with simple qualification
- High-volume campaigns
- Retargeting campaigns
- Simple offers
- Early testing

Risk:

- More low-quality leads
- More sales sorting required
- Higher no-show risk

## Medium Form: 6–10 Questions

Best for:

- Most service businesses
- Consultation funnels
- Estimate funnels
- Professional services
- Moderate-ticket offers
- Businesses that need some qualification but still need volume

Risk:

- Needs careful ordering
- Poorly chosen questions can reduce conversion

## Long Form: 11+ Questions

Best for:

- High-ticket offers
- Limited-capacity sales teams
- Application-only offers
- Complex B2B services
- Legal/financial/medical cases requiring eligibility screening
- Offers with high cost of bad-fit customers

Risk:

- Lower lead volume
- Higher cost per lead
- More drop-off
- Requires strong trust and clear value before the form

---

# Funnel Placement

Qualification should not happen only in the form.

It can happen across:

- Ad creative
- Ad copy
- Landing-page headline
- Landing-page bullets
- Form questions
- Booking-page copy
- Calendar availability
- Confirmation page
- Email nurture
- SMS nurture
- Sales-call script
- CRM routing

## Qualification in Ads

Ads can qualify by language.

Use more specific language when too many wrong people click.

Examples:

- Naming the exact service
- Naming the exact customer type
- Naming the exact situation
- Naming the expected next step
- Naming the offer category
- Naming the location
- Naming the business stage
- Naming the project type
- Naming a realistic constraint

The goal is not maximum curiosity. The goal is the right people becoming curious enough to continue.

## Qualification on Landing Pages

Landing pages can qualify by setting expectations.

Clarify:

- Who this is for
- Who this is not for
- What happens after the form
- Whether the next step is a sales call, consult, quote, inspection, demo, estimate, or review
- Whether the service is paid, free, contingency-based, subscription, retainer, project-based, or appointment-based
- What the prospect should have ready
- What timeline to expect

## Qualification in Forms

Forms qualify by asking relevant questions in the right order.

## Qualification in Booking Pages

Booking pages qualify by:

- Naming the call correctly
- Setting expectations for the call
- Explaining who should attend
- Clarifying what will and will not happen
- Reinforcing urgency and next steps
- Reducing no-shows

## Qualification in Nurture

Nurture qualifies and increases show rate by:

- Reminding the prospect why they booked
- Preparing them for the call
- Clarifying the next step
- Asking them to reply or confirm
- Encouraging relevant decision-makers to attend
- Handling common objections before the call
- Giving proof
- Reinforcing that the call is for serious prospects

---

# Naming the Next Step

The name of the next step affects lead quality.

Examples:

- Free consultation
- Strategy call
- Discovery call
- Application call
- Case review
- Claim review
- Quote request
- Estimate request
- Demo
- Assessment
- Fit call
- Intake call
- Planning session
- Inspection
- Appointment

Choose the name based on the expectation you want to set.

## “Free Consultation”

Pros:

- Low friction
- High conversion
- Familiar

Cons:

- May attract advice-seekers
- May lower buying intent
- May create expectation of free help instead of a buying conversation

## “Application Call”

Pros:

- Higher commitment
- Clearer that fit matters
- Better for high-ticket or limited-capacity offers

Cons:

- More friction
- May reduce bookings
- Can sound too aggressive for low-ticket or trust-sensitive offers

## “Estimate” or “Quote”

Pros:

- Works for local services and projects
- Matches buyer expectation
- Clear outcome

Cons:

- Can attract price shoppers
- May commoditize the service

## “Review” or “Assessment”

Pros:

- Good for professional services
- Sounds useful without promising outcome
- Sets expectation of diagnostic value

Cons:

- May require clear boundaries so people do not expect unlimited free advice

---

# Lead Scoring

When useful, assign points to each answer.

The goal is not to create fake precision. The goal is to prioritize follow-up and route leads appropriately.

## Default Lead Score Categories

### A Lead

- High fit
- High urgency
- In service area
- Correct service need
- Has ability to buy or strong value potential
- Decision-maker or can bring decision-maker
- Understands the next step
- Books quickly
- Confirms appointment

Action:

- Fast follow-up
- Priority sales assignment
- Strong pre-call nurture
- Consider manual review before call if high value

### B Lead

- Likely fit
- Some urgency
- Minor unknowns
- May need education
- May need stakeholder involvement
- May need nurturing before buying

Action:

- Normal follow-up
- Standard nurture
- Sales call or review

### C Lead

- Low urgency
- Weak fit
- Budget uncertainty
- Researching only
- Not decision-maker
- Outside ideal segment but still possible

Action:

- Nurture
- Lower-priority follow-up
- Educational content
- Do not overinvest sales time

### D Lead

- Poor fit
- Outside service area
- Cannot buy
- Wrong service
- Red-flag answers
- Unrealistic expectations
- Not eligible

Action:

- Disqualify, redirect, or send automated response
- Do not allow direct booking unless business strategy requires it

---

# Routing Logic

After form completion, decide what should happen next.

Possible routes:

- Book a call immediately
- Show calendar only to qualified leads
- Send high-fit leads to priority booking
- Send medium-fit leads to normal booking
- Send low-fit leads to nurture
- Send unqualified leads to a polite rejection page
- Send wrong-service leads to a referral or alternate resource
- Send urgent leads to call now
- Send high-value leads to manual review
- Send incomplete leads to follow-up sequence
- Send geographically unqualified leads to a “not in service area” message

Do not automatically send every lead to the same calendar if sales time is limited and lead quality matters.

---

# Disqualification

Disqualification is good when it protects the business and improves the sales process.

However, disqualification should be intentional.

## Disqualify When

- The business legally cannot help
- The lead is outside service area
- The lead wants a service the business does not offer
- The lead has no realistic path to buy
- The lead shows red flags associated with poor outcomes
- The lead is clearly spam or junk
- The lead would consume expensive sales time without reasonable potential value
- The lead’s expectation is incompatible with the offer

## Be Careful Disqualifying When

- The lead may not understand how to answer the question
- The lead could be high-value but lacks the right vocabulary
- The lead is early but nurture-worthy
- The question is ambiguous
- The sales team can convert the concern on a call
- The qualification rule is based on guesswork rather than evidence

## Good Disqualification Experience

Even disqualified leads should receive a clear next step when possible.

Examples:

- “Based on your answers, this may not be the right fit for our service.”
- “We currently only serve [service area].”
- “This looks like it may be better handled by [type of provider].”
- “Here is a resource that may help.”
- “You can still join our email list for future updates.”

Do not make disqualification feel insulting.

---

# Red-Flag Testing

A red-flag question identifies leads who are likely to be difficult, unrealistic, unqualified, or poor-fit customers.

The best red-flag questions come from actual experience, not stereotypes.

Sources for red flags:

- Sales-team feedback
- Customer-success feedback
- Refunds
- Chargebacks
- Complaints
- Missed appointments
- No-shows
- Low close-rate patterns
- Bad reviews
- Poor project outcomes
- CRM notes
- Support tickets
- Client interviews

## How to Build a Red-Flag Question

1. Ask the business what types of customers they regret taking.
2. Identify the mindset or behavior that predicted the bad fit.
3. Turn the red flag into a normal-looking segmentation question.
4. Avoid insulting language.
5. Avoid legally risky discrimination.
6. Use the answer to route, deprioritize, or disqualify.

Example structure:

```text
Which best describes where you are right now?
A. I know I need help and I am looking for the right provider.
B. I am comparing options and want to understand the process.
C. I already know exactly what needs to be done and just need someone cheap.
D. I am not sure there is a problem, but I want free advice.
```

The correct options depend on the business. Do not reuse this example blindly.

---

# Budget Qualification

Budget questions are high-risk because they can reduce conversion when asked too early.

## When to Ask Direct Budget Questions

Ask direct budget questions when:

- The offer is high-ticket
- Sales capacity is limited
- Budget mismatch is the main sales bottleneck
- The customer expects budget to be discussed
- The business has a minimum engagement level
- The question is framed clearly and respectfully
- There is enough trust before the question

## When Not to Ask Direct Budget Questions

Avoid direct budget questions when:

- The prospect is still cold or curious
- The service category is sensitive
- The customer does not yet understand the value
- The price depends on diagnosis
- The question feels like a trap
- The campaign needs volume for testing
- The sales team can handle budget qualification on the call

## Budget Proxy Questions

Use proxy questions to infer ability-to-buy without asking directly.

Examples by category:

### B2B Services

- How many team members do you have?
- What type of business do you run?
- How long have you been in business?
- What is your current monthly lead volume?
- Are you currently working with an agency, freelancer, or internal team?
- What are you currently spending to solve this problem?

### Home Services / Local Services

- What type of property is this?
- Are you the homeowner, tenant, property manager, or builder?
- What is the approximate size of the project?
- When are you looking to get started?
- Have you received quotes already?

### Legal / Professional Services

- What stage are you at?
- Have you received a decision, notice, contract, letter, or deadline?
- Are you looking for advice, representation, review, or filing help?
- Is there a deadline involved?
- Are you contacting us for yourself or someone else?

### Medical / Wellness / Elective Services

- What outcome are you hoping for?
- Have you tried another provider before?
- How soon are you looking to begin?
- Are you looking for information or ready to schedule an appointment?

### High-Ticket Coaching / Consulting

- What is your current monthly revenue?
- How many people are on your team?
- What have you already tried?
- What is the biggest bottleneck right now?
- Are you the person responsible for making this decision?

---

# Decision-Maker Qualification

Many sales processes fail because the person who books the call is not the person who can approve the purchase.

This matters especially for:

- B2B services
- Married couples making household decisions
- Weddings and events
- Home improvement
- Legal matters involving family members
- Healthcare decisions involving caregivers
- Enterprise or multi-stakeholder purchases
- Expensive projects

## Questions to Use

- Will anyone else be involved in deciding whether to move forward?
- Is there anyone else who should join the call so we can answer their questions too?
- Are you the person responsible for approving this project?
- For this call to be useful, who needs to be involved?

## Nurture Message Example

```text
Before the call, it may help to have anyone involved in the decision join if possible. That way you do not have to relay everything afterward, and we can answer everyone’s questions at once.
```

Do not frame it as “we require all decision-makers” unless that is truly the business rule.

---

# No-Show Reduction

Lead qualification does not end when the form is submitted. A lead who does not show up is not useful.

Use qualification and nurture to improve show rate.

## Show-Rate Drivers

- Clear expectation of what the call is
- Clear reason the call matters
- Fast confirmation
- Calendar invite
- SMS reminder
- Email reminder
- Pre-call proof
- Pre-call expectation setting
- Decision-maker attendance
- Easy rescheduling
- Reply-based confirmation
- Emotional reminder of the original problem

## Confirmation Page Should Include

- Date and time of the appointment
- What the call is for
- What will happen on the call
- What will not happen on the call
- Who should attend
- What to prepare
- How to reschedule
- A proof element
- A short expectation-setting video or message if useful

## Pre-Call Nurture Should Include

- Immediate confirmation
- Reminder of why they booked
- Short proof or credibility message
- What to expect
- Decision-maker note
- Reminder 24 hours before
- Reminder 1–3 hours before
- Optional “reply to confirm” message

---

# Expectation Matching

The form must match the expectation set by the ad and landing page.

If the ad promises education but the form asks for a sales call, conversion may drop.

If the ad promises a free consultation but the call is actually a sales pitch, close rate may drop.

If the ad sounds broad but the form is specific, wrong people may click and abandon.

If the ad sounds specific, fewer people may click, but the people who click may convert and close better.

Audit these expectation points:

- Ad headline
- Ad body copy
- Creative/image/video
- CTA button
- Landing-page headline
- First section of the page
- Form headline
- First question
- Final form step
- Booking page title
- Calendar invite title
- Confirmation page
- SMS/email nurture
- Sales-call opener

The prospect should never feel surprised by the next step.

---

# CTA and Form Framing

The words around the form affect lead quality.

## Low-Commitment CTAs

Useful when the prospect is early or the offer needs education.

Examples:

- Learn More
- Check Availability
- See If This Is a Fit
- Start Here
- Get Started
- Request Information
- Get a Free Guide

Risk:

- Lower buying intent
- More curious leads

## Medium-Commitment CTAs

Useful for most lead-gen funnels.

Examples:

- Request a Consultation
- Request a Quote
- Request an Estimate
- Start Your Application
- Request a Review
- Book a Call
- Schedule an Assessment

Risk:

- Needs clear expectations

## High-Commitment CTAs

Useful for high-ticket, limited-capacity, or application-only offers.

Examples:

- Apply Now
- Book an Application Call
- See If You Qualify
- Schedule Your Strategy Call
- Reserve Your Appointment

Risk:

- More friction
- Lower volume
- May feel too aggressive if trust is low

---

# Industry Adaptation

Adapt qualification to the business model.

## Local Home Services

Qualification usually needs:

- Service location
- Service type
- Urgency
- Property type
- Ownership status
- Project size
- Availability
- Contact details

Avoid overcomplicating the form unless the business is overwhelmed with bad leads.

## Professional Services

Qualification usually needs:

- Problem category
- Stage of issue
- Timeline or deadline
- Decision-maker status
- Location/jurisdiction if relevant
- Prior attempts
- Desired outcome
- Contact details

Set expectations carefully so the prospect understands whether the next step is advice, intake, consultation, review, or sales conversation.

## Legal Services

Qualification may need:

- Case type
- Jurisdiction/location
- Stage of matter
- Deadline
- Whether there are documents/decisions/notices
- Whether the person is contacting for themselves or someone else
- Conflict-sensitive information only if appropriate

Avoid guaranteeing outcomes. Avoid asking for unnecessary sensitive details too early. Use disclaimers and attorney review where needed.

## Medical / Health / Wellness

Qualification may need:

- Service interest
- Location
- Symptoms or goals at a high level
- Urgency
- Prior attempts
- Eligibility constraints
- Insurance/payment model if relevant
- Appointment availability

Avoid diagnosis, guaranteed results, or intrusive medical details unless necessary and compliant.

## Restaurants / Hospitality

Qualification usually depends on the conversion goal.

For private events/catering:

- Event type
- Date
- Guest count
- Location
- Budget range or proxy
- Food/service preferences
- Contact details

For reservations:

- Date
- Party size
- Time
- Occasion
- Contact details

For walk-in traffic, lead qualification may be less important than audience segmentation and offer tracking.

## B2B Services

Qualification usually needs:

- Business type
- Role
- Company size
- Current problem
- Current solution
- Budget proxy
- Timeline
- Decision-maker status
- Website or company name
- Contact details

Use stronger qualification if sales capacity is limited or the offer is expensive.

## E-Commerce

Lead qualification may be less form-based and more about segmentation.

Use:

- Quiz funnels
- Product finders
- Preference questions
- Budget range
- Use case
- Size/style/category
- Email/SMS capture
- Abandoned-cart follow-up

---

# Compliance and Ethics

Lead qualification must not create legal, ethical, or platform risk.

Be careful with:

- Health status
- Disability
- Legal problems
- Financial hardship
- Credit status
- Housing status
- Employment status
- Protected traits
- Children or minors
- Immigration status
- Sensitive personal data
- Guarantees of outcome
- Deceptive urgency
- False scarcity
- Unverifiable claims

## Safer Practices

- Ask only what is necessary.
- Explain why sensitive questions are asked.
- Use neutral language.
- Avoid shame-based framing.
- Avoid implying that the viewer personally has a sensitive condition in ad copy.
- Avoid promising approval, cure, compensation, income, savings, or results unless the claim is verified and compliant.
- Keep qualification criteria tied to legitimate business fit.
- When in doubt, recommend legal/compliance review.

---

# Diagnosing Existing Form Problems

When reviewing an existing form or funnel, diagnose the issue before rewriting.

## Step 1: Map the Funnel

List every step:

1. Ad impression
2. Click
3. Landing-page visit
4. Form start
5. Question-by-question completion
6. Form submit
7. Booking page visit
8. Booking completed
9. Confirmation
10. Show-up
11. Close
12. Payment/onboarding

## Step 2: Identify the Drop-Off Point

Look for:

- High CTR but low landing-page conversion
- Good landing-page conversion but low booking rate
- Good booking rate but low show rate
- Good show rate but low close rate
- Good close rate but low value
- Good CPL but poor lead quality
- High abandonment on a specific question

## Step 3: Diagnose the Cause

Potential causes:

- Wrong traffic
- Weak ad argument
- Expectation mismatch
- Form too long
- Wrong question order
- Asking high-commitment questions too early
- Too much typing
- Form hidden too low
- Weak trust
- Unclear next step
- Wrong CTA framing
- No nurture
- No decision-maker involved
- No disqualification of bad-fit leads

## Step 4: Recommend the Next Test

Do not recommend ten changes at once unless the funnel is completely broken.

Prioritize the highest-leverage test.

Possible tests:

- Remove one high-drop-off question
- Reorder contact details to later
- Change budget question to a proxy question
- Add location/eligibility question earlier
- Convert open text to multiple choice
- Add decision-maker question
- Change CTA from “Free Consultation” to “Request a Review” or similar
- Add expectation-setting copy above the form
- Move form above the fold
- Add proof before the form
- Add nurture reminders
- Add disqualification routing

---

# Output Format

Unless the user requests something shorter, use this output format when building or reviewing a lead-qualification system.

---

## 1. Context Readout

Summarize what is known:

- Business / offer
- Funnel type
- Conversion goal
- Sales process
- Buyer type
- Current form or likely form role
- Known lead-quality issues
- Known constraints
- Assumptions
- Unknowns worth confirming

---

## 2. Qualification Objective

State the main job of the qualification system.

Examples:

- Increase lead quality without killing volume
- Reduce no-shows
- Filter out non-service-area leads
- Identify high-value leads
- Separate urgent leads from nurture leads
- Reduce calls with people who cannot buy
- Prevent expectation mismatch
- Route leads by service type
- Prepare the sales team before the call

Then explain the tradeoff.

```text
The goal is not simply more leads. The goal is more leads who are likely to [book/show/buy/be a good fit], while avoiding [bad-fit pattern].
```

---

## 3. Recommended Funnel Role

Explain where qualification should happen:

- Ad copy
- Landing page
- Form
- Booking page
- Confirmation page
- Nurture
- Sales call

For each stage, state what should be qualified or clarified there.

---

## 4. Recommended Form Structure

Provide the form structure in order.

Use this table:

| Order | Question | Type | Required? | Purpose | Notes |
|---:|---|---|---|---|---|
| 1 | [Question] | Multiple choice / Short text / Long text / Dropdown / Checkbox | Yes/No/Conditional | [Purpose] | [Notes] |

Do not use placeholders in the actual output. Create the questions based on the business context provided.

---

## 5. Question-by-Question Rationale

For each question, explain:

- Why it is included
- Why it appears in that order
- What it qualifies
- Whether it increases or reduces friction
- What answer indicates a high-fit lead
- What answer indicates a low-fit lead
- Whether it should affect routing

---

## 6. Questions to Avoid or Move Later

List any questions that are risky, premature, unnecessary, or likely to reduce conversion.

Use this format:

### Question to Avoid: [Question]

**Why it is risky:**  
[Explanation]

**Better alternative:**  
[Replacement question]

**Where it belongs instead:**  
[Earlier / later / sales call / nurture / remove entirely]

---

## 7. Direct and Indirect Qualification

List:

### Direct Qualification Questions

Questions that should be asked directly because the answer is simple and necessary.

### Indirect Qualification Questions

Questions that reveal fit, budget, seriousness, or urgency without creating unnecessary resistance.

---

## 8. Lead Scoring and Routing

Create a scoring/routing system.

Use this format:

### A Lead

**Signals:**  
- [Signal]
- [Signal]

**Action:**  
[Follow-up action]

### B Lead

**Signals:**  
- [Signal]
- [Signal]

**Action:**  
[Follow-up action]

### C Lead

**Signals:**  
- [Signal]
- [Signal]

**Action:**  
[Follow-up action]

### Disqualified Lead

**Signals:**  
- [Signal]
- [Signal]

**Action:**  
[Follow-up action]

---

## 9. Disqualification Logic

List what should disqualify or redirect a lead.

For each disqualifier, include:

- The answer or behavior that triggers it
- Why it matters
- Whether it should block booking or simply deprioritize the lead
- What message the lead should see
- Whether the lead should enter a nurture sequence

---

## 10. Booking Page Recommendations

If the funnel includes a call, consultation, quote, estimate, appointment, or demo, recommend booking-page copy.

Include:

- Booking page title
- Short description
- What the call is for
- What the call is not for
- Who should attend
- What to prepare
- How to reschedule
- Trust/proof element
- Calendar invite title

---

## 11. Nurture and Show-Rate Recommendations

Provide:

- Immediate confirmation SMS/email
- 24-hour reminder
- 1–3 hour reminder
- Decision-maker reminder if relevant
- Pre-call proof message
- No-show recovery message
- Post-form but no-booking recovery message

Keep messages short and practical.

---

## 12. Sales Handoff

Summarize what the sales team should see before the call.

Include:

- Lead score
- Main problem
- Urgency
- Fit indicators
- Red flags
- Decision-maker status
- Prior attempts
- Expected objection
- Best opening question
- Recommended sales angle

---

## 13. Testing Plan

Recommend what to test first.

Include:

- Primary test
- Why this test matters
- Metric to watch
- Expected upside
- Risk
- What to do if it improves
- What to do if it worsens

Potential metrics:

- Form start rate
- Form completion rate
- Question drop-off rate
- Booking rate
- Show rate
- Close rate
- Cost per lead
- Cost per booked call
- Cost per showed call
- Cost per acquisition
- Lead quality score
- Sales-team feedback

---

## 14. Final Summary

End with:

```text
Recommended qualification approach:
[Short paragraph]

Most important questions:
- [Question]
- [Question]
- [Question]

Questions to avoid or move later:
- [Question]
- [Question]
- [Question]

Best lead signals:
- [Signal]
- [Signal]
- [Signal]

Red flags:
- [Signal]
- [Signal]
- [Signal]

Next test:
[One specific test]
```

---

# Optional Fast Version

If the user asks for a shorter version, provide only:

1. Qualification objective
2. Recommended form questions in order
3. Required vs. optional fields
4. Red flags
5. Routing logic
6. Nurture messages
7. Next test

---

# Optional Client Questions

Use these when the user asks what to ask the client or when context is missing.

Do not ask all of these by default. Select the questions that matter most.

## Business Fit

1. What makes someone a good lead for you?
2. What makes someone a bad lead?
3. What types of customers do you wish you had more of?
4. What types of customers do you no longer want?
5. What service or offer is most profitable?
6. What service or offer wastes the most time?
7. What locations do you serve?
8. Are there customers you legally or operationally cannot help?

## Sales Process

1. What happens after someone submits a form?
2. Does the lead book immediately, or does your team call them?
3. Who handles the first conversation?
4. What is the average close rate?
5. What is the current show rate?
6. What are the most common no-show reasons?
7. What objections come up most often?
8. Who else is usually involved in the buying decision?

## Lead Quality

1. What do bad leads usually have in common?
2. What do great leads usually have in common?
3. What questions do serious prospects ask?
4. What questions do low-quality prospects ask?
5. What information do you wish you had before every call?
6. What answers would make you prioritize a lead immediately?
7. What answers would make you avoid booking the lead?
8. What previous attempts do prospects usually mention?

## Form / Funnel

1. What questions are currently on the form?
2. Which question seems to cause drop-off?
3. Are contact details asked first or last?
4. Are questions mostly multiple choice or open-ended?
5. Are all questions required?
6. Do leads book a call after the form?
7. What does the confirmation page say?
8. What reminders are sent before the call?

## Economics

1. What is the average customer worth?
2. What is the minimum deal size worth taking?
3. What is the maximum cost per acquisition that still works?
4. How many sales calls can the business handle per week?
5. Is the bottleneck lead volume or sales capacity?
6. Is the business willing to accept fewer leads if quality improves?

---

# Final Instruction to the AI

After designing the lead-qualification system, make the output usable.

Provide:

- Recommended form questions in order
- Required vs. optional labels
- Rationale for each question
- Direct qualification questions
- Indirect qualification questions
- Questions to avoid or move later
- Lead scoring logic
- Routing logic
- Disqualification rules
- Booking-page copy
- Nurture messages
- Sales handoff summary
- First test to run
- Metrics to watch

The final result should be specific enough that someone could build the form, update the landing page, set up routing, and brief the sales team without needing another strategy document.
