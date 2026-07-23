# Provenance, Semantic Status Color & the Review Queue

This reference closes the most load-bearing concept in ux-rigor: **provenance is a first-class UI state**, and the single reserved **attention / needs-review** status color is the machine-detectable signal that a human is needed. Its scarcity is protected two ways — a **closed status-color vocabulary** and a **closed, machine-detectable trigger set** — so "is this cell needs-review?" is always a pass/fail computation, never a judgment call.

The two halves of this reference are one loop. The **needs-review state generates work items**; the **review queue is the inbox that collects those items, clears them, and heals the source record** so the flag disappears at its origin. A high-integrity data app that adopts this pattern gains a reliable answer to the operator's real question: *can I trust this number, or does a human have to look at it first?*

> **Token names below are illustrative.** `color.status.attention`, `table.row.height.sm`, `space.300`, `motion.moderate-02`, and the threshold/TTL defaults are examples to adapt to your own token system — the *structure* (a closed role set, a closed trigger set, config-driven thresholds) is the mandate, not the specific names or values.

---

## Provenance & semantic status color

**1. Provenance resolves to exactly three states — verified / needs-review / error.** Every value the operator relies on is in one:
- **Verified** — a trusted source produced it and no needs-review trigger fired. Rendered neutral (no signal ink).
- **Needs-review (attention)** — one or more triggers fired (rule 3). Rendered `color.status.attention` dot + review glyph + label; the save is allowed and the record is routed to the review queue (below).
- **Error** — the pipeline could not produce a value at all (sync/parse/compute failed). Rendered `color.status.critical`; the value is absent or last-known-with-error, and it blocks dependent commits.

— why: provenance is a first-class UI state (P4); design all states (Refactoring UI). *This supersedes any separate "stale" hue: provenance-staleness is a trigger of needs-review (rule 3.2), not its own color. Concurrency-staleness — the record changed under you — is a different state entirely (enterprise-patterns).*

**2. Exactly five status roles exist app-wide. Any status color not in this table is a review defect.**

| Role | Token | Hue family (illustrative) | Means | Allowed on | Never on |
|---|---|---|---|---|---|
| Neutral / default | `color.status.neutral` | monochrome | no special state | every resting row, label, chrome | to imply success, error, or attention |
| Success | `color.status.success` | green | verified, paid, complete, in good standing | status dots/pills, save-confirm flash | chrome/branding; as generic "info" |
| Critical | `color.status.critical` | red | hard error, failed transmission, blocked/over-limit, void, severely overdue | error banners, blocking validation, void/failed states | reversible/routine warnings; decoration |
| Attention (needs-review) | `color.status.attention` | warm (e.g. amber) | provenance only: a human is needed (rule 3) | provenance chips, needs-review cells, review-queue badges | chrome, branding, hover, charts, primary actions, generic warnings, any non-provenance meaning |
| Info | `color.status.info` | muted accent (e.g. slate-blue) | non-urgent notable state: on hold, backorder, in progress | on-hold / backorder / in-progress pills | to signal a problem or a success |

— why: a semantic color budget is only real if it is enumerated and closed (P3; WCAG 1.4.1; Refactoring UI). Note: the **saturated action accent** (primary buttons, selection, focus ring — see visual-hierarchy and accessibility) may draw from the same hue family as `color.status.info` but is an **action** role, not a status; it never carries status meaning.

**3. A value earns `color.status.attention` (needs-review) if and only if at least one of these machine-detectable triggers is true. If none is true, needs-review is forbidden.**

| # | Trigger | Fires when | Policy token / default |
|---|---|---|---|
| 1 | Low confidence | any AI/auto-derived value's confidence < threshold | `provenance.confidence.min` (default 0.85) |
| 2 | Stale source | source record's age > its staleness TTL | `provenance.ttl.<source>` (e.g. quoted price 24h; imported address 30d) |
| 3 | Exception-flagged | a business rule routed the record for human exception handling | rule emits `needs_human=true` |
| 4 | Human-overridden | a machine-sourced value was edited by a human and not yet re-verified | `provenance.override.unverified=true` |

— why: a load-bearing signal must be operationalized as a testable predicate, not a taste call — "is this needs-review?" is `any(triggers)` evaluated against stored thresholds (P4). The thresholds are config tokens with defaults, so review can pass/fail them and CI can assert them. — In practice: a healthcare records tool marks a lab value needs-review when an OCR import scores 0.79 confidence, when a demographics record is older than its 30-day TTL, when a coding rule flags a chart for human review, or when a clinician overrode a machine-suggested code and has not re-signed it; a clean, fresh, high-confidence, un-overridden value never turns.

**4. Map every domain state to the closed roles explicitly — never invent an ad-hoc hue.** Enumerate your domain's states once and assign each to exactly one of the five roles. Severity *within* a role comes from weight and position, not from new colors (see visual-hierarchy). — why: an unenumerated domain state silently invites an ad-hoc hue, breaking the closed-vocabulary guarantee; an explicit one-to-one mapping keeps the color budget testable (P3; WCAG 1.4.1; Refactoring UI). — In practice, a finance / AR-ops board: current and recently-due balances → neutral (severity by weight); severely overdue → critical; on credit hold or in a payment plan → info; a disputed balance a human must resolve → attention; paid in full → success. The same five roles carry a support-ticketing board (open → neutral, breached SLA → critical, on-hold-for-customer → info, flagged-for-supervisor → attention, resolved → success).

**5. A record leaves the needs-review state only when the triggering condition is resolved or a human clears it in the review queue.** Re-sync inside TTL, a recomputed confidence above threshold, an exception cleared, or a human confirmation removes the flag; clearing is recorded (who/when) per data-tables and heals the source record per the review queue (rule 3 below). — why: a signal that can be silently dropped is not trustworthy (P4).

---

## The review queue (work inbox)

The needs-review state generates work items, and async operations generate failures (see states-and-feedback). The review queue is the single surface that collects and clears them, so nothing the system flags is ever lost. Every item cleared here writes back to its source record, closing the loop opened by the trigger set above.

**1. One persistent review queue aggregates every needs-review item app-wide.** All needs-review records (low-confidence matches, stale-past-TTL values, import quarantines, exception-flagged records) plus failed async transmissions surface in one inbox, reachable from a global badge and filtered per role (see enterprise-patterns). — why: work items with no home are silently lost (Nielsen #1). — In practice: on a logistics dispatch platform, a dispatcher, a billing clerk, and a warehouse lead each open the same queue scoped to their role, so a stale rate quote, a disputed invoice, and an unmatched inbound each land with the person who can clear it.

**2. The global badge count reflects only unresolved needs-review items + failures, prioritized (critical/failed first, then aging attention), and clears as items resolve.** No marketing, no "unread" inflation. — why: notification inflation trains dismissal (NN/g).

**3. Each item follows a defined lifecycle: enter → triage → clear.** An item records how it entered (import, sync fail, low-confidence match, TTL expiry), supports acknowledge / resolve / reassign, and on clear removes the needs-review flag on the SOURCE record (provenance rule 5 above) with who/when recorded. — why: an unclearable queue, or a clear that doesn't heal the source, is a broken loop.

**4. Failed transmissions persist until acted on — never auto-fade.** Sync/integration failures live as a queue item and an inline badge on the affected record (see states-and-feedback), not a few-second toast. — why: a faded failure is lost work — an unshipped order, an unsent claim, a dropped posting (NN/g).
