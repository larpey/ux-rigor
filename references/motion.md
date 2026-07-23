# Motion & Micro-interaction

Motion is information, not decoration. It must orient, show causality, or maintain context, or it is deleted. Default posture: restraint. **The governing distinction is trigger, not component: keyboard-initiated surfaces are instant; pointer-initiated surfaces may animate (rule 4).**

1. **For POINTER-initiated opens, enter with a decelerating (ease-out) curve, exit with an accelerating (ease-in) curve, and make the exit shorter than the enter** (durations from the token scale in rule 2, in the ~200–300ms band). Keyboard-initiated opens render instantly (rule 4). — why: pointer-summoned elements read as arriving and settling; ease-out feels responsive (Material Design; Emil Kowalski). — In practice: a mouse-opened popover, side panel, toast, or record quick-view animates in ease-out and dismisses faster; closing a mouse-opened quick-view feels instant so the operator moves on.

2. **Keep interface transitions in 200–300ms, micro-interactions under ~150ms, and never exceed ~400ms on work screens.** — why: durations should usually be <300ms; anything triggered dozens of times an hour must not exceed moderate tokens (Emil Kowalski; IBM Carbon). — In practice: wire durations to motion tokens (names and values below are illustrative — adapt them to your system, keep the bands):

   | Token | ms | Use |
   |---|---:|---|
   | `motion.fast-01` | 70 | Button/toggle/checkbox feedback |
   | `motion.fast-02` | 110 | Small state flips (status chip) |
   | `motion.moderate-01` | 150 | Row expand |
   | `motion.moderate-02` | 240 | Panel/drawer slide |
   | `motion.slow-01` | 400 | Expressive, rare moments only |

   — source: IBM Carbon duration tokens.

3. **Animate only `transform` and `opacity`; never layout-affecting properties** (width, height, top/left, margin, padding). — why: transform/opacity trigger only compositing and hold 60fps; box-model animation forces layout/paint and drops frames (Emil Kowalski). — In practice: expanding an inventory line or opening a side drawer uses `transform: scale/translate` + opacity — critical when a grid of thousands of rows already taxes the main thread.

4. **Any surface opened, dismissed, or navigated via the keyboard renders instantly with no transition — regardless of component type** (palette, row menu, cell edit, drawer, quick-view, drill-in). Motion is reserved for pointer/discretionary actions only. *(This resolves the animate-vs-instant tension in rules 1 and 6.)* — why: keyboard actions repeat hundreds of times a day, so animation makes them feel slow and disconnected (Emil Kowalski; Rauno Freiberg). — In practice: in a healthcare-records workspace, arrowing the patient list, tabbing between fields, Enter/F2 to open the field editor, and Enter-to-commit all update with zero transition; the command palette and row menu open with zero animation.

5. **Use "productive" (short, restrained) motion on efficiency screens; reserve "expressive" (longer) motion for infrequent, high-significance moments.** — why: mixing expressive motion into everyday flows makes the tool feel slow (IBM Carbon). — In practice: the daily-grind screens (queues, ledgers, worklists, dispatch boards) use productive tokens; expressive motion appears only at rare beats (a shift marked complete, an end-of-day close).

6. **Scale duration to element size/distance; make all animations interruptible; anchor motion to its trigger and use directional/shared-element transitions to maintain context — for pointer-initiated navigation only.** — why: large surfaces need more time; input must never wait out a transition; origin-aware and shared-axis motion show causality and orientation (Material Design; Emil Kowalski; Val Head & Nabors). — In practice: in an AR-collections tool a status chip flips in ~70–110ms; a **mouse-opened** full-height drawer slides in ~240–400ms; a record quick-view scales up from the clicked row when opened by pointer (instantly when opened by keyboard, rule 4); pointer drilling account → invoice animates along a consistent forward axis (reverse on back), while keyboard drill-in is instant and lateral tab switches never move spatially.

7. **Reserve linear easing for opacity/color changes and continuous loops only; give all spatial motion an eased curve. Cap staggered choreography to a few related elements and a small total delay; never stagger long or virtualized lists.** — why: linear looks mechanical for spatial motion; oversized stagger becomes decorative and harms scannability on long lists (Val Head & Nabors). — In practice: a status color transition may be linear; a drawer slide always uses an eased token; a few newly-revealed fields in a line editor may stagger ~20–30ms each (≤150ms total), but list/table rows appear together.

8. **Honor `prefers-reduced-motion` as a hard default, avoid large translate/scale/parallax/spin, and gate every transition behind a reduced-motion branch that swaps to an opacity fade or none.** — why: WCAG 2.3.3 — non-essential interaction motion must be disableable; large spatial motion triggers vestibular nausea (WCAG 2.3.3; Rachel Nabors). — In practice: no parallax dashboards, no big zoom transitions, no spinning decorative loaders; provenance and error states are always conveyed by color+icon+text, never by motion alone.

9. **For attention / needs-review provenance signals, use at most one brief, purposeful attention cue on change — never an indefinitely looping animation — and honor Pause/Stop/Hide and reduced-motion.** — why: any motion running >5s must be pausable/stoppable; a one-shot cue attracts the eye without becoming ambient noise (WCAG 2.2.2; Val Head & Nabors). — In practice: when a value flips to the reserved attention / needs-review status (see provenance-and-status), it may play one subtle fade/pulse, then hold static; the needs-review meaning is always carried by color+icon+text, using the single reserved `color.status.attention` role earned only by a machine-detectable provenance trigger — never by motion alone.
