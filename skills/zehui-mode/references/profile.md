# The profile section

The project's values live in `.agents/project-profile.md` under a level-2 heading `## Segmented delivery`, as one fenced `yaml` block. The section sits in the profile body, not its front matter, so it cannot collide with keys a harness owns there; scripts find the block by the heading.

Fill a value only after confirming it in the repository: run the command, open the file, find the heading. The project's check keeps them confirmed (**adopting**, step 3). Write `none` for a piece the project does not have yet, and say in the profile prose what replaces it.

Models are not project values: which model runs each role depends on the user's host and plan, so they live in the user rule **setup-zehui-mode** writes.

## Keys

| Key | Value |
|---|---|
| `segmented-delivery` | Format version of this section; `1` |
| `reference` | Where a reference implementation of `next` and `deliver` can be read; optional |
| `documents.rules` | The page and section holding what the project adds to the playbooks or tightens; `none` when it adds nothing |
| `documents.board` | The board file |
| `documents.briefs` | The directory of task briefs; a brief's file name starts with the two-digit item number |
| `documents.brief-format` | The page that defines the brief's sections and how to split segments |
| `documents.acceptance` | Where the ID families, each ID's home, and the test-title format are stated: an acceptance checklist that also defines the IDs, or the page that says where feature, technical, and product-rule IDs are defined |
| `documents.id-table` | The section of the checklist whose table maps each item to the IDs it verifies; `none` when each brief's front matter is the one home of the IDs its segments verify |
| `documents.layout` | The page and section defining the planning documents' tree, each kind's skeleton, and the citation form ([documents.md](documents.md)); optional |
| `documents.records` | The directory of delivery records, one per item |
| `documents.record-template` | The page and section holding the record template as a `markdown` fence |
| `documents.review-checklist` | The one-page review checklist |
| `documents.open-questions` | The page and section listing the questions only the owner can answer, one row each |
| `documents.metrics` | The ledger `commands.metrics` writes; `none` without the command |
| `documents.scratch` | An untracked directory for work orders, gate logs, blind sets, and report copies |
| `commands.next` | Starts a session; takes optional item and segment arguments |
| `commands.deliver` | Closes a segment; takes item and segment, or item and an accept flag that sets `done` once the last manual result is recorded |
| `commands.judge` | Writes a segment's blind set of screenshots; with a score flag, scores the verdict as `deliver` does. `none` when the project has no UI |
| `commands.metrics` | Records one session's cost from its transcript into `documents.metrics`; `none` when the project does not measure |
| `commands.acceptance` | Checks one item's acceptance evidence |
| `commands.gate` | The full local gate that must pass before delivery |
| `commands.e2e` | The end-to-end run whose report carries the screenshots; `none` when the project has no UI |
| `commands.format` | Formats the files `deliver` wrote, with a `<files>` placeholder, so the commit passes the project's format check |
| `segments.max-ids` | The most IDs one segment verifies |
| `segments.uncounted-ids` | ID families that do not count toward `max-ids`, such as cross-cutting rules every segment checks |
| `segments.high-risk` | The kinds of change that make a segment high-risk |
| `acceptance.owner` | Who marks an item done: `agent` when `commands.deliver` sets it from the records, or `owner` when the owner accepts each item |
| `acceptance.manual-check-judge` | Who judges the IDs verified by looking, from the screenshots: `review` for a judge on the `review` model through `commands.judge`, or `owner`; never the session that wrote the change |
| `commit.segment-footer`, `commit.planning-footer` | The footer that ties a commit to its segment or planning session, with `<N>` and `<M>` placeholders |
| `commit.segment-title`, `commit.planning-title` | Instead of the footers, when the project puts the item and segment in the commit title |
| `commit.fix-footer` | The footer a fix carries to name the commit that introduced the defect, with a `<sha>` placeholder |
| `terms.*` | The project's own words for the generic terms below: headings, labels, and status words exactly as they appear in its documents |

### Terms

