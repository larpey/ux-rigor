# Dense Data Tables & Enterprise Grids (flagship)

In a dense operator or enterprise data app, the grid *is* the product surface — used all day by keyboard-heavy operators across catalogs of thousands of records, order and line entry, account directories, aging and exception queues, dispatch boards, and inventory. This is the flagship section by design; its values ship as tokens. Token names below (`table.row.height.sm`, `space.300`, `motion.moderate-02`, `color.status.attention`) are illustrative — adapt the values to your system, not the intent.

1. **Right-align every numeric column and render numbers with tabular (equal-width) figures, aligned on the decimal.** This is the single canonical home for numeric alignment across the whole ruleset. — why: right-alignment + tabular figures let the eye compare length = magnitude; proportional figures make `$1,111.11` render narrower than `$999.99` and break the scan (Butterick, *Practical Typography*; NN/g; Pencil & Paper). — In practice: in finance/AR ops, aging buckets, line prices and extended totals, and on-hand quantity/unit counts all right-align. Enable tabular figures via a token (`font-variant-numeric: tabular-nums`, `font-feature-settings: 'tnum' 1, 'lnum' 1`) applied to every numeric cell and footer/total; most modern operator typefaces ship them.

2. **Left-align text and ID columns, and align each header to its column's content edge** (numeric headers right, text headers left). — why: text is scanned from the left edge; a header off its data's axis forces re-reading (Pencil & Paper; NN/g). — In practice: in an inventory grid, SKU code and item description left-align, while ZIP, phone, and dates are treated as text (left). **Never center-align cells** in a large catalog — centering destroys the scan edge across thousands of rows.

3. **Freeze the header row** so labels survive vertical scroll, and **freeze the first column** as a human-readable identifier with related columns adjacent. — why: once a long table scrolls past its header every cell is "mystery meat"; a frozen readable identifier keeps rows addressable during horizontal scroll (NN/g, Data Tables; Pencil & Paper). — In practice: in healthcare records, pin the patient name, not `PT_48213`; keep the columns an operator reads together (identifier, status, key date) adjacent. The sticky header is not a focusable grid row and must coexist with virtualization.

4. **Density is a user setting, not a designer's fixed choice.** Ship a persisted density control with at least three named, tokenized levels, defaulted per screen. — why: all-day operators trade rows-per-screen against scan comfort by task and lighting (Pencil & Paper; Adobe Spectrum; IBM Carbon). — In practice: bind a toolbar density switcher (outside the scroll area) to row-height tokens; **default high-volume review queues to compact (`sm`), transactional entry to regular (`md`), and touch/glove field use to spacious (`lg`)** (device class may raise the default — see enterprise-patterns).

   | Token | Height | Default use |
   |---|---:|---|
   | `table.row.height.xs` | 24px | Never below this — clips the attention / needs-review chip / status dot |
   | `table.row.height.sm` | 32px | Compact: review queues, dense catalogs (default) |
   | `table.row.height.md` | 40px | Regular: transactional entry (default) |
   | `table.row.height.lg` | 48px | Spacious: field / touch / glove use (default) |

   — source: IBM Carbon Data Table row-height scale; Adobe Spectrum density. (Heights are example values to adapt, not mandates.)

5. **Default to hairline 1px dividers + hover row-highlight; reserve zebra striping for tables that do NOT already encode row state with color.** *(Conflict resolved: NN/g notes zebra aids comparison; Pencil & Paper notes zebra collides with status color. Resolution: state-bearing tables use dividers + hover; near-neutral stateless tables may zebra.)* — why: thin dividers orient with minimal clutter; zebra plus per-row status color makes states ambiguous (Pencil & Paper; NN/g). — In practice: any state-bearing table (an AR aging view, a dispatch board) carries status color (overdue → critical, on-hold → info, needs-human → attention; see provenance-and-status), so it uses dividers + hover, never zebra.

6. **Make columns sortable with a clear default sort, a visible direction indicator, and reserved space for the chevron** so toggling never nudges a right-aligned numeric header. — why: sorting is the primary comparison tool; users need current sort and direction (Pencil & Paper; NN/g). — In practice: a support ticket queue defaults to oldest-unanswered; an aging view to largest outstanding; a catalog to name A–Z.

7. **Provide discoverable, powerful filtering with an explicit active-filter indication and one-click clear.** — why: hidden or unindicated filters cause a filtered view to be misread as the whole dataset (NN/g). — In practice: on a logistics dispatch board, show an active-filter count/chips bar above the grid so an operator never dispatches against a silently filtered list; a filtered export carries the same filter label (see enterprise-patterns).

