### Adopting

**Map what the repository already has; keep its names.** One commit for the adoption, then one planning session per in-flight item.

1. Inventory what exists: a board, briefs, an acceptance checklist with IDs, per-item records, a review step, a check that ties IDs to tests. Map each to the pieces in [workflow.md](../references/workflow.md#the-pieces). The project's own headings and words become the profile's `terms`.
2. Write the `## Segmented delivery` profile section ([profile.md](../references/profile.md)). Fill only values confirmed in the repository: run the command, open the file, find the heading. Models do not go in the profile; they are per user (**setup-zehui-mode**).
3. Move the board's rules into `documents.rules`, their one home. The board keeps state: "now" lines, items tables, and one handoff entry. Extra "now" lines the project already uses stay. Durable facts in older handoff entries move into the record or brief they belong to.
4. Add `terms.record.for-later-items` to the record template, and give the template the generated block's two markers so a new section starts with them.
5. Write the one-page review checklist ([templates.md](../references/templates.md#review-checklist)): scope, the project's product rules, structure, high-risk questions, prose. Link every question to its rule.
6. Build `commands.next` and `commands.deliver` on the project's own document parsers, to the contracts in [scripts.md](../references/scripts.md), with tests. Until they exist, assemble the work order by hand to the same contract and run the gate steps in the same order.
7. Make the end-to-end specs attach light and dark screenshots of each page they change to the report (one shared helper). Without it the report `deliver` copies holds no screenshots, and the record's screenshot item says so. Specs that change data create their own accounts; a shared seed account that an earlier run changed makes later runs fail for reasons unrelated to the segment.
8. Leave segments delivered before adoption as they are: their records hold hand-written evidence, and `deliver` refuses to write a second block into them.
9. Update the project's root `AGENTS.md` to point at `commands.next`, `commands.deliver`, and `documents.rules`, within its word budget. Record the adoption decision where the project records decisions.
10. Prove it: run `commands.next` on the current item. It should ask for a planning session; run the **planning-session** playbook, then read the work order it produces. Run `commands.deliver` once against a segment whose tests already exist to see the success path, then restore what it wrote.

**Reply:** the mapping from pieces to the project's files, what the scripts cover and what they do not, and the first work order's length.
