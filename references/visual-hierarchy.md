# Visual Hierarchy, Typography & Layout

The cheapest structural material is whitespace, not borders. Emphasis is spent, not sprinkled. Everything derives from a small fixed set of tokens.

> Token names and values below (`text.primary`, `space.300`, `motion.moderate-02`, `table.row.height.sm`, `12px`, `−0.02em`, `~1.2–1.25`) are **illustrative** — adopt the names into your own system and tune the values to your platform. They are examples to adapt, not mandates. What is fixed is the *rule*, not the number.

1. **Build hierarchy with WEIGHT and COLOR before SIZE.** For any pair where one must dominate, use heavier weight (600 vs 400) and/or a darker text tier first. Escalate to a larger type step **only across the modular scale (rule 7) and only to separate titles from body — never to rank two values inside the same data row** (a data row stays one type size; that is the pass/fail check). — why: over-relying on size blows up dense layouts and yields only a crude two-level hierarchy (Refactoring UI). — In practice: in an inventory row the item description leads at weight 600 / primary tier while pack size, unit, and location sit at weight 400 / secondary tier at the *same* size — keeping 40-row grids from ballooning.

2. **Define exactly three text-color tiers on a surface and assign every string to one; never introduce ad-hoc grays.** — why: a fixed ramp makes de-emphasis systematic instead of guessed (Refactoring UI). — Wire to tokens (illustrative):

   | Tier | Token | Carries |
   |---|---|---|
   | Primary (~gray-900) | `text.primary` | Values: names, quantities, amounts |
   | Secondary (~gray-600) | `text.secondary` | Labels, units |
   | Tertiary/muted (~gray-500) | `text.tertiary` | Metadata: timestamps, IDs, "updated by" |

   In practice: an AR-aging cell shows the balance in primary and the invoice number in tertiary — no border needed to rank them. Note: any tertiary text an operator must transcribe still clears 4.5:1 (see accessibility).

3. **De-emphasize the majority so the exceptional minority pops without extra ink.** Default rows stay low-contrast and neutral; spend saturated color and heavier weight only on rows/values that demand attention. — why: emphasize-by-de-emphasizing + Von Restorff — a single deviating item is found fastest (Refactoring UI; von Restorff, 1933). — In practice: on a logistics dispatch board, on-time loads are quiet neutral text; only delayed and at-risk loads get color/weight (per the status role mapping in provenance-and-status). A screen where every load is colored tells the operator nothing.

4. **Reserve saturated / hue-bearing color for ACTION and EXCEPTION only; never as decoration or resting-state chrome. A single reserved attention / needs-review status color encodes "a human is needed" and never appears on non-actionable elements.** — why: signal color loses meaning if spent on branding or resting states (WCAG 1.4.1; Refactoring UI; P3). — In practice: in a support console the action accent marks the single primary action, selection, and focus; the status hues (green / red / attention-needs-review / info) are *earned* states; nav, headers, and cards stay neutral. The attention / needs-review color sits inside a **closed** status-color vocabulary and is granted only by machine-detectable provenance triggers — never hand-painted (the closed vocabulary and its triggers live in provenance-and-status). This is the primary anti-slop guardrail (see anti-slop).

5. **Never encode state by color alone.** Every semantic signal pairs color with a second channel — icon, glyph shape, text label, or position. — why: WCAG 1.4.1 — colorblind users, glare-prone field tablets, monochrome printouts. — In practice: on a healthcare records screen the attention / needs-review signal is a status dot *plus* an icon and/or "Review" label, legible on a sun-glared bedside tablet and a black-and-white printout (print legibility gate: enterprise-patterns).

6. **Group by proximity: whitespace inside a group must be visibly smaller than the whitespace between groups; fix this ratio before adding any divider, and prefer shared background (common region) over borders.** — why: Gestalt proximity/common region — unequal spacing alone communicates structure; borders add noise and are the hallmark of "boxes in boxes" AI UIs (Refactoring UI; Gestalt; Palmer & Rock). — In practice: on an account detail view, a label sits 4px from its value while field groups (Billing / Terms / Contacts) are 24–32px apart; group panels with an off-white card surface + spacing, not 1px outlines around every sub-section.

