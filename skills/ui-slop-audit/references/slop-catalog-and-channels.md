# Slop Catalog & Channels

Visual AI-slop categories are adapted in part from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (@heydamir), licensed under CC BY 4.0, and expanded with empirical patterns from Impeccable, Slop Patterns, Design Slop Cop, and daily.dev Slop Bench.

Every tell below is a contextual editorial signal, never an absolute ban and never proof of AI authorship. Ignore unused framework CSS, blog quotes, and intentional brand identity. A single tell is usually a defensible choice; the cluster rule in Layer C decides when tells add up to a finding.

## Channel 1 — Source & Static Pre-Scan Protocol

Run whenever code is accessible, before reading component logic in depth. The goal is a short list of leads to read in context, not an automatic failure list.

**Step 1 — Inventory authoritative visual sources first.** Find `DESIGN.md`, CSS variables/tokens (`tokens.css`, `theme.css`), the Tailwind theme config, and shared `ui/` primitives. These decide what counts as drift in Layer B. If none exist, record that and treat sibling components as the de-facto system.

**Step 2 — Run fast deterministic pattern checks.** These are copyable regex/grep cues. Each hit is a lead to read in context, never an automatic failure:

| Area | Cue (regex) | Typical lead |
|---|---|---|
| Raw color | `#[0-9A-Fa-f]{3,8}` outside token files | raw hex that bypasses the token system |
| Glows | `rgba\(.*\).*shadow` or `shadow-\[0_0_` | decorative glow shadows |
| Arbitrary offsets | `-\[\d+px\]` | off-scale spacing/sizing (`mt-[13px]`) |
| Motion/weight | `transition-all`, `animate-(pulse\|ping\|bounce)`, `hover:scale`, `font-(extrabold\|black)` | reflex motion and weight tells |
| Surfaces | `backdrop-blur`, `bg-gradient-`, `rounded-full` on `<input` | glassmorphism, gradients, pill inputs |
| Semantics & a11y | `<div[^>]*onClick`, `<input` without a matching `<label` or `aria-label`, `<img` without `alt`, skipped heading tags (`h1` → `h3`) | clickable divs, unlabeled inputs, missing alt, broken outline |
| Placeholder/unsourced proof | `Lorem ipsum`, `John Doe`, `Trusted by`, `10,000+`, `99\.9%`, `✨`, UI emoji | filler content and unsourced social proof |

A grep hit that turns out to be a token file, a test fixture, or a legitimately branded gradient is recorded as checked, not as a finding.

**Step 3 — Optional external deterministic tools.** If already installed or user-approved, `npx impeccable detect <src|url>` or `design-slop-cop` can supply raw evidence before Channel 3 judgment. Never install external packages unasked. Treat their output as leads to verify in context, exactly like your own grep hits.

## Channel 2 — Rendered Browser & Visual Inspection Protocol

**Trigger:** run automatically whenever a live URL, a running local dev server, or a user screenshot/image is available. This is the only channel that sees what users actually see; static code cannot prove a visual defect.

**Capture and inspect:**

- Desktop (~1280 px) and mobile (~375 px) widths, plus 200% zoom or worst-case long labels when the surface is interactive.
- For a live URL or app, walk at least one primary task from entry → happy path → invalid input/error → empty state → keyboard-only navigation (`Tab`, `Shift+Tab`, `Enter`, `Esc`).

**Rendered-only defects that static code misses — check each explicitly:**

- Text occlusion: sticky headers, badges, or overlays covering readable text.
- Clipped dropdowns, popovers, or tooltips inside `overflow: hidden` containers.
- Content stuck at `opacity: 0` because a scroll-reveal or animation handler never fired.
- Broken heading rhythm: a heading visually closer to the previous section than to its own content.
- Uncomfortable reading measure (body lines longer than ~75 characters) or tight line-height.
- Cramped control padding, or body text touching the viewport edge.
- Unbalanced opening/first-viewport columns, or horizontal overflow at narrow widths.
- Broken or placeholder images (`naturalWidth === 0`) and JS console errors on load.
- WCAG 2.2: text contrast below 4.5:1 (3:1 for large text and UI components), invisible or obscured focus ring, targets under 24×24 CSS px (44×44 px on touch phones), color-only status signaling.

**When no render or screenshot exists:** record `Channel 2 (Rendered): Not run — no live URL, running server, or screenshot provided` in the report. Computed contrast ratios from exact hex tokens in CSS may be noted as `Source (computed)`, never claimed as rendered measurements.

