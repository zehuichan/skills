### Adopting

**Map what the repository already has; keep its names.** One commit for the adoption, then one planning session per in-flight item.

1. Install this skill into the repository (`.agents/skills/zehui-mode/`) pinned to a commit of its source, with a check that fails when a file there no longer matches the pin. The flow changes in the skill's own repository and is installed again; the project never edits its copy.
2. Inventory what exists: a board, briefs, an acceptance checklist with IDs, per-item records, a review step, a check that ties IDs to tests. Map each to the pieces in [workflow.md](../references/workflow.md#the-pieces). The project's own headings and words become the profile's `terms`.
3. Write the `## Segmented delivery` profile section ([profile.md](../references/profile.md)). Fill only values confirmed in the repository, and add a check that keeps them so: every path exists, every quoted heading is in its file, every command's script exists, every term occurs in the documents it names. Models do not go in the profile; they are per user (**setup-zehui-mode**).
4. Cut `documents.rules` down to what the project adds to the playbooks or tightens. The board keeps state: "now" lines, items tables, and one handoff entry. Extra "now" lines the project already uses stay. Durable facts in older handoff entries move into the record or brief they belong to.
5. Give the record template the generated block's two markers, so a new section starts with them, and one hand-written item, `terms.record.departures`.
6. Write the one-page review checklist ([templates.md](../references/templates.md#review-checklist)): scope, the project's product rules, structure, high-risk questions, prose. Link every question to its rule.
7. Build `commands.next`, `commands.deliver`, `commands.judge`, and `commands.metrics` on the project's own document parsers, to the contracts in [scripts.md](../references/scripts.md), with tests. Until they exist, assemble the work order by hand to the same contract and run the gate steps in the same order.
8. Make the end-to-end specs take screenshots only through one shared helper that names each screenshot's twin in the design source (the route, the clicks, the differences that do not count) and attaches light and dark copies to the report; a lint rule rejects other attachments. Specs that change data create their own accounts; a shared seed account that an earlier run changed makes later runs fail for reasons unrelated to the segment.
9. Leave segments delivered before adoption as they are: their records hold hand-written evidence, and `deliver` refuses to write a second block into them.
10. Update the project's root `AGENTS.md` to point at this skill, `commands.next`, and `commands.deliver`, within its word budget. Record the adoption decision where the project records decisions.
11. Prove it: run `commands.next` on the current item. It should ask for a planning session; run the **planning-session** playbook, then read the work order it produces. Run `commands.deliver` once against a segment whose tests already exist to see the success path, then restore what it wrote.

**Reply:** the mapping from pieces to the project's files, what the scripts cover and what they do not, and the first work order's length.
