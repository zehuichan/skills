# Planning documents

The shape of a planning corpus split by feature, which `commands.next` builds work orders from. A project names the directories and files in its own language and defines them on the page `documents.layout` names; the structure stays. [workflow.md](workflow.md#why-it-is-built-this-way) records the restructuring this shape came from.

## The tree

| Part | Holds |
|---|---|
| Intent | Why the product exists and for whom: goals with their stop conditions, risks, product rules (`G` IDs), scope with what is not built, roles and their flows, open questions (`documents.open-questions`) |
| Features | One directory per feature, named by its two-digit `F` number and name, holding three files: requirement, acceptance, design |
| Architecture | How the system is built: an overview with the directory layout, permissions, interface conventions, data conventions, one page per key part, and the technical acceptance page (`T` IDs) |
| Briefs | One brief per development item (`documents.briefs`) |
| Records | One delivery record per item, and the page holding the record template (`documents.records`, `documents.record-template`) |
| Prototype | One file, never split; requirements name its anchors |
| Design system | The only source of visual values; the prototype and the app read it |
| Board | `documents.board` |

## IDs

| Family | Defined in | Notes |
|---|---|---|
| `F<n>-NN` | The feature's acceptance page, one table row each | A long standard is split into lettered sub-IDs (`F7-05a`); the parent row keeps its place, its standard starts with the project's split marker, lists every sub-ID, and adds only what they share |
| `T<n>` | The technical acceptance page | Its front matter maps each `T` number to the architecture pages it depends on |
| `G<n>` | The product rules page, each with how it is checked | Cross-cutting rules every segment watches; usually `segments.uncounted-ids` |

A struck ID stays struck with its reason in the standard, and its number is never reused. Test titles start with the ID (`documents.acceptance` states the exact form).

## Skeletons

| Document | Front matter | Headings, in order |
|---|---|---|
| Requirement | `id` (`F<n>`, matching the directory number), `name`, `prototype` (anchor → what to look at there), `design` (headings of the design system) | Title `F<n> <name>`, then who, scenario, what it does, what it does not do. Each line of "what it does" ends with the IDs that verify it; the standards stay in the acceptance page |
| Acceptance | none | Title, then one table: ID, standard, verification method |
| Design | `architecture` (pages under the architecture part) | Title, then routes, tables, implemented; one level-3 section per route or table not yet built. Once a route has its contract or a table its schema, the section goes and "implemented" links the code |
| Brief | See [templates.md](templates.md#task-brief) | The same |
| Intent and architecture pages | none, except the technical acceptance page's map | One level-1 title; no section numbers in headings |

A prototype anchor is an element ID or an attribute selector that occurs in the prototype file.

## Rules

Write these on the `documents.layout` page, one line each, naming the check that enforces it:

- Split documents by subject; documents of one kind share the skeleton above. (skeleton check)
- Each ID is defined in exactly one row of its home; elsewhere write only the ID, never its standard. (skeleton check)
- Which IDs a segment verifies lives only in its brief's front matter; the board, indexes, and work orders are built from it, never copied by hand. (skeleton check)
- Data a tool reads goes in front matter; text for people and agents goes in the body. (skeleton check)
- Write one rule per line. (review)
- Cite a document as its path plus a heading; never cite a section number, and never put two citations in one pair of parentheses. (reference check)
- A delivered route or table keeps no section of its own; its design page links the contract or schema file instead. (reference check)

## Checks

Items of the acceptance check that `commands.acceptance` runs. Each carries a test that feeds it a bad case and asserts the rejection.

- **Skeleton.** Every feature directory holds its three files; front matter and headings follow the skeletons; the `F` number matches the directory; each ID is defined once; every prototype anchor occurs in the prototype and every design-system heading in the design system; brief front matter parses and names only defined IDs.
- **References.** Every link and every quoted path plus heading resolves; retired document names, section numbers, and parenthesized lists of citations are rejected. Text that only looks like a citation goes in an exemption list written once with the check; an entry whose text is gone fails, and review rejects added entries, so the list only shrinks.
- **IDs to tests.** Every ID of a delivered segment has a test titled with it.
