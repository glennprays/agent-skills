# Unique UX & Exploration

Loaded in `Explore` mode and whenever the work is novel or greenfield. Section 1–3 shape the problem before any sketch; Section 4 runs the parallel divergence; Section 5–7 keep the result distinctive without making it strange.

## 1. Surface Design Tensions & Trade-off Principles (before sketching)

Distill real user behavior, context constraints, messy data traits, and existing off-app workarounds into **1–2 Design Tensions** — a sentence of the form *"People want X, but won't do Y"*:

> People want confidence before committing to a rollback, but won't read 20 rows of telemetry to get it.

From each tension, derive **2–3 concrete Trade-off Principles** that will resolve real screen decisions:

> Show failure evidence inline before asking for a retry. Never hide the rollback trigger behind a confirmation wall.

A principle is concrete when it can settle an argument about a specific screen element. Ban generic virtues (*clean, modern, sleek, intuitive, user-friendly*) — they settle nothing.

## 2. Information Shape First — Anti-Template & Workbench Thinking

Choose the **information shape** that fits the user's mental model before picking widgets: *workbench, timeline, ledger, split list–detail inspector, triage queue, diff view, spatial canvas, progressive sheet*.

- **Surface archetype alignment.** An *operational/work tool* opens directly into the working surface — no marketing hero, no explanatory intro section, no card-wrapped welcome. A *marketing/landing* page earns its hero with a literal product, place, or offer H1; value props live in supporting copy, not in a headline stack.

Resist default templates. Never reach reflexively for a 3-card feature grid, a generic stat-banner dashboard, or a CRUD table when the task is temporal, comparative, or diagnostic:

| Task is… | Reach for… | Not… |
|---|---|---|
| Temporal / progressive | timeline, staged progression, burn-down strip | stat cards |
| Comparative | diff view, side-by-side cohorts, split inspector | single-column cards |
| Diagnostic / triage | triage queue, ranked ledger with inline evidence | generic dashboard |

**Unframed-by-default container discipline.** Default to full-width bands, hairlines, and plain rows separated by spacing. Use cards **only** for repeated discrete items, modals, or genuinely framed tools. Never nest cards inside cards, and never style entire page sections as floating cards — if everything is a card, nothing is.

**AI/agentic feature rule (Karri Saarinen's workbench principle):** do not default to a floating chat box or a `✨` button. Give AI capabilities structured form inside the domain workbench — a proposed-change panel beside the artifact it edits, with visible context, stated constraints, and human review/approval states. For full AI/agentic state, preview, confidence, and disclosure contracts, load [agentic-surfaces.md](agentic-surfaces.md).

## 3. Convention vs. Originality Budget

- **Spend predictability** on navigation, standard controls, form behavior, keyboard shortcuts, accessibility, and system feedback (Jakob's Law / NN/g Heuristic #4). Users should never have to learn how a button works here.
- **Spend the originality budget on 1–2 signature product choices** — the information shape, the primary interaction model, or one domain-grounded signature detail (an inline retry timeline, a columnar diff) that makes the product unmistakable and directly serves the core job. Everything else stays conventional so the signature reads as intentional, not as noise.

## 4. Reference Research & True Parallel Divergence (Explore Mode)

Run the `Specify` grounding in [requirements-and-flows.md](requirements-and-flows.md) first so every option uses the same real requirements and the same realistic dataset.

**References**

- Search by task and screen type across shipped products, product docs with screenshots, [Mobbin](https://mobbin.com/), [Landbook](https://land-book.com/), or adjacent real-world domains (an archive index, a dispatch board, a ledger).
- Inspect 2–4 references. For each, note the observed decisions, one thing worth adapting, and where it falls short for this product.
- Report access limits plainly ("paywalled; only the thumbnail was visible") rather than inferring the rest.

**Parallel divergence (NN/g Parallel Design)**

- Sketch **2 structurally different options**. Add a third only for a distinct structural tradeoff — never a restyling of Option A.
- Sketch **without a UI kit first**: plain boxes, ASCII, or Mermaid breadboards. A UI kit converges every option on the kit's own defaults before the structure is decided.
- Vary the **experience axis** between options:
  - *Direct / repeat-speed path* — the expert route with the fewest steps.
  - *Guided decision path* — the novice route that sequences the decision.
  - *Exploratory / comparative path* — the analyst route that exposes evidence side by side.
  - or genuinely different *information shapes* (an expandable triage table vs. a split list–timeline inspector).
- Sketch each option across the **full task flow** — `entry → decision → action → feedback → recovery` — using the **same realistic dataset**, including worst-case lengths.
- For each option specify: initial view, reading order, primary action placement, narrow-screen behavior, the signature UX decision, and its tradeoff/consequence.
- Recommend one direction grounded in the brief's primary job and **stop for user selection** unless implementation was explicitly delegated in the same turn.

## 5. The 5-Question Distinctiveness Gut-Check

Before recommending any distinctive choice, test it against five questions:

1. Is it rooted in a real user need, data shape, or product truth?
2. Does it help users understand, decide, or act faster or more accurately?
3. Does it hold up across the whole flow (empty, error, dense, mobile), not just one screenshot?
4. Can users still recognize familiar controls and predict what actions will do?
5. Would this idea still make sense stripped of visual styling?

If the answer is mostly no, it is visual novelty — cut it and simplify.

## 6. UX Craft & Subtractive Restraint (system-agnostic, no house style)

**Subtractive rule (highest empirical leverage):** *"Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining."* Cut eyebrow chips, kickers, redundant subtitles, nested cards, and decorative borders before adding anything.

- **No UI self-narration or triple restatement.** Never add in-app prose explaining what the screen, its controls, or its shortcuts do ("Use the filters below to narrow results"), and never restate the same metric, status, or provenance across multiple elements on one screen.
- **Media & icon discipline.** Use the repo's icon library only — no hand-coded SVG UI icons, no rounded text pills where a standard icon works, no decorative gradient or bokeh orbs, and no hand-coded SVG hero illustrations when real or provided media, or clean typography, fits.

**Cognitive-load discipline**

- Recognition over recall; chunking; sensible defaults.
- Progressive disclosure that never hides primary actions.
- Undo and recovery over irreversible traps.

**Optical & typographic craft**

- 45–75 characters reading measure for running text.
- A heading sits visually closer to its own content than to the previous section.
- Tabular figures for any numeric comparison.
- Hierarchy through spacing and contrast steps rather than weight-800 headings or a palette of competing colors.
- **Layout stability:** fixed or bounded dimensions for toolbars, buttons, tiles, and metric slots so loading text, hover labels, or dynamic data never shift surrounding elements.

**Behavioral & motion craft**

- Legible, immediate feedback on every action.
- Motion explains a state change or spatial continuity; nothing else earns it.
- Routine, frequent actions stay fast and quiet; exits are faster than entrances.
- A reduced-motion path is always specified.

## 7. Anti-Convergence Guardrails

- Never prescribe a borrowed brand template. Copying a Linear or Stripe `DESIGN.md` verbatim collapses every generated screen into one clone of that brand — empirical testing showed exactly this failure.
- Keep Layer 2 constraints concise and product-specific, so companion visual skills (`tactile-design`, `unslop`, `impeccable`) or coding agents have clear boundaries without collapsing into a rigid template. Constraints name roles and budgets, not fixed palettes.
