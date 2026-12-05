# The scripts

Each project builds `next`, `deliver`, `judge`, and `metrics` on its own document parsers; the formats differ too much between projects for one shared implementation to stay small. This page fixes what they must do. Build them on the parsers the acceptance check already tests, so the work order and the evidence read the documents exactly as the check does.

## `next`

Input: optional item and segment arguments. Without them, the start order on the board picks the step.

Output, in this order, to standard output:

1. **Trunk state.** Whether the worktree is clean, whether the trunk matches its remote, and the latest pipeline result when credentials are available. When the pipeline cannot be read, print the board's `terms.now.trunk` line instead; a line starting with `terms.now.trunk-broken` means the trunk is broken.
2. **The next step**, one of:
   - the trunk is broken: fix it, start nothing else;
   - the item needs a planning session (the brief's segments section has no planning line, whether or not segments were delivered before the workflow was adopted, or every planned segment is delivered while the item is still open);
   - every segment is delivered: the item moves to `awaiting-acceptance`, or a planning session adds a segment;
   - nothing can start: everything waits on the owner or is blocked;
   - **the work order** of one segment.
3. **The latest handoff entry**, at most five lines.

The work order holds, in this order:

- The title with item, segment, and the high-risk kind when marked.
- The brief's path and title.
- The goal: the segment line from the segments section.
- Each ID with its definition and verification method **copied verbatim** from its home (`documents.acceptance` says where each family is defined). An ID without a home is printed as missing, not dropped.
- The tasks: bullets outside any per-segment subsection, plus the bullets of subsections naming this segment.
- The reading. When `terms.brief.reading` is `none`, it is built from the segment's IDs ([documents.md](documents.md)): for each feature, its requirement and its design page; the architecture pages the design page's front matter names; the design-system sections and prototype anchors the requirement's front matter names, the anchors as pointers with what to look at; for each technical ID, the pages the technical acceptance page maps it to. Otherwise it is the brief's reading section, scoped like the tasks, with each bullet resolved by a form the script recognizes (feature ID, route, table, quoted heading). Either way, a route or table that already has a contract or schema resolves to that file; an undelivered section is excerpted into the work-order file only, its headings demoted so the shallowest is level 4 under the excerpt's label; anything else stays a pointer for the reader. The printed order lists the excerpts by label and says how long they are.
- Under the reading, one fixed line with the reading rule, citing its home, step 2 of the **coding-segment** playbook: an excerpt is read in the work order, not in its source file; a pointer is read at the place it names; a file read a second time means the earlier reading was lost, so stop and check the work order instead of reading it a third time. The coding session reads the work order, not the rules page, so the rule reaches it only this way.
- The exclusions, plus one line per later segment of the item.
- The pre-start checks without a segment prefix, plus those prefixed with this segment.
- For a high-risk segment, one line restating the extra proof it needs.

Relative links copied from the brief are rewritten relative to the repository root, because the work order lives in a different directory.

It writes the work order and its excerpts to `<documents.scratch>/<work orders>/<N>-<M>.md` and prints the order without the excerpts.

Exit codes: 0 when it prints a next step, 1 when a document cannot be parsed (name the file and what was expected), 2 on a bad argument or an item the board does not have.

## `deliver`

Input: item and segment; or item and the accept flag.

Steps for a segment, in order, stopping at the first failure:

1. Resolve the segment's IDs from the brief: its front matter, or its segment line and `documents.id-table`. A segment the brief does not list is a bad argument.
2. **Every ID has a test** whose title starts with it. Print the IDs that lack one.
3. **The screenshots were judged on the code as it is now, and the judging passed**: score the verdict as `judge` does and compare the answer's hash with the working tree. A segment whose tests take no screenshots passes this step with nothing to judge.
4. **The acceptance check passes for the item with this segment counted as delivered and the board advanced**: build the record section and the board in memory and run the same checks `commands.acceptance` runs. A section delivered before adoption, holding a hand-written evidence line and no markers, is refused here: a second block would give the segment two ID lines.
5. Run `commands.gate`, then `commands.e2e`, each with standard output and error in `<documents.scratch>/<deliveries>/<N>-<M>/<script>.log`. On failure print the last 40 lines and the log path; print only progress lines otherwise.
6. Read the counts the evidence block needs from the logs. A log whose counts cannot be found is a failure, not a zero.
7. Copy the end-to-end HTML report to `<documents.scratch>/<deliveries>/<N>-<M>/e2e-report/`. A missing report after a passing run is a failure.

Only after every step passes, it writes:

- The record's generated block between two HTML comment markers at the top of the segment's section. The block uses the evidence lines the project's acceptance check already parses (its ID line, its local-check line), so `commands.acceptance` reads a generated section exactly as a hand-written one: each ID with the test files that cover it (manual and drill IDs by their method), the gate and end-to-end counts with the runtime, the log directory, the acceptance summary, and the judging result (screenshots passed, planted defects caught, the judging model). A missing record or section is made from `documents.record-template`, which stays the template's only home, with its placeholders for item, segment, date, and brief path filled. A rerun replaces only the block; the hand-written item stays.
- The board: the item's status (`in-progress` after a middle segment; after the last, `done` when `acceptance.owner` is `agent` and every manual check and drill of the item has a passing result, otherwise `awaiting-acceptance`), its note's leading delivered-segment phrase, the "doing" line, and after the last segment the "waiting" line, which names the missing manual checks or drops the item. Applying the same advance twice changes nothing.

Then it runs `commands.format` on the two files, because a rewritten table row loses the formatter's alignment. A failure here says that the files were already written and that a rerun rewrites them.

Last, it prints the record path, the board change, how to open the report, the section's unticked hand-written item, and the commit title or footer.

With the accept flag, for an `awaiting-acceptance` item whose last manual result is now recorded as passing, it reruns the acceptance check with the item `done` and changes only the board.

The report carries screenshots only when the specs attach them; `deliver` copies what the run produced and does not take screenshots itself.

Exit codes: 0 when the block or the board is written, 1 when an ID lacks a test, the screenshots are unjudged or failed judging, a check fails, a report is missing, the item cannot be accepted, or a document, the board, a log, or the repository state cannot be read, 2 on a bad argument.

## `judge`

Input: item, and optionally a segment; without one, the whole item. A score flag scores the verdict instead.

Without the flag it runs the end-to-end tests whose titles name the scope's IDs, with the screenshot helper told to also write each twin from the design source at the same viewport and theme, and a copy with a planted defect. It then writes the blind set into `<documents.scratch>/<blind sets>/<N>-<M>/`: the shuffled pairs under neutral names, the instructions (each pair's ID definitions and ignore notes, the verdict's format, the blocker and minor scale), and the answer with the planted pairs and the hash of every path whose change could change a screenshot (the apps and packages, the end-to-end specs, the design source and design system, the pages that define the IDs). The answer is never shown to the judge.

With the score flag it reads the judge's verdict beside the answer and scores it as [workflow.md](workflow.md#screenshots-are-judged-not-looked-at) describes, printing blockers, planted defects missed, and minor findings.

Exit codes: 0 when the set is written, or when the scoring passed or there is nothing to judge; 1 when the tests fail, a document, a screenshot, or the repository state cannot be read, or the judging did not pass; 2 on a bad argument.

## `metrics`

Input: item, segment, and the path of the session's transcript as the host stores it, subagent transcripts included; or nothing, to print the ledger.

It counts the session's owner messages, questions asked, assistant turns, reads and repeat reads by file, commands, edits, `deliver` runs, and subagents, and writes one line per session into `documents.metrics`, replacing an earlier measurement of the same session. It prints every recorded session, one line each. Exit codes: 0 after printing, 1 when the ledger or the transcript cannot be read, 2 on a bad argument.

## Module split of a reference implementation

| Module | Responsibility |
|---|---|
| Board | Read the "now" lines and the latest handoff across any number of item tables; compute the board after an advance, refusing table cells it cannot rewrite safely; keep the file's line endings |
| Brief | Read the dependencies, the planning date, and each segment's IDs and risk from the front matter (or from the dependency line, outside parentheses, the planning line, and the segment lines), and the scoped bullets of tasks, exclusions, pre-start checks, and any reading section |
| Choose | Pick the next step by the start order from item states (owner, status, segments, delivered segments, dependencies, planned) |
| Reading | Build the reading from the IDs' homes, or resolve each reading bullet, into code files, excerpts, prototype pointers, and manual pointers |
| Work order | Render the order from the brief parts, the ID definitions, and the resolved reading; return the excerpts separately |
| Status | Read the worktree, the remote, and the pipeline |
| Evidence | Match each ID's test requirement against the collected test titles; render the block |
| Logs | Read counts from the gate and end-to-end logs; return a log's tail |
| Record | Read the template; place or replace the block, refusing a pre-adoption section; list unticked items |
| Blind set | Pair screenshots with their twins, choose and shuffle the planted copies, render the instructions and the answer |
| Verdict | Read the judge's verdict and score it against the answer |
| Code hash | Hash the paths a screenshot depends on, so a verdict on older code is refused |
| Ledger | Read the transcript's events into counts; read, replace, and render ledger lines |

The command-line files only parse arguments, call these modules, and map typed document-shape errors to exit code 1.

## Tests that pin the scripts

- Brief parsing: front matter with dependencies, planning date, and per-segment IDs and risk (or dependencies outside parentheses and risk markers on segment lines), ranges and lists of segment numbers in subsection headings, one ID qualified differently in two segments, pre-start checks scoped by prefix.
- Choosing: each rung of the start order, a planning step before the first segment and before the next segment of an item delivered in part without a planning line, the all-delivered step, only agent-owned items chosen.
- Work order: verbatim ID text, a missing ID shown as missing, later segments under exclusions, the reading-rule line under the reading, the high-risk line, relative links rebased to the repository root.
- Reading: a feature ID brings its requirement, its design page, the architecture pages the design names, and the design-system sections and prototype anchors the requirement names; a technical ID brings its mapped pages; a shipped route or table resolves to code; excerpt headings are nested under the label, code fences left alone; anything unresolved becomes a pointer.
- Board advance: middle and last segment, `done` and `awaiting-acceptance` after the last by the manual results, accepting, idempotence, an existing note keeps its tail, a board with CRLF line endings, extra "now" lines kept.
- Judging: a verdict that skips a pair, passes a planted pair, or fails a pair without a blocker does not count; a blocker on a real screenshot fails; a verdict on an older hash is refused.
- Metrics: counts read from a real transcript sample, a repeat read counted once per extra read, a second measurement of a session replacing the first.
- Record: a new record from the template, a template that already carries the markers, a new section placed before the first table, a rerun replacing only the block, a begin marker without its end marker rejected, a pre-adoption section rejected.
- Logs: counts read from a real log sample, a log without counts rejected.
- Evidence: an ID covered by several files, a manual ID, a missing test.
