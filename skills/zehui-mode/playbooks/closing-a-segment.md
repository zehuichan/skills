### Closing a segment

**The gate writes the evidence; the session writes the judgment.**

1. Answer `documents.review-checklist` against the diff. Fix each "no", or keep it with its reason for the record's review item.
2. Run `commands.deliver --item <N> --segment <M>`. It checks the cheap things first (every ID of the segment has a test; `commands.acceptance` passes with this segment counted as delivered), then runs `commands.gate` and `commands.e2e` with their logs in `documents.scratch`. **Only when everything passes** does it write the record's generated block, copy the end-to-end report, advance the board, and run `commands.format` on the files it wrote. A failure writes nothing and prints the tail of its log; fix it and rerun.
3. Fill in the section's hand-written items, which `deliver` lists: departures, review, which specs attached screenshots, manual checks, a new technical trade-off recorded where the project records decisions.
4. Leave the screenshots to `acceptance.manual-check-judge`. When the specification and the prototype disagree, stop and ask instead of choosing one.
5. Move durable facts out of the session: what a later segment needs goes into the brief's pre-start checks with that segment's prefix; what a later item needs goes into the record's `terms.record.for-later-items` section.
6. Replace the board's handoff with this session's entry, five lines: done (linking the record), not done, findings outside the brief (pointers to where they were written), questions for the owner, next step.
7. Commit once: code, tests, any brief change, the record section, and the board, titled with `commit.segment-title` or carrying `commit.segment-footer`. The record and the handoff never cite the commit's own hash. Before committing, check that whitespace and line endings are clean (`git diff --check`) and that the commit hooks pass; never skip them.
8. Push only as the profile's `vcs` keys and the project's rules allow.

**Reply:** one paragraph: what the segment delivered, the link to its record section, what is left, and the next step.
