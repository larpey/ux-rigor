# Design Tokens & System Structure

The visual language is *data-driven*, not eyeballed. No raw hex or pixel reaches a component; meaning — including the reserved **attention / needs-review** provenance status and the closed status vocabulary (provenance-and-status) — is encoded in semantic tokens the whole app themes against.

Token names below (`color.status.attention`, `space.300`, `table.row.height.sm`, and the rest) are **illustrative** — a coherent naming grammar and a set of example values to adapt, not a mandated dictionary.

1. **Structure tokens in exactly three tiers — primitive/option, semantic/alias, component — with references flowing only downward** (component → semantic → primitive). — why: options vs. decisions, built simple→complex; a strict reference direction makes tokens traceable and refactorable (Nathan Curtis / EightShapes). — In practice: all dense grids pull from one semantic set (`color.text.primary`, `color.bg.row-hover`, `space.inset.cell`), so a contrast tweak edits one primitive and flows everywhere.

2. **Components may only consume semantic (or their own component) tokens — never a primitive directly.** Primitives are an internal palette, not an API. — why: raw options must be applied through a role before use or theming breaks (Material 3; Curtis). — In practice: a dispatch-board row cell uses `color.status.critical`, never `color.red.600`.

3. **Name semantic tokens by role/function, never appearance** (`color.text.danger`, `color.bg.surface`, `color.border.strong` — not `color.red` or `color.gray-2`). — why: appearance names become lies when re-themed (Carbon; Polaris; Material 3). — In practice: the attention / needs-review signal is `color.status.attention` / `color.bg.status-attention.subtle`, not `color.amber` — so every provenance chip, aging badge, and exception flag reads the same role and the meaning is searchable and enforceable. The complete closed status set lives in provenance-and-status.

4. **Follow a fixed level-order naming grammar** — `[namespace]-[object]-[category]-[concept]-[property]-[variant]-[state]-[mode]` — and lint every token against it. Avoid homonyms; keep concepts homogeneous; prefer specificity (`color.bg.success`, not a bare `color.success`). — why: a consistent level order makes names parseable and machine-groupable; homonyms are a top pitfall; specificity enforces correct application (Curtis, Naming Tokens). — In practice: in a finance/AR domain full of overloaded words (account, entry, line, batch, item), disciplined concept grouping (`color.status.*` vs `color.data.*` for chart series) stops collisions as modules grow.

5. **Author every token per the W3C DTCG format** — mandatory `$value` and resolvable `$type`, names free of `$`/`.`/`{`/`}`, `$description` for intent — stored as spec-compliant `.tokens.json`. — why: DTCG makes `$value` mandatory and type non-inferable, keeping the file portable across Figma / Style Dictionary / build tooling (W3C DTCG). — In practice: one file generates the framework theme vars; `$description` carries the "a human is needed" rationale so the attention token is self-documenting.

6. **Theme light/dark (and any brand) by re-aliasing the semantic tier onto different primitives; primitive values and component tokens stay identical across modes.** — why: Carbon ships one semantic set across four themes by swapping underlying values; theming must be a data swap, not a code fork (Carbon; DTCG aliases). — In practice: a low-light operations dark theme and a back-office light theme run the same components; only the semantic→primitive map differs, so `color.bg.surface` and the attention token both re-point with no per-screen conditional CSS.

7. **Build spacing on a single 4px base exposed as a discrete scale; use spacing tokens for every margin/padding/gap. Constrain radius to a small discrete scale. Model elevation as semantic shadow tokens tied to a layering order.** — why: a 4px grid enforces vertical rhythm and prevents 13/17px drift; a limited radius scale keeps components coherent; the DTCG composite shadow type keeps stacking consistent and themeable in dark mode (Polaris; Curtis; DTCG; Material 3; Carbon). — In practice, an illustrative spacing scale to adapt:

   | Token | px |
   |---|---:|
   | `space.050` | 2 |
   | `space.100` | 4 |
   | `space.150` | 6 |
   | `space.200` | 8 |
   | `space.300` | 12 |
   | `space.400` | 16 |
   | `space.600` | 24 |
   | `space.800` | 32 |

   A "compact mode" is a one-line scale swap, not hand-editing every table. Radius stays mostly `radius.sm` on chips, inputs, and cells for a crisp grid; `elevation.100/200/300` tokens paired with layer-background tokens keep sticky headers, frozen columns, popovers, and modals legible on both surfaces.

8. **Pair every foreground role with the surface it sits on via `on-` tokens** (`color.text.on-brand`, `color.text.on-status-attention`) so contrast is guaranteed by the pairing. — why: Material 3's role system bakes accessibility into the token structure. — In practice: `color.text.on-status-attention` is defined alongside the attention background so badges never render low-contrast text when a clerk scans an AR aging list for the one row needing a human.

9. **Namespace every token with a short system prefix** (e.g. `app-` / `--app-color-…`). — why: guarantees uniqueness and safe coexistence with headless component libraries' CSS vars in the same DOM (Polaris `--p-`; Curtis namespace level). — In practice: with a component stack (React plus one or more headless UI libraries) all emitting CSS vars, a system prefix keeps theming deterministic.

10. **Deprecate tokens with the DTCG `$deprecated` flag through a migration window; never hard-delete a live token; promote a token to global only after 3+ components share it (rule of three).** — why: deleting a referenced token breaks alias chains and silently changes output; speculative globalization pollutes the namespace (DTCG `$deprecated`; Curtis). — In practice: a support-tooling badge color stays component-local until other modules need it too; a retired status color is marked `$deprecated` with a pointer to the new provenance token so screens migrate without any operator seeing a broken needs-review signal mid-shift.

---

**Related references:** provenance-and-status (the closed status vocabulary and the machine-detectable triggers that earn the reserved attention / needs-review status), visual-hierarchy (text-color tiers, the modular type scale, and how emphasis is spent), data-tables (row-height tokens and the density scale), motion (duration tokens), accessibility (the contrast gate that `on-` token pairings satisfy).
