# Output Contract: Templates & Handoff Guide

The `design-ui-first` deliverable is a **Split-Concern UI Contract**: Layer 1 locks behavior, Layer 2 locks the visual system, and a handoff cue carries both to whoever executes. Return it in chat unless the user asked for a file or the work spans multiple screens or sessions.

## Sizing rule

| Size | When | Shape |
|---|---|---|
| **Compact Contract** | Small change, single modal or control, settled layout, no open questions | 5–8 focused bullets: Scenario, Flow/Rules, Fields/States, Token Lock, Do-Not-Invent, Handoff Cue |
| **Full Split-Concern UI Contract** | New screen, form-heavy workflow, multi-step flow, major redesign, or ambiguous requirements | Layer 1 + Layer 2 + Handoff Cue in full below |

When in doubt, start compact and expand only the sections the user's answers or the code make necessary. Padding a one-field dialog with a full object map is its own kind of slop.

## Template 1 — Layer 1: Feature/Screen UI Spec

```markdown
### Layer 1 — <Feature / Screen name> UI Spec

**1. Scenario, Roles & Outcome**
- User: <role>. Trigger: <how they arrive>. Goal: <job>.
- Surface archetype: <operational tool | marketing/landing | docs/editorial | storefront | creative/canvas>.
- Preconditions: <permissions, data, account state required>.
- Observable done state: <what changes on screen and in data; where the user lands next>.
- Source: <brief | route guard | user decision | ASSUMPTION: …>.
- Design tension & trade-off principles (Explore / ambiguous work): <1–2 tensions + 2–3 concrete principles>.

**2. Business Flow & Rules**
Breadboard:
<Place> -> [<Affordance>] -> <Destination / State change>
…

| Rule / Condition | Enforced | Roles | Visible UI behavior | Recovery |
|---|---|---|---|---|
| … | UI / Backend / Both | … | … | … |

**3. Objects, Shown Data & Sample Dataset**
| Object | Key attributes shown | Relationships | User actions | Role rules |
|---|---|---|---|---|

- Immediate: <elements>
- Supporting: <elements>
- On-demand: <elements>
- Data sources & truth boundary: <map each shown value to API/computed, user-entered, static copy, or AI/probabilistic; mark sample data non-shipping>.

Sample dataset — typical: <values>. Worst case: <long title, large figure, missing optional field, i18n length>. Minimum: <0 / 1 items>.

**4. Input Fields & Validation**
| Field & Visible Label | Control Type | Required / Conditional | Format, Limits & Default | Validation Timing | Error Copy & Placement | Persistence on Error / Back |
|---|---|---|---|---|---|---|
| … | … | … | … | … | … | … |

(Write `None — read-only surface` when there are no inputs.)
Submit in flight: <disabled state, label, max wait>. Focus management: <order, first-invalid, return-to-trigger>. Destructive confirm: <if any>.

**5. UI States & Transitions**
- Ideal: <…>
- Empty (first use / zero results / cleared): <…>
- Loading (initial / refresh / inline submit / background): <…>
- Partial (missing prerequisites / truncated / limited role / offline): <…>
- Error (inline field / submit / API / permission): <…>
- Transitions: submit -> loading -> ideal | error (inputs preserved); load -> loading -> ideal | empty | partial | error (retry).

**6. Layout & Responsive Direction**
- Structure: <composition>. Reading order: <…>. Primary action: <placement>.
- Narrow screens (<640 px): <what stacks, hides, or moves; 44×44 px touch targets, ≥16 px input text, dialogs as sheets>. Breakpoints: <…>.
- Keyboard & contrast: <focus order, visible ring, 4.5:1 text>.
- Container, stability & media lock: <unframed bands/rows by default; allowed card uses (no nested cards); stable dimensions across loading/error; icon library + real/provided media or none>.
- Information shape & originality budget: <domain shape + 1–2 signature choices; conventional controls elsewhere>.

**7. Explicit Boundaries ("Do Not Invent")**
- Untouched surfaces: <nav, sibling screens, settings pages that must not change>.
- Banned fabrications: <no new metrics, badges, testimonials, features, or claims beyond those listed>.
- Closed set (actions, modes, options): <exact allowed buttons, tabs, filters, select options — no unrequested modes, export buttons, or analytics/tracking events>.
- Copy & chrome bans: <no UI self-narration, no triple restatement of numbers/provenance, no eyebrow chips/kickers, no decorative SVGs/orbs>.
- Never-decide-silently escalations: <unresolved high-impact forks — preview vs. undo, blast radius, billing/terms, role enforcement — awaiting owner decision>.
- Open assumptions awaiting confirmation: <ASSUMPTION: … — confirm with <who>>.

**8. Acceptance Criteria**
- Given <state>, when <action>, then <observable result>.
- <checkable behavior: every field validates on blur; error text is announced; inputs persist after a failed submit; all 5 states are reachable in Storybook or test>.
```

