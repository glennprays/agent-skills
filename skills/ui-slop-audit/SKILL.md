---
name: ui-slop-audit
description: Audits existing screens, frontend code, live URLs, or screenshots for functional UX gaps, cognitive load, design-system drift, and AI UI slop without editing code. Use to inspect interfaces across source, rendered UI, and skeptical design critique channels and produce a prioritized redline report and handoff checklist.
---

# UI Slop Audit

This is a read-only inspection skill for interfaces that already exist. It finds functional gaps, cognitive-load problems, design-system drift, and AI UI slop, then hands over a prioritized report. It never redesigns, and it never edits UI code unless the user explicitly delegates implementation in the same turn.

Use the user's language. Match the depth to the size of the surface.

## 1. Posture & write-safety

- **Detect weak decisions, not authorship.** Every pattern in the catalog is a contextual editorial signal. No tell proves who or what built a screen: a human-designed screen can be slop, and an AI-generated screen can be clean.
- **Read-only by default.** Stop at the prioritized audit report and handoff checklist. Never edit UI code unless the user explicitly delegates implementation in the same turn.
- **Adaptive persistence.** Return audit reports in chat by default. Naming a file path does not authorize a write. Write a durable report only when explicitly asked or for cross-session handoff.
- **Skeptical evaluator posture.** Never praise weak output or talk away real bugs. When auditing UI produced in the same session, label the round `self-audit` and note its limitation; when the runtime supports fresh subagents, prefer an independent pass.

## 2. Adaptive 3-Channel Inspection Protocol

| Channel | Run when | What you do |
|---|---|---|
| **1 — Source & Static Scan** | Always, when code is accessible | Inspect repo tokens first (`tokens.css`, Tailwind config, `DESIGN.md`, sibling components), then run the targeted deterministic pattern checks, then read the component logic. |
| **2 — Rendered Browser & Visual Inspection** | Automatically whenever a live URL, running dev server, or screenshot is available | Inspect what the user actually sees and operates at desktop and mobile widths, tracing the happy, validation, error, empty, and keyboard paths. With no render or screenshot, record `Channel 2 (Rendered): Not run` plainly and never fabricate visual measurements. |
| **3 — Skeptical UX, Cognitive-Load & 4-Axis Critique** | Always | Evaluate in strict priority order: **Layer A** functional, flow, cognitive-load, deceptive-pattern, and assumption gaps (P0/P1) → **Layer B** design-system & token consistency drift (P1/P2) → **Layer C** 3-era visual, copy & motion AI-slop tells (P2/P3, with the cluster rule and *Keep when* carve-outs). |

The channels feed one report. Channel 2 evidence overrides contradictory source-only guesses, and a defect no channel observed is a hypothesis, not a finding.

## 3. Load the references on every audit

- [3-channel protocol and 3-era slop catalog](references/slop-catalog-and-channels.md) — Channel 1 regex pre-scan cues, Channel 2 rendered-only defect list, Layer B drift checks, and the Layer C era catalog with *Keep when* carve-outs.
- [UX critique, cognitive load, and report contract](references/ux-critique-and-report.md) — Layer A checks, NN/g heuristic questions, the 4-axis rubric, severity calibration, verdict tiers, and the fixed report template.
- For deep long-form prose or marketing copy beyond UI microcopy, note `write-natural-content` rather than duplicating prose rules.

## 4. Triage rules

- **Cluster rule.** A single visual tell is often intentional; **3+ stacked tells without product rationale** signal a slop cluster worth a P2 finding. Summarize clusters instead of listing every instance.
- **Observed vs. hypothesis.** Separate **Observed** evidence (`file:line`, viewport/state, or screenshot detail) from **Hypothesis** (predicted user impact). Never present a hypothesis as measured.
- **One honest verdict first.** **Heavy issues**, **Light issues**, or **Clean** — never churn a clean screen. Resolve Layer A blockers before polishing Layer C tells; a tidy catalog of slop must not bury a broken submit flow.

## 5. Deliver the report

Write the report in the fixed heading order from [ux-critique-and-report.md](references/ux-critique-and-report.md), writing `None found` under every empty heading rather than dropping it. Each finding names its location, channel, and Observed/Hypothesis status, and ends with a concrete `Fix:`. Close with the prioritized handoff checklist a companion UI skill or implementer can execute without re-reading the audit.

## Research & reference credits

- [unslop by Damir Sokolovsky (@heydamir)](https://github.com/heydamir/unslop) (CC BY 4.0) — visual/copy/motion AI-slop redline categories.
- [Impeccable — Slop Catalog (Paul Bakaus)](https://impeccable.style/slop/) — 69 tells split across source, browser, and design review channels, including the 2022/2025/2026 slop eras.
- [Slop Patterns — The Same Page (Pavithra Lamahewa)](https://sloppatterns.com/research/the-same-page) — 4,725 Show HN launch pages (2016–2026); false-positive discipline and non-authorship framing.
- [Design Slop Cop (Adrian Krebs)](https://github.com/AdrianKrebs/design-slop-cop) — 14 deterministic rendered DOM slop signals and cluster thresholds.
- [daily.dev — Slop Bench](https://daily.dev/blog/how-to-make-website-not-look-ai-generated/) and [Opus 5.6 follow-up](https://daily.dev/blog/best-anti-slop-skill-opus-5-6/) — 1,600-page empirical distribution of modern tells; bloated blacklists backfire.
- [Anthropic — Harness Design for Long-Running Apps](https://www.anthropic.com/research/harness-design-long-running-apps) — skeptical generator/evaluator separation, rendered browser QA, and 4-axis grading (Functionality, Craft, Design Quality, Originality).
- [NN/g — 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) and [How to Conduct a Heuristic Evaluation](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/) — rendered heuristic inspection and cognitive load.
- [W3C — WCAG 2.2](https://www.w3.org/TR/WCAG22/) — contrast, focus visibility, reflow, and 24×24 px minimum target size.
- [CHI 2025 — Breaking Bad (Design)](https://mintviz.usv.ro/publications/2025.CHI.4.pdf) and [CHI 2026 — Deception at Scale](https://s3.us-east-1.amazonaws.com/kvaccaro.com/documents/CHI2026_DeceptionAtScale.pdf) — flow integration gaps and dark/deceptive patterns in generated UI.
