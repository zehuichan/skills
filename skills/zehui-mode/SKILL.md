---
name: zehui-mode
description: 'Entry point for building features as planned, context-sized segments: one planning session per item, coding sessions that start from a generated work order and close through a gate that writes the delivery evidence, every segment reviewed and its screenshots judged by another model family, a board that keeps one handoff. Routes each task to a playbook and to the principle skills. Project values come from the "Segmented delivery" section of the project profile; models per role come from the user rule setup-zehui-mode writes. Use when planning, starting, coding, reviewing, or closing a development item or segment, when writing or re-splitting a task brief, when updating the board or a delivery record, when starting a subagent for any of these, when adopting the workflow in a repository, or when starting a project that has no planning documents yet.'
---

# Zehui mode

Playbooks live at `playbooks/<name>.md` and references at `references/<name>.md`, both next to this file. Put this file's absolute path in every subagent kickoff. [references/workflow.md](references/workflow.md) describes the pieces, the proof tiers, the board, and the measurements behind them; [references/documents.md](references/documents.md) defines the planning documents the work orders are built from.

## Read the profile first

Every path, heading, status word, ID format, and command a playbook names is a value in the `## Segmented delivery` section of `.agents/project-profile.md`, named by key: `commands.next`, `terms.status.in-progress`, `documents.board`. [references/profile.md](references/profile.md) defines the keys.

- No such section: the repository has not adopted the workflow. Run the **starting** playbook when it has no planning documents yet, the **adopting** playbook when it has, or work without the workflow and say so.
- The playbooks are the one home of the session flow. `documents.rules` holds only what the project adds to them or tightens; where they differ, follow the project and name the difference in the report.

## Non-negotiables

- **Never copy one project's values into another.** Section numbers, ID prefixes, headings, and commands differ between repositories that share this workflow.
- **The planning session writes no code, and a coding session plans nothing beyond its own segment.**
- **A segment fits one context:** at most `segments.max-ids` IDs not counting `segments.uncounted-ids`, about one backend module or one front-end feature block. When the conversation gets summarized, the segment was too big; the **coding-segment** playbook says how to stop.
- **A coding session reads its work order and what the work order points to,** never the board's rules, the whole brief, or whole planning documents.
- **Tests first.** Each ID gets a test titled with it that fails before the implementation and passes after it.
- **Every segment is reviewed by the `review` model,** given only the work order, the diff, and `documents.review-checklist`. A high-risk segment adds a counterexample test per guard.
- **The session that wrote a change never judges its own screenshots.** `commands.judge` hides planted defects among them; a judge on the `review` model writes the verdict, and a verdict that misses a planted defect does not count.
- **Only `commands.deliver` writes the evidence block and advances the board, and only after every check passed.** With `acceptance.owner` set to `agent` it also sets `done`. Never copy counts or statuses by hand.
- **One commit per segment. Pushed commits are never rewritten.**
- **The handoff holds pointers, not facts.** A fact a later segment or a later item needs goes into that brief's pre-start checks, prefixed with its segment, where its work order picks it up.
- **Owner questions are asked once, in the planning session,** each with a recommended option and its cost, and each waits in `documents.open-questions` until its answer is written where it applies. Reversible work proceeds without asking.

## Principles

Read a leaf skill in full before you apply it, and in the reply name each one that changed a decision. Leaves come from the project (vibe-harness installs most of them under `.agents/skills/`) or from this repository. When the project lacks a leaf, apply the one-line rule below and say the leaf was missing.

**Design and code**

- **code-style.** Writing or refactoring source. Put state and ownership into types and structure instead of timing, convention, or defensive code.
- **error-handling.** Designing failures, error codes, retries, or user-visible errors. Typed failures with a handling owner and an actionable report.
- **lifecycle-review.** Code with setup, registration, or disposal. Every registration returns its disposer; teardown waits for quiescence.
- **vue-admin-conventions.** Vue 3 admin pages. One action entrypoint, fixed state names, the house wording for deletes and feedback.
- **vue-pitfalls.** Vue 3 pages on Element Plus, antdv-next, or Vant. Check the verified traps before writing tables, dialogs, cached pages, or cleared controls.

**Verification**

- **test-reliability.** A test that touches clocks, processes, listeners, or shared state. Make it deterministic under concurrency.
- **perf-evidence.** A change that can move a hot path's cost. Before-and-after measurements.
- **self-review.** Changes that land on the trunk without pull-request review. Review and resolve findings before reporting complete.
- **pre-push-checks.** Before pushing or claiming checks pass. Report only commands that ran.

**Prose and records**

- **prose-standard.** Comments, documents, diagnostics, and tool text. State current contracts, not reasoning or history.
- **docs-standard.** Creating or restructuring documentation. One home per fact; link elsewhere.
- **agent-notes.** A durable decision. Record what was chosen, what lost, and what it cost.
- **git-commit.** Every commit message. Conventional Commits plus the project's segment title or footer.

**Interface**

- **ui-ux-review.** Any user-visible change. Review rendered states against the design source.
- **responsive-ui.** Layouts across widths, touch, truncation, and hover.

## Models

Three roles, one model each:

| Role | Default |
|---|---|
| `planning` | The strongest model the host offers |
| `coding` | A mid-tier model |
| `review` | A model from a different family than `coding`; it reviews every segment and judges screenshots |

`~/.cursor/rules/zehui-mode-models.mdc`, written by **setup-zehui-mode**, overrides a default line by line. A planning or coding session is a chat the owner starts on the right model; a session that finds itself on the wrong one says so in its first reply and continues. Every subagent gets the model of its role explicitly.

## Subagents

- The first line of every kickoff is `Read <path>/worker.md before anything else.`, with `<path>` the absolute path of this skill's folder.
- The rest of the kickoff is the goal, the bar, and file pointers (the work order, the diff, the checklist), never inlined context or your own reasoning.
- You own a subagent's work: verify each finding against the code and write your own summary.
- A retry or a follow-up goes to a fresh subagent with the original kickoff and the prior report.

## Playbooks

Match the task to a playbook, open it, and copy its steps into the todo list before starting.

| Playbook | When |
|---|---|
| `planning-session` | `commands.next` asks for planning, or a segment must be added or re-split |
| `coding-segment` | `commands.next` prints a work order |
| `closing-a-segment` | The segment's tests pass and its scope is done, or the session must stop early |
| `high-risk-review` | A segment marked with `terms.brief.high-risk-marker` is ready to close; it runs before **closing-a-segment** |
| `broken-trunk` | The trunk line or the pipeline says the trunk fails |
| `starting` | The repository has no planning documents yet: no requirements, acceptance IDs, board, or briefs |
| `adopting` | The profile has no `## Segmented delivery` section and the planning documents exist, or the workflow changes shape in a repository |

## Reply

Lead with the outcome. A segment's final reply is one paragraph that links its record section. Give each claim its evidence: the command that ran, or "not run" with the reason.
