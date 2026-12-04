# The `next` and `deliver` scripts

Each project builds these two commands on its own document parsers; the formats differ too much between projects for one shared implementation to stay small. This page fixes what they must do. Build them on the parsers the acceptance check already tests, so the work order and the evidence read the documents exactly as the check does.

## `next`

Input: optional item and segment arguments. Without them, the start order on the board picks the step.

Output, in this order, to standard output:

1. **Trunk state.** Whether the worktree is clean, whether the trunk matches its remote, and the latest pipeline result when credentials are available. When the pipeline cannot be read, print the board's `terms.now.trunk` line instead.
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
- Each ID with its definition and verification method **copied verbatim** from the checklist. An ID the checklist lacks is printed as missing, not dropped.
- The tasks: bullets outside any per-segment subsection, plus the bullets of subsections naming this segment.
- The reading, scoped the same way. A route or table that already has a contract or schema resolves to that file. An undelivered section the bullet names by a form the script recognizes (section number, feature ID, route, table, quoted heading) is excerpted into the work-order file only; anything else stays a pointer for the reader. The printed order lists the excerpts by label and says how long they are.
- Under the reading, one fixed line with the reading rule, citing its home in `documents.rules`: an excerpt is read in the work order, not in its source file; a pointer is read at the place it names; a file read a second time means the earlier reading was lost, so stop and check the work order instead of reading it a third time. The coding session reads the work order, not the rules page, so the rule reaches it only this way.
- The exclusions, plus one line per later segment of the item.
- The pre-start checks without a segment prefix, plus those prefixed with this segment.
- For a high-risk segment, one line restating the extra proof it needs.

Relative links copied from the brief are rewritten relative to the repository root, because the work order lives in a different directory.

It writes the work order and its excerpts to `<documents.scratch>/<work orders>/<N>-<M>.md` and prints the order without the excerpts.

Exit codes: 0 when it prints a next step, 1 when a document cannot be parsed (name the file and what was expected), 2 on a bad argument or an item the board does not have.

## `deliver`

Input: item and segment, both required.

Steps, in order, stopping at the first failure:

1. Resolve the segment's IDs from the brief and the ID table. A segment the brief does not list is a bad argument.
2. **Every ID has a test** whose title starts with it. Print the IDs that lack one.
3. **The acceptance check passes for the item with this segment counted as delivered**: build the record section in memory and run the same checks `commands.acceptance` runs. A section delivered before adoption, holding a hand-written evidence line and no markers, is refused here: a second block would give the segment two ID lines.
4. Run `commands.gate`, then `commands.e2e`, each with standard output and error in `<documents.scratch>/<deliveries>/<N>-<M>/<script>.log`. On failure print the last 40 lines and the log path; print only progress lines otherwise.
5. Read the counts the evidence block needs from the logs. A log whose counts cannot be found is a failure, not a zero.
6. Copy the end-to-end HTML report to `<documents.scratch>/<deliveries>/<N>-<M>/e2e-report/`. A missing report after a passing run is a failure.

Only after every step passes, it writes:

- The record's generated block between two HTML comment markers at the top of the segment's section. The block uses the evidence lines the project's acceptance check already parses (its ID line, its local-check line), so `commands.acceptance` reads a generated section exactly as a hand-written one: each ID with the test files that cover it (manual and drill IDs by their method), the gate and end-to-end counts with the runtime, the log directory, and the acceptance summary. A missing record or section is made from `documents.record-template`, which stays the template's only home, with its placeholders for item, segment, date, and brief path filled. A rerun replaces only the block; the hand-written items stay.
- The board: the item's status (`in-progress` after a middle segment, `awaiting-acceptance` after the last), its note's leading delivered-segment phrase, the "doing" line, and after the last segment the "waiting" line. Applying the same advance twice changes nothing.

Then it runs `commands.format` on the two files, because a rewritten table row loses the formatter's alignment. A failure here says that the files were already written and that a rerun rewrites them.

Last, it prints the record path, the board change, how to open the report, the section's unticked hand-written items, and the commit title or footer.

The report carries screenshots only when the specs attach them; `deliver` copies what the run produced and does not take screenshots itself.

Exit codes: 0 when the block is written, 1 when an ID lacks a test, a check fails, a report is missing, or a document, the board, or a log cannot be parsed, 2 on a bad argument.

## Module split of a reference implementation

| Module | Responsibility |
|---|---|
| Board | Read the "now" lines and the latest handoff across any number of item tables; compute the board after an advance, refusing table cells it cannot rewrite safely; keep the file's line endings |
| Brief | Read the dependencies (first sentence of the dependency line, outside parentheses), the planning line, segment lines with their risk marker, and the scoped bullets of tasks, reading, exclusions, and pre-start checks |
| Choose | Pick the next step by the start order from item states (owner, status, segments, delivered segments, dependencies, planned) |
| Reading | Resolve each reading bullet to a code file, an excerpt, a manual pointer, or a "do not read" line |
| Work order | Render the order from the brief parts, the ID definitions, and the resolved reading; return the excerpts separately |
| Status | Read the worktree, the remote, and the pipeline |
| Evidence | Match each ID's test requirement against the collected test titles; render the block |
| Logs | Read counts from the gate and end-to-end logs; return a log's tail |
| Record | Read the template; place or replace the block, refusing a pre-adoption section; list unticked items |

The command-line files only parse arguments, call these modules, and map typed document-shape errors to exit code 1.

## Tests that pin the scripts

- Brief parsing: dependencies outside parentheses, ranges and lists of segment numbers in subsection headings, risk markers, one ID qualified differently in two segments, pre-start checks scoped by prefix.
- Choosing: each rung of the start order, a planning step before the first segment and before the next segment of an item delivered in part without a planning line, the all-delivered step, only agent-owned items chosen.
- Work order: verbatim ID text, a missing ID shown as missing, later segments under exclusions, the reading-rule line under the reading, the high-risk line, relative links rebased to the repository root.
- Reading: a shipped route or table resolves to code, a recognized section is excerpted, anything else becomes a pointer.
- Board advance: middle and last segment, idempotence, an existing note keeps its tail, a board with CRLF line endings, extra "now" lines kept.
- Record: a new record from the template, a template that already carries the markers, a new section placed before the first table, a rerun replacing only the block, a begin marker without its end marker rejected, a pre-adoption section rejected.
- Logs: counts read from a real log sample, a log without counts rejected.
- Evidence: an ID covered by several files, a manual ID, a missing test.
