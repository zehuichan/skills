# How the workflow fits together

A long planning corpus does not fit one session, and a session that has been summarized forgets rules it read earlier. The workflow moves every judgment into one planning session per item, so each coding session loads one segment's work order instead of the board, the whole brief, and the documents behind it. What a person used to check by reading (records, screenshots, a second opinion on the code) is checked by gates and by a model of another family, so the owner's queue holds only what no machine can supply: manual checks of the outside world, facts only the owner knows, and questions.

## The pieces

| Piece | Holds | Written by |
|---|---|---|
| Board (`documents.board`) | "Now": `terms.now.doing`, `terms.now.waiting`, `terms.now.trunk`, plus any lines the project keeps there. Items: one or more tables with number, item, owner, status, brief, record, note. Handoff: only the latest entry | `commands.deliver` advances status; sessions write the handoff |
| Task brief, one per item (`documents.briefs`) | Front matter: dependencies, the planning date, and each segment's IDs and risk. Body: tasks, exclusions, segments, touched directories, pre-start checks, delivery extras (`terms.brief.*`); tasks split into per-segment subsections. Pre-start checks also carry what earlier items left for this one | Planning session; any session that finds a fact this item needs |
| Feature directories (`documents.layout`) | Per feature: the requirement, the acceptance page defining its IDs, and the design page listing routes and tables not yet built ([documents.md](documents.md)) | Requirement changes; the change that ships a route or table replaces its section with a link to the code |
| ID homes (`documents.acceptance`) | Each ID's definition and verification method in one row: feature IDs in their acceptance page, technical IDs in the technical acceptance page, product rules in theirs; the test-title format | Requirement changes |
| Open questions (`documents.open-questions`) | One row per question only the owner can answer, until the answer is written where it applies and the row is deleted | The session that raises the question |
| Work order | One segment's goal, IDs with definitions copied verbatim, scoped tasks, the reading built from the IDs, exclusions plus the item's later segments, scoped pre-start checks | `commands.next`, into `documents.scratch` |
| Blind set | One segment's screenshots, each paired with the design source in the same state, planted copies, the judge's instructions, and the answer tied to a hash of the judged code | `commands.judge`, into `documents.scratch`; the judge writes the verdict beside it |
| Delivery record, one per item (`documents.records`) | One section per segment: a generated evidence block between markers, then the one hand-written item, `terms.record.departures`. After the sections: tables for manual checks, send-backs, and fixes after done | `commands.deliver` writes the block; the session writes the departures and the tables' rows |
| Metrics ledger (`documents.metrics`) | One line per session: turns, owner messages, questions asked, reads and re-reads, commands, edits, `deliver` runs, subagents | `commands.metrics`, read by scripts, not people |
| Review checklist (`documents.review-checklist`) | One page of yes-or-no questions, each linking the rule that owns it | Changes with the rules |

Which IDs a segment verifies is stored once, in the brief's front matter; `commands.acceptance` checks that every ID is defined once and that every ID of a delivered segment has a test titled with it. A project that keeps an acceptance checklist with a per-item ID table (`documents.id-table`) instead copies the item's row into the brief's ID line, lists the reading by hand in the brief, and has the check compare the two copies. The review's findings and the decision records a segment adds go into its commit message, which `git log` finds by the segment's title or footer.

## Proof scales with risk

| | Ordinary segment | High-risk segment |
|---|---|---|
| Which | Pages, ordinary reads and writes | Any kind in `segments.high-risk`, as the planning session marked it |
| Tests | Each ID fails first, then passes | The same, plus a counterexample test per guard that fails while the guard is removed |
| Review | The author answers the review checklist, then a `review` model from another family gets only the work order, the diff, and the checklist | The same; the reviewer also answers the checklist's high-risk questions |

The test-exists check is weakest for `segments.uncounted-ids`: cross-cutting rules that every segment verifies are satisfied by any earlier segment's test. The review checklist carries them, with one question each about whether this segment's change is covered.

## Screenshots are judged, not looked at

