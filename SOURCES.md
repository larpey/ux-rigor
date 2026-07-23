# Sources

Every rule in this skill traces to a named primary source below. The citations are the point: a rule you can't attribute is an opinion, and opinions don't belong in a rulebook. Where two sources conflict, the reference files resolve it explicitly rather than averaging.

**Foundational HCI laws & psychology**
- Robert B. Miller, "Response Time in Man-Computer Conversational Transactions," AFIPS (1968) — the 100ms / 1s / 10s thresholds.
- George A. Miller, "The Magical Number Seven, Plus or Minus Two," *Psychological Review* (1956) — working-memory capacity (used only for recall across screens, deliberately *not* for on-screen group counts).
- Walter J. Doherty & Arvind J. Thadani, "The Economic Value of Rapid Response Time," IBM Systems Journal (1982) — the 400ms Doherty Threshold.
- William E. Hick (1952) & Ray Hyman (1953) — the Hick–Hyman law (choice time for undifferentiated option sets).
- Paul M. Fitts, "The information capacity of the human motor system…," J. Exp. Psych. (1954) — Fitts's law.
- Hedwig von Restorff (1933) — the isolation effect.
- Max Wertheimer (1923); Palmer & Rock — Gestalt grouping: proximity, similarity, common region, connectedness.
- Larry Tesler — Law of Conservation of Complexity.
- Laws of UX (Jon Yablonski), lawsofux.com — modern codification of the above.
- Clayton Christensen Institute — Jobs to Be Done, christenseninstitute.org.
- Peter Pirolli & Stuart Card, "Information Foraging Theory," Xerox PARC (*Psychological Review*, 1999).

**Interaction & product design canon**
- Alan Cooper, Robert Reimann et al., *About Face: The Essentials of Interaction Design* — implementation/represented/mental models, goal-directed design, personas, perpetual intermediates, the elastic user, excise, no database-shaped screens.
- Steve Krug, *Don't Make Me Think, Revisited* — persistent navigation, conventions, Krug's First Law.
- The Linear Method, linear.app/method — meaningful defaults, say no to busy work, simple-first-then-powerful, speed & quality bar.
- Rauno Freiberg, "Invisible Details of Interaction Design," rauno.me/craft.
- pacocoursey, "cmdk" command-menu library, cmdk.paco.me; Superhuman / Raycast command-palette conventions.

**Nielsen Norman Group & heuristics**
- Jakob Nielsen, "10 Usability Heuristics for User Interface Design" — esp. #1 Visibility of System Status, #2 Match System & Real World, #4 Consistency & Standards, #6 Recognition Rather Than Recall, #7 Flexibility & Efficiency, #9 Error Recovery.
- NN/g: "Progressive Disclosure"; "Top 10 Application-Design Mistakes"; "Data Tables"; "Menu Design: 15 UX Guidelines"; "Breadcrumbs: 11 Guidelines"; "Recognition vs. Recall in UX"; "The Danger of Defaulting to Cognitive Strain in Navigation"; "Information Scent"; "Card Sorting"; "Search Is Not Enough"; "Keyboard Accessibility"; "Website Forms Usability: Top 10 Recommendations"; "How to Report Errors in Forms"; "Confirmation Dialogs Can Prevent User Errors — If Not Overused"; "Progress Indicators Make a Slow System Less Insufferable"; "Response Times: The 3 Important Limits"; "Indicators, Validations, and Notifications"; "When Designing Empty States, Communicate Status and Guide the User"; "Error-Message Guidelines"; "The Difference Between Disabled and Read-Only." nngroup.com.

**Visual hierarchy, typography & craft**
- Adam Wathan & Steve Schoger, *Refactoring UI*, refactoringui.com — hierarchy, emphasize-by-de-emphasizing, spacing/type scales, color-for-meaning, fewer borders, shadows/elevation, tables & numeric alignment, design with real data, don't-rely-on-color, no gray-on-color.
- Matthew Butterick, *Practical Typography*, practicaltypography.com — measure 45–90 characters, line spacing 120–145%, tabular/lining figures.
- Tim Brown, "More Meaningful Typography," A List Apart; modularscale.com — modular type scale.
- Edward R. Tufte, *The Visual Display of Quantitative Information* — data-ink ratio, graphical integrity (the sole authority for "charts must not lie").
- Vercel Geist type system, vercel.com/geist — intentional typeface, tabular numerals, tracking.

