### Broken trunk

**Fixing the trunk is the session's only work.**

1. Start the `terms.now.trunk` line with `terms.now.trunk-broken` and the item and segment of the failing commit, so every other session waits. Reproduce the failure locally with the command that failed. Read its log in `documents.scratch` or the pipeline before guessing.
2. Find the commit that introduced it, and the item and segment that commit belongs to.
3. Fix forward when the cause is clear and the change is small. Otherwise revert in a new commit so the trunk passes first, keep the item `terms.status.in-progress`, and say why in the handoff.
4. Route the root cause:
   - In an `awaiting-acceptance` item: send it back to `in-progress`.
   - In a `done` item already covered by tests: fix it and log it in that record's `terms.record.fixes-after-done` table without changing its status.
   - In a `done` item without a covering test: write a new acceptance ID and send the item back.
5. **Pushed commits are never rewritten.** The fix is a new commit of the item that introduced the defect, carrying `commit.fix-footer` with the defect's commit, and fixes the items built on it in the same commit.
6. Set the `terms.now.trunk` line back to passing in the fixing commit, and replace the handoff.

**Reply:** the cause, the fixing commit's scope, and which items changed status.
