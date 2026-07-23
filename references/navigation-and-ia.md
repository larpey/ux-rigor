# Navigation, Wayfinding & the Command Model

Navigation in a dense operator app is not a marketing menu — it exists so a trained power operator (see intent-and-tasks) can re-orient on arrival and move between modules dozens of times an hour without hunting. Every rule below is imperative and testable, and every "— why" citation to a primary source is load-bearing: it is the reason the rule survives.

The status vocabulary referenced here — a single reserved **attention / needs-review** color earned only by machine-detectable provenance triggers — is defined in provenance-and-status; this file only consumes it.

---

## Rules

1. **Keep persistent wayfinding on every authenticated screen: product identity, top-level sections, current location, and global search.** — why: operators deep-link into single records from alerts, dispatch flags, and the review queue, and switch modules many times an hour; persistent navigation and a fixed "you are here" let a trained operator re-orient instantly on arrival and hop between modules without hunting (Krug, persistent navigation & conventions). This serves the trained power operator, *not* a first-time visitor — so the chrome is compact and collapsible, never allowed to crowd the dense grid. — In practice: a logistics dispatch app keeps a persistent (collapsible) left sidebar plus a top bar with the product mark, a command-palette search, and a breadcrumb available everywhere — including on a single load deep-linked from an exception queue.

2. **Always mark the current location** with an active sidebar state *and* a hierarchical breadcrumb. — why: failing to indicate current location is "the single most common menu mistake" (NN/g, Menu Design); reinforces heuristic #1. — In practice: in a healthcare records app, `Patients › J. Rivera › Encounters › Visit #4471` sits above dense tables so a clinician ten records deep knows the scope on screen. Mark the active item by weight/indicator, **not color alone** (see visual-hierarchy).

3. **Model breadcrumbs on hierarchy, not click history.** Start at a root, list only real navigable pages, render the current page as a non-clickable final crumb. — why: breadcrumbs show structural location, which is what helps deep-link arrivals; history trails add no wayfinding value (NN/g, Breadcrumbs). — In practice: in an AR-ops tool, an invoice flagged **attention / needs-review** and opened from an alert shows `Accounts › Acme Corp › Aging › Invoice #8830` — its structural home — not the alert queue it launched from.

4. **Ship a first-class command palette.** Globally invocable; fuzzy-searches navigation targets, records, and actions; groups results by type; fully driveable with Arrow/Enter/Escape, with Escape/Backspace stepping back through nested pages. — why: the cmdk pattern (Superhuman, Linear, Raycast, VS Code) turns recall into filtered recognition and collapses deep menu traversal (pacocoursey, cmdk; Linear Method). — In practice: in a support tool, type a customer name to jump to their account, a ticket ID to open it, "new ticket" to start one, "open p1" to run a saved filter. Groups: Go to, Records, Actions, Recent.

5. **Design for recognition: surface recents and aliases.** Attach keyword aliases to commands and show recently-viewed items rather than requiring memorized codes or paths; render shortcut hints inline next to menu items. — why: heuristic #6; autocomplete/history/recommendations convert recall into recognition (NN/g). — In practice: in an inventory system, operators must never memorize SKU numbers — the palette and every product field autocomplete on name, code, and alias, and the palette's top group is "Recent."

6. **Give every label strong information scent; ban vague labels.** Use concrete domain vocabulary and front-loaded trigger words; forbid "More," "Manage," "Tools," and invented brand names. — why: users follow the highest-scent link, judged from wording before clicking (Pirolli & Card, Information Foraging; NN/g). — In practice: in a finance/AR app, labels read "AR Aging," "Credit Hold," "Write-off," "Disputes"; every row action names its object ("Void invoice," "Release credit hold").

7. **Provide two reinforcing findability paths on every data module: structured navigation AND scoped search, with facets that double as navigation.** — why: users split into search-dominant and navigation-dominant; neither is served by one alone, and faceted navigation teaches structure (NN/g, Search Is Not Enough). — In practice: a support queue offers scoped search *and* persistent facets (status, priority, queue, assignee) that filter and reveal the module's structure at the same time.