**Tables & enterprise grids**
- Pencil & Paper, "UI Guidelines: Data Tables," pencilandpaper.io.
- IBM Carbon Design System — Data Table (row-height scale, sticky header, batch selection, skeleton, pagination), carbondesignsystem.com.
- Adobe Spectrum — Table (density, numeric alignment, dividers, selection, sortable columns), spectrum.adobe.com.
- Corroborating enterprise patterns: Linear, Attio, Airtable (density toggles, keyboard-first nav, saved/filtered views, frozen first column).

**Forms & data entry**
- Adam Silver, *Form Design Patterns* / "Form Design From Zero to Hero," adamsilver.io.
- GOV.UK Design System — Question pages; Error summary; Text input, design-system.service.gov.uk.
- Baymard Institute, "Inline Form Validation," baymard.com.
- Luke Wroblewski, *Web Form Design* and inline-validation study with Etre.

**Motion**
- Material Design — Motion (easing/duration, shared axis, container transform), m3.material.io/styles/motion.
- IBM Carbon — Motion (productive vs. expressive; duration tokens fast-01 70ms … slow-02 700ms), carbondesignsystem.com/elements/motion.
- Emil Kowalski, "Great Animations," emilkowal.ski/ui/great-animations.
- Val Head & Rachel Nabors, *Designing Interface Animation* (Rosenfeld Media, 2016).
- Rachel Nabors — vestibular disorders & motion accessibility (WCAG contributor).
- Denys Mishunov, "True Lies of Optimistic User Interfaces," Smashing Magazine (2016).

**Performance**
- Google Chrome RAIL performance model (Response 100ms / Animation 16ms / Idle 50ms / Load ~1s), web.dev.
- Google Core Web Vitals — Cumulative Layout Shift (CLS).

**Concurrency, data, formatting & documents**
- Martin Fowler, *Patterns of Enterprise Application Architecture* — Optimistic Offline Lock, Pessimistic Offline Lock.
- IETF RFC 9110, *HTTP Semantics* — conditional requests, ETag / If-Match / 412 Precondition Failed.
- Unicode CLDR & ICU — locale-aware number, currency, and date/time formatting.
- W3C CSS Paged Media & CSS Fragmentation Module; MDN `@media print`, `break-inside`, `break-before` — print stylesheets, header repetition, deterministic page breaks.
- GS1 General Specifications — barcode symbology, quiet zones, SSCC / GS1-128 labels.

**Accessibility (WCAG 2.2 & ARIA)**
- W3C, WCAG 2.2, w3.org/TR/WCAG22 — SC 1.4.1 Use of Color (A); 1.4.3 Contrast Minimum (AA); 1.4.11 Non-text Contrast (AA); 1.4.12 Text Spacing (AA); 2.1.1 Keyboard (A); 2.1.2 No Keyboard Trap (A); 2.2.2 Pause, Stop, Hide (A); 2.3.3 Animation from Interactions (AAA); 2.4.3 Focus Order (A); 2.4.7 Focus Visible (AA); 2.4.11 Focus Not Obscured Minimum (AA); 2.4.13 Focus Appearance (AAA); 2.5.8 Target Size Minimum (AA); 3.3.1 Error Identification (A); 3.3.2 Labels or Instructions (A); 3.3.3 Error Suggestion (AA); 4.1.2 Name, Role, Value (A); 4.1.3 Status Messages (AA).
- W3C WAI-ARIA Authoring Practices Guide — Grid, Combobox, Modal Dialog, Menu Button patterns, w3.org/WAI/ARIA/apg/patterns.

**Design tokens & system structure**
- W3C Design Tokens Community Group — Design Tokens Format Module, designtokens.org.
- Nathan Curtis, EightShapes — "Tokens in Design Systems" and "Naming Tokens in Design Systems."
- Shopify Polaris — Design tokens (roles, `--p-` namespace, 4px spacing), polaris.shopify.com.
- IBM Carbon — Color tokens & themes.
- Material 3 (Google) — Color roles & `on-*` pairings, m3.material.io/styles/color/roles.

---

*Note on verification.* Numeric claims trace to their named primary sources: the 100ms/1s/10s limits (Miller 1968), the 400ms Doherty Threshold (Doherty & Thadani 1982), the RAIL budgets (Google), the motion durations (IBM Carbon duration tokens), and the contrast/target-size numbers (WCAG 2.2). Illustrative percentages that could not be tied to a primary source were removed rather than presented as fact. The structural idea of pairing each rule with a named law and an anti-pattern is inspired by how [designmotionhq](https://designmotionhq.com) codifies a design rulebook — used only as a *format* model, never as the authority for any research fact.
