# Project reset

Use when the user wants to re-plan or simplify a project built up over many agent sessions ("fix this vibecoded project", "this got too complex, start from what I actually wanted"). The director produces the reset report and the simplification plan. The executor performs the cuts the user approved.

The output is a proposal until the user decides. Nothing is handed off or changed before that.

## Inputs

- Raw history, not summaries: prompts and transcripts, newest last. Sources in order of availability: `history://` and `session://` for this project, the project's task record (`.agent/tasks/`, see task-record.md), its decision register, and `git log`. When two prompts conflict the newer wins, unless the newer one is clearly a one-off.
- If no history is reachable, say so. Work from the code, the docs, and a short interview with the user. Do not invent intent.

## The reset report

Send this as the first message, in this order, with every list numbered so the user can answer "1 yes 2 drop".

1. **Real intent.** A few sentences in the user's wording, each backed by a direct quote with its date.
2. **Top 5 decisions to question.** Ranked. One line each on why.
3. **Gap list.** Four groups: what is missing; what the project believes it has but does not; what should be good but is bad; blind spots never discussed.
4. **Five options.** Ordered from the boring one to the highest-variance one. Name the one you would pick and why.
5. **Simplification plan.** One numbered item per cut or change. Each item gives what to remove or change, the measure before and the target after (lines, branches, files, steps, dependencies), and what breaks if it is simply deleted.
6. **Checks run.** Each marked proven, with the command or source and its actual result, or guessed.
7. **Questions.** Every real fork in the road, in one batch.

End the message with one line: "Or should I go ahead and fix everything?" A yes means decide every open question yourself, record each decision and its reason in the task record under a heading `Assumptions`, and continue.

## Where accumulated complexity hides

Work through this list. The burden of proof is on keeping a thing, not on removing it.

- Caches, retries, fallbacks, queues, and background jobs. Delete and measure; if nothing slows down or breaks, it stays deleted.
- Two ways of doing the same thing: two formats, two code paths, two versions of one concept. Keep one.
- Config options, flags, and settings nobody changes. Hardcode the one value in use.
- Generic frameworks, plugin systems, and flexibility built for a future that never arrived. Replace with the plain direct version.
- State saved, synced, or copied in more than one place. Keep it in one.
- Special cases and workarounds for a single example. Remove them and fix the general case.
- Docs, slides, and process steps that never change an outcome: appendices, "for completeness" sections, approval steps, handoffs.
- Rules in agent instruction files (`CLAUDE.md`, `AGENTS.md`, skills): duplicated rules, rules that restate the default, and rules serving a case seen once.

Prefer removing, then editing, and adding last. Simpler means easier to follow, not only shorter: flag any cut that would spread the same complexity over more files.

## Working rules

- Behaviour-preserving by default. Visible output and UI, stored data formats, and public interfaces stay as they are, except for bug fixes. Any change to those is a separate numbered item in the simplification plan and needs the user's approval.
- Before a rewrite, the executor writes tests for the expected behaviour, including everything the user asked for earlier, as few tests as possible. Bugs found during the rewrite are fixed in later, separate revisions.
- Deleting data or files beyond the approved plan, sending anything to people, and spending money are escalated to the user before they reach a handoff.

## Handoff

Once the user approves, publish the next revision of the task record following task-record.md: one `Direction changes` entry per approved item, with the before measure and the target after as the criterion to recheck. Hand off with the "Director to executor" template in handoff.md, where `Next` is the first slice. Ask the executor to report the measured before and after for each item it completes.
