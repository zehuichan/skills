### High-risk review

**Proof aimed where a missed defect costs most.** Applies to a segment the planning session marked with `terms.brief.high-risk-marker`, before **closing-a-segment**.

1. For each guard the segment adds or changes (the code that rejects a request, blocks a write, or serializes concurrent work), write a counterexample test: the guarded case is rejected. Remove the guard temporarily, see the test fail, and restore the guard.
2. Answer the high-risk questions of `documents.review-checklist` yourself and fix what they find.
3. In the review of **closing-a-segment**, name the segment's risk kind in the kickoff, so the reviewer answers the high-risk questions too.
4. The commit message lists each counterexample test with the guard it covers.

Then continue with **closing-a-segment**.
