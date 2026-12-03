---
name: segmented-delivery
description: 'Runs feature development as planned, context-sized segments: one planning session per item on the strongest model, coding sessions that start from a generated work order and close through a gate that writes the delivery evidence, proof tiered by risk, and a three-section board that keeps one handoff. Paths, headings, ID formats, commands, and models come from the "Segmented delivery" section of the project profile. Use when planning, starting, coding, or closing a development item or segment, when writing or re-splitting a task brief, when updating the development board or a delivery record, or when adopting this workflow in a repository.'
---

# Segmented delivery

A long planning corpus does not fit one session, and a session that has been summarized forgets rules it read earlier. This workflow moves every judgment into one planning session per item, so each coding session loads one segment's work order instead of the board, the whole brief, and the documents behind it. It is guidance, with the rules in **bold** as the exceptions that hold every time.

## Read the profile first

Every path, heading, status word, ID format, command, model, and commit footer this skill mentions is a value in the `## Segmented delivery` section of `.agents/project-profile.md`; [references/profile.md](references/profile.md) defines the keys. This skill names values by key: `commands.next`, `terms.status.in-progress`, `documents.board`.

- No such section: the repository has not adopted the workflow; see [Adopt in a repository](#adopt-in-a-repository).
- `documents.rules` is the project's one home for its session flow. It may tighten or extend this skill; where they differ, follow the project page and mention the difference in the report.
- **Never copy one project's values into another.** Section numbers, ID prefixes, and Chinese headings differ between repositories that share this workflow.

## The pieces

| Piece | Holds | Written by |
|---|---|---|
| Board (`documents.board`) | Three sections only: "now" (`terms.now.doing`, `terms.now.waiting`, `terms.now.trunk`), the items table (number, item, owner, status, brief, record, note), and the handoff, which keeps only the latest entry | `commands.deliver` advances status; sessions write the handoff |
| Task brief, one per item (`documents.briefs`) | Dependencies, tasks, exclusions, reading, IDs, segments, touched directories, pre-start checks, delivery extras (`terms.brief.*`); tasks and reading may be split into per-segment subsections | Planning session |
| Acceptance checklist (`documents.acceptance`) | Each ID's definition and how it is verified, and the per-item ID table (`documents.id-table`) that is the authority on which IDs an item verifies | Requirement changes |
| Work order | One segment's goal, IDs with their definitions copied verbatim, scoped tasks and reading, exclusions plus the item's later segments, settled decisions | `commands.next`, into `documents.scratch` |
| Delivery record, one per item (`documents.records`) | One section per segment: a generated evidence block between markers, then hand-written items; at the end, tables for manual checks, send-backs, and fixes after done | `commands.deliver` writes the block; the session writes the rest |
| Review checklist (`documents.review-checklist`) | One page of yes-or-no questions, each linking the rule that owns it | Changes with the rules |

The brief's ID line is a copy of the item's row in the ID table; `commands.acceptance` checks the two agree and that every ID of a delivered segment has a test titled with it.

## Sessions

| Session | Model | Does | Edits |
|---|---|---|---|
| Planning | `models.planning` | Once per item before its first segment, and again when a segment must be added or re-split | Documents only |
| Coding segment | `models.coding` | One segment per session, from its work order | Code, tests, the brief when scope moves, the record, the board |
| High-risk review | `models.review`, from a different model family than the author | Reviews one high-risk segment | Nothing; reports findings |

## Planning session

1. Run `commands.next`. It asks for a planning session when the brief's segments section has no planning line (`terms.brief.planning-line`).
2. Confirm every dependency is `terms.status.awaiting-acceptance` or `terms.status.done`. A dependency blocked on the owner that the brief gives a workaround for (a stub, a draft rule) does not block; without one, mark the item `terms.status.blocked`.
3. Check the brief against the current code. Pre-start checks and reading that name a shipped route or table point to its contract or schema file instead of the planning document. Settle each "agent decides" line (`terms.brief.agent-decides`) with the concrete decision, written back into that line.
4. Re-split the segments. **A segment fits one context:** about one backend module or one front-end feature block, at most `segments.max-ids` IDs not counting `segments.uncounted-ids`. Tables one migration creates belong to one segment. Each segment is deliverable on its own. Mark a segment that touches any kind in `segments.high-risk` with `terms.brief.high-risk-marker`. The union of the segments' IDs equals the item's row in the ID table.
5. Scope the tasks and reading into per-segment subsections (`terms.brief.segment-subsection`), and prefix pre-start checks that belong to one segment with it. An unscoped brief gives every segment's work order every bullet, which defeats the work order.
6. Collect every question only the owner can answer and ask them all in this session, each with a recommended option and its cost. Write each answer into the documents it affects. An unanswered question blocks the item: status `terms.status.blocked`, the note and `terms.now.waiting` name the question.
7. Write the planning line with the date and commit once with `commit.planning-footer`. **The planning session writes no code.**

## Coding segment

1. Run `commands.next`, or name the segment with its item and segment arguments. It prints the trunk state, writes and prints the work order, and shows the latest handoff. **Read the work order and what it points to; do not read the board's rules, the whole brief, or whole planning documents.**
2. When the trunk line says the trunk is broken, fixing it is the session's only work ([When the trunk is broken](#when-the-trunk-is-broken)).
3. **Tests first.** Each ID gets a test titled with the ID (the project's title format is in `documents.acceptance`) that fails before the implementation and passes after it. Run only the related tests while working; the full gate runs at closing.
4. Do only what the work order lists. Triage anything outside it the moment you find it, and leave only a pointer in the handoff:
   - It belongs to a later item: add it to that brief's pre-start checks in this segment's commit, and to the ID table when it changes scope.
   - It needs the owner: mark the question in the owning brief, add it to the plan's open-questions list, and add a line to `terms.now.waiting`.
   - It is a defect in a delivered or done item: write it as a new acceptance ID and ask the owner whether to send that item back.
5. A departure from the brief is written once, in the record's departures item (`terms.record.departures`). Edit the brief first only when the departure changes this item's scope or split; edit the planning documents only when the project's rules say so.
6. **When the conversation gets summarized, the segment was too big.** Deliver what passes as this segment, write the rest back to the brief as the next segment, and renumber the later segments that have not started. When nothing passes, return to the last passing state, stash the rest under a name built from the item and segment, put the stash name in the handoff, and stop. Continue in a new session.

## Proof scales with risk

| | Ordinary segment | High-risk segment |
|---|---|---|
| Which | Pages, ordinary reads and writes | Any kind in `segments.high-risk`, as marked by the planning session |
| Tests | Each ID fails first, then passes | The same, plus a counterexample test per guard (the code that rejects a request, blocks a write, or serializes concurrent work): the guarded case is rejected, and the test fails while the guard is temporarily removed |
| Review | The author answers the review checklist alone | After the author's pass, `models.review` gets only the work order, the diff, and the checklist, never the author's reasoning; verify each finding before changing code. A host that cannot switch model families records "not run" and lists the changes the owner should look at |

Both tiers write their result into the record's review item.

## Closing a segment

1. Run `commands.deliver`. It checks the cheap things first: every ID of the segment has a test, and `commands.acceptance` passes with this segment counted as delivered. Then it runs `commands.gate` and `commands.e2e` with their output in `documents.scratch`. **Only when everything passes** does it write the record's generated block (creating the record or the section from `documents.record-template` when missing), copy the end-to-end report with its screenshots, and advance the board; then it lists the hand-written items still unticked and prints the commit footer. A failing step writes nothing and prints the tail of its log.
2. Fill in the hand-written items: departures, review, which specs took screenshots, manual checks. Record a new technical trade-off where the project records decisions.
3. **The agent does not open the screenshots.** Specs attach light and dark screenshots to the report; the owner looks at them during acceptance. When the specification and the prototype disagree, stop and ask instead of choosing one.
4. **One commit per segment**, carrying the code, the tests, any brief change, the record's section, and the board, with `commit.segment-footer`. The record and the handoff do not cite the commit's own hash; the footer finds it.
5. Replace the handoff with this session's entry: done (linking the record), not done, findings outside the brief, questions for the owner, next step. Facts a later segment needs, such as helper signatures and sample locations, go into the delivery record, not the handoff.
6. Push as the profile's `vcs` keys and the project's rules say. The report in the session is one paragraph that links the record.

## The board

| Status (`terms.status.*`) | Meaning | Changed by |
|---|---|---|
| `not-started` | No session is on it and it waits on no one; partly delivered items note the last delivered segment | The session that unblocks it or makes way for a priority send-back |
| `in-progress` | A middle segment is delivered; the note names it | `commands.deliver` |
| `awaiting-acceptance` | The last segment is delivered and waits for the owner; an item missing only an external manual check is here too, with the missing check in the note | `commands.deliver`; the agent adds what is missing |
| `sent-back` | The owner rejected delivered work, or the item's ID-table row gained or lost an ID; the note says why and which step | The owner; the agent that edits the ID table, in the same commit |
| `blocked` | Waiting on the owner or something external; the note names it | Whoever finds it; the session that learns it is resolved |
| `done` | The owner accepted it | Only the owner; before recording it, run `commands.acceptance` for the item and report any missing evidence |
| `dropped` | Removed from scope | The commit that changes the scope |

- At most one item is `in-progress`; `blocked` does not count.
- Start order, which `commands.next` follows: (1) a broken trunk; (2) a `sent-back` item; (3) a `not-started` item with delivered segments; (4) the lowest-numbered `not-started` item owned by the agent whose dependencies are all `awaiting-acceptance` or `done`.
- A send-back does not interrupt the current item unless the owner marks it as urgent; then the current item becomes `not-started` after its current segment, with a note saying which item it made way for.
- When a dependency is sent back and the defect touches what this item uses, this item becomes `blocked` until the dependency is fixed.
- A status change updates "now" in the same commit.

## When the trunk is broken

- Fix forward when the cause is clear and the change is small; otherwise revert in a new commit so the trunk passes first, keep the item `in-progress`, and say why in the handoff.
- A root cause in an `awaiting-acceptance` item sends it back to `in-progress`. In a `done` item already covered by tests, fix it and log it in that record's fixes-after-done table without changing its status; a missing test means a new acceptance ID and a send-back.
- **Pushed commits are never rewritten.** Fix a defect in the item that introduced it, as a new segment or commit of that item, and fix the items built on it in the same commit.

## Adopt in a repository

1. Inventory what the repository already has: a board, briefs, an acceptance checklist, per-item records, a review step, a check that ties IDs to tests. Map each to the pieces above and keep the project's own names; the mapping becomes the profile's `terms`.
2. Write the profile section ([references/profile.md](references/profile.md)). Fill only values confirmed in the repository.
3. Move the board's rules into `documents.rules`, their one home. The board keeps state; the handoff keeps one entry, and durable facts in older handoff entries move into the records they belong to.
4. Write the one-page review checklist ([references/templates.md](references/templates.md)): scope, the project's product rules, structure, high-risk questions, prose. Link every question to its rule.
5. Build `commands.next` and `commands.deliver` on the project's own document parsers, to the contracts in [references/scripts.md](references/scripts.md). Until they exist, assemble the work order by hand to the same contract and run the gate steps in the same order.
6. Record the adoption decision where the project records decisions, and link it from the previous process decision.
7. Prove it on the current item: run `commands.next`, run the planning session, and read the work order it produces. A work order longer than about a page means the brief is not scoped by segment yet.

## Why it is built this way

Measured in one project before adopting the workflow:

- Closing one segment took about 110 turns in the main session (about 49 commands, 38 edits, 37 file reads) plus 38 turns in a separate review session. Each session re-read the board's rules and a handoff log with one entry per unfinished segment, and re-checked its brief against the code.
- Segments sized at up to 12 IDs and two backend modules ran in summarized conversations twice in a row.
- An independent review of every segment found real defects (16 in one segment, mostly missing tests and contract mismatches) but cost a third of the segment. The failing-first rule and the checklist's scope questions target the same gaps; the independent review stays where a missed defect costs most.
- Copying test counts into the record by hand cost turns and drifted from what ran; generating the block from the run that passed removes both.

The cost: an ordinary segment has no second reviewer before the owner's acceptance, each item adds one planning commit, and briefs must name sections in forms the work-order script recognizes.

## References

- [references/profile.md](references/profile.md): the profile section's keys, with an annotated example.
- [references/scripts.md](references/scripts.md): what `next` and `deliver` must do, how a reference implementation is split into modules, and the tests that pin it.
- [references/templates.md](references/templates.md): skeletons for the board, a brief, a work order, a delivery record, and the review checklist.
