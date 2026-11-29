# ux-rigor

> **Superseded by EZ Design.** ux-rigor is no longer developed. Its approach lives on in EZ Design, a larger successor with a build workflow and checks. A link will be added here when EZ Design is public. This repo stays up for reference.

**A research-backed UI/UX rulebook, as a Claude Code skill.** It makes Claude design and build interfaces the way a senior product designer would reason about them — starting from the user's job, ranking by hierarchy, handling every state, and clearing accessibility gates — with every rule cited to a primary source.

It is built for the UI most design guidance ignores: **dense operator and enterprise data apps** — data tables, forms, dashboards, admin panels, back-office and internal tools — where the screen is used all day by keyboard-heavy power users and a wrong number has real consequences.

## Why this exists

AI coding tools ship "database-shaped" UI by default: a table for every table, a form for every schema, no hierarchy, no empty/loading/error states, inaccessible, and — visually — the same near-black-with-a-neon-accent dashboard every time. That last part is the tell. The look reads as *slop* because it was picked first and justified never.

`ux-rigor` inverts that. **The visual language is a consequence of the rules, not a palette you choose.** Every color, size, radius, spacing, duration, and shadow has to name the rule and the source it descends from — and arbitrariness is what slop actually is.

## What makes it different

- **Cited, not vibes.** Every rule carries a `— why: … (source)` clause tracing to NN/g, *Refactoring UI*, WCAG 2.2, the ARIA Authoring Practices Guide, IBM Carbon, GOV.UK, Baymard, Tufte, Cooper, Fowler, the DTCG spec, and more. See [`SOURCES.md`](./SOURCES.md).
- **Enterprise-dense depth.** Most design guidance is consumer/marketing-flavored. This leads with the flagship [`data-tables.md`](./references/data-tables.md) — numeric alignment, density tokens, the ARIA grid keyboard model, inline editing — and covers concurrency, RBAC, bulk import/EDI, print output, and a reusable **provenance / needs-review** pattern for high-integrity data.
- **Testable.** Every rule is a pass/fail gate you can enforce in review or, where it's numeric (contrast, target size, the type scale), in CI.

## Honest scope

This is a **reasoning and enforcement layer**, not a taste generator. It reliably fixes the teachable ~80% of UI quality — intent, hierarchy, dense-data mechanics, states, accessibility, anti-slop. It will **not** hand you an ownable brand identity; that last mile is human judgment. Use it to make a UI *correct and un-generic*, not to outsource a visual signature.

## Install

Clone into your Claude Code skills directory:

```bash
# personal (all projects)
git clone https://github.com/<your-handle>/ux-rigor ~/.claude/skills/ux-rigor

# or per-project
git clone https://github.com/<your-handle>/ux-rigor .claude/skills/ux-rigor
```

Claude loads [`SKILL.md`](./SKILL.md) on demand when a task involves designing, building, or reviewing UI. You can also invoke it explicitly (`/ux-rigor`) or ask Claude to "apply ux-rigor."

## What's inside

```
SKILL.md                     # entry point: the 8 principles + reasoning process + index
references/
  intent-and-tasks.md        # design the job, not the schema
  navigation-and-ia.md       # wayfinding + the Cmd-K command model
  data-tables.md             # FLAGSHIP — dense enterprise grids
  forms.md                   # labels, validation, errors, defaults
  visual-hierarchy.md        # weight/color before size, one primary action
  states-and-feedback.md     # the state matrix + perceived performance
  motion.md                  # motion as information, not decoration
  accessibility.md           # WCAG 2.2 AA as numeric gates
  design-tokens.md           # three-tier tokens, DTCG, theming
  provenance-and-status.md   # SIGNATURE — verified / needs-review / error
  enterprise-patterns.md     # concurrency, RBAC, bulk I/O, print, responsive
  anti-slop.md               # how the look falls out of the rules + guardrails
agents/
  intent-discovery.md        # sub-agent: a locked intent brief before you build
SOURCES.md                   # the cited bibliography
```

## Contributing

Rules live or die by their citation. A pull request that adds or changes a rule must name the primary source and keep the rule imperative and testable. Unsourced "best practice" is declined by design.

## License

MIT © 2026 Luke Arpey. See [`LICENSE`](./LICENSE).
