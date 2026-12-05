### Coding segment

**One segment per session, from its work order.** Runs on the `coding` model. Edits code, tests, the brief when scope moves, the record, and the board's handoff.

1. Run `commands.next`, or name the segment with its item and segment arguments. It prints the trunk state, writes and prints the work order, and shows the latest handoff. A trunk reported broken routes to the **broken-trunk** playbook; nothing else starts.
2. Read the work order and what it points to, nothing more. Its links are relative to the repository root. Read the principle leaves the router lists for the kinds of code the order touches.
   - A section the work order already excerpted is read from the work order. Do not open the whole document it came from.
   - A passage the order names (a row, a panel, a snippet) is read by that name, not by reading the file again.
   - A file you have read twice in this session means the earlier reading was lost. Stop and check the work order against what you need, instead of reading the file a third time.
3. **Tests first.** For each ID write a test titled the way `documents.acceptance` says, run it, and see it fail for the reason the ID describes. Then implement until it passes. Run only the related tests while working; the full gate runs at closing.
4. Do only what the work order lists. Triage anything outside it the moment you find it:
   - It belongs to a later segment of this item: add it to the brief's pre-start checks with that segment's prefix.
   - It belongs to a later item: add it to that item's pre-start checks, and to that item's IDs (its brief, or `documents.id-table`) when it changes scope.
   - It needs the owner: mark the question in the owning brief with `terms.brief.owner-question`, add a row to `documents.open-questions`, and add a line to `terms.now.waiting`.
   - It is a defect in a delivered or done item that an existing ID covers: ask the owner whether to fix it now. The fix is a commit of that item, logged in its record's `terms.record.fixes-after-done` table.
   - It is a defect no ID covers: write it as a new acceptance ID and ask the owner whether to send that item back.
5. A departure from the brief is written once, in the record's `terms.record.departures` item. Edit the brief in the same commit only when the departure changes this item's scope or split.
6. **When the conversation gets summarized, the segment was too big.** Deliver what passes as this segment, write the rest back into the brief as the next segment, and renumber the later segments that have not started. When nothing passes, return to the last passing state, stash the rest under a name built from the item and segment, write the stash name into the handoff, and stop.
7. A segment marked high risk runs the **high-risk-review** playbook. Every segment then runs **closing-a-segment**.

**Reply:** at the end of **closing-a-segment**.
