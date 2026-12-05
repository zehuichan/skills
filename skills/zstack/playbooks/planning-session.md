### Planning session

**Every judgment the coding segments would otherwise make, made once.** Runs on the `planning` model, once per item before its next coding segment, and again when a segment must be added or re-split. Edits documents only.

1. Run `commands.next`. It asks for planning whenever the brief's segments section has no `terms.brief.planning-line`, including an item that already has delivered segments from before the workflow was adopted.
2. Confirm every dependency is `terms.status.awaiting-acceptance` or `terms.status.done`. A dependency waiting on the owner that the brief gives a workaround for (a stub, a draft rule) does not block; without one, mark the item `terms.status.blocked` and stop.
3. Check the brief against the current code. A task, pre-start check, or reading bullet that names a shipped route or table points to its contract or schema file instead of the planning document. Settle each `terms.brief.agent-decides` line with the concrete decision, written back into that line.
4. Re-split the segments that have not been delivered:
   - At most `segments.max-ids` IDs per segment, not counting `segments.uncounted-ids`; about one backend module or one front-end feature block.
   - The tables one migration creates belong to one segment. Each segment is deliverable on its own.
   - An ID whose parts land in different segments is written once per segment, each with its part in the project's qualifier form (for example `F4-1 (the documents desk's undo)`). The union of all segments' IDs, delivered ones included, is what the item verifies: with `documents.id-table`, it equals the item's row there; otherwise the brief is the authority, and an ID moved to another item goes into that item's brief in the same commit.
   - Mark a segment that touches any kind in `segments.high-risk` with `terms.brief.high-risk-marker`.
   - Use the project's `terms.brief.segment-line` and front-matter keys exactly; the scripts parse them.
5. **Scope by segment.** Move every task bullet, and every reading bullet when the brief has a reading section, that serves one segment under a `terms.brief.segment-subsection` heading, and prefix every pre-start check that serves one segment with that segment. A bullet left unscoped lands in every segment's work order.
6. Run `commands.next --item <N> --segment <first undelivered>` and read the work order it writes. More than about a page, or bullets that belong to other segments, means step 5 is not done.
7. Collect every question only the owner can answer and ask them all now, one at a time, each with a recommended option and its cost. Write each answer into the documents it affects. An unanswered question gets a row in `documents.open-questions`, deleted once its answer is written where it applies; one that blocks the next segment also marks the item `terms.status.blocked`, and `terms.now.waiting` names it.
8. Write the planning line with today's date, replace the board's handoff with a planning entry whose next step is the first undelivered segment, and commit once with `commit.planning-title` or `commit.planning-footer`. Run the project's document checks and `commands.acceptance` for the item before committing.

**Reply:** the segments with their IDs, the decisions settled, the questions asked and their answers, and the length of the first work order.