| Key | The project's word for |
|---|---|
| `terms.now.section`, `terms.items.section`, `terms.handoff.section` | The board's three section headings |
| `terms.now.doing`, `terms.now.waiting`, `terms.now.trunk` | The labels of the three "now" lines the scripts read; other lines the project keeps in "now" are left alone |
| `terms.now.trunk-broken` | The word the trunk line starts with while the trunk is broken; `commands.next` then starts nothing else |
| `terms.status.not-started`, `in-progress`, `awaiting-acceptance`, `sent-back`, `blocked`, `done`, `dropped` | The status words in the items table |
| `terms.brief.depends`, `tasks`, `exclusions`, `reading`, `ids`, `segments`, `touches`, `preflight`, `delivery` | The brief's section headings; for `depends` and `ids`, the line label or the front-matter key. `reading` is `none` when `commands.next` builds the reading from the segment's IDs |
| `terms.brief.planning-line` | The line the planning session adds to the segments section, or the front-matter key it sets, with a `<date>` placeholder |
| `terms.brief.segment-line` | The start of a segment line in the segments section, with `<M>`, and `<N>` when the line names the item too |
| `terms.brief.segment-subsection` | The level-3 heading that scopes tasks or reading to segments, with `<M>` |
| `terms.brief.high-risk-marker` | The marker on a high-risk segment line, or the segment's front-matter key, with `<kind>` |
| `terms.brief.agent-decides`, `terms.brief.owner-question` | The prefixes of pre-start checks the agent settles and the owner must answer |
| `terms.record.departures` | The record's one hand-written item, the departures from the brief |
| `terms.record.manual-checks`, `terms.record.sent-back`, `terms.record.fixes-after-done` | The headings of the record's three tables |

## Example

A hypothetical project with English documents split by feature ([documents.md](documents.md)), whose briefs keep their IDs in front matter. A project with documents in another language writes its own headings as the values; the keys stay in English. A project that keeps an acceptance checklist with an ID table instead names that section under `documents.id-table` and its brief's section headings under `terms.brief.ids` and `terms.brief.reading`.

```yaml
segmented-delivery: 1
reference: none
documents:
  rules: docs/records/README.md "Segmented delivery"
  layout: docs/AGENTS.md "Planning documents"
  board: docs/board.md
  briefs: docs/briefs/
  brief-format: docs/briefs/README.md "Brief format"
  acceptance: docs/records/README.md "Test titles"
  id-table: none
  records: docs/records/
  record-template: docs/records/README.md "Record template"
  review-checklist: docs/review-checklist.md
  open-questions: docs/intent/open-questions.md "Open questions"
  metrics: docs/records/metrics.jsonl
  scratch: .scratch/
commands:
  next: npm run next -- [--item <N> [--segment <M>]]
  deliver: npm run deliver -- --item <N> (--segment <M> | --accept)
  judge: npm run judge -- --item <N> --segment <M> [--score]
  metrics: npm run metrics -- --item <N> --segment <M> --transcript <file>
  acceptance: npm run check:acceptance -- --item <N>
  gate: npm run check
  e2e: npm run e2e
  format: npx prettier --write <files>
segments:
  max-ids: 6
  uncounted-ids: [R]
  high-risk: [authentication, authorization, migrations, concurrency, deleting data]
acceptance:
  owner: agent
  manual-check-judge: review
commit:
  segment-footer: "Refs: item <N> segment <M>"
  planning-footer: "Refs: item <N> planning"
  fix-footer: "Fixes: <sha>"
terms:
  now: { section: Now, doing: "Doing:", waiting: "Waiting on you:", trunk: "Trunk:", trunk-broken: "Broken:" }
  items: { section: Items }
  handoff: { section: Handoff }
  status:
    not-started: not started
    in-progress: in progress
    awaiting-acceptance: awaiting acceptance
    sent-back: sent back
    blocked: blocked
    done: done
    dropped: dropped
  brief:
    depends: "depends:"
    tasks: Tasks
    exclusions: Not in this item
    reading: none
    ids: "ids:"
    segments: Segments
    touches: Touched directories
    preflight: Before starting
    delivery: Delivery
    planning-line: "planned: <date>"
    segment-line: "Segment <M>:"
    segment-subsection: "### Segment <M>"
    high-risk-marker: "risk: <kind>"
    agent-decides: "Agent decides:"
    owner-question: "Ask the owner:"
  record:
    departures: Departures from the brief
    manual-checks: Manual checks
    sent-back: Sent back
    fixes-after-done: Fixes after done
```
