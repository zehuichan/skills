# How the workflow fits together

A long planning corpus does not fit one session, and a session that has been summarized forgets rules it read earlier. The workflow moves every judgment into one planning session per item, so each coding session loads one segment's work order instead of the board, the whole brief, and the documents behind it.

## The pieces

| Piece | Holds | Written by |
|---|---|---|
| Board (`documents.board`) | "Now": `terms.now.doing`, `terms.now.waiting`, `terms.now.trunk`, plus any lines the project keeps there. Items: one or more tables with number, item, owner, status, brief, record, note. Handoff: only the latest entry | `commands.deliver` advances status; sessions write the handoff |
| Task brief, one per item (`documents.briefs`) | Dependencies, tasks, exclusions, reading, IDs, segments with the planning line, touched directories, pre-start checks, delivery extras (`terms.brief.*`); tasks and reading split into per-segment subsections | Planning session; coding sessions when scope moves |
| Acceptance checklist (`documents.acceptance`) | Each ID's definition and verification method, the test-title format, the record template, and the per-item ID table (`documents.id-table`) that is the authority on which IDs an item verifies | Requirement changes |
| Work order | One segment's goal, IDs with definitions copied verbatim, scoped tasks and reading, exclusions plus the item's later segments, scoped pre-start checks | `commands.next`, into `documents.scratch` |
| Delivery record, one per item (`documents.records`) | One section per segment: a generated evidence block between markers, then hand-written items. After the sections: facts for later items (`terms.record.for-later-items`), then tables for manual checks, send-backs, and fixes after done | `commands.deliver` writes the block; the session writes the rest |
| Review checklist (`documents.review-checklist`) | One page of yes-or-no questions, each linking the rule that owns it | Changes with the rules |

The brief's ID line copies the item's row in the ID table; `commands.acceptance` checks that the two agree and that every ID of a delivered segment has a test titled with it.

## Proof scales with risk

| | Ordinary segment | High-risk segment |
|---|---|---|
| Which | Pages, ordinary reads and writes | Any kind in `segments.high-risk`, as the planning session marked it |
| Tests | Each ID fails first, then passes | The same, plus a counterexample test per guard that fails while the guard is removed |
| Review | The author answers the review checklist | Then a `review` model from another family gets only the work order, the diff, and the checklist |

The test-exists check is weakest for `segments.uncounted-ids`: cross-cutting rules that every segment verifies are satisfied by any earlier segment's test. The review checklist carries them, with one question each about whether this segment's change is covered.

## The board

| Status (`terms.status.*`) | Meaning | Changed by |
|---|---|---|
| `not-started` | No session is on it and it waits on no one; a partly delivered item's note names the last delivered segment | The session that unblocks it or makes way for an urgent send-back |
| `in-progress` | A middle segment is delivered; the note names it | `commands.deliver` |
| `awaiting-acceptance` | The last segment is delivered and waits for acceptance; an item missing only an external manual check is here too, with the check in the note | `commands.deliver`; the agent adds what is missing |
| `sent-back` | Delivered work was rejected, or the item's ID-table row gained or lost an ID; the note says why and which step | The acceptor; the agent that edits the ID table, in the same commit |
| `blocked` | Waiting on the owner or something external; the note names it | Whoever finds it; the session that learns it is resolved |
| `done` | Accepted, by whoever `acceptance.owner` names | The acceptor, after running `commands.acceptance` for the item |
| `dropped` | Removed from scope | The commit that changes the scope |

- At most one item is `in-progress`; `blocked` does not count.
- Start order, which `commands.next` follows: a broken trunk; a `sent-back` item; an `in-progress` item; a `not-started` item with delivered segments; the lowest-numbered `not-started` item owned by the agent whose dependencies are all `awaiting-acceptance` or `done`.
- A send-back does not interrupt the current item unless the owner marks it urgent; then the current item becomes `not-started` after its current segment, with a note saying which item it made way for.
- When a dependency is sent back and the defect touches what this item uses, this item becomes `blocked` until the dependency is fixed.
- A status change updates "now" in the same commit.

## Why it is built this way

Measured in one project before adopting the workflow:

- Closing one segment took about 110 turns in the main session (about 49 commands, 38 edits, 37 file reads) plus 38 turns in a separate review session. Each session re-read the board's rules and a handoff log with one entry per unfinished segment, and re-checked its brief against the code.
- Segments sized at up to 12 IDs and two backend modules ran in summarized conversations twice in a row.
- An independent review of every segment found real defects (16 in one segment, mostly missing tests and contract mismatches) but cost a third of the segment. The failing-first rule and the checklist's scope questions target the same gaps; the independent review stays where a missed defect costs most.
- Copying test counts into the record by hand cost turns and drifted from what ran; generating the block from the run that passed removes both.

Measured while adopting it in a second project:

- A brief that was not scoped by segment produced a work order holding every bullet of the item; scoping it in the planning session brought one segment's order to about 7,500 characters.
- `deliver` runs the full gate and the end-to-end suite in about 140 seconds there; its cheap checks stop a segment with a missing test or a mismatched ID line before the gate starts.
- Rewriting one board row by script broke the formatter's table alignment, so `deliver` formats what it writes.
- The first segment run on the workflow (item 9, segment 4: high risk, authentication, touching the API, the web app, and end-to-end specs) ran one `deliver` that passed, and cost far more main-session turns than the baseline: about 281 assistant turns against about 110, with about 112 shell calls (baseline 49), about 152 edits (baseline 38), and about 227 reads and searches (baseline 37). The same run also ran a reviewer on another family (`gpt-6.2-sol-medium`, given only the work order, the diff, and the checklist), which returned 10 findings: 8 fixed, 2 declined with reasons, 3 of them real races. Counter-example tests failed when their guard was removed for 15 of 15 API guards and 16 of 17 web guards.
- The run's own prose refers to "the summary" several times, which suggests the conversation was summarized at least once. The transcript shows no marker for it, so this is inferred, not measured.
- Much of the extra cost was debugging the end-to-end suite against a shared development database: an earlier run had changed a seed account's password, so later runs failed on the wrong password. Specs that change data need accounts of their own.
- Caveats: the segment was not the baseline's kind of segment (it spanned three surfaces and a shared refactor), and the turn counts come from the transcript's entries, so they are approximate.
- The second run (item 9, segment 5: dark mode, an ordinary segment with five IDs across the web app, the design tokens, the lint rule, and end-to-end specs) also ran one `deliver`, which passed first time, and took about 204 assistant turns: about 82 shell calls, 107 edits, and 168 reads and searches. Its review was a self-review against the checklist plus four counter-example runs, with no cross-family reviewer, as an ordinary segment does. Its end-to-end specs created their own accounts and the run passed.
- A trace of the reads in the second run: 118 reads of 82 distinct files, so 36 were repeats. `docs/原型.html` was read 8 times and `DESIGN.md` 6 times, although the work order had already excerpted the `DESIGN.md` sections and named the prototype's one row and one panel to read. The work order's own reading list was followed; the whole-file reads came after it, which is what a session that has lost its earlier reading does. Whether the loss came from summarization cannot be seen in the transcript.
- Across the two runs, the turns stayed near twice the baseline even for an ordinary segment, so the high-risk tier and the surface count do not explain the whole gap. The baseline came from another project and a different kind of segment, so the gap may also come from the project's size rather than the workflow.

The cost: an ordinary segment has no second reviewer before acceptance, each item adds one planning commit, and briefs must name sections in forms the work-order script recognizes. The measurements above say the cost of a multi-surface segment is not yet bounded by the ID count alone; sizing that counts surfaces is an open question for the next revision.
