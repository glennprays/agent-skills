# UX Critique & Report Contract

Loaded on every audit. Layer A is checked first and reported first; a screen with a broken flow is not rescued by clean tokens, and a screen with clean tokens is not rescued by a tidy slop catalog.

## Layer A — Functional, Flow, Cognitive-Load, Deceptive-Pattern & Assumption Gaps (check first; P0/P1)

**Primary action & hierarchy**

- Unclear or competing filled primaries; more than one filled button with equal weight on the same view.
- Destructive actions styled as primary; a delete that looks like the default next step.
- Secondary chrome (banners, promos, navigation) dominating the primary task.

**Missing UI states** — only the Ideal state exists:

- Missing **Empty** (first use, zero results, cleared by the user), **Loading** (initial, submit), **Partial** (truncated list, limited role, missing prerequisite), or **Error** recovery.
- Silent failures: a `fetch` with no loading, error, or empty handling; a submit button that never changes state.

**Broken form & data mechanics**

- Unmarked required fields; missing `<label>`, `inputMode`, or `autoComplete`.
- Missing validation or vague errors ("Something went wrong") that do not name the field or the fix.
- Inputs wiped on failure; no in-flight double-submit guard; no focus restoration after a modal closes or a validation fails.
- Raw sensitive data held in client state (for example a PAN kept in React state after submit).
- No `<form>` element, so Enter does not submit.

**Ungrounded AI assumptions & fabricated content**

- Invented backend capabilities (a "Export to PDF" button with no route behind it).
- Unsourced social proof (`Trusted by 10,000+ teams`), fabricated stats or charts.
- CTA text mismatched to its actual destination; placeholder filler shipped to the UI.

**Deceptive / dark interaction patterns (CHI 2026)**

- Business-goal coercion that obscures the user's choice; asymmetric decline/cancel styling (the cancel link is low-contrast and two steps away).
- Hidden price, terms, or consequences before commitment.
- Missing confirmation on irreversible destructive actions.

**Permission & role leakage**

- Controls exposed to roles that cannot execute them; hidden restrictions with no explanation.

**Responsive & WCAG 2.2 accessibility gaps**

- Hover-only critical actions; broken mobile reflow or horizontal overflow.
- Clickable `div`s instead of `<button>`/`<a>`; skipped heading levels; missing focus rings.
- Contrast below 4.5:1 (3:1 for large text and UI components); undersized targets (<24×24 CSS px).

## Channel 3 — Cognitive-Load & Heuristic Critique Checklist

Map NN/g's 10 Usability Heuristics to concrete questions about this screen:

| # | Heuristic | Ask |
|---|---|---|
| 1 | Visibility of system status | Is every wait, submit, and background update visibly communicated? |
| 2 | Match between system and real world | Does the copy use the user's domain words, or internal jargon and code names? |
| 3 | User control and freedom | Can the user undo, back out, or cancel every committed action? |
| 4 | Consistency and standards | Do controls behave like the platform and sibling screens? |
| 5 | Error prevention | Are destructive or irreversible actions guarded before they happen? |
| 6 | Recognition rather than recall | Are options visible, or must the user remember values from a previous step? |
| 7 | Flexibility and efficiency of use | Are there sensible defaults and shortcuts for repeat users? |
| 8 | Aesthetic and minimalist design | Is every element earning its place, or is signal drowned in noise? |
| 9 | Help users recognize, diagnose, and recover from errors | Do errors say what happened and how to fix it, in plain language? |
| 10 | Help and documentation | Is contextual help available where the user will actually need it? |

Cognitive-load triggers to flag:

- Forced memory across steps (a code shown on one screen and required on the next).
- Unchunked choice overload (more than ~7 peer options with no grouping or search).
- Internal jargon in user-facing copy.
- Unclear consequences before commit (what happens to my data if I click this?).
- Distracting promos or banners competing with the task.
- Unnecessary secondary descriptions duplicating what the layout already communicates.

## Anthropic 4-Axis Qualitative Rubric

No arbitrary 0–100 numeric score. Grade each axis `Strong / Adequate / Weak` with a one-line evidence justification.

- **Functionality:** can the user tell where they are, what matters, what to do next, what will happen, and how to recover?
- **Craft:** technical fundamentals — type hierarchy, spacing and heading rhythm, contrast, semantics, responsive and keyboard behavior.
- **Design Quality:** a coherent visual system where color, type, spacing, and components belong to one product rather than pasted fragments.
- **Originality / Specificity:** deliberate product-grounded choices versus interchangeable template defaults and stacked slop tells.

## Severity Calibration & Verdict Tiers

| Severity | Definition |
|---|---|
| **P0 Blocker** | Broken flow, data loss or silent payment failure, security/PCI leak, fabricated claim, deceptive trap, critical a11y blocker |
| **P1 Consistency, Missing State, or UX Gap** | Missing UI Stack state, token/color drift, validation/label/focus gap, cognitive-load blocker, competing primaries |
| **P2 Slop or Polish** | Visual/copy/motion tells, slop clusters, spacing and type rhythm refinements |

| Verdict | When | Recommended next step |
|---|---|---|
| **Heavy issues** | Any P0, or multiple cross-layer P1s | Full UI Contract via `design-ui-first`, then a redesign handoff |
| **Light issues** | P1s confined to one layer, or P2s only | Targeted fix list preserving the current layout and palette |
| **Clean** | No P0/P1; at most isolated, intentional tells | State it plainly; offer at most 2–3 optional refinements |

## Audit Report Template

Fixed heading order. Write `None found` under any empty heading rather than dropping it.

```markdown
## Verdict & Scope
- Verdict: <Heavy issues | Light issues | Clean>
- Scope: <files, URLs, or screenshots audited; viewports>
- Channels Run: <1 (Source) | 2 (Rendered) | 3 (Critique)>
- Channels Not Run: <channel + reason, or None>
- Audit posture: <independent | self-audit — <limitation>>

## 4-Axis Snapshot & Slop Cluster Summary
| Axis | Grade | Evidence |
|---|---|---|
| Functionality | <Strong/Adequate/Weak> | <one line> |
| Craft | <Strong/Adequate/Weak> | <one line> |
| Design Quality | <Strong/Adequate/Weak> | <one line> |
| Originality / Specificity | <Strong/Adequate/Weak> | <one line> |

Stacked tells: <count> across eras <1/2/3>. Clusters: <name each cluster and its era, or None>.

## P0/P1 Functional, Flow, Cognitive-Load & Assumption Findings
- **<P0|P1> — <location>** (*<Source|Rendered|Critique> · <Observed|Hypothesis>*) — <issue & heuristic/tell>. Fix: <concrete change>.

## P1/P2 Design-System & Color Consistency Findings
- **<P1|P2> — <location>** (*<Source|Rendered|Critique> · <Observed|Hypothesis>*) — <issue & heuristic/tell>. Fix: <concrete change>.

## P2/P3 Visual, Copy & Motion Slop Findings
- **<P2|P3> — <location>** (*<Source|Rendered|Critique> · <Observed|Hypothesis>*) — <issue & heuristic/tell>. Fix: <concrete change>.

## Unverified Claims / Questions for Owner
- <claim or behavior no channel could confirm; who can answer>

## Prioritized Handoff Checklist for Companion UI Skill / Implementer
1. <highest-severity fix first; each item executable without re-reading the audit>
```

Finding format: `- **<P0|P1|P2> — <location>** (*<Source|Rendered|Critique> · <Observed|Hypothesis>*) — <issue & heuristic/tell>. Fix: <concrete change>.`
