---
name: design-ui-first
description: Defines UI requirements, explores divergent layouts, and shapes distinctive UX before implementation. Use to lock business flows, design tensions, information shape, shown data, input fields, UI states, and product-specific visual-token constraints, then hand off a clear UI contract to design or coding skills. Do not use for auditing existing screens or UI slop; route audit requests to ui-slop-audit.
---

# Design UI First

This is a pre-design UI specification, exploration, and UX-shaping skill — not a visual house style and not an audit checklist. It locks flows, states, the originality budget, and visual-system constraints so companion UI skills (`tactile-design`, `unslop`, `impeccable`) or coding agents build without guessing or converging on templates.

Use the user's language. Match the depth to the size of the change.

**Audit requests are out of scope.** If the user asks to audit, review, inspect, or redline an existing screen, component, URL, or screenshot — even if they name `design-ui-first` — do not run an audit here. Tell the user in one line that auditing lives in `ui-slop-audit` and you are switching to it, then load `ui-slop-audit` and run the request with it. This skill no longer contains an audit checklist, so do not improvise one.

## 1. Choose the mode

| Mode | Use when | What you do |
|---|---|---|
| **Specify** (default) | New screen, feature, or redesign with a settled direction | Inspect code, tokens, and flows; run a tight discovery interview (2–3 grouped questions per round, max 2 rounds; assert inferable defaults); output a confirmed **Split-Concern UI Contract** + handoff cue. Load [requirements-and-flows.md](references/requirements-and-flows.md) and [output-contract.md](references/output-contract.md) (plus [unique-ux-and-exploration.md](references/unique-ux-and-exploration.md) for novel UX or greenfield direction). |
| **Explore** | Layout, information shape, or interaction model is open | Run `Specify` grounding first; surface design tensions, trade-off principles, and the domain information shape; research 2–4 shipped references; compare 2–3 structurally divergent options sketched without a UI kit on the same realistic dataset; pass the 5-question distinctiveness gut-check; recommend one and stop for user selection. Load [requirements-and-flows.md](references/requirements-and-flows.md), [unique-ux-and-exploration.md](references/unique-ux-and-exploration.md), and [output-contract.md](references/output-contract.md). |

If neither mode fits because the request is an audit of existing UI, stop and use `ui-slop-audit` as instructed above. Surface includes AI generation, suggestions, or agentic actions? Also load [agentic-surfaces.md](references/agentic-surfaces.md).

## 2. Collaboration & write-safety

- Stop at the confirmed UI Contract or option comparison by default. Do not write UI implementation code unless the user explicitly delegates implementation in the same turn.
- When composing with a visual-craft skill, that skill owns aesthetic craft while obeying this contract's locked behavior and tokens.
- **Adaptive persistence:** return specs in chat by default. Naming a file path does not authorize a write. Write or update durable files (a feature UI spec doc or `DESIGN.md`) only when explicitly asked or for multi-screen/cross-session handoff.

## 3. Inspect before asking

- Read existing routes, components, CSS/theme/Tailwind tokens, `DESIGN.md`, sibling screens, screenshots, sample data, and product copy before asking the user anything.
- Separate **observed facts**, **user decisions**, **labeled testable assumptions**, and **open questions**. Never invent backend capabilities, metrics, testimonials, or unverified claims.
- Separate **safe assertable defaults** (observed in code or minor and reversible — assert and invite correction) from **never-decide-silently forks** (blast radius, preview vs. undo, billing/terms, permissions, AI disclosure) — stop and ask, or mark them as blocking open decisions.

## 4. Core standards (fixed order)

1. **Business flow, domain objects, surface archetype & design tensions first.** Lock the surface archetype (operational tool / marketing / docs / storefront / canvas), user role, entry trigger, goal, preconditions, permissions, and exit outcome. Map domain objects, attributes, relationships, and actions (OOUX) as a closed set and connect places, affordances, and transitions (Shape Up breadboarding) before choosing visual widgets. Distill 1–2 real design tensions and 2–3 concrete trade-off principles. Load [requirements and business-flow guide](references/requirements-and-flows.md) in `Specify` and `Explore` modes.
2. **Information shape, shown data, input fields & all 5 UI states.** Choose a domain-native information shape and spend the originality budget on 1–2 signature choices (conventional controls elsewhere). Rank content into *immediate*, *supporting*, and *on-demand* tiers with realistic min/typical/max data ranges (no `Lorem ipsum` or fake `123,456` figures), tagging every value `API/computed`, `user`, `static`, or `AI`. Lock the closed action/mode set. For every input field, specify control type, required/conditional rules, format/limits, default, validation timing, error copy/placement, and value preservation on failure. Cover all 5 UI states (**Ideal, Empty, Loading, Partial, Error**) plus state transitions, layout-stable regions, 44 px touch targets, ≥16 px inputs, responsive breakpoints, and keyboard/contrast accessibility.
3. **Product-specific visual & token lock (no house style, no borrowed templates).** Lock the repository's existing semantic tokens, color roles, typography scale, spacing scale, icon set, and reusable components first, pointing to the authoritative repo token files or `DESIGN.md` rather than duplicating raw hex codes per screen. Only when no real visual identity exists: **Variant B1** — hand a 5-line **Product Direction** (`Product / Character / World / Moments / Signature`, adapted from `heydamir/unslop`, CC BY 4.0) to a companion visual-craft skill; or **Variant B2** — author a concise, product-authored Google `DESIGN.md` (YAML tokens + rationale) for direct coding-agent handoff. Never clone a borrowed brand file. Lock icons to the repo's icon library and media to real or provided assets.
4. **Subtractive restraint & "Do Not Invent" boundaries.** *Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining.* No UI self-narration or triple restatement of the same metric or provenance. Unframed-by-default containers (bands, hairlines, plain rows; cards only for repeated discrete items, modals, or framed tools; never nested). Name untouched surfaces, the closed action/mode/tracking set, banned fabrications (fake metrics/proof, extra widgets/cards/badges, unrequested export buttons or analytics events, unapproved colors/gradients/glows), and avoid 3+ stacked template tells without product rationale.