7. **Derive every font size from a fixed modular type scale (ratio ~1.2–1.25); use only those steps.** — why: a constrained ratio-based set prevents near-duplicate sizes (13/14/15) that read as sloppiness (Refactoring UI; Tim Brown, modular scale). — In practice: ship a type-scale token set and forbid off-scale sizes in review (illustrative scale):

   | Step | Size | Use |
   |---:|---:|---|
   | 1 | 12px | Dense grid metadata, headers |
   | 2 | 14px | Grid body, form fields |
   | 3 | 16px | Base body / prose |
   | 4 | 20px | Section titles |
   | 5 | 25px | Page titles |
   | 6 | 31px | Rare display |

   Dense grids live at 12–14; the *jump* between steps, not raw size, signals rank. Titles (steps ≥4) carry `type.tracking.tight` (= −0.02em); body/data never tracks negative.

8. **Constrain running text to 45–90 characters and set body line-height 120–145% (tight ~1.25 for grid rows, ~1.4 for prose); group each screen into a small number of scannable, labeled zones (~5–9 top-level groups) with no more than ~3–4 emphasis levels.** — why: 45–90ch is the readable measure and 120–145% the readable leading (Butterick); a few labeled, spatially-grouped zones are found faster by visual search than a flat field of equals (Gestalt grouping; information foraging), and too many emphasis tiers flatten hierarchy (Refactoring UI). *The zone count is a scanning heuristic, not a working-memory limit — a persistently displayed labeled grid does not tax recall, so Miller's 7±2 is deliberately not invoked here.* — In practice: cap note fields, tooltips, error text, and audit-log prose at ~60–75ch even on a 1920px monitor; a dispatch console is ~5 labeled zones (inbound, assigned, in-transit, exceptions, completed), not 15 equal tiles.

9. **Apply similarity and rank actions visually.** Identical semantic roles get identical treatment app-wide; **exactly one high-emphasis solid primary action per view** (the terminal commit), repetitive in-flow actions large but lower-emphasis (outline), other secondaries lower still (subtle), tertiary/destructive as quiet links or icon buttons. This is the canonical action-ranking rule. — why: users learn a visual language only if it is stable; "not every button deserves a background color" — competing full-weight buttons destroy the primary path (Gestalt similarity; Refactoring UI). — In practice: on an invoice-entry screen "Post Invoice" is the lone solid primary; "Add line" is a large outline (and bound to Enter on the last line); "Save Draft" is a subtle secondary; "Discard" is a text link — so a keyboard operator's default Enter target is always the intended commit. A toolbar of ten equal-weight buttons is banned.

10. **Size and place targets by frequency and consequence; give the single terminal commit the one solid primary, repetitive in-flow actions a distinct large-but-lower-emphasis treatment, and physically separate destructive actions from routine ones.** — why: Fitts's law — high-frequency targets large and near, dangerous ones deliberately slower; and exactly one solid primary must stay unambiguous (rule 9; Fitts, 1954). — In practice, in a receiving flow: **Post Receipt** is the lone solid primary and the default Enter target; **Add line** is large and anchored near the active row but rendered as a large outline (and bound to Enter on the last line), so it is fast to hit without becoming a second solid primary; **Void receipt** and **Write off** move into an overflow menu with confirm so a fast operator never fat-fingers a destructive action (see accessibility).

11. **Never let a chart lie.** Start bar-value axes at zero, don't truncate or dual-scale to exaggerate, and strip non-data ink. — why: Tufte's graphical integrity and data-ink ratio — truncated/non-zero baselines manufacture false trends (Tufte, *The Visual Display of Quantitative Information*). — In practice: throughput and AR-aging bar charts use a zero baseline and one consistent scale, because operators make reorder and credit decisions off these shapes. Chart series pull from `color.data.*`, never from the status roles (provenance-and-status) — a series color must never be mistaken for "needs a human."