8. **Scope search explicitly and never dead-end it.** A module search searches that module; the palette searches everything and labels each result's type; both show ranked typeahead and an actionable empty state. — why: users don't know what makes a good query, so scoped, forgiving search lowers cost; cmdk mandates a defined empty state (NN/g; pacocoursey, cmdk). — In practice: in an inventory catalog, an unmatched SKU yields "No product matches 'XYZ' — search all modules, or create SKU," never a blank panel.

9. **Chunk the sidebar into a few task-based groups validated by card sorting; add headers rather than lengthening a flat list.** — why: labeled groups are scanned faster than a long flat list and carry stronger information scent; group by user-validated categories, not an org chart (NN/g card sorting & information scent; Gestalt grouping). *(Do not lean on Hick's law here — its choice-time model fits undifferentiated option sets, not a scannable, labeled, persistent menu.)* — In practice: in a healthcare records app, cluster into clinician workflows — **Intake**, **Chart**, **Orders**, **Billing** — validated with real clinicians and coders, not the department org chart.

10. **Activate menus on click/Enter, not hover; avoid thin multi-level cascades.** Use single-level groups, mega-panels, or landing pages. — why: thin roll-over menus and deep cascades demand fine motor control and exclude touch/keyboard users (NN/g, Navigation Cognitive Strain). — In practice: a fast dispatcher's cursor slips off fly-outs; a row's actions open on click into a stable, keyboard-navigable menu, so "Reassign load → Route 12" never needs a pixel-perfect hover path.

11. **Keep the interaction grammar identical across modules and aligned to platform convention.** The palette opens everywhere, Escape closes/steps back everywhere, `/` focuses search, arrow keys traverse lists. — why: consistency & standards (heuristic #4); conventions let expertise compound (Krug). — In practice: an operator who learns the order-entry keyboard model already knows the customers and dispatch modules — one navigation grammar for the whole app.

12. **Manage focus deliberately across navigation events.** Provide a "skip to main content" (and "skip to table") link, move focus to the primary heading/first control on view change, trap focus in modals and the palette, and return focus to the invoking element on close. — why: skip links bypass repetitive nav; WCAG 2.4.3 Focus Order and the ARIA dialog pattern require predictable focus and focus return (see accessibility). — In practice: opening the command palette traps focus in its input; closing it returns focus to the exact grid cell the operator left.

13. **Expose and teach shortcuts in place.** Show the key hint beside each command and provide a discoverable "?" shortcut sheet grouped by module. — why: heuristic #7, accelerators that speed experts while staying invisible to novices; the cmdk/Linear pattern renders chips inline so recognition drives adoption. — In practice: in a support tool, a new agent clicks menus on day one and, seeing the inline chips, graduates to an all-keyboard workflow within a week.

---

## Keyboard command map

One grammar, identical in every module (rules 4, 11, 12). Bindings below are the conventional defaults — adapt the exact keys to your platform, but keep them consistent across the whole app once chosen.

| Key | Action | Scope |
| --- | --- | --- |
| `Cmd/Ctrl-K` | Open the command palette | Global, every screen |
| `/` | Focus the scoped module search | Any data module |
| `Arrow ↑ / ↓` | Traverse list / result / row items | Lists, palette, tables |
| `Enter` | Open the focused target / run the focused command | Lists, palette |
| `Esc` | Close, or step back one level through nested pages | Palette, modals, menus |
| `Backspace` | Step back through nested palette pages | Command palette |
| `?` | Open the discoverable shortcut sheet | Global |

— why: turning recall into recognition and collapsing deep menu traversal is the entire point of the cmdk pattern (pacocoursey, cmdk; Linear Method), and a single consistent grammar lets expertise compound across modules (heuristic #4; Krug).

---

## Cross-references

- intent-and-tasks — who the trained power operator is and why the chrome is built for them.
- visual-hierarchy — marking the active item and status by weight/indicator, never color alone.
- provenance-and-status — the closed status vocabulary, including the reserved **attention / needs-review** color.
- data-tables — the dense grids this navigation deep-links into and sits above.
- accessibility — WCAG 2.4.3 Focus Order, skip links, and the ARIA dialog pattern behind rule 12.
- states-and-feedback — actionable empty states for search (rule 8).
