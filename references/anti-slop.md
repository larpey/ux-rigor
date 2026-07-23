# Anti-Slop: Deriving the Visual Language, and the Guardrails

The visual language a dense operator app ends up wearing — its type scale, its spacing rhythm, its restraint, its single accent — is not authored. It is what remains after the rules in the rest of this ruleset are obeyed. This file makes that mechanism explicit and then hardens it into a concrete do / do-not gate a reviewer can enforce line by line.

**The mechanism, stated once:**

> **Slop is arbitrariness.** Craft is the opposite: every visual property can name the rule and the primary source it descends from. A value that exists only because it was the framework default, a generative-tool default, or "looked nice" is a defect — it decorates without a semantic job. A value that can point to a rule and a citation is legitimate, because it is a *consequence* rather than a preference.

This is why a look picked first and justified never reads as generic machine-generated slop, while an identical-looking screen derived from rules reads as craft. The pixels can be the same; the difference is whether each one can be traced.

---

## 1. How the visual language falls out of the rules

The look is a residue. Trace each visible property back to the rule and source that forced it, and none of it can be arbitrary.

- **The type scale exists because of the modular-scale rule (visual-hierarchy) and the tabular-figures rule (data-tables).** Dense grids live at small steps (illustrative 12–14px) because the density tokens and readable-leading rules demand a high rows-per-screen count; titles pull from higher steps because hierarchy is built with weight and color first and size last. The result — a compact, tabular, few-sized interface — is *derived*, not styled. — why: a constrained ratio-based set prevents near-duplicate sizes that read as sloppiness (Refactoring UI; Tim Brown, modular scale).

- **The spacing rhythm exists because of the proximity rule (visual-hierarchy) and a fixed spacing scale (design-tokens).** Groups read pre-attentively because inner spacing is visibly smaller than outer spacing, and borders are absent because whitespace did the job first. The airy-but-dense feel is the visible shadow of the proximity rule, not a mood. — why: Gestalt proximity/common region — unequal spacing alone communicates structure (Refactoring UI; Gestalt; Palmer & Rock).

- **The near-neutral, low-chroma surface exists because color is a finite semantic budget (visual-hierarchy) spent only on action and exception, inside a closed status vocabulary (provenance-and-status).** Chrome is therefore neutral, and the one place saturation lands as a *signal* — the reserved attention / needs-review status — means "a human is needed," earned only on a machine-detectable provenance trigger. The palette is a residue of the color-as-signal rule, which is exactly why it cannot read as a decorative accent chosen for taste. — why: use color for meaning; a signal spent on decoration can no longer be trusted as a signal (Refactoring UI; WCAG 1.4.1).

- **The one-accent discipline exists because of the single-solid-primary rule (visual-hierarchy) and the scarcity/isolation logic behind it.** One solid primary action per view, everything else demoted, is what makes the keyboard operator's Enter target unambiguous. The restraint is a *correctness* requirement, not minimalism-as-taste. — why: emphasize by de-emphasizing; the Von Restorff isolation effect — a single deviating item is found fastest (Refactoring UI; von Restorff, 1933).

- **The contrast and target sizing exist because they are numeric accessibility gates (accessibility).** Illustrative thresholds — 4.5:1 text, 3:1 non-text, 24px pointer targets (44px on touch) — are pass/fail; the crisp, legible, generously-hit density that results is the geometry those thresholds force under real operator lighting. — why: WCAG 2.2 AA as measurable criteria (W3C).

- **The tabular, right-aligned, monospaced-figure numerics — and parenthesized negatives — exist because of the numeric-alignment rule (data-tables) and the money-formatting rule (design-tokens).** A long price column scanning as a clean vertical edge, with credits reading `(…)` rather than a color, is what the alignment and formatting rules produce; it looks financial and precise because comparison-of-magnitude was the goal. — why: right-alignment + tabular figures let the eye compare length = magnitude (Butterick, *Practical Typography*; NN/g).

- **The quiet, fast, transform-only motion exists because motion is rationed to causality and orientation (motion).** Short ease-out on pointer opens, zero motion on any keyboard action, reduced-motion honored — the interface feels calm and instant because motion was spent only where it carries information. — why: motion is information, not decoration (Val Head & Nabors; Emil Kowalski).

Every one of these is a *consequence*. That is the anti-slop mechanism: because each visual property can name the rule and source it descends from, none of it can be arbitrary — and arbitrariness is what slop is.

---

## 2. Anti-slop guardrails

Slop is the absence of decisions and the presence of decoration. Craft is systematized values, semantic color/motion budgets, and quality that lives in interaction (latency, focus, hit targets, states, provenance) rather than surface styling. The concrete do / do-not gate:

### Do