## Layer B — Design-System & Color Consistency Drift (P1/P2)

Check Channel 1 leads against the authoritative sources from Step 1.

- **Raw or off-scale values when tokens exist:** `#7C3AED`, `mt-[13px]`, an off-scale font size or weight, inconsistent radii.
- **Accent inflation:** the accent is sprayed across more than three distinct roles instead of being reserved for the primary action, selection, or one key metric.
- **Semantic color collisions:** status red/green/amber used decoratively, or the brand accent reused for success or error.
- **Component reinvention & unmatched siblings:** rebuilding repo primitives instead of composing them; uneven padding, height, radius, icon stroke, or date format across sibling components.
- **Stale or unused visual contract:** `tokens.css` or `DESIGN.md` unused or out of sync with the live UI — name which one drifted.

## Layer C — 3-Era AI-Slop Catalog (P2/P3, with *Keep when* carve-outs)

**Cluster rule:** 0–1 tells with product rationale = normal. 2 tells = watch. **3+ stacked tells without product rationale = slop cluster** — summarize it once in the report's `Slop Cluster Summary` instead of listing every instance.

### Era 1 — 2022–2024 Purple/Neon Slop

Purple/violet/indigo gradients (`from-[#7C3AED]`), gradient-clipped hero text, saturated colored glows and neon borders, unmotivated glassmorphism (`backdrop-blur` over a decorative wash), dark mode with glowing cyberpunk accents.

*Keep when:* purple or gradient is a documented brand identity, or the color is content-driven (photography, a data heat map).

### Era 2 — 2025–2026 Editorial / Reflex-Warm Slop

Reflex cream/beige warm paper surfaces reached for without brand rationale; italic serif display headlines; two fonts mixed inside one hero headline; tiny uppercase kickers (`FEATURES`, `OVERVIEW`) and `01 / 02 / 03` numbered section labels above headings; floating eyebrow pill chips above the H1 (`Introducing v2`); **unnecessary secondary labels and descriptions** explaining what the layout should already make clear; aphoristic contrast copy (`Not X. Y.`, `We killed X theater`); excessive em-dashes in UI copy.

*Keep when:* the editorial serif/warm ground is an explicit brand identity, or a concise subtitle removes real ambiguity.

### Era 3 — 2025–2026 Neo-Brutalist / SaaS Template Slop

**Surfaces & layout**

- Bold borders + hard offset shadows + sticker badges; thick colored side-stripe accent on rounded cards; 1px hairline border + wide soft shadow ("ghost card"); decorative dot-grid or grid-line wallpaper.
- Generic centered hero + two CTAs + floating mockup; vanity stat-banner row (`10K+ teams · 99.9% uptime · 4.9★`); identical 3-card feature grids for everything; nested cards inside cards; perma-dark mode with muted gray body text; reflex FAQ accordion; decorative sparklines inside stat cards; `PRO` / `New ✨` / `Beta 🚀` badge spam; extreme blob radii and `rounded-full` pills on every input and control; rough hand-coded SVG mascots, or raster images buried under heavy color washes.

*Keep when:* homogeneous items genuinely fit an equal grid, the brutalist look is a documented brand identity, or the stats are verified and sourced.

**Typography & icons**

- Weight 800–900 headings; crushed negative letter-spacing; wide-tracked uppercase labels or body text; justified body text; stub headings (unbalanced last line) and straggler single-word last lines; tiny <12 px UI text; mixed number formats without tabular figures; emoji in sidebar/nav items or used as UI icons; the sparkle `✨` standing in for AI; mixed icon libraries and stroke widths.

*Keep when:* the emoji are user-generated content, the heavy weight is a documented brand typeface, or the numerals are not being compared.

**Copy & motion**

- Greeting headlines (`Welcome back! 👋`); exclamation marks; hype buzzwords (`supercharge`, `seamless`, `revolutionize`, `next-generation`); repeated container text (the same label echoed in kicker + title + body); unreferenced deltas (`+12%` with no baseline or period); looping `animate-pulse`/`animate-ping` on non-live elements; decorative blinking terminal cursors; auto-scrolling logo marquees; `transition-all`; bounce/overshoot modal easing; `hover:scale` on cards.

*Keep when:* the pulsing dot is genuinely live telemetry, the delta names its baseline and period, or the motion is the product's documented signature.

### Template-Look / Competitor-Swap Test

Swap the product name for a competitor's. If the headline, layout, badges, and proof still fit unchanged, flag weak product specificity (P2) and recommend grounding the copy, data, or a domain-native signature detail.
