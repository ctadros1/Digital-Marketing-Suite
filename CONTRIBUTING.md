# Contributing to Digital Marketing Suite

Thanks for your interest in improving the suite. Contributions are welcome — new frameworks, refinements to existing ones, bug fixes in the router, and real-world usage examples especially.

This project is a collection of direct-response marketing frameworks that Claude loads as a Skill. Keeping it useful depends on every file following the same shape, so the router (`SKILL.md`) can chain them reliably and the tone stays consistent.

---

## Ways to contribute

- **New framework** — add a missing part of the funnel (see the [Roadmap](README.md#-roadmap) for ideas).
- **Refine a framework** — sharpen logic, fix unclear instructions, add a stronger output format.
- **Improve the router** — better routing rows, clearer chaining logic in `SKILL.md`.
- **Add examples** — real prompts and the outputs they produced (scrub client-identifying details).
- **Fix typos / formatting** — small but appreciated.

---

## Repository layout

```text
digital-marketing-suite/
├── SKILL.md          # Router: frontmatter + routing table + funnel chain
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── references/       # One file per framework
```

All frameworks live in `references/`. `SKILL.md` never contains a full framework — it only routes to them.

---

## Adding a new framework

1. **Create the file** in `references/` using `SCREAMING_SNAKE_CASE.md` (e.g. `EMAIL_NURTURE.md`), matching the existing naming.
2. **Follow the standard file shape** so routing and tone stay consistent:

   > **Purpose → Role → Core Principle → How to use → Output / final-answer format**

3. **Hold the suite's design principles** (see the [README](README.md#-design-principles)):
   - Right click over more clicks
   - Qualified leads over cheap leads
   - Net profit over vanity ROAS
   - Diagnose before you build
   - One system, not silos
   - End with the next move
4. **Write for inferred context.** Frameworks should use whatever the user provides and infer the rest — never ask the user to "fill out" a template or rely on placeholder fields. Ask clarifying questions only when missing info would materially change the recommendation.
5. **Register it in `SKILL.md`:**
   - Add one row to the routing table.
   - Slot it into the funnel chain in the correct order.
6. **Update the README** — add a row to the *What's inside* table and check the item off the Roadmap if applicable.

---

## Style guidelines

- Write in plain, operator-grade English — practical over academic.
- Use Markdown headings, tables, and fenced code blocks for structure.
- Keep instructions specific and testable; avoid vague "best practice" filler.
- Prefer concrete examples over abstract advice.
- Don't hardcode sensitive data (API keys, client names, account IDs).

---

## Submitting a pull request

1. Fork the repo and create a branch: `git checkout -b add-email-nurture`.
2. Make your changes following the guidelines above.
3. Sanity-check that `SKILL.md` references resolve — every file mentioned in the routing table should exist in `references/`, and every file in `references/` should be routed.
4. Open a PR with a clear description of what you added or changed and why.

For anything large or structural, open an issue first so we can align before you invest the work.

---

## Code of conduct

Be respectful and constructive. This is a practical resource built by and for operators — keep feedback specific and grounded in real marketing reasoning.

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
