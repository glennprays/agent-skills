---
name: design-ui-first
description: Defines UI requirements, compares layout options, or audits existing screens before and alongside UI design or implementation. Use to lock business flows, shown data, input fields, UI states, and design-system/color consistency, prevent AI assumptions and UI slop, and hand off a clear UI contract to design or coding skills.
---

# Design UI First

This is a pre-design specification and audit skill, not a visual house style. It locks requirements, states, and existing visual-system constraints so companion UI skills (`tactile-design`, `unslop`, `impeccable`) or a coding agent can execute without guessing or introducing slop.

Use the user's language. Match the depth to the size of the change.

## 1. Choose the mode

| Mode | Use when | What you do |
|---|---|---|
| **Specify** (default) | New screen, feature, or redesign with a settled direction | Inspect code, tokens, and flows; run a tight discovery interview (2–3 grouped questions per round, max 2 rounds; assert inferable facts instead of asking); output a confirmed **Split-Concern UI Contract** + downstream handoff cue |
| **Explore** | Layout, information hierarchy, or interaction model is open | Run core `Specify` grounding first; research 2–4 real shipped-product references (or user screenshots); compare 2–3 lightweight layout/breadboard options using the same realistic dataset; recommend one and stop for user selection |
| **Audit** | Existing screens, code, live URLs, or screenshots | Inspect against three ordered layers — (1) functional/UX completeness (flows, fields, states, unbacked assumptions), (2) design-system & color consistency (token drift, component reuse), (3) visual/copy/motion AI-slop tells — and output a prioritized redline report without editing UI code unless asked |

## 2. Collaboration & write-safety

- Stop at the confirmed UI Contract, option comparison, or audit report by default. Do not write UI implementation code unless the user explicitly delegates implementation in the same turn.
- When composing with a visual-craft skill, that skill owns aesthetic craft while obeying this contract's locked behavior and tokens.
- **Adaptive persistence:** return specs and audits in chat by default. Naming a file path does not authorize a write. Write or update durable files (a feature UI spec doc or `DESIGN.md`) only when explicitly asked or for multi-screen/cross-session handoff.

## 3. Inspect before asking

- Read existing routes, components, CSS/theme/Tailwind tokens, `DESIGN.md`, sibling screens, screenshots, sample data, and product copy before asking the user anything.
- Separate **observed facts**, **user decisions**, **labeled testable assumptions**, and **open questions**. Never invent backend capabilities, metrics, testimonials, or unverified claims.

## 4. Core standards (fixed order)

1. **Business flow & domain objects first.** Lock user role, entry trigger, goal, preconditions, permissions, and exit outcome. Map domain objects, attributes, relationships, and actions (OOUX) and connect places, affordances, and transitions (Shape Up breadboarding) before choosing visual widgets. Load [requirements and business-flow guide](references/requirements-and-flows.md) in `Specify` and `Explore` modes.
2. **Shown data, input fields, and all 5 UI states.** Rank content into *immediate*, *supporting*, and *on-demand* tiers with realistic min/typical/max data ranges (no `Lorem ipsum` or fake `123,456` figures). For every input field, specify control type, required/conditional rules, format/limits, default, validation timing, error copy/placement, and value preservation on failure. Cover all 5 UI states (**Ideal, Empty, Loading, Partial, Error**) plus state transitions, responsive breakpoints, and keyboard/contrast accessibility.
3. **Visual & color consistency lock (no house style).** Lock the repository's existing semantic tokens, color roles, typography scale, spacing scale, icon set, and reusable components first, pointing to the authoritative repo token files or `DESIGN.md` rather than duplicating raw hex codes per screen. Only when no real visual identity exists, draft a 5-line **Product Direction** (`Product / Character / World / Moments / Signature`, adapted from `heydamir/unslop`, CC BY 4.0) without imposing fixed colors, fonts, or radii.
4. **Explicit "Do Not Invent" boundaries & anti-slop guardrails.** Name untouched surfaces, forbidden fabrications (fake metrics/proof, extra widgets/cards/badges, unapproved colors/gradients/glows), and check both options and existing UI against [the UI anti-slop & audit catalog](references/anti-slop-audit.md).

## 5. Deliver the split-concern output

Summarize the two layers plus the handoff cue. Templates, sizing rules, and a worked example live in the [output templates and handoff guide](references/output-contract.md).

- **Layer 1 — Feature/Screen UI Spec:** scenario & roles, breadboard flow & business rules, objects & shown-data priority with realistic dataset, input fields & validation table, 5 UI states & transitions, layout/option decision, explicit "Do Not Invent" exclusions, and acceptance criteria. Scale depth to change size (compact 5–8 bullets for small settled changes; full spec for forms, multi-step flows, or ambiguous work).
- **Layer 2 — Visual & Token Consistency Lock:** reference existing repo token files / `DESIGN.md` plus screen-specific color-role/accent budget and component-reuse rules (or the 5-line Product Direction if greenfield).
- **Downstream Handoff Cue:** a short, self-contained instruction block ready to pass to a companion UI skill or coding agent so it executes without loading `design-ui-first` or guessing requirements.

## 6. Self-check before handoff

- Every field has control type, requiredness, validation timing, error copy, and value persistence on failure.
- Every surface has all 5 UI states with transition paths.
- Every fact is sourced (code, user, or labeled assumption); no fabricated metrics, testimonials, or features.
- Every color, type, spacing, and radius resolves to a repo token or an approved Product Direction line.
- The handoff cue is copyable and self-contained: a reader with only the cue and the contract can act.

## Research & reference credits

- [Shape Up — Breadboarding (Ryan Singer)](https://basecamp.com/shapeup/1.3-chapter-04) — places, affordances, and functional connections before 2D layout.
- [Object-Oriented UX (OOUX / ORCA)](https://ooux.com/) — objects, relationships, calls to action, and attributes before screen design.
- [The UI Stack (Scott Hurff)](https://www.scotthurff.com/posts/why-your-user-interface-is-awkward-youre-ignoring-the-ui-stack/) — ideal, empty, error, partial, and loading states plus transitions.
- [unslop by Damir Sokolovsky (@heydamir)](https://github.com/heydamir/unslop) (CC BY 4.0) — 5-line Product Direction (`Product / Character / World / Moments / Signature`) and visual/copy/motion AI-slop redline catalog.
- [DESIGN.md (Google Labs)](https://github.com/google-labs-code/design.md) — persistent visual tokens paired with design rationale.
- [Impeccable (Paul Bakaus)](https://github.com/pbakaus/impeccable) — `shape` discovery interview cadence and anti-slop review posture.
- [NN/g — Design Systems 101](https://www.nngroup.com/articles/design-systems-101/) and [Principles of Visual Design](https://www.nngroup.com/articles/principles-visual-design/) — enforceable design-system standards, hierarchy, scale, and balance.
- [Figma — LLM Context Design](https://www.figma.com/resource-library/llm-context-design/) — structured token and component context for AI-consistent interfaces.
- [IIBA — Interface Validation Checklist](https://www.iiba.org/contentassets/a6cb1a7722ee49b6a14132964129bebd/interface-validation-checklist.pdf) — input field formats, defaults, validation rules, error handling, and alternate flows.
- [Anthropic — Improving Frontend Design Through Skills](https://claude.com/resources/articles/improving-frontend-design-through-skills) and [OpenAI — Designing Delightful Frontends](https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4) — replacing generic AI defaults with real content and deliberate references.
