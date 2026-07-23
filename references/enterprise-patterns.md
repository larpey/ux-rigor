# Enterprise Patterns: Concurrency, RBAC, Bulk I/O, Formatting, Print & Responsive

These are the cross-cutting patterns a high-integrity operator app needs once more than one person, more than one device, and more than one data source touch the same records. Each rule is imperative and testable; each carries its `— why:` clause with the primary source it descends from, so the reasoning travels with the rule. Cross-references point to the other ux-rigor references (`intent-and-tasks`, `data-tables`, `forms`, `states-and-feedback`, `accessibility`, `provenance-and-status`, and the rest).

Two conventions carry over from the rest of the ruleset:

- **Tokens are illustrative.** Names like `color.status.attention`, `table.row.height.lg`, `space.300`, and `bp.md` are examples of the *shape* a token should take — adapt the names and values to your own system; they are not mandates.
- **The attention / needs-review status is reserved.** A single status color — `color.status.attention` — means *a human is needed*. It is earned only by machine-detectable provenance triggers, never spent on chrome, hovers, or decoration. Its full trigger set and closed status vocabulary live in `provenance-and-status`; this file only consumes it.

---

## Concurrency & multi-user editing

Data integrity is the operator's real job, and a shared system means records change under operators mid-edit. These rules keep a concurrent write from silently destroying work.

1. **Every editable record carries a version/ETag; a save sends the version it was loaded at (If-Match semantics). If the server's version advanced, the save is rejected as a conflict, never blindly applied.** — why: the optimistic-offline-lock / conditional-request pattern prevents lost updates (Fowler, PoEAA, Optimistic Offline Lock; IETF RFC 9110, If-Match / 412 Precondition Failed). — In practice: two clinicians editing the same patient chart — the second save surfaces a conflict instead of clobbering the first.

2. **On a save conflict, show a conflict-resolution panel — reload / overwrite / merge — that names what changed and who changed it. Never auto-resolve silently.** Offer: reload theirs (discard mine), keep mine (overwrite, if the role permits — see Authorization below), or field-level merge. — why: a lost update is an integrity failure; the human must choose (Fowler). — In practice: a field-level diff on invoice lines lets an AR clerk keep their amount edit while accepting another user's terms change.

