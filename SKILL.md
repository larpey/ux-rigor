---
name: ux-rigor
description: >-
  Research-backed UI/UX rules for building dense operator and enterprise data
  apps — data tables, forms, dashboards, admin panels, back-office tools. Use
  when designing or building any application UI (a screen, a table, a form, a
  flow, a component), when reviewing UI for quality, or when a UI "looks like
  generic AI slop" and needs an intentional, defensible design. Every rule is
  imperative, testable, and cited to a primary source (NN/g, Refactoring UI,
  WCAG 2.2, the ARIA APG, IBM Carbon, GOV.UK, Baymard, Tufte, and more). The
  visual language is a *consequence* of the rules — not a palette you pick.
---

# ux-rigor — the research-backed UI/UX rulebook

**The north star is not a color palette. It is following research-backed UI/UX rules.** The look an app ends up wearing — its type scale, spacing, restraint, single accent — is a *consequence* of applying these rules well. A visual value that exists only because it was the framework default, the AI default, or "looked nice" is a defect. That arbitrariness is exactly what reads as "AI slop"; this skill exists to replace it with decisions that can each name the rule and the primary source they descend from.

This skill is a **reasoning and enforcement layer**, not a taste generator. It reliably fixes the teachable ~80% of UI quality — intent, hierarchy, dense-data mechanics, states, accessibility, anti-slop. It does **not** hand you an ownable brand identity; that last mile is judgment. Scope it honestly.

## When to use this

- **Building** any screen, table, form, flow, or component — especially dense/operator/enterprise UI.
- **Reviewing** UI in a PR: every rule below is a pass/fail gate ("Where is the token?" "What law does this descend from?" "Does this cell meet a needs-review trigger, or is the attention color being spent on decoration?").
- **Rescuing** a UI that reads as generic AI output — start at `references/anti-slop.md`.

## How to apply it (the reasoning process)

1. **State the job first (`references/intent-and-tasks.md`).** Write *"When [situation], the user wants to [make progress], so they can [outcome]"* before any layout. Represent the user's mental model, never the database schema. No screen begins as a table of rows.
2. **Rank by hierarchy (`references/visual-hierarchy.md`).** Decide the one thing that matters and de-emphasize everything else. Emphasis is a scarce budget.
3. **Pull the rules for the surface you're building** — a grid → `data-tables.md`; a form → `forms.md`; a loading/empty/error state → `states-and-feedback.md`; navigation → `navigation-and-ia.md`; trust/verification signals → `provenance-and-status.md`.
4. **Clear the gates.** Accessibility (`accessibility.md`) is WCAG 2.2 AA pass/fail. Motion (`motion.md`) is rationed to causality and orientation. Everything resolves to a token (`design-tokens.md`).
5. **Check against `anti-slop.md`.** If any color, size, radius, spacing, duration, or shadow can't name the rule and source it descends from, it's a defect.

For a rigorous version of step 1, invoke the `agents/intent-discovery.md` sub-agent to produce a locked intent brief before building.

## The eight foundational principles

Every reference rule is an application of one of these.

- **P1 — Intent before interface; build for the job, not the schema.** Answer *whose job, what progress, what is the worst mistake* before layout. The represented model tracks the user's mental model, never the storage model — no database-shaped screens. — *Cooper, About Face; Christensen, Jobs-to-be-Done.*
- **P2 — Hierarchy is relative; emphasize by de-emphasizing.** Raise the one thing that matters by muting the surrounding majority. If everything is bold, colored, or boxed, nothing reads. — *Refactoring UI; von Restorff (1933).*
- **P3 — Color and motion are finite semantic budgets; spend them only on meaning.** Neutral surfaces are the canvas; a saturated hue or an animation must encode state to earn its place. Reserve one **attention / needs-review** color for "a human is needed" and never spend it on chrome, branding, hovers, or charts. — *Refactoring UI; WCAG 1.4.1; Val Head & Nabors.*
- **P4 — Provenance is a first-class UI state.** "Trustworthy" vs. "needs a human" must be legible at a glance. Provenance resolves to exactly three designed states — **verified / needs-review / error** — each with its own token, icon, and text. — *Nielsen heuristic #1; Refactoring UI.*
- **P5 — Keyboard-first for the perpetual-intermediate power user; speed is a feature.** Design the default path for a trained operator on the keyboard all day. Sub-400ms feedback and full keyboard operability are requirements, not polish. — *Cooper; Doherty & Thadani (1982), the 400ms threshold; WCAG 2.1.1; ARIA APG.*
- **P6 — Whitespace and tokens over borders and magic numbers.** Space is the primary structural material; reach for a border only when space can't do the job. Every value resolves to a token — no raw hex, no eyeballed pixels. — *Refactoring UI; Gestalt proximity; DTCG; Nathan Curtis.*
- **P7 — Design the whole state matrix, and the worst-case dense screen, with real data.** Ideal, empty (first-run / no-results / no-access), loading, partial, error, needs-review, and concurrency-conflict all ship. Compose against the record with 4,000 children and a failed sync, never tidy demo data. — *Refactoring UI; NN/g; Linear Method.*
- **P8 — Conformance and consistency are gates, not garnish.** WCAG 2.2 **AA** is pass/fail before ship. Identical semantic roles get pixel-identical treatment app-wide; one accent style means exactly one thing everywhere. — *Nielsen heuristic #4; Gestalt similarity; WCAG 2.2.*

## Reference index

| Reference | Covers |
|---|---|
| `references/intent-and-tasks.md` | Job statements, mental-model-not-schema, progressive disclosure, smart defaults, recognition over recall |
| `references/navigation-and-ia.md` | Persistent wayfinding, breadcrumbs, the Cmd-K command palette, information scent, keyboard grammar |
| `references/data-tables.md` | **Flagship.** Numeric alignment & tabular figures, density tokens, frozen header/column, the ARIA grid keyboard model, inline editing, sort/filter/saved views |
| `references/forms.md` | Top-aligned labels, validation timing, inline + summarized errors, input sizing, smart defaults, one-thing-per-page vs dense-expert |
| `references/visual-hierarchy.md` | Weight/color before size, three text tiers, the modular type scale, one solid primary action, proximity over borders, graphical integrity |
| `references/states-and-feedback.md` | The 100ms/400ms/1s/10s limits, skeletons vs spinners, optimistic UI, undo over confirm, the two empty states |
| `references/motion.md` | Motion as information, duration tokens, transform/opacity only, keyboard-instant vs pointer-animated, `prefers-reduced-motion` |
| `references/accessibility.md` | WCAG 2.2 AA as numeric gates: contrast, visible focus, keyboard, target size, the APG composite-widget patterns |
| `references/design-tokens.md` | Three-tier tokens, role-based naming, theming by re-aliasing, the DTCG format, spacing/radius/elevation scales |
| `references/provenance-and-status.md` | **Signature pattern.** The verified/needs-review/error model, a closed status-color vocabulary, machine-detectable review triggers, the review queue |
| `references/enterprise-patterns.md` | Concurrency (optimistic locking), role-driven UI (hide vs disable), bulk import/export, data formatting, print/document output, responsive & input modality |
| `references/anti-slop.md` | How the visual language *falls out* of the rules, plus the concrete do / do-not guardrails |

`SOURCES.md` is the consolidated, cited bibliography — the credibility of every rule traces there.
