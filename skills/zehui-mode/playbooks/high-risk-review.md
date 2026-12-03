### High-risk review

**A second model looks where a missed defect costs most.** Applies to a segment the planning session marked with `terms.brief.high-risk-marker`.

1. For each guard the segment adds or changes (the code that rejects a request, blocks a write, or serializes concurrent work), write a counterexample test: the guarded case is rejected. Remove the guard temporarily, see the test fail, and restore the guard.
2. Answer the high-risk questions of `documents.review-checklist` yourself first and fix what they find.
3. Start a reviewer on the `review` model, which is a different family from the author's. The kickoff opens with the `worker.md` line and gives only the work order path, the diff (staged, or against the segment's base), and the checklist path. Never pass your own reasoning or summary.
4. Verify each finding against the code before changing anything. Fix the real ones, with a test when the finding is a missing case. Record a rejected finding with the reason.
5. Write into the record's review item: the counterexample tests, the reviewing model, each finding and how it was handled.
6. A host that cannot run another family records "not run" in the review item and lists the changes the owner should look at during acceptance.

Then continue with **closing-a-segment**.