- **Every screenshot names its twin.** The end-to-end specs take screenshots through one helper, which records the state in the design source the screenshot is judged against: the route, the clicks that open the state, and the differences that do not count (parts later items build, demo data, things only development has).
- **A blind set with planted defects.** `commands.judge` runs the segment's end-to-end tests, renders each twin at the same viewport and theme, and copies a third of the screenshots (at least two) with one blatant defect each: a color, hidden buttons, a shift, a font, borders. It shuffles everything under neutral names and writes the judge's instructions with each pair's ID definitions and ignore notes.
- **The verdict is scored, not trusted.** It counts only when it covers exactly the set's pairs, every "fail" names a blocker and every "pass" none, and every planted pair is failed. It passes when, on top of that, no real screenshot has a blocker. Minor findings are printed and do not block. `commands.deliver` accepts a verdict only while the judged code is unchanged.

## The board

| Status (`terms.status.*`) | Meaning | Changed by |
|---|---|---|
| `not-started` | No session is on it and it waits on no one; a partly delivered item's note names the last delivered segment | The session that unblocks it or makes way for an urgent send-back |
| `in-progress` | A middle segment is delivered; the note names it | `commands.deliver` |
| `awaiting-acceptance` | The last segment is delivered and a manual check or drill of the item has no passing result yet; `terms.now.waiting` names what is missing | `commands.deliver` |
| `sent-back` | Delivered work was rejected, or the item gained or lost an ID; the note says why and which step | The owner; the agent that edits the item's IDs, in the same commit |
| `blocked` | Waiting on the owner or something external; the note names it | Whoever finds it; the session that learns it is resolved |
| `done` | Every segment is delivered and every manual check and drill passed; the owner can still send it back | With `acceptance.owner` set to `agent`, `commands.deliver`: at the last segment when nothing is missing, otherwise once the last result is recorded. With `owner`, the owner, after running `commands.acceptance` for the item |
| `dropped` | Removed from scope | The commit that changes the scope |

- At most one item is `in-progress`; `blocked` does not count.
- Start order, which `commands.next` follows: a broken trunk; the `in-progress` item; a `sent-back` item; a `not-started` item with delivered segments; the lowest-numbered `not-started` item owned by the agent whose dependencies are all `awaiting-acceptance` or `done`.
- A send-back does not interrupt the current item unless the owner marks it urgent; then the current item becomes `not-started` after its current segment, with a note saying which item it made way for.
- When a dependency is sent back and the defect touches what this item uses, this item becomes `blocked` until the dependency is fixed.
- A status change updates "now" in the same commit. `commands.acceptance` holds the board to the records both ways: `done` needs every manual result passing, `awaiting-acceptance` at least one missing.

## Why it is built this way

Measured in one project before adopting the workflow:

- Closing one segment took about 110 turns in the main session (about 49 commands, 38 edits, 37 file reads) plus 38 turns in a separate review session. Each session re-read the board's rules and a handoff log with one entry per unfinished segment, and re-checked its brief against the code.
- Segments sized at up to 12 IDs and two backend modules ran in summarized conversations twice in a row.
- An independent review of every segment found real defects (16 in one segment, mostly missing tests and contract mismatches) but cost a third of the segment.
- Copying test counts into the record by hand cost turns and drifted from what ran; generating the block from the run that passed removes both.

Measured while adopting it in a second project:

- A brief that was not scoped by segment produced a work order holding every bullet of the item; scoping it in the planning session brought one segment's order to about 7,500 characters.
- `deliver` runs the full gate and the end-to-end suite in about 140 seconds there; its cheap checks stop a segment with a missing test or a mismatched ID line before the gate starts.
- Rewriting one board row by script broke the formatter's table alignment, so `deliver` formats what it writes.
- The first segment run on the workflow (item 9, segment 4: high risk, authentication, touching the API, the web app, and end-to-end specs) ran one `deliver` that passed, and cost far more main-session turns than the baseline: about 281 assistant turns against about 110, with about 112 shell calls (baseline 49), about 152 edits (baseline 38), and about 227 reads and searches (baseline 37). The same run also ran a reviewer on another family (`gpt-6.2-sol-medium`, given only the work order, the diff, and the checklist), which returned 10 findings: 8 fixed, 2 declined with reasons, 3 of them real races. Counter-example tests failed when their guard was removed for 15 of 15 API guards and 16 of 17 web guards.
- The run's own prose refers to "the summary" several times, which suggests the conversation was summarized at least once. The transcript shows no marker for it, so this is inferred, not measured.
- Much of the extra cost was debugging the end-to-end suite against a shared development database: an earlier run had changed a seed account's password, so later runs failed on the wrong password. Specs that change data need accounts of their own.
- Caveats: the segment was not the baseline's kind of segment (it spanned three surfaces and a shared refactor), and the turn counts come from the transcript's entries, so they are approximate.
- The second run (item 9, segment 5: dark mode, an ordinary segment with five IDs across the web app, the design tokens, the lint rule, and end-to-end specs) also ran one `deliver`, which passed first time, and took about 204 assistant turns: about 82 shell calls, 107 edits, and 168 reads and searches. Its review was a self-review against the checklist plus four counter-example runs, with no cross-family reviewer, as ordinary segments then did. Its end-to-end specs created their own accounts and the run passed.
- A trace of the reads in the second run: 118 reads of 82 distinct files, so 36 were repeats. The prototype was read 8 times and the design system 6 times, although the work order had already excerpted the design sections and named the prototype's one row and one panel to read. The work order's own reading list was followed; the whole-file reads came after it, which is what a session that has lost its earlier reading does. Whether the loss came from summarization cannot be seen in the transcript.
- Across the two runs, the turns stayed near twice the baseline even for an ordinary segment, so the high-risk tier and the surface count do not explain the whole gap. The baseline came from another project and a different kind of segment, so the gap may also come from the project's size rather than the workflow.
- The first machine judging covered one item's 19 screenshots across five segments. The judge failed a password dialog carrying a close button that no dialog in the design source has, a defect that had passed the segment's self-review and was waiting for the owner's acceptance. The same run showed that dark screenshots taken right after a theme switch caught menus and inputs mid-transition, so the helper waits for fonts and finite animations before capturing.
- A segment's record had about 30 hand-written lines (commit, review, reruns, mismatches, decisions, manual checks) that the owner read at acceptance. Once the gates and the judge ran those checks, the record kept one hand-written item, the departures later items read, and the rest moved to the commit message.

Measured while restructuring the second project's planning corpus by feature ([documents.md](documents.md)):

- Four documents (a plan, an interface reference, a schema document, and an acceptance checklist) became intent pages, one directory per feature, and architecture pages; none of the 426 acceptance IDs changed. Two acceptance-check items existed only to compare copies of which IDs each item verifies (the checklist's table against the briefs, and a checklist column against the same table); with the IDs stored once in brief front matter, both were deleted.
- The first work order built from IDs (item 9, segment 2: seven IDs of one feature) printed about 12,800 characters, and about 27,600 with its excerpts, against about 4,700 and 20,100 for a hand-scoped segment of the same item before the change. The whole requirement and design page of a feature come in even when the segment verifies a few of its IDs. Whether this costs a coding session more reads has not been measured.
- The **starting** playbook follows the order that corpus was written in (intent, design system, features, architecture, development list); it has not yet been run from an empty repository.

The cost: each segment spends a review subagent and, when it changes a page, a targeted end-to-end run and a judge subagent; any change to the judged code after judging means shooting and judging again. Each item adds one planning commit, and the documents must keep the skeleton the work-order script reads: IDs in brief front matter, and each feature's pages in the shape [documents.md](documents.md) defines. A defect that the gates, the reviewer, and the judge all miss can reach `done`; the owner's send-back and the fixes-after-done table catch it there. The measurements above say the cost of a multi-surface segment is not yet bounded by the ID count alone; sizing that counts surfaces is an open question for the next revision, and so is excerpting only the parts of a feature's pages that a segment's IDs name.
