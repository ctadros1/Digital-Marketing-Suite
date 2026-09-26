<div align="center">

<img src="assets/mark.svg" width="88" height="88" alt="Digital Marketing Suite mark">

# 📈 Digital Marketing Suite

### An agency-grade advertising & copywriting brain for Claude

*Nine connected direct-response frameworks that turn Claude into a senior paid-media strategist — diagnose campaigns, research customers, write the argument, pick the channel, build the creative, fix the funnel, and close the loop.*

<br>

![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Claude Code](https://img.shields.io/badge/Runs%20in-Claude%20Code-000000?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Built%20with-Markdown-083FA1?style=for-the-badge&logo=markdown&logoColor=white)

![Modules](https://img.shields.io/badge/Frameworks-9-success?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Direct%20Response-blue?style=flat-square)
![PRs](https://img.shields.io/badge/PRs-Welcome-orange?style=flat-square)

</div>

<p align="center">
  <a href="#-whats-inside">Frameworks</a> ·
  <a href="#-how-it-works">Workflow</a> ·
  <a href="#-install">Install</a> ·
  <a href="#-usage-examples">Examples</a> ·
  <a href="#-contributing">Contribute</a>
</p>

![Five stages of the Digital Marketing Suite workflow, from diagnosis through sales feedback](assets/funnel-map.svg)

---

> **TL;DR** — Install this skill and Claude stops giving you generic "run Google and Facebook ads" advice. Instead it thinks like a direct-response agency: it diagnoses the *system*, attracts the *right* click, filters out the wrong people, and judges every move by net profit — not vanity metrics.

---

## ✨ Why this exists

Most AI marketing prompts produce surface-level fluff: clever taglines, recycled "pain points," and ROAS theater. This suite is different.

It's **distilled from professional agency advertising and copy-development practice** — the way real direct-response shops actually run paid acquisition for service businesses, local businesses, and high-trust sales processes. Every framework encodes hard-won operator logic: message-market fit over clever creative, qualified leads over cheap leads, and full-funnel economics over isolated platform KPIs.

Drop it into **Claude Code** (or any Claude app that supports Skills) and Claude automatically loads the right framework for the job — no copy-pasting prompts, no re-explaining your methodology every session.

---

## 🧠 What's inside

Nine self-contained frameworks, each a complete operating manual for one part of the growth machine:

| # | Framework | What it does |
|---|-----------|--------------|
| 🔍 | **[Ad Strategy Diagnostic](references/AD_STRATEGY_DIAGNOSTIC.md)** | Pinpoints *why* a campaign is underperforming and what to fix first — before spending a dollar on new creative. |
| 👤 | **[Customer Avatar](references/CUSTOMER_AVATAR.md)** | Builds a usable buyer profile: situation, fears, desires, beliefs, and the real language they use. |
| 🗣️ | **[Messaging Argument Builder](references/MESSAGING_ARGUMENT_BUILDER.md)** | Turns customer insight into persuasive arguments, angles, and objection handling — marketing as debate at scale. |
| 🧭 | **[Channel Selection](references/CHANNEL_SELECTION.md)** | Decides where to advertise *first* (demand capture vs. demand creation) and in what sequence. |
| 🎨 | **[Ad Creative Strategy](references/AD_CREATIVE_STRATEGY.md)** | Designs creative that earns the *right* click, repels poor-fit prospects, and sets accurate expectations. |
| 🖥️ | **[Landing Page Review](references/LANDING_PAGE_REVIEW.md)** | Audits pages for message match, friction, and conversion — selling the next step, not everything at once. |
| ✅ | **[Lead Qualification](references/LEAD_QUALIFICATION.md)** | Engineers forms, scoring, and routing to balance lead *volume* against lead *quality*. |
| 📊 | **[Funnel Forecasting](references/FUNNEL_FORECASTING.md)** | Models spend → leads → bookings → sales → profit, exposes assumptions, and finds the highest-leverage metric. |
| 🔁 | **[Sales Feedback Loop](references/SALES_FEEDBACK_LOOP.md)** | Feeds real sales-call, no-show, and closing data back into ads, pages, forms, and scripts. |

---

## 🔗 How it works

The frameworks aren't standalone — they form a single funnel. The included `SKILL.md` acts as a **router**: Claude reads your request, loads only the framework(s) it needs, and chains them in the correct order.

```text
   Ad Strategy Diagnostic      → find the bottleneck
            │
   Customer Avatar             → who we're targeting
            │
   Messaging Argument Builder  → why they should act
            │
   Channel Selection           → where to reach them
            │
   Ad Creative Strategy        → earn the right click
            │
   Landing Page Review         → convert the click
            │
   Lead Qualification          → filter for fit
            │
   Funnel Forecasting          → launch / fix / scale / pause
            │
   Sales Feedback Loop         → feed sales data back in
```

> Ask a narrow question, get one framework. Ask "why aren't my ads converting?" and Claude walks the chain.

---

## 🚀 Install

### Claude Code (recommended)

Clone into your personal skills directory so it's available across every project:

```bash
git clone https://github.com/ctadros1/Digital-Marketing-Suite.git \
  ~/.claude/skills/digital-marketing-suite
```

Start a new Claude Code session — the skill is auto-detected. Confirm it loaded:

```bash
/skills
```

That's it. Just talk to Claude about a client's ads and the relevant framework fires automatically.

### Claude desktop / web

1. Download this repo as a ZIP (**Code → Download ZIP**), or zip the `digital-marketing-suite/` folder.
2. In Claude, go to **Settings → Capabilities → Skills → Create skill**.
3. Upload the ZIP and toggle the skill **on**.

> **Note:** the skill folder name should be lowercase-hyphenated (`digital-marketing-suite`). The display name remains **Digital Marketing Suite**.

---

## 💬 Usage examples

Once installed, no special syntax is required — just describe the work:

```text
"My client is a local roofing company spending $3k/mo on Meta with no booked
 calls. Diagnose what's wrong."
        → loads Ad Strategy Diagnostic, then Funnel Forecasting

"Build a customer avatar for a B2B fractional-CFO service."
        → loads Customer Avatar

"Review this landing page against the ad that drives traffic to it." (+ paste/screenshot)
        → loads Landing Page Review

"Our sales team says the leads are unqualified. Fix the funnel."
        → loads Sales Feedback Loop + Lead Qualification
```

Claude pulls from whatever context you give it — client notes, ad reports, screenshots, transcripts, CRM exports, landing-page URLs — and **infers what it can rather than making you fill out a template.**

---

## 📁 Repository structure

```text
digital-marketing-suite/
├── SKILL.md                          # Router: frontmatter + routing table + funnel chain
├── README.md                         # You are here
└── references/
    ├── AD_STRATEGY_DIAGNOSTIC.md
    ├── CUSTOMER_AVATAR.md
    ├── MESSAGING_ARGUMENT_BUILDER.md
    ├── CHANNEL_SELECTION.md
    ├── AD_CREATIVE_STRATEGY.md
    ├── LANDING_PAGE_REVIEW.md
    ├── LEAD_QUALIFICATION.md
    ├── FUNNEL_FORECASTING.md
    └── SALES_FEEDBACK_LOOP.md
```

---

## 🧭 Design principles

Every framework in the suite holds the same line:

- **Right click > more clicks.** Attract the right person with the right expectation.
- **Qualified leads > cheap leads.** A cheap lead that can't buy costs more than no lead.
- **Net profit > vanity ROAS.** The dashboard number that feels good often hides weak economics.
- **Diagnose before you build.** Find the bottleneck before writing a single ad.
- **One system, not silos.** Ads, landing pages, forms, and sales are one connected loop.
- **End with the next move.** Every output says what to do first, what to measure, and what *not* to touch yet.

---

## 🗺️ Roadmap

This is an actively expanding marketing suite. Planned and in-progress modules include:

- [ ] Email & nurture sequence framework
- [ ] Offer design & pricing strategy
- [ ] Retargeting & audience strategy
- [ ] Analytics & tracking setup
- [ ] Creative testing & iteration system

> Adding a module is intentionally simple: drop a new framework into `references/`, add a row to the routing table in `SKILL.md`, and slot it into the funnel chain.

---

## 🤝 Contributing

Issues and PRs are welcome — new frameworks, refinements, and real-world examples especially. To keep routing and tone consistent, match the existing file shape:

> **Purpose → Role → Core Principle → How to use → Output / final-answer format**

---

## 📜 License

Released under the [MIT License](LICENSE) — free to use, modify, and build on. Attribution appreciated but not required.

<div align="center">

<br>

**Built for operators who'd rather ship the right campaign than the clever one.**

⭐ *If this sharpens your ad strategy, star the repo.*

</div>
