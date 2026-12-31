# Requirements & Flows

Loaded in `Specify` and `Explore` modes. Work top to bottom; each section feeds the next. Every row must trace to an **observed fact** (code, data, or copy you read), a **user decision**, or a **labeled assumption** — never to an invention.

## 1. Discovery interview cadence

1. **Inspect first.** Read repo routes, schemas, components, CSS/theme/Tailwind tokens, `DESIGN.md`, and screenshots before asking anything. Never ask what code already answers (a permission check in the router answers "who can open this screen"; the token file answers "what is the accent color").
2. **Ask 2–3 grouped, high-leverage questions per round. Maximum 2 rounds.** Assert the defaults you can infer ("I'll assume Admin-only, matching `requireRole('admin')` in `routes/billing.ts` — correct me if not") and invite correction.
3. **Skip straight to the contract** when the brief is already concrete. A settled brief with no gaps gets zero questions.

**Assertable defaults vs. never-decide-silently**

- *Assert and invite correction:* facts observed in code, tokens, or sibling screens (a `requireRole('admin')` guard, the existing accent token, a sibling dialog's radius) and minor reversible defaults (default sort order, empty-search hint, items per page).
- *Never decide silently — stop and ask, or flag as a blocking open decision, when unresolved:* destructive scope or blast radius, preview-before-apply vs. apply-and-undo, billing/commitment/auto-renewal terms, role/permission enforcement (UI-only vs. backend), real-time vs. manual refresh, pagination vs. infinite scroll, and AI disclosure/consent boundaries.

**Round 1 — purpose and truth**

- **Surface archetype** — declare it up front: *operational/work tool*, *marketing/landing*, *docs/editorial*, *storefront*, or *creative/canvas*. Operational tools open straight into dense, quiet working surfaces — never a marketing hero or card-wrapped explanatory sections.
- Who uses this (role), and what triggers them to open it (entry point, notification, schedule)?
- What is the primary job, and what does observable success look like (what changes, what can they do next)?
- Product-specific truth: what makes this flow *this* product's flow rather than a generic one?

**Round 2 — only for unresolved gaps**

- Business rules and permissions: who can see, edit, or approve what?
- Realistic data ranges: how few, how many, how long, how large?
- Which edge states are required (first use, zero results, partial data, offline)?
- Field validation rules and cross-field dependencies.
- Untouched boundaries: which surfaces, nav, or flows must not change?
- Platform, accessibility, and i18n constraints (RTL, text expansion, locale formats).

**Never ask** for raw CSS values or canned aesthetic labels ("minimal", "playful", "premium") during discovery. Those come from the repo's tokens or from the Product Direction exercise in Layer 2, not from the user's memory.

## 2. Objects before screens (OOUX)

List the domain objects the screen touches before choosing widgets.

| Object | Key attributes shown | Relationships | User actions | Role / permission rules |
|---|---|---|---|---|
| *Invoice* | number, total, due date, status | belongs to *Customer*; paid by *Payment method* | view, download, void | Admin: all; Viewer: read-only |
| *Payment method* | brand, last 4, expiry | belongs to *Customer*; funds *Autopay* | add, select, remove | Admin only |

Rules of thumb:

- Every noun on screen maps to a row. If a noun has no object, either add the object or remove the noun.
- Actions are verbs on objects. An action with no object is usually a navigation, not a domain action — label it as such.
- Permission rules name the enforced check (route guard, API policy, UI-only) so the spec never promises what the backend does not enforce.
- **Closed action & mode set.** Treat `User actions` plus the declared tabs, filters, modes, and select options as a **closed set**: the implementer must not invent unrequested modes, export buttons, secondary toggles, or analytics/tracking events. If a mode or action is not in this table or the Layer 1 contract, it does not ship.

## 3. Breadboard the flow (Shape Up)

Connect places and affordances before drawing 2D layout. Notation:

```
Place -> [Affordance] -> Destination / State change
```

Example:

```
Invoice list -> [Autopay: Off → turn on] -> Autopay setup modal
Autopay setup modal -> [Select saved card] -> Card selected (radio)
Autopay setup modal -> [Add new card] -> Card form (inline, replaces selector)
Autopay setup modal -> [Confirm] -> Loading (button disabled) -> Success toast -> Invoice list (Autopay: On)
Autopay setup modal -> [Cancel / Esc] -> Invoice list (no change)
```

Validate the journey end to end: every place is reachable, every affordance has a destination or state change, and every dead end has an exit. Mermaid `flowchart LR` is acceptable when the user prefers a diagram; plain text is the default because it survives copy-paste into any handoff.

## 4. Business rules

| Rule / Condition | Enforced (UI / Backend / Both) | Affected roles | Visible UI behavior | Conflict / failure recovery |
|---|---|---|---|---|
| Account suspended → autopay cannot be enabled | Both | Admin | Setup action disabled with reason tooltip; modal cannot open | Show suspension banner linking to billing contact |
| Autopay applies to future invoices only | Backend | Admin | Helper text under confirm: "Applies to invoices issued after enablement" | None needed; copy sets expectation |
| At least one valid payment method required | Backend | Admin | Confirm disabled until a card is selected or added | Inline error: "Select or add a card to continue" |

A rule with no enforcement column is a wish, not a rule. A UI-only enforcement must say so, because a knowledgeable user can bypass it.

## 5. Content priority and realistic data

Rank every element into three tiers before layout:

| Tier | Purpose | Typical placement |
|---|---|---|
| **Immediate** | The primary decision or action; what the user came for | Above the fold, first in reading order, largest visual weight |
| **Supporting** | Scannable evidence and context needed to make the decision | Same view, secondary weight |
| **On-demand** | Drill-down, history, help text, verbose detail | Drawer, tooltip, expandable, secondary tab |

**Realistic data envelope.** Specify the dataset the design must survive, not a happy path:

- **Minimum:** `0` items, `1` item, an empty optional field.
- **Typical:** what most users see most days.
- **Worst case:** a 140-character title, a multi-line address, a 7-digit amount in a narrow column, a missing optional field, RTL text, or a 40% longer German translation.

Prohibited filler: `Lorem ipsum`, `John Doe`, `Jane Smith`, `$123,456`, `Acme Corp`, `foo@bar.com`. If the real data is unknown, label sample values as assumptions and ask in Round 2. Sample values should look like they came from the product's actual database or from the user's own examples.

**Data-source & truth contract.** Tag every shown value with its source: `API / computed`, `user-entered`, `static copy`, or `AI / probabilistic`. Deterministic values — prices, counts, dates, inventory, status, permissions — never come from UI invention or model recall. Sample and demo fixtures are labeled **non-shipping** so they never leak into production copy.

## 6. Input fields and forms

For every field:

| Field & Visible Label | Control Type | Required / Conditional Rule | Format, Limits & Default | Validation Timing (blur / change / submit) | Error Copy & Placement | Persistence on Error / Back |
|---|---|---|---|---|---|---|
| Card number | Text input, numeric, auto-format `#### #### #### ####` | Required when "Add new card" selected | 13–19 digits; Luhn check; no default | On blur; re-check on submit | "Enter a valid card number." below field, `aria-describedby` linked | Preserved |
| Expiry | Two selects (month, year) | Required when adding a card | MM/YY; must be in the future | On change of year | "This card has expired." below the pair | Preserved |

Mechanics every form must specify:

- **Cross-field dependencies:** when one field's requiredness, visibility, or options depend on another, write the dependency as a rule ("Card number is hidden until 'Add new card' is chosen").
- **Submit in flight:** the submit button is disabled and labelled ("Enabling…") for the duration of the request; a second click does nothing; keyboard Enter does not resubmit. State the expected and maximum wait before the UI offers a cancel or a retry.
- **Keyboard order and focus restoration:** tab order follows visual order; on validation failure, focus moves to the first invalid field and the error summary (if present) receives focus first; after a modal closes, focus returns to the trigger.
- **Destructive actions:** confirm with a dialog that names the object and the consequence ("Delete API key `sk-live-…4f2a`? Requests using this key will fail immediately."). The confirm button carries the destructive verb and the destructive semantic color; Cancel is the default focused element. Never rely on `window.confirm`.

## 7. The 5 UI states and transitions

Every surface specifies all five. If a state cannot occur, say so explicitly ("Loading is instantaneous here because data ships with the page") — silence is what produces missing states.

| State | Variants to specify | Must include |
|---|---|---|
| **Ideal** | Data present, permissions satisfied | Realistic typical dataset; primary action enabled |
| **Empty** | First use vs. zero results vs. cleared by user | What the user sees, why it's empty in one sentence, and the next action (or an explicit statement that no action exists) |
| **Loading** | Initial, refresh, inline submit, background | Skeleton or spinner; which regions are interactive during load; specify **working vs. stuck** — the expected wait threshold, what appears past it, and cancel/retry behavior |
| **Partial** | Missing prerequisites, paginated or truncated lists, read-only or limited role, offline | What is shown, what is withheld and why, how to load more or regain access |
| **Error** | Inline field, form submit, API or network failure, permission denied | Plain-language cause, recovery action, preserved input |

Required transition paths to write down:

```
submit        -> loading (button disabled, inputs preserved) -> ideal (success feedback) | error (banner or inline, inputs preserved)
load          -> loading (skeleton) -> ideal | empty | partial | error (retry action)
clear filters -> empty (zero results) with "Clear search" affordance
role change   -> partial (read-only) with explanation and upgrade path if applicable
```

Never use optimistic success on irreversible or billing writes: the UI shows success only after the system confirms the write.

Also record: responsive breakpoints at which layout changes and what changes; keyboard reachability of every action; visible focus ring; 4.5:1 contrast for actionable text.

**Layout, touch, and accessibility floors**

- **Layout stability:** give spinners, dynamic labels, metric slots, and error regions stable min/max or grid-track sizing so a state change never shifts surrounding elements.
- **Touch & mobile floors:** 44×44 px touch targets; ≥16 px input font size (prevents mobile focus zoom); dialogs become bottom sheets on phones.
- **WCAG 2.2 floors:** 4.5:1 text contrast; 3:1 contrast for UI component boundaries; a visible focus ring on every interactive element.

For Explore mode, design tensions, information shapes, parallel divergence, and UX craft checks, load [unique-ux-and-exploration.md](unique-ux-and-exploration.md).

If the surface includes AI generation, suggestions, or agentic actions, also load [agentic-surfaces.md](agentic-surfaces.md).
