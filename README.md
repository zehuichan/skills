# skills

[English](README.md) | [简体中文](README.zh.md)

Agent skills for Vue 3 business pages (PC back office, H5, mini-program) and for the agent workflow that builds them, distilled from 10+ years of business-frontend work. They record only what was checked: pitfalls verified against library source or reproduced, conventions counted in a production codebase, workflows measured in the projects that run them.

## Scope

These skills carry three kinds of knowledge, and nothing else:

- **Library facts that are library-version-specific.** What `el-select` writes when cleared, when `KeepAlive` skips a page. Only recorded after reading the source or reproducing the failure.
- **House conventions that repeat across projects.** One action entrypoint, fixed state names, where errors are reported. Only recorded after counting them in real code, so the rule states its own evidence.
- **Agent workflows that repeat across projects.** How development is planned, cut into sessions, proved, and handed off. Only recorded after running in a real project, with the measurements that shaped it. The skill holds the mechanism; each project's values (paths, headings, ID formats, commands) live in that project's profile.

Project facts stay out: proxy targets, menu sources, one business module's own logic. Those belong in that project's `AGENTS.md`, which is the only place that can stay true.

A rule that a formatter, a wrapper component, or a lint rule already enforces does not go in a skill — it would be restated and would drift.

## Install

```sh
npx skills add zehuichan/skills
```

Or copy the `skills/<name>/` directories you want into a project's `.agents/skills/` (Cursor, Codex) or `.cursor/skills/`. Each skill stands alone: its adapter table, playbooks, and references travel with it. In Cursor the repository also installs as a plugin (`.cursor-plugin/plugin.json`). After installing `zehui-mode`, run `/setup-zehui-mode` once per machine to pick the model for each role.

## Skills

| Skill | Use |
|---|---|
| `vue-pitfalls` | Verified traps, each with symptom, cause, fix, and the source it was checked in: keep-alive name matching, table selection cleared when data is replaced, echo-hook timing, close/cancel double-binding that depends on the wrapper's emits, close firing after a successful save, cleared controls emitting different empty values, a date picker writing a `Date` |
| `vue-admin-conventions` | House conventions for admin pages, each with the count that made it a rule: one `handleActions` entrypoint, fixed list state names, the view trusting the response envelope, comments only for business rules, named template handlers, `null` form defaults, permission codes and dict lookups, delete and feedback wording, modal and drawer event bindings |
| `zehui-mode` | The entry point for building features as planned, context-sized segments. Non-negotiables, an index of the principle skills it applies, models per role, and playbooks: starting a project with no planning documents, planning session, coding segment, closing a segment, high-risk review, broken trunk, adopting. Project values come from the profile's "Segmented delivery" section |
| `setup-zehui-mode` | Writes the user rule that names the model for each `zehui-mode` role (planning, coding, review) |

## How it works

- **Every entry names its evidence.** A pitfall says which library version's source was read, or which failure was reproduced. A convention says how many files follow it. A claim that is still a hypothesis goes in the library reference under "Unverified", not in the entry.
- **Adapters map roles to libraries.** The `## Adapters` section of a skill is a small table: role by PC / Element Plus, PC / antdv-next, H5 / Vant. Mini-program is not mapped yet.
- **References hold library specifics.** `vue-pitfalls/references/<library>.md` records what has been verified for that library. A library with no reference is read from source before any claim is made about it.
- **Adding a platform or library** adds a column to the adapter table and one reference file.
- **Workflows are a router plus playbooks.** `zehui-mode` holds the rules that apply to every session and routes each task to one playbook, whose steps the agent copies into its todo list. Principles are not restated: the router names the leaf skill (from vibe-harness in the project, or from this repository) and when it applies. A subagent's kickoff starts by pointing at `worker.md`, so the rules reach it too.
- **Agents read `SKILL.md`.** `SKILL.zh.md` is the Chinese reading copy with the same sections, in the same order.

## Contributing

- A pitfall is recorded only after its source was read or the failure was reproduced; say which, and name the library version.
- A convention is recorded only after counting it, or after pointing at the decision that made it. A rule with a low count is stated with that count rather than dropped — the code may simply be drifting, and the entry should say so.
- When a measurement contradicts an existing entry, fix the entry. An earlier version of the close/cancel pitfall claimed the double binding was always wrong; counting 43 files showed it is safe on a modal wrapper that does not declare `close`.
- Before adding a skill, check whether a lint rule or the library's own tooling already does the job; measure it on real code rather than assuming.
- `SKILL.md` is authoritative. Change `SKILL.zh.md` in the same commit.
- Keep project names out of skill bodies.
