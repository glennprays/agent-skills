# Anti-slop pattern catalog

Load this file when revising, auditing, or reviewing a long draft. Every pattern here is a contextual editorial signal. None proves AI authorship, and this catalog is not a detector-evasion hack: a clean draft can still be hollow, and a strong writer may use any of these deliberately. Check the groups in order. Clarity faults cost the reader the most, so they come first; vocabulary clusters and formatting residue come last.

Each group ends with **Keep when** carve-outs. Preserve deliberate rhythm, nuance, and caveats that change meaning or action.

## 1. Clarity faults (check first)

| Fault | Unclear | Clear | Keep when |
|---|---|---|---|
| Hidden action in a noun or empty verb | `performed a comparison of` | `compared` | The noun names a real object or deliverable (`the comparison took two days`). |
| Passive voice hiding a known responsible actor | `Removal of stale entries was performed in run B.` | `Run B removed the stale entries.` | The actor is unknown or irrelevant; reference docs describe a state or procedure (`The flag is set at startup`); UX errors avoid blaming the user. |
| Session-coined labels and undefined abbreviations | `the sync gap`, `run B`, `the MRR lift` | The name the reader already knows, or the label defined at first use | The term is defined in the piece and the definition is still in the reader's short-term reach. |
| Noun stacks of three or more | `invoice export timeout retry policy` | `the policy for retrying a timed-out invoice export` | The stack is the product's own term or a proper name. |
| Ambiguous `it` / `this` with no referent noun | `The team tested the cache and it failed.` | `The team tested the cache, and the cache failed.` | The referent is the only plausible one in the sentence. |
| Numbers missing quantity, unit, baseline, or direction | `dropped from 14 to 11` | `Exporting a 2 GB file dropped from 14 minutes to 11 minutes` | The unit and baseline are already stated in the same sentence or table header. |
| Buried main point, delayed clause, or two unrelated points in one sentence | `Although timing varied across runs and the cache was warm, and because the dataset was large, we found a 3-minute reduction.` | `We found a 3-minute reduction. Timing varied across runs; the cache was warm and the dataset large.` | The delay sets up a genuinely surprising turn the reader needs to feel. |
| Over-explanation and premise stacking | Re-stating the same point two or three times in different words; re-explaining what the reader already knows | State it once, at the point of use | The audience is new to the topic and the restatement adds a concrete example or a new angle. |
| Synonym cycling for one referent | `the exporter` … `the tool` … `the module` … `the pipeline` | One term, repeated | The words genuinely name different things. |

## 2. Staging instead of stating (structural rhetoric)

| Pattern | Examples | Fix | Keep when |
|---|---|---|---|
| Negative parallelism | `not X, but Y`; `not just X, but also Y`; `not X. not Y. just Z.`; `Y rather than X` | State `Y` directly, or name both sides with their real difference | The contrast is the point: the reader genuinely holds misconception X and must drop it. |
| Announce-then-answer preambles and compulsive counting | `Here's the thing`; `Two constraints shape this decision`; `Let's dive in`; `What most people miss` | Delete the announcement and start with the content | The count previews a list the reader must track, or the announcement sets up a genuine surprise. |
| Reasoning leaks | Narrating what the text or writer is about to do: `Before we look at the numbers, it's worth noting that…` | Start at the content | The signpost helps the reader navigate a long, genuinely complex document. |
| Self-posed rhetorical Q&A and colon reveals | `The result? Devastating.`; `The best part: it learns.` | State the result or the benefit plainly | A question the reader is actually asking at that point, answered directly. |
| Arguing with invented objections and belaboring the unnecessary | `I'm not saying X`; `Some might argue…`; explaining why an obvious point is obvious | Drop the straw man and the belabor | A real, named objection exists and the reader holds it. |

## 3. Template rhythm and framing

