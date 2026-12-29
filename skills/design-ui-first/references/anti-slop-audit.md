# Anti-Slop & Audit Catalog

Loaded in `Audit` mode and for the pre-handoff self-check in `Specify` and `Explore` modes.

*Visual AI-slop categories and the 5-line Product Direction check are adapted from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (@heydamir), licensed under CC BY 4.0.*

Every visual tell below is a **contextual editorial signal, not an absolute ban**. Judge each choice by whether it helps the user complete the task and whether it fits the product's design system. A gradient that is the user-confirmed brand identity is not slop; the same gradient applied because the model reached for a default is.

## Audit order

Run the layers in order and report in order. Functional gaps outrank polish; a missing error state is never excused by beautiful spacing.

### Layer A — Functional, Business-Logic & Assumption Gaps (check first; P0/P1)

- **Competing or unclear primary actions.** Two filled buttons of equal weight on one surface; a primary action that is actually secondary to the user's job; a destructive action styled as primary.
- **Missing UI states.** Only the Ideal state exists: no Empty, Loading, Partial, or Error treatment; failures are silent or swallowed; loading gives no feedback; lists truncate without a load-more.
- **Broken form mechanics.** Unmarked required fields; no validation or unhelpful errors ("Invalid input"); input wiped on failure; no submit-in-flight guard (double-submit possible); no focus management after error or dialog close.
- **Ungrounded AI assumptions and fabricated content.** Invented features or capabilities; fake social proof (`Trusted by 10,000+ teams` with no source); fabricated metrics or charts; CTA text that mismatches its destination; placeholder data shipped to production.
- **Permission and role leakage.** Actions visible to roles that cannot perform them; missing destructive confirmation; data shown that the role should not see.
- **Responsive and accessibility gaps.** Critical controls available only on hover; broken mobile stack or horizontal overflow; missing visible focus ring; actionable text below 4.5:1 contrast; touch targets under 44×44 px (24×24 minimum with spacing); images or icon buttons without accessible names.

### Layer B — Design-System & Color Consistency Drift (P1/P2)

Only applies when the project has tokens, a component library, or a `DESIGN.md`. When it does not, skip to Layer C and note that Layer 2 of the contract will be a Product Direction instead.

- **Raw or off-scale values.** Literal hex (`#7C3AED`) where a token exists; arbitrary spacing (`mt-[13px]`, `p-[7px]`); font sizes or weights that do not appear on the type scale; radii that do not match sibling components.
- **Accent inflation.** The accent color sprayed across surfaces, headers, borders, and icons instead of reserved for the primary action, selection state, or one key metric. Count accent usages on the screen; more than roughly three distinct roles is a smell.
- **Semantic color collisions.** Status red, green, or amber reused for decoration; a brand hue that is indistinguishable from the error or success color; success states rendered in the brand color rather than the success token.
- **Component reinvention and unmatched siblings.** Rebuilding a button, input, badge, or modal that exists in the repo; sibling rows or cards with uneven padding, height, radius, or icon size; two different date formats on one screen.
- **Stale visual contract.** `DESIGN.md` or the token file disagrees with the live UI — either the code drifted or the document did. Name which.

### Layer C — Visual, Copy & Motion AI-Slop Tells (P2/P3)

Each group lists the tell and its *Keep when* carve-out.

**Surfaces and color**

- Purple-to-blue or violet-to-pink gradients; gradient text; colored glows and neon borders; radial color washes and glossy blobs; unmotivated glassmorphism.
- *Keep when:* purple or a gradient is an established, user-confirmed brand identity, or the visual is justified by content (a photo backdrop, a data-driven heat color).

**Layout and components**

- Generic stacked centered hero with an eyebrow pill, two buttons, and a floating mockup; equal-width card grids for everything; cards nested inside cards; decorative sparklines inside stat cards; glowing count pills; `PRO` / `New ✨` / `Beta 🚀` badge spam; fully rounded pills on every control.
- *Keep when:* homogeneous items genuinely warrant an equal grid (a pricing table, a file grid), or a real release badge helps users orient (a stable "Beta" marker on an unreleased feature).

**Typography and icons**

- Weight 800–900 headings; wide-tracked uppercase labels everywhere; mixed number formats without tabular figures; emoji used as UI icons; sparkle `✨` icons standing in for "AI"; mixed icon libraries or stroke widths.
- *Keep when:* emoji is user-generated content or explicit brand voice; a single, deliberate display weight anchors the brand.

**Copy and motion**

- Greeting headlines (`Welcome back! 👋`); exclamation marks; hype words (`supercharge`, `seamless`, `revolutionize`, `unlock`, `10x`); unreferenced deltas (`+12%` with no baseline or period); looping `animate-pulse` or `animate-ping` on elements that are not live; `transition-all`; bouncy `hover:scale` on cards.
- *Keep when:* a pulse marks genuinely live telemetry or streaming status; a number is labelled with its comparison period and source.

**Template-look test**

Swap the product name for a competitor's. If the screen still fits unchanged — same headline, same badge, same proof point — flag weak product specificity and recommend strengthening copy, data, or the one signature detail that only this product could show.

## Severity calibration and honest triage

| Tier | Means | Examples |
|---|---|---|
| **P0 Blocker** | Broken flow, data loss, unrecoverable error, fabricated claim, critical accessibility failure | Submit silently fails and clears the form; "Trusted by 10,000+ teams" with no source; keyboard user cannot reach the primary action |
| **P1 Consistency / Missing State** | A missing UI Stack state, token or color drift, a validation gap, competing primaries | No empty state; raw `#7C3AED` instead of `--accent`; email accepted without validation |
| **P2 Slop / Polish** | Visual tells, copy hype, spacing and type rhythm | Gradient hero, `New ✨` badge, weight-800 heading, `Welcome back! 👋` |

**Verdict levels — pick one and say it first:**

- **Heavy issues:** the screen needs a full UI Contract and a redesign handoff. Reserve this for P0s or several P1s across layers.
- **Light issues:** a targeted fix list preserves the current palette and layout. Most real-world audits land here.
- **Clean:** say so plainly. Offer at most 2–3 optional refinements and never churn a good screen to look thorough.

## Audit report template

Use these headings, in this order. Each finding cites the exact file, component, or location; the observed issue; the severity; and a concrete fix.

```markdown
## Verdict & Scope
<Heavy issues | Light issues | Clean> — <one sentence why>. Audited <files/URLs/screens> against <tokens / DESIGN.md / nothing>. Not audited: <out of scope>.

## P0/P1 Functional, Flow & Assumption Findings
- **P0 — <location>** — <observed issue>. Fix: <concrete change>.
- **P1 — <location>** — <observed issue>. Fix: <concrete change>.

## P1/P2 Design-System & Color Consistency Findings
- **P1 — <location>** — `<raw value>` vs `<token>` in `<token file>`. Fix: <token to use>.

## P2/P3 Visual, Copy & Motion Slop Findings
- **P2 — <location>** — <tell> (<Keep when> does not apply because <reason>). Fix: <change>.

## Unverified Claims / Questions for Owner
- <claim or assumption that code alone cannot settle; who can answer>

## Prioritized Handoff Checklist for Companion UI Skill / Implementer
1. <highest-severity fix with file and expected result>
2. ...
```

Write "None found" under a heading rather than dropping it — the reader needs to know the layer was checked.