When the surface includes AI or agentic behavior, append the **Agentic Surface Addendum** (§9) from [agentic-surfaces.md](agentic-surfaces.md) to this template.

## Template 2 — Layer 2: Visual & Token Consistency Lock

### Variant A — Existing design system (default when the repo has tokens, components, or `DESIGN.md`)

```markdown
### Layer 2 — Visual & Token Consistency Lock

**Authoritative sources**
- Tokens: `src/styles/tokens.css` (CSS custom properties), `tailwind.config.ts` (theme extension)
- Components: `src/components/ui/*` (Button, Input, Select, Dialog, Badge)
- Design rationale: `DESIGN.md` § Color, § Type

**Color roles & accent budget**
- Ground and surfaces: `--bg`, `--surface`, `--ink` for all chrome and body text.
- Accent `--accent` is reserved for: the primary action (Confirm), the selected card radio, and the enabled Autopay toggle. Not more than three roles on this screen.
- Status: `--danger` for destructive and error; `--success` for the enabled state. Never reuse `--accent` for success.
- Forbidden: raw hex, raw `px` outside token files, raw hex fallbacks inside `var(--token, #hex)`, inline gradients, glows, or any color not defined in `tokens.css`.

**Icons & media**
- Icons: reuse the repo's icon library only (`lucide-react`, `@heroicons/react`, or the project's own set) — no hand-coded SVG UI icons.
- Media: <list provided or real media assets> or `None` — no hand-drawn SVG hero art, no decorative gradient/bokeh orbs. Clean typography is the default when no real media exists.

**Reusable components**
- Use: `Dialog`, `Button` (variant `primary` / `ghost`), `RadioCard` if present, `Field` + `Input`, `Toast`.
- Justified extensions: <none | a `PaymentMethodPicker` composed from `RadioCard` — new composition, no new primitives>.

**Type, spacing, radius**
- Type scale: `--text-sm` body, `--text-base` dialog title, `--font-medium` emphasis; no weight above 600.
- Spacing: 4 px base; 24 px dialog padding; 16 px between fields; 8 px label-to-input.
- Radius: `--radius-md` for inputs and buttons; `--radius-lg` for the dialog. Match sibling dialogs.
- Guardrail: never substitute a borrowed brand template (such as a Linear or Stripe clone) for these product-specific tokens.
```

### Variant B — Greenfield (only when no real visual identity exists)

Two sub-variants. **B1** when a companion visual-craft skill (`tactile-design`, `unslop`, `impeccable`) will produce the exact tokens; **B2** when a coding agent implements directly or the user asks for a durable `DESIGN.md`. Never clone a borrowed brand template in either path.

#### Variant B1 — Handing off to a companion visual-craft skill

```markdown
### Layer 2 — Product Direction (greenfield)

Adapted from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (@heydamir), CC BY 4.0.

- **Product:** <what it is, in one sentence a user would recognise>.
- **Character:** <three adjectives grounded in the user's job — e.g. calm, exact, unhurried — not "modern" or "sleek">.
- **World:** <the setting the interface evokes — a ledger, a control room, a workshop — described in nouns, not colors>.
- **Moments:** <the one or two interactions that should feel distinctly good — the confirm that lands, the status that updates>.
- **Signature:** <the single recognizable detail only this product would have — a columnar total, a timeline tick, a specific empty state illustration style>.

**Minimal constraints to record in `DESIGN.md` (if the user asks for one)**
- One accent, used only for primary action and selection. Neutral ground for everything else.
- Semantic success, warning, and danger colors distinct from the accent.
- Density: <compact | comfortable>. Type intent: <humanist | grotesque | serif> without naming a specific font.
- Leave colors, typefaces, radii, and motion to the executing design skill.
- Guardrail: never substitute a borrowed brand template (such as a Linear or Stripe clone) for this Product Direction.
```

#### Variant B2 — Handing off directly to a coding agent, or writing a durable `DESIGN.md`

Write a concise, product-authored `DESIGN.md` in the [Google `DESIGN.md` format](https://github.com/google-labs-code/design.md): minimal YAML frontmatter tokens plus brief Markdown rationale. Author it from the Product Direction above and the product's own truth — never by cloning a borrowed brand file (a Linear or Stripe `DESIGN.md` collapses every screen into that brand).

```markdown
---
name: <product>
colors:
  bg: <hex>
  surface: <hex>
  ink: <hex>
  muted: <hex>
  accent: <hex>
  success: <hex>
  warning: <hex>
  danger: <hex>
typography:
  heading: <family>
  body: <family>
rounded: <px>
spacing: <base px>
components:
  button: <radius, weight, accent rule>
  input: <radius, focus ring rule>
  card: <when a card is allowed; otherwise "none — bands and rows">
---

# <product> — Design

## Overview
<two or three sentences: what the product is, who uses it, and the character the interface should have>

## Colors
<why this accent, what the neutrals are for, and where success/warning/danger are reserved>

## Typography
<why these families, the scale intent, tabular figures for numbers>

## Layout
<unframed bands and rows by default; density; stable dimensions; when a card is allowed>

## Do's and Don'ts
- Do <product-specific rule>
- Don't <product-specific ban — no nested cards, no decorative orbs, no borrowed brand template>
```

If `@google/design.md` is installed, or the user explicitly approves installing it, verify token references and WCAG contrast with `npx @google/design.md lint DESIGN.md` before coding. Never install packages unasked.

## Template 3 — Downstream Handoff Cues

Copy the relevant cue with the contract. The cue must make sense to a reader who has never loaded `design-ui-first`.

**To a companion UI/UX craft skill** (`tactile-design`, `unslop`, `impeccable`):

```
Apply your visual craft rules to the attached UI Contract. Layer 1 (Feature/Screen UI Spec) locks the flow, fields, validation, and all 5 UI states — do not add, remove, or reorder them. Its "Closed Set" and "Copy & chrome bans" lines are hard boundaries: no unrequested modes, export buttons, analytics/tracking events, UI self-narration, or nested cards. Layer 2 (Visual & Token Consistency Lock) defines the only colors, type, spacing, and components you may use — do not introduce new tokens, gradients, glows, badges, or claims. Improve hierarchy, rhythm, and polish within those bounds. If a requirement seems wrong, say so before changing it. After implementation, verify the rendered desktop and mobile states yourself, then run `ui-slop-audit` on the built screen/URL to verify states, tokens, rendered layout, and slop-free execution.
```

**To a coding / implementation agent (no visual skill):**

```
Implement the attached UI Contract exactly. Use only the components and tokens named in Layer 2 (`src/components/ui/*`, `src/styles/tokens.css`); do not add dependencies, colors, or new primitives without asking. Build every field in the Layer 1 table with its validation timing, error copy, and input persistence. Implement all 5 UI states and the listed transitions. Treat "Do Not Invent", the "Closed Set", and the "Copy & chrome bans" as hard boundaries: no unrequested modes, export buttons, analytics/tracking events, UI self-narration, or nested cards. Verify each Acceptance Criterion and report which you ran. After implementation, verify the rendered desktop and mobile states yourself, then run `ui-slop-audit` on the built screen/URL to verify states, tokens, rendered layout, and slop-free execution.
```

## Worked example — Invoice Autopay Setup (compact)

A demonstration of a small, settled change. Not a rigid template; the full contract expands each section.

> **Scenario.** Admin opens Invoice → "Autopay: Off" → chooses a saved card or adds one → confirms. Done when the invoice row shows "Autopay: On" and the next invoice is charged automatically. Disabled when the account is suspended (enforced in `routes/billing.ts`, shown as a tooltip on the disabled control). *(Source: brief + route guard.)*
>
> **Flow & rules.** `Invoice row -> [Autopay: Off] -> Setup dialog`; `Setup dialog -> [Select card | Add card] -> Card chosen`; `[Confirm] -> Submitting (button disabled) -> Toast "Autopay enabled" -> Invoice row (Autopay: On)`; `[Cancel | Esc] -> Invoice row (no change)`. Applies to future invoices only — stated in helper text under Confirm.
>
> **Fields.** Card: radio group of saved cards, required, default none. New card number (shown only when "Add card" chosen): digits, Luhn, validated on blur, "Enter a valid card number." below the field, preserved on failure. Expiry: MM/YY, must be future, "This card has expired."
>
> **States.** Ideal: two saved cards listed, Confirm enabled after selection. Empty (no saved cards): "No cards on file" + "Add a card" as the only action. Loading: saved cards skeleton; submit shows "Enabling…" with inputs preserved. Partial: suspended account — dialog cannot open, reason in tooltip. Error: API failure keeps the dialog open with a banner "Couldn't enable autopay. Try again." and the selected card intact.
>
> **Token lock.** `src/styles/tokens.css`: `--accent #1F4E5F` for the Confirm button and the selected radio only; `--danger #B8422E` for error text and the banner border; `--bg`/`--surface`/`--ink` for everything else. Reuse `Dialog`, `Button`, `RadioCard`, `Toast`. No new colors.
>
> **Do not invent.** No "recommended card" badge, no savings estimate, no change to the invoice list layout, no new typography.

**Handoff cue (to `tactile-design`):**

```
Design the Invoice Autopay Setup dialog per the attached contract. Accent #1F4E5F (token --accent) only on Confirm and the selected card; danger #B8422E only for errors. Keep both cards, the add-card path, the suspended-state tooltip, and all five states exactly as specified. Improve spacing, hierarchy, and the enabled-state moment within those bounds; add nothing else.
```
