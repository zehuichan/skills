# Skeletons

The skeletons use the English words of the example in [profile.md](profile.md). A project writes its own `terms` values in their place and keeps the structure: the scripts parse these shapes.

## Board

```markdown
# Development board

What each development item has reached. Statuses, who changes them, and the start order: <documents.rules>.

## Now

- Doing: item 9, delivered through segment 3; next is segment 4.
- Waiting on you: item 8 lacks only one manual check; open questions in the plan.
- Trunk: last seen passing at <commit>.
- <Any other line the project keeps here; the scripts leave it alone.>

## Items

| # | Item | Owner | Status | Brief | Record | Note |
| --- | --- | --- | --- | --- | --- | --- |
| 9 | Sign-in and shell | Agent | in progress | [09](briefs/09-sign-in.md) | [09](records/09-sign-in.md) | delivered through segment 3 |

## Handoff

Each session replaces the entry below with its own, five lines.

### Item 9 segment 3 (<date>)

- Done: <one line>, see the [record](records/09-sign-in.md).
- Not done: <segments left, or the stash name>.
- Findings outside the brief: none / <pointer to where it was written>.
- Questions for you: none / <question>.
- Next: item 9 segment 4.
```

## Task brief

The front matter is the one home of which IDs each segment verifies; `commands.next` builds the reading from those IDs ([documents.md](documents.md)), so the brief lists no reading.

```markdown
---
depends: [5]
planned: <date>
segments:
  1: {ids: "F4-01 to F4-06"}
  2: {ids: "F4-07, G4 (the part this segment covers)", risk: migrations}
---

# Item N: <name>

## Tasks

- <A bullet that applies to every segment. Owner-blocked facts and their workarounds; cross-cutting rules to watch; who runs the manual checks.>

### Segment 1

- <One verifiable result, with its source as a path plus heading.>

### Segments 2 and 3

- <...>

## Not in this item

- <A tempting neighbour and the item it belongs to.>

## Segments

- Segment 1: <goal, one to three lines>.
- Segment 2: <goal>.

## Touched directories

<Directories, by the project's layout rules.>

## Before starting

- <A fact to confirm against the code.>
- Agent decides: <the concrete decision, written back by the planning session>.
- Ask the owner: <question, recommended option and its cost>.
- Segment 2: <a check only segment 2 needs>.

## Delivery

<Only what this item adds to the record template.>
```

A project that keeps an ID table and hand-written reading instead puts the dependency line (`Depends on: item 5 (<what this item uses from it>).`) under the title, adds `## Read` after the exclusions (bullets that name a section exactly, scoped by the same segment subsections, and a "Do not read" line) and `## IDs` (a copy of the item's row in the ID table), and writes the planning line and each segment's IDs and risk marker in the segments section.

## Work order

```markdown
# Work order: item N segment M (high risk: <kind>)

Brief: <path> (<title>)

## Goal

<The segment line.>

## IDs

- <ID> <definition, verbatim> (<verification method>)

## Tasks

- <Scoped bullets.>

## Read

- Code: `<path>` (<route or table>)
- Excerpted below: <label> (<length>)
- Prototype: `<anchor>`: <what to look at there>
- Read yourself: <pointer the script could not resolve>

<The reading rule line, citing coding-segment step 2.>

## Not in this item

- <Exclusions.>
- Later segment of this item: segment M+1 <goal>

## Settled decisions and checks

- <Scoped pre-start checks.>

High-risk segment: a counterexample test per guard, and the reviewer answers the checklist's high-risk questions.

## Excerpts

### <label> (<file>)

<Verbatim section text, its headings demoted so the shallowest is level 4.>
```

## Delivery record

```markdown
# Record: item N

## Segment M (<date>)

<!-- deliver --item N --segment M writes this block; do not edit, a rerun rewrites it -->

(Written by the deliver command: each ID's tests, the gate and end-to-end counts, the acceptance result, the judging result.)

<!-- end of the generated block -->

- [ ] Departures from the brief: none / each one here, written only here (a change to this item's scope or split also edits the brief in the same commit).

## Manual checks

| ID | Result | Date | By | Note |
| --- | --- | --- | --- | --- |

## Sent back

| Date | Reason | IDs added or struck | Fixing segment and commit |
| --- | --- | --- | --- |

## Fixes after done

| Date | Defect | Fixing commit | Test that covers it |
| --- | --- | --- | --- |
```

## Review checklist

One page. Every question is answered "yes" before delivery and links the rule that owns it; a "no" that stays unfixed goes into the record's review item with its reason.

```markdown
# Review checklist

## Scope

- Does the change deliver the work order's goal and IDs, and nothing on its exclusions?
- Did each ID's test, titled with the ID, fail before the implementation and pass after it?
- Is each cross-cutting rule (`segments.uncounted-ids`) this change touches covered by a test of this segment, not only by an earlier one?
- Is each departure from the brief written once, in the record?

## <Project> product rules

- <One question per product rule a reviewer can answer from the diff, linking the rule.>

## Structure

- <Layering, ownership, migrations, extension points: one question each, linking the page that owns the rule.>

## High-risk segments

- Does each guard have a counterexample test that failed with the guard removed?
- Authorization: does every path, including alternate callers, reach the same decision?
- Concurrency: do two simultaneous requests leave the same state as the same two in sequence?
- Deleting data: is the deletion recoverable as specified, and does nothing still reference what was removed?

## Prose

- Do comments and documents state current contracts? Does a changed documented behavior update its owning page in the same commit?
```