3. **Show a non-blocking "being edited by X" presence indicator when another user holds an active edit session on a record.** — why: visibility of system status (Nielsen #1). — In practice: opening a support ticket already open by another agent shows "Editing: J. Ruiz" in the header before the operator starts.

4. **Provenance-stale ≠ concurrency-stale — distinct states, distinct tokens, distinct icons, never conflated.** A record whose SOURCE data passed its TTL is attention / needs-review (`color.status.attention`; see `provenance-and-status`). A record that CHANGED since load is a concurrency conflict (rule 2, `color.status.critical` treatment on save). — why: two different failures need two different signals (P4; consistency).

5. **A live background refresh must never move or overwrite a row the operator is actively editing or has focused.** Background/live-mode updates may repaint idle rows but must freeze the focused/edited row (or cell), cause no layout shift, and queue the change to apply on blur with a subtle "updated" marker. — why: position is muscle memory; CLS causes mis-clicks (Google CWV; `states-and-feedback`). — In practice: a logistics dispatch board in live mode updating stop statuses must not renumber or reflow the stop a dispatcher is mid-editing.

---

## Authorization & role-driven UI (RBAC)

Different roles have genuinely different access. The UI must express permission without leaking capability or confusing the operator.

1. **Hide unauthorized actions; disable (with a reason) only state-blocked ones.** If a role may *never* perform an action, omit the control entirely. Reserve disabled-with-tooltip for actions the user *could* do but that the record's current STATE forbids. — why: showing controls a user can never use adds noise and teaches a dead end; disabled controls should communicate a temporary, explainable block (NN/g, hide-vs-disable). — In practice: a read-only analyst role never sees the "Post adjustment" control at all, while an action the user is permitted but the record's state forbids — "Release shipment" before loading completes — is disabled with that exact reason.

2. **Read-only is a designed state, not a greyed-out form.** A field/grid a role may view but not edit renders as labeled read-only text (no input chrome, no fake-disabled inputs), visually distinct from both editable and empty. — why: disabled inputs read as "temporarily off," not "you can't edit this" (Adam Silver; `forms`). — In practice: a billing role views clinical notes as read-only text, and price columns a role cannot edit are absent entirely (see `data-tables`), not greyed.

3. **A route/record a role cannot open shows a first-class "no access" state**, never a blank screen, a crash, or a silent redirect ("You don't have access to Payroll — contact an admin"). — why: visibility of status + error recovery (Nielsen #1, #9). — In practice: this is the third empty-state case alongside the first-run and no-results voids in `states-and-feedback`.

4. **Permission-blocking ≠ validation-blocking.** The "submit is never disabled" rule in `forms` governs VALIDATION (let it fire, return errors). PERMISSION is enforced earlier: an unauthorized commit control is **hidden**, not a disabled submit — so the two never collide. — why: distinct causes need distinct UI (consistency; `forms`).

5. **Enforce authorization on the server; the UI is a convenience, not the boundary.** Hidden/disabled controls are UX; every gated action is authorized server-side. — why: client-side gating is trivially bypassed (security baseline).

---

## Bulk import, export & feeds

Enterprise systems run on bulk data — price-list imports, record/order ingestion (including EDI and other machine feeds), CSV export. This applies the full state matrix (P7) to the flow that produces the most needs-review records.

1. **Stage every import explicitly: upload → column-map → validate-preview → commit. Never commit on upload.** Map incoming columns to fields (remembering mappings per source), then show a pre-commit validation preview. — why: an unmapped/unvalidated bulk write is the highest-blast-radius mutation in an enterprise system (P7; NN/g). — In practice: a finance journal-entry import maps columns and shows a validation preview before a single line posts.

2. **Partial success is the default contract: commit valid rows, quarantine invalid ones.** Valid rows post; invalid or low-confidence rows are held to the review queue as attention / needs-review (`color.status.attention`; provenance triggers in `provenance-and-status`), never silently dropped and never blocking the whole batch. — why: all-or-nothing imports punish the whole file for one bad row. — In practice: a 3,000-line inventory price import commits 2,960 and routes 40 to review (unmatched item, out-of-range price).

3. **Produce a per-row, downloadable error report keyed to the source line.** Every rejected/quarantined row reports its source line number, the field, the problem, and the fix — on-screen and as a download that follows the Data formatting rules below and the error wording in `accessibility`. — why: a bulk failure with no per-row detail is unfixable.

4. **Guarantee idempotency and dedupe.** Re-importing the same file (or an overlapping feed batch) must not double-post; detect by a stable key/hash and surface "N duplicates skipped." — why: EDI and retries resend; double-posting money or inventory is an integrity failure. — In practice: re-importing an overlapping carrier EDI batch detects duplicates by stable key and reports "N duplicates skipped" rather than double-billing.

5. **Export honors the on-screen view and formatting.** CSV/print exports carry the current filters, column order, and the number/date/unit formatting below; a filtered export is labeled with its filter so it is never mistaken for the full set (ties to the active-filter indication in `data-tables`). — why: an unlabeled filtered export becomes a wrong decision downstream. — In practice: a filtered support-ticket export is stamped with its filter so a downstream reader never treats it as the whole queue.

---

## Data formatting & localization

Numbers need conventions beyond alignment (tabular figures live in `data-tables`). These four are lint rules, checkable like the type scale.

1. **Negative / credit money uses parentheses, not color or a bare minus:** `($4,180.00)`, never a red `-4,180`. — why: color-alone is barred (WCAG 1.4.1; `accessibility`), a leading minus is easy to miss in a scanning column, and parentheses are the accounting convention that survives grayscale print (see Print & document output below). — In practice: AR credit balances and write-offs render `(…)`, right-aligned with tabular figures.

2. **One currency + separator convention app-wide, resolved by locale.** Currency symbol, thousands separator, and 2-dp precision come from CLDR/ICU, not hand-formatting per screen. — why: inconsistent separators break the scan and the token discipline (Unicode CLDR / ICU).

3. **One date/time format app-wide, and always show the zone where sites differ.** A single format (e.g. `2026-07-21`, `14:05`); any cross-site time shows its zone/offset. — why: ambiguous `07/08` and zoneless times cause dispatch errors (CLDR; NN/g match-real-world). — In practice: a logistics board spanning depots labels every ETA with the depot-local zone.

4. **Canonical unit-of-measure display grammar.** Units render in one fixed grammar with pack/size context, never raw enum codes. — why: match real world (`intent-and-tasks`); consistency (P8). — In practice: an inventory grid shows units in one fixed grammar (e.g. `CS` / `EA` / `PL` with pack size), and a linter flags a red negative, an off-locale separator, a zoneless cross-site time, or a raw unit enum.

---

## Print & document output

Printed and exported documents — pick tickets, invoices, statements, manifests, labels — are first-class operator surfaces. Screen CSS is not print CSS.

1. **A dedicated print stylesheet strips chrome.** `@media print` removes nav/sidebar/toolbars and renders the document only. — why: screen chrome wastes paper and confuses hard copy (W3C CSS Paged Media; MDN `@media print`).

2. **Repeat table headers on every page and keep line-groups together.** Use `thead`/`tfoot` repetition and `break-inside: avoid` so a multi-page document carries column headers per page and never splits a line item across a page break. — why: a headerless continuation page is "mystery meat" on paper (`data-tables`; CSS Fragmentation Module).

3. **Grayscale legibility is a hard gate for operational documents.** Any document that gets printed and acted on must be fully legible in monochrome — every status carries icon/label/position, never color alone (reinforces the color-alone bar in `accessibility`). — why: operational and thermal printers are monochrome.

4. **Deterministic page breaks and page identity.** Every page shows document ID, "page N of M," and a print timestamp; breaks fall on logical boundaries (`break-before` / `break-after`), never mid-record. — why: paginated operational documents get physically separated in handling.

5. **Labels are a fixed-format surface, not reflowed HTML.** Case/asset/shipping labels render at fixed physical dimensions for the target label stock, high-contrast, with barcode/QR quiet zones preserved and human-readable text beneath the symbol. — why: scanners require quiet zones and a minimum bar width (GS1 General Specifications). — In practice: a shipping or asset label honors the barcode quiet zone or it won't scan at the point of handoff.

---

## Responsive & input modality

Enterprise apps run on back-office desktops, floor/field tablets (sometimes gloved), and handheld/phone apps. The same screens must degrade predictably across device classes rather than pretending a phone can host a 12-column grid.

1. **Three device classes, explicitly declared: desktop-pointer, tablet-touch, handheld.** Each screen declares which classes it supports; dense grids are desktop-pointer-primary and tablet-adaptive, not handheld. — why: a dense operator grid cannot honestly serve a phone; pretending it does is worse than scoping it out (`intent-and-tasks`).

2. **Breakpoints and density default per class.** A small fixed breakpoint set (`bp.sm` / `bp.md` / `bp.lg` / `bp.xl`) drives layout; touch classes default to the spacious row-height token (`table.row.height.lg`, see `data-tables`) and ≥44px effective targets. — why: touch/glove needs larger targets than the 24px WCAG minimum (`accessibility`; Fitts). — In practice: a gloved warehouse tablet defaults to spacious rows while the back-office desktop defaults to compact, resolving the row-height default tension by device class rather than guesswork.

3. **Pointer vs touch adapts behavior, not just size.** Hover-revealed affordances (row checkboxes, row-action reveal — see `data-tables`) must have a touch-equivalent that does not depend on hover; the keyboard grid model is desktop-primary. — why: hover does not exist on touch (NN/g; `navigation-and-ia`).

4. **Handheld surfaces are purpose-built, not shrunk grids.** Field and handheld flows are task-specific screens (scan, confirm, one decision) — not a responsive reflow of the desktop grid. — why: a dense operator grid and a one-handed field task are different jobs (`intent-and-tasks`). — In practice: a driver or field-tech app is built as scan-and-confirm screens, not a squeezed version of the dispatch grid.
