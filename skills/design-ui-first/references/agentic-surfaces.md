# Agentic Surfaces

Load **only** when the requested surface includes AI generation, suggestions, rankings, copilots, or agentic actions. Skip completely for standard deterministic UIs — the rules below add no value to a form, a table, or a settings page and should never be loaded for them.

This reference extends the 5 UI states in [requirements-and-flows.md](requirements-and-flows.md) §7 and the AI/agentic feature rule in [unique-ux-and-exploration.md](unique-ux-and-exploration.md) §2. Everything here is a specification the implementer must receive; nothing is implementation advice for this skill to execute.

## 1. Structured input and entry point

- **Prefer structured input over a bare prompt box.** Offer presets, pickers, structured options, and a small number of explicit parameters before a free-text field. Users should not have to articulate what a picker can show them; a prompt-only entry point taxes every user for the sake of a power-user few.
- **Place the entry point inside the domain workbench**, beside the artifact it acts on, with the surrounding context visible — never a floating chat bubble or a generic corner `✨` button detached from the work (Karri Saarinen's workbench principle).
- **State capabilities and limits at first use**, once, in the language of the job ("Drafts a reply from the last 3 orders; does not issue refunds") — not in a generic onboarding tour.
- A free-text prompt may exist alongside structured controls, but it is never the only way to reach the capability.

## 2. Action risk, non-executing previews, and side-effect disclosure

- **Lock the confirmation model explicitly.** Choose and write down either *before/after preview then confirm* or *apply-and-undo*. Never let the implementer pick silently. Use preview-then-confirm when the action is costly, external, irreversible, or touches many records; apply-and-undo is acceptable only for low-stakes, fully reversible creation.
- **A preview never executes what it previews.** It runs on a separate read-only plan path: no emails sent, no charges, no writes, no state changes. If a preview needs live data, it reads; it never commits.
- **Scale the preview to the blast radius.** Name the number of affected records, users, or variations ("Applies to 412 SKUs") and show representative examples plus the full list on demand. A one-line summary hiding a 10,000-row change is a defect.
- **Disclose side effects at confirm time**, not after: "This also emails the customer." List every external effect the confirm will trigger; a side effect first discovered in a follow-up notification is a bug.
- **Low-stakes reversible creation** (a draft, a suggestion, a new editable record) may apply directly as a draft without a heavy confirmation, provided the undo path is visible in the same view.

## 3. Required agentic states (extending the 5 UI states)

Specify each of these with the same fidelity as the Ideal state.

- **"I can't" / insufficient-input state.** When the model cannot act because input, permissions, or data are missing, name the specific blocker and the next step ("No order is selected — choose an order to draft a reply"). Never a bare "Something went wrong" for a condition the UI could have explained.
- **Working vs. stuck waiting state.** Distinguish active progress (streaming tokens, a step counter, a checklist of steps completing) from stalled execution. State the expected wait threshold for the task type and what the UI shows past it ("Still working — this usually takes under 10 s" with a retry or cancel). Always provide a keyboard-reachable cancel/interrupt; a streaming response with no stop control is a trap.
- **Honest degradation.** When a deterministic fallback renders instead of model output (template reply, rule-based ranking, cached suggestion), make that visible in the UI and **never** label deterministic fallback output as AI. The user must be able to tell which text the model wrote and which the system did.
- **Regenerate vs. edit-in-place — decide per output type.**
  - *Structured records* (a field value, a classification, a status): edit in place with a scoped selection; no full regenerate.
  - *Images, long prose, or layouts*: offer full **Regenerate** that carries the prior prompt and history forward, with an explicit overwrite warning when the previous output will be replaced. Keep the previous version reachable until the new one is accepted.
  - Never offer regenerate as the only correction path for a one-word fix, and never offer in-place editing that silently diverges from the model's reasoning trace.

## 4. Structural confidence, provenance, and scoped disclosure

- **Confidence is structural, not cosmetic.** High-stakes probabilistic output (a refund decision, a classification that triggers an action) carries a *structural* difference — a distinct region, a required human confirmation step, or a different control state — not a tooltip or a color alone. Provide a distinct **unknown / low-confidence** state that routes to human review rather than being rendered as a weaker version of the confident state.
- **Provenance once, at the container level.** State source data, assumptions, and editable parameters once where the reasoning matters — at the top of the proposal panel or in an expandable "How this was generated" region. Never repeat "based on what you told us" on every element; repeating provenance is the triple-restatement anti-pattern.
- **Scoped AI disclosure.** Label actual AI-generated output plainly at display time, and carry that provenance with the content if it is published or sent externally (a reply email notes it was drafted with AI when the product's policy requires it). Never tag deterministic parts of the screen as AI.
- **Deterministic truth rule.** Prices, counts, inventory, dates, permissions, and order status come from the data layer — never from model recall. If a generated summary includes such a value, the UI renders the value from the API and treats the model's phrasing as text only.

## 5. Verification, audit trail, and streaming accessibility

- **Report success only after verifying real system state changed.** Read back the record, the sent message, or the created object; never trust the model's self-report ("I've sent the email") as a success signal.
- **Record every agent write in an audit entry** distinguishable from user actions: what changed, when, which data was touched, and a direct recovery or undo link. The user must be able to answer "what did the AI do here?" without leaving the surface.
- **Request granular consent at the moment data moves or triggers external effects** — when the action sends, publishes, charges, or shares — not bundled into a blanket first-run agreement.
- **Streaming accessibility.**
  - Use a polite `aria-live="polite"` region for progress updates; announce completion once, not token by token. Keep token-level text out of live regions.
  - On completion, move focus only when the user has nothing else in flight and the result is the new primary content; otherwise leave focus and announce the result.
  - The interrupt/stop control is in the tab order and operable by keyboard at all times while streaming.
  - A persistent copilot or assistant panel has a landmark role (`complementary` or `region` with an accessible name), a heading, and a dismissal path that returns focus to the invoking control.

## 6. Copyable Layer-1 agentic surface addendum

Append these bullets to Layer 1 (Template 1 in [output-contract.md](output-contract.md)) when the surface is agentic. Replace the angle-bracket text; delete nothing.

```markdown
**9. Agentic Surface Addendum**
- Entry & structured input: <in-workbench entry location; presets/pickers offered; free-text role; capabilities and limits stated at first use>.
- Confirmation model: <preview-then-confirm | apply-and-undo — and why>. Preview is read-only: <what it reads, what it never does>. Blast radius: <affected records/users/variations shown how>. Side effects disclosed at confirm: <emails, charges, writes>.
- Agentic states: "I can't" (<blocker + next step>); working vs. stuck (<expected wait, past-threshold UI, keyboard cancel>); honest degradation (<deterministic fallback, labeled, never marked AI>); regenerate vs. edit-in-place per output (<per type>).
- Confidence, provenance & disclosure: <structural high-stakes difference; unknown/low-confidence route to review>; provenance stated once at <container>; AI-labeled outputs: <which>; deterministic-truth fields rendered from API: <prices, counts, dates…>.
- Verified writes, consent & audit: success confirmed by <read-back>; audit entry records <what/when/data + undo link>; consent requested at <moment>.
- Streaming accessibility: <aria-live politeness, completion announcement, focus on arrival, keyboard interrupt, panel landmark + dismissal>.
```