## 5. Deliver the split-concern output

Summarize the two layers plus the handoff cue. Templates, sizing rules, and a worked example live in the [output templates and handoff guide](references/output-contract.md).

- **Layer 1 — Feature/Screen UI Spec:** scenario & roles, breadboard flow & business rules, objects & shown-data priority with realistic dataset, input fields & validation table, 5 UI states & transitions, layout/option decision, explicit "Do Not Invent" exclusions, and acceptance criteria. Scale depth to change size (compact 5–8 bullets for small settled changes; full spec for forms, multi-step flows, or ambiguous work).
- **Layer 2 — Visual & Token Consistency Lock:** reference existing repo token files / `DESIGN.md` plus screen-specific color-role/accent budget and component-reuse rules (or, if greenfield, Variant B1 Product Direction or Variant B2 product-authored `DESIGN.md`).
- **Downstream Handoff Cue:** a short, self-contained instruction block ready to pass to a companion UI skill or coding agent so it executes without loading `design-ui-first` or guessing requirements; it ends by asking the implementer to verify rendered desktop/mobile states and run `ui-slop-audit` on the built screen.

## 6. Self-check before handoff

- Surface archetype declared; closed action/mode set locked; every high-impact fork (blast radius, preview vs. undo, billing/terms, permissions, AI disclosure) either decided by the user or listed as a blocking open decision — never assumed silently.
- Every field validated and persisted on failure; all 5 UI states and their transitions specified.
- Every shown value tagged with its data source — zero fabricated metrics, copy, or claims.
- Tokens, Product Direction, or `DESIGN.md` locked, plus icon/media and container boundaries.
- The handoff cue is copyable and self-contained, and names rendered-state verification and the `ui-slop-audit` gate.

## Research & reference credits

- [Shape Up — Breadboarding (Ryan Singer)](https://basecamp.com/shapeup/1.3-chapter-04) — places, affordances, and functional connections before 2D layout.
- [Object-Oriented UX (OOUX / ORCA)](https://ooux.com/) — objects, relationships, calls to action, and attributes before screen design.
- [The UI Stack (Scott Hurff)](https://www.scotthurff.com/posts/why-your-user-interface-is-awkward-youre-ignoring-the-ui-stack/) — ideal, empty, error, partial, and loading states plus transitions.
- [unslop by Damir Sokolovsky (@heydamir)](https://github.com/heydamir/unslop) (CC BY 4.0) — 5-line Product Direction (`Product / Character / World / Moments / Signature`) and the subtractive rule against unnecessary secondary labels.
- [DESIGN.md (Google Labs)](https://github.com/google-labs-code/design.md) — persistent visual tokens paired with design rationale.
- [Impeccable (Paul Bakaus)](https://github.com/pbakaus/impeccable) — `shape` discovery interview cadence and anti-slop review posture.
- [NN/g — Design Systems 101](https://www.nngroup.com/articles/design-systems-101/), [Principles of Visual Design](https://www.nngroup.com/articles/principles-visual-design/), [Parallel & Iterative Design](https://www.nngroup.com/articles/parallel-iterative-design/), and [Consistency & Standards](https://www.nngroup.com/articles/consistency-and-standards/) — enforceable design-system standards, divergent option generation, and predictable controls.
- [IDEO — Design Thinking](https://designthinking.ideo.com/) — framing the problem through tensions before solutioning.
- [Karri Saarinen — Design for the AI Age](https://karrisaarinen.com/posts/design-for-the-ai-age/) — AI features belong inside the domain workbench, not a floating chat box.
- [Automattic Design System — Agentic Design Best Practices & Guardrails](https://system.automattic.design/ai/design-best-practices-for-agentic-experiences/) — 60-run A/B guardrails, closed-set minimal scope, and agentic UX contracts.
- [OpenAI — Frontend Prompt Instructions](https://developers.openai.com/api/docs/guides/frontend-prompt) — surface archetypes, unframed containers, media/icon rules, and layout stability.
- [Rauno Freiberg — Interaction Design](https://rauno.me/craft/interaction-design) — invisible interaction details and behavioral craft.
- [Figma — LLM Context Design](https://www.figma.com/resource-library/llm-context-design/) — structured token and component context for AI-consistent interfaces.
- [IIBA — Interface Validation Checklist](https://www.iiba.org/contentassets/a6cb1a7722ee49b6a14132964129bebd/interface_validation_checklist.pdf) — input field formats, defaults, validation rules, error handling, and alternate flows.
- [Anthropic — Improving Frontend Design Through Skills](https://claude.com/resources/articles/improving-frontend-design-through-skills) and [OpenAI — Designing Delightful Frontends](https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4) — replacing generic AI defaults with real content and deliberate references.
- [daily.dev — Slop Bench](https://daily.dev/blog/how-to-make-website-not-look-ai-generated/) and [Opus 5.6 follow-up](https://daily.dev/blog/best-anti-slop-skill-opus-5-6/) — empirical proof across 1,600 pages that product-authored `DESIGN.md` and concise subtractive rules outperform bloated skills.