- **Trace every color, size, radius, spacing, duration, and shadow to a token** (design-tokens). Token names here are illustrative and their values are examples to adapt, not mandates — e.g. `color.status.attention`, `space.300`, `motion.moderate-02`, `table.row.height.sm`. If a value can't name its token, it's a defect.
- **Design the worst-case dense screen first** — full table, error, provenance flags, a save-conflict, a record with thousands of children — and compose against real data (states-and-feedback). In practice: a healthcare records list should be laid out against a patient with 400 encounters and a failed chart-sync, never a tidy demo of three.
- **Right-align numbers with tabular figures; left-align text and IDs; render negative/credit money in parentheses; give each column one alignment axis** (data-tables, design-tokens).
- **Spend the color budget on the closed status vocabulary** (provenance-and-status); reserve the attention / needs-review status *only* for values whose machine-detectable provenance trigger has fired, applied consistently everywhere it can occur. In practice: in an AR-ops queue the same needs-review status marks a stale imported price, an uncertain auto-matched remittance, and a low-confidence parsed address — never anything else.
- **Pair every status color with a text label and/or distinct icon**, readable in grayscale and on a monochrome printout (accessibility, enterprise-patterns).
- **Emphasize by de-emphasizing:** mute secondary/tertiary text, give one terminal commit a solid background, in-flow repeats a large outline, everything else subtle or link (visual-hierarchy).
- **Prefer whitespace, alignment, and shared background over borders;** add a hairline only where space can't separate (visual-hierarchy).
- **Make it keyboard-first** with an always-visible focus ring and a command palette; ship meaningful defaults instead of offloading configuration (navigation-and-ia, accessibility). In practice: a support-tooling console should let an agent jump to any ticket, macro, or queue from one palette rather than hunting menus.
- **Ship a real type system:** a deliberately chosen UI sans, a monospace for IDs / codes / reference numbers, tabular figures on all data, and tight tracking (illustrative −0.02em) on titles ≥20px only (data-tables, visual-hierarchy). A named typeface with configured features is a decision; a framework default left untouched is not.
- **Design the full state matrix per screen** — empty (first-run, no-results, no-access), loading (skeleton, not a blank spinner), partial/optimistic, error, concurrency-conflict, and dense/overflow (states-and-feedback, enterprise-patterns).
- **Hide actions a role can never take; disable-with-reason only state-blocked ones; render view-only data as read-only text, not greyed inputs** (enterprise-patterns).
- **Commit valid import rows and quarantine invalid ones** to a review queue under the needs-review status; never all-or-nothing, never silent-drop (provenance-and-status, enterprise-patterns). In practice: a nightly inventory feed imports every clean line and flags the ambiguous ones for a human, rather than failing the whole batch.
- **On a save conflict, surface reload / overwrite / merge;** never silently overwrite another user's edit (enterprise-patterns).
- **Give printed operational documents a real print stylesheet:** no chrome, repeated headers, deterministic page breaks, grayscale-legible (enterprise-patterns). In practice: a logistics dispatch manifest or bill of lading must print clean, not as a screenshot of the app.

### Do not

- **No decorative surface theming with no semantic job** — saturated-hue-on-near-black panels, glassmorphism / backdrop-blur top bars, gradient hero banners, glowing floating KPI cards. These are the most common signature of generative-tool output: a look chosen first and justified never. They decorate without encoding state (visual-hierarchy).
- **No rows of identical pastel rounded "floating" cards as the default container;** no boxes-inside-boxes with a 1px outline around every sub-section (visual-hierarchy).
- **No emoji as section markers; no icon-in-a-colored-pastel-circle by default** (accessibility).
- **No centered body content, form fields, or table data** — centering destroys the scan edge; reserve it for short symmetric elements such as a dialog action or an empty-state illustration (data-tables, visual-hierarchy).
- **No gray text on colored backgrounds; no ad-hoc grays outside the fixed text ramp; no status hue outside the closed vocabulary** (visual-hierarchy, provenance-and-status).
- **No arbitrary one-off pixel sizes or magic-number spacing; no near-duplicate sizes** (e.g. 15/16/17px); **no second type size inside a single data row** (visual-hierarchy, design-tokens).
- **No animation on any keyboard-initiated action** (palette, cell edit, row select, tab, Enter, keyboard drill-in); no layout-property animation; no perpetual full-screen loaders; no parallax / big-zoom / spin (motion).
- **No attention / needs-review color anywhere but a trigger-earned provenance state** — not on buttons, links, charts, hovers, or branding. A cell wearing that status must always mean "a human is needed" (provenance-and-status).
- **No routine "Are you sure?" confirmations;** use undo, and reserve specific-restatement dialogs for the truly irreversible (states-and-feedback).
- **No auto-generated IDs, enum integers, or table names surfaced as a primary identifier or status** (intent-and-tasks).
- **No bare-minus-in-red for negative money** (use parentheses); **no timezone-naive timestamps across sites; no raw enum / unit-of-measure codes surfaced to operators** (data-tables, enterprise-patterns).
- **No whole-row click-to-open on an editable grid** — it hijacks cell selection; use a leading chevron or Enter-on-row (data-tables).
- **No shrunk desktop grid served as a phone screen;** handheld flows are purpose-built (enterprise-patterns, accessibility).
- **No un-configured framework default shipped as the finished design** — a default UI font at default settings is not a type system, and a component-library default is not a decision.
- **No screen composed only with tidy happy-path demo data** — a product is judged on its worst screen.
