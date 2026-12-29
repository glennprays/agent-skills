# Medium and voice guide

Load this file when matching a voice sample or style guide, writing multilingual copy, adapting one message across formats, or when you need worked examples for a specific lane. Everything here supports the standards in `SKILL.md`; when the two differ, `SKILL.md` wins.

## Voice calibration protocol

From any supplied voice sample or style guide, extract these six signals privately (in your reasoning, not in the output):

1. **Register and forms of address** — formal or casual; named forms such as `saya/Anda`, `aku/kamu`, or `gue/lu` in Indonesian; `tu`/`vous` in French; first names or titles.
2. **Sentence rhythm** — short and clipped, long and winding, mixed; where the pauses fall.
3. **Vocabulary and code-switching** — the words the speaker reaches for; whether they mix languages, and when.
4. **Paragraph openings and transitions** — how they start sections and move between ideas.
5. **Punctuation habits** — dashes, ellipses, exclamation marks, or none.
6. **Deliberate quirks and humor** — catchphrases, self-deprecation, running jokes, asides.

Note when the sample is too small to support a conclusion rather than over-extrapolating; one line cannot tell you a writer's paragraph rhythm. Keep every fact from the sample out of the deliverable: the sample shows how to sound, not what to say.

## Multilingual and dialect calibration

- Write natively in the requested language and dialect rather than translating English rhetorical structures. A thought that would be an English negative parallelism often becomes a plain statement in another language; let it.
- Calibrate pronouns and register to the speaker–audience relationship. In Indonesian, for example, `gue/lu` signals close friends, `aku/kamu` signals casual warmth, `saya/Anda` signals formal distance, and an implicit subject is often the most natural choice of all.
- Keep code-switching purposeful. A borrowed English word is fine when the audience actually uses it; decorative slang or English dropped in for cool is not.

## Medium playbooks

### Dialogue and skits

- Give each speaker a distinct motivation, knowledge set, and rhythm; what a character does not know shapes what they say.
- Make each turn respond to the previous line, an action, or an unspoken concern; characters should rarely deliver speeches at each other.
- Run the hide-speaker-labels test: if you cannot tell who is speaking without the labels, differentiate further.
- Use silence, interruption, and fragments only when they serve the scene.

### Voiceover and spoken scripts

- Write for one listen: subject and verb early, one idea per sentence, no structure the ear must rewind to parse.
- Place natural breath points; prefer speakable names and numbers (`fourteen minutes` over `14 min`).
- Let visuals carry details they already show; the voiceover should add what the picture cannot.
- Estimate spoken timing and pauses, and run a timed read when runtime matters.

### Marketing, captions, and landing pages

- Lead with a concrete offer and the effects you can support; never invent results or testimonials.
- Put evidence next to consequential claims (a number, a named source, a demonstration).
- Write informative headings a skimmer can act on; avoid Wh-word defaults and repeating the heading in the first line.
- Name the actual next step in the call to action and keep it consistent with where the button leads (`Download the CSV` leads to a download, not a signup).

### Product and UX copy

- Use the product's own terms; do not rename a feature in the copy.
- At the point of use, state the current state, the consequence, and the next action.
- Match labels to the actual action (`Save changes` saves changes; it does not submit the form).
- For errors, avoid blame and offer a feasible recovery when one exists (`Card declined. Try another card.`).

### Technical and work prose (READMEs, docs, PR descriptions, reports, Slack and email updates)

- Lead with the answer, decision, or change; supporting detail follows.
- Active voice for actions (`Run B removed the stale entries`); agentless passive in reference docs when the state is the subject (`The flag is set at startup`), keeping the action in the verb either way.
- Repeat one consistent term per concept; do not cycle synonyms for variety.
- Cut `simply`, `just`, `easy`, and similar reassurances; empty section intros; prose that restates adjacent code; and background the reader already knows.
- Define every label and abbreviation the reader cannot resolve from the piece itself.

### Emails, articles, and explanations

- Organize around the reader's purpose and prior knowledge; open with what they need most.
- Progress cleanly; do not recap what you just said before moving on.
- Keep the nuance and complexity the subject needs; plain language does not mean simplified claims.

## Worked before/after examples

These demonstrate decisions, not mandatory templates.

| Situation and supplied facts | Weak line | Grounded revision |
|---|---|---|
| Dialogue: a friend has the speaker's helmet; their ride has arrived. | “You have not returned my helmet.” | “Do you still have my helmet? My ride's here.” / “It's by the door. I'll get it.” |
| Voiceover: a freelancer copies last month's invoice and changes the date because the recurring bill is unchanged. | “Use the old invoice. Change the date. Send it.” | “The amount's the same this month, so I copy the last invoice and change the date.” |
| Landing page: the supplied, verified feature exports paid and unpaid invoices as a CSV. | “Revolutionize your invoicing.” | “Download paid and unpaid invoices in one CSV.” |
| UX error: a card was declined; another card is available. | “Something went wrong. Try again.” | “Card declined. Try another card.” |
| Work update: run B removed stale cache entries and cut search latency from 210 ms to 180 ms. | “An enhancement of the caching layer was implemented, with the result being a noticeable improvement in perceived responsiveness.” | “Run B removed stale cache entries. Search latency fell from 210 ms to 180 ms.” |
| Product post: export of a 2 GB file dropped from 14 minutes to 11 minutes; lead engineer said “We shipped CSV export on May 4.” | “It's not just a faster exporter—it's a paradigm shift for finance teams, underscoring our commitment to seamless, robust, effortless invoicing. That's the real win.” | “Exporting a 2 GB file now takes 11 minutes, down from 14. ‘We shipped CSV export on May 4,’ the lead engineer said.” |
| Marketing draft with no verified features: “Our platform streamlines team workflows and helps everyone work smarter.” | “Our platform empowers teams to unlock seamless collaboration and elevate every workflow.” | `[HOLLOW]` — no supplied feature, number, or example to ground a claim. Supply at least one verified capability or result before publishing; until then the honest line is a plain description of what the product does. |

## Same fact across placements

Supplied fact: the product lets a user copy last month's invoice and change the date when the recurring bill is unchanged.

- **Voiceover:** “The amount's the same this month, so I copy the last invoice and change the date.”
- **Landing page:** “Copy last month's invoice and change the date in two clicks.”
- **Menu label:** “Duplicate last invoice”
- **Release note:** “Invoices: copy last month's invoice and edit the date instead of rebuilding it.”

Each placement fits its job: the voiceover explains, the landing page promises the outcome, the label names the action, and the release note says what changed.