- **Forced triads (rule-of-three padding).** `seamless, robust, and effortless` — three adjectives where one or two carry the meaning. Fix: keep the accurate ones; cut the filler. Keep when three items are genuinely distinct and all matter (for example, three separate steps).
- **Dramatic short-fragment stacks and one-line mic-drop closers.** `That's the real win.` `Let that sink in.` `Game changer.` Fix: delete the closer, or merge its content into the previous sentence. Keep when the fragment carries new information or marks real speech in dialogue.
- **Repeated sentence openings, uniform paragraph templates, and excessive prose enumeration.** `The first… The second… The third…`; every paragraph opening with a time phrase. Fix: vary the openings, drop the enumeration when the list is not the point. Keep when the reader must track an ordered procedure.
- **Fractal summaries, signposted conclusions, tie-backs, never-ending conclusions, and rigid arcs.** `In conclusion`; `So, to answer your question…`; `Despite its challenges, X continues to thrive`; a summary of a summary. Fix: end on the last useful point. Keep when a long document genuinely needs a one-paragraph recap for a reader who will act on it.
- **Em-dash overuse as a universal connector and comma-clipped trailing phrases.** `It's fast—and reliable—and affordable—every time.` Fix: use a period, a colon, or a plain conjunction; keep an em-dash only where it marks a real interruption or aside. Keep when the dash carries a genuine interruption that a comma would blur.

## 4. Inflation, hollowness, and weak grounding

- **Importance puffery and grandiose stakes.** `marks a pivotal moment`; `serves as a testament`; `the broader landscape`; promotional "marketese" (`revolutionize your invoicing`). Fix: replace with the concrete fact or effect. Keep when the piece is genuinely about a historic or strategic shift and the claim is supported.
- **Superficial trailing `-ing` commentary.** `…, highlighting the importance of…`; `…, underscoring our commitment to…`; `…, reflecting broader trends…`; `…, showcasing…`. Fix: cut it, or make it a separate sentence with a concrete consequence. Keep when the `-ing` phrase states a specific, checkable consequence.
- **Copula avoidance.** `serves as`, `stands as`, `boasts`, `features` where `is` or `has` is clearer. Fix: use `is`, `has`, or a specific verb. Keep when the specific verb is more accurate (`The app features offline mode` is fine when "features" is the accurate verb and no plainer verb fits).
- **Invented concept labels and forced figurative language.** `the supervision paradox`; `the acceleration trap`; a metaphor that does not survive inspection. Fix: name the thing in plain terms. Keep when the label is the subject of the piece and is defined at first use.
- **Vague associations and weasel or borrowed authority.** `associated with` when the literal relationship is known; `experts say`; `studies show`; `famously`; `a classic`. Fix: state the actual relationship and name the source. Keep when the vagueness matches the real state of the evidence and the piece says so.
- **Caveat dumping, stacked qualifiers, and false ranges.** `could potentially`; `from startups to enterprises` with no real scale. Fix: one qualifier that carries the meaning; name the actual range. Keep when the caveat changes what the reader should do.
- **Overused AI vocabulary clusters.** `delve`, `tapestry`, `landscape`, `pivotal`, `underscore`, `quietly`, `robust`, `seamless`, `leverage`, `testament`, `transformative`, `elevate`, plus self-echo repetition (the same phrase or sentence shape recurring across paragraphs). A single occurrence proves nothing; inspect clusters and repetition. Fix: replace with the plain, precise word. Keep when the word is the accurate term in its field (`leverage` in finance, `robust` in statistics).
- **Clean-but-hollow check.** A draft can trigger zero surface tells and still offer no concrete claim, measurement, example, or defensible point of view. When that happens, flag `[HOLLOW]` outside the copy and specify what concrete input the author needs to supply (a verified feature, a number, an example, a source). Never fill the gap with invented specifics.

## 5. Formatting and chatbot residue

- Decorative bold-first bullets where prose would work better, and mid-sentence bold sprinkling. Fix: convert to prose or keep bold only for genuine labels and scannable keys.
- Ornamental emojis in prose that did not ask for them. Fix: remove unless the brand guide or the medium (social captions) calls for them.
- Default Wh-word headings (`What is X?` `Why It Matters`) and Title-Case-Every-Word headings, plus repeating the heading in the first sentence. Fix: informative headings that name the content; vary the opening.
- Assistant preambles and sign-offs: `Great question!`, `I hope this helps`, `Want me to go deeper?`; model knowledge-cutoff disclaimers; leaked citation or tool tokens (`[1]`, ` citeturn0`, `[[source]]`); accidental invisible or stray characters (zero-width spaces, stray `*` or `#`).
- Never strip intentional multilingual Unicode, math and unit symbols, code, direct quotations, or template slots such as `{{var}}` and `[Slot]`. When in doubt, treat a character as intentional and leave it.