8. **Let users resize, reorder, and hide columns (keyboard-accessible, not drag-only), signal hidden columns, and always offer reset-to-default.** — why: control over what shows makes dense tables productive, but hidden data must be signalled and reversible (NN/g; Pencil & Paper). — In practice: an inventory grid hides cost/margin columns for some roles (also an RBAC rule — see enterprise-patterns); a "N hidden" badge and "Reset columns" prevent silent data loss.

9. **Persist each user's full table configuration** — sort, filters, column order/width/visibility, density — across the session and to their account; offer named saved views. — why: rebuilding a working view every visit is pure friction (Pencil & Paper). — In practice: a finance/AR collections clerk returns tomorrow to the exact "Overdue > 60 days" view they left.

10. **Implement the full WAI-ARIA grid keyboard model.** This is the canonical keyboard contract for tabular data. — why: keyboard-heavy operators must traverse and edit thousands of cells without a mouse; the ARIA grid pattern is the standardized, accessible contract (W3C WAI-ARIA APG, Grid Pattern). — In practice: a good headless grid/table primitive gives this for free — **do not override its roving tabindex with per-cell tab stops.**

    | Key | Action |
    |---|---|
    | Arrow keys | Move cell-to-cell in two dimensions |
    | Home / End | To row start / end |
    | Ctrl+Home / Ctrl+End | To first / last cell of the grid |
    | Page Up / Page Down | By a visible page of rows |
    | Tab | One stop for the whole grid (roving tabindex) |
    | Enter / F2 | Begin editing the focused cell |
    | Escape | Cancel edit, restore navigation |

    — source: W3C WAI-ARIA APG Grid Pattern.

11. **Support inline editing in place with an explicit commit (Enter/checkmark) and Escape to cancel; keep the row in context — no modal.** — why: inline editing preserves context; an explicit commit prevents accidental changes in a high-integrity system (Pencil & Paper; WAI-ARIA APG). — In practice: in an inventory or records grid, editing a quantity, price override, or field value happens in-cell. **Because provenance matters, an inline edit of a machine-sourced value flips that cell/row to the attention / needs-review status ("human-overridden, needs review"; see provenance-and-status) and records who/when — commit is explicit, never on blur alone.** A save that collides with another user's edit resolves per enterprise-patterns (concurrency), not by silent overwrite.

12. **Use hover-revealed row checkboxes; surface bulk actions in a contextual action bar only after selection**, with an explicit "select all on page" vs "select all matching filter" distinction. — why: persistent per-row controls clutter dense grids; deferring action controls keeps the default clean (Pencil & Paper). — In practice: in support tooling, select rows to "send reminder" or bulk-reassign; the bar appears on first selection and shows the count. On touch, provide a non-hover equivalent (see enterprise-patterns).

13. **Set vertical cell alignment by content height: center rows up to ~3 lines, top-align rows that can exceed 3–4 lines.** — why: center reads best for short uniform rows; top-align keeps the start of wrapping content and the status chip at a predictable position (Pencil & Paper). — In practice: on a logistics dispatch board, compact single-line rows center; a multi-line delivery address top-aligns.

14. **Design distinct empty, loading, and error table-body states, and virtualize (or paginate) large datasets while preserving the sticky header and the ARIA keyboard nav.** — why: a grid with no rows / mid-load / errored must say which; thousands of DOM rows break performance (NN/g; Pencil & Paper; IBM Carbon). — In practice: a large inventory catalog virtualizes with a **skeleton** load (not a spinner-blank); distinguish "no records match this filter" (with clear-filter) from "no records exist"; virtualization must preserve Ctrl+End-to-last-row and the frozen first column. *(Full state-matrix rules: states-and-feedback. Live background refresh must never move an actively-edited row: enterprise-patterns.)*

15. **Size targets by frequency and consequence; place high-value global actions at screen edges/corners; scope whole-row activation to read/navigate grids only — never to editable grids.** — why: Fitts's law rewards large and edge/corner targets, but a whole-row button destroys cell selection, text selection, and inline edit in an editable operator grid (Fitts, 1954; Rauno Freiberg; Pencil & Paper; WAI-ARIA APG Grid). — In practice: in a read-mostly drill-in list (an alert list, a customer directory) the whole row is a generous click/Enter target. In editable grids — where cell-level roving focus (rule 10), inline edit (rule 11), row checkboxes (rule 12), and cell copy are primary — expose a **dedicated row-open affordance** (a leading chevron cell, or Enter on a focused non-editing cell) so opening a record never competes with selecting/editing/copying a cell. Destructive actions (Void, Write-off, Delete) stay out of the primary cluster behind a confirm (see visual-hierarchy, accessibility).
