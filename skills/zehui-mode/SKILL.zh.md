# Zehui mode

> 中文阅读版，与 [SKILL.md](SKILL.md) 章节一一对应。agent 读取 `SKILL.md`；两者不一致时以 `SKILL.md` 为准。剧本、references 和 `worker.md` 仅有英文版。

剧本在 `playbooks/<name>.md`，references 在 `references/<name>.md`，都和这个文件放在一起。每个子代理的开场都带上这个文件的绝对路径。[references/workflow.md](references/workflow.md) 讲各个部件、证明分档、看板，以及这套做法背后的测量；[references/documents.md](references/documents.md) 定义工单从中拼出来的规划文档。

## 先读 profile

剧本里提到的路径、标题、状态词、编号格式、命令，都是 `.agents/project-profile.md` 里 `## Segmented delivery` 一节的值，用键指代：`commands.next`、`terms.status.in-progress`、`documents.board`。键的定义见 [references/profile.md](references/profile.md)。

- 没有这一节：这个仓还没采用这套流程。还没有规划文档的跑 **starting** 剧本，已经有的跑 **adopting** 剧本；或者不用这套流程干活并说明。
- 剧本是会话流程的唯一出处。`documents.rules` 只写项目在剧本之上加的、收紧的；两边不一样时照项目的来，并在报告里说出不一样的地方。

## 不让步的规矩

- **一个项目的值不抄到另一个项目。** 共用这套流程的仓，节号、编号前缀、标题、命令都不一样。
- **规划会话不写代码；写代码的会话只管自己这一段，不替后面的段做规划。**
- **一段装得进一次会话：** 不算 `segments.uncounted-ids`，最多 `segments.max-ids` 个编号，大约一个后端模块或一块前端功能。对话被自动总结了，就是这一段切大了；怎么收手见 **coding-segment** 剧本。
- **写代码的会话只读工单和工单指向的内容，** 不读看板的规矩、整份简报、整份规划文档。
- **先写用例。** 每个编号一条用例，标题带上编号，实现之前先失败，实现之后通过。
- **每一段都由 `review` 模型复查，** 只给它工单、diff 和 `documents.review-checklist`。高风险段每道守卫再加一条反例用例。
- **写改动的会话不评自己的截图。** `commands.judge` 在截图里混进埋了缺陷的副本；评判由 `review` 模型写，漏判一处埋的缺陷就不算数。
- **只有 `commands.deliver` 写证据块、推进看板，而且只在每项检查都过了之后。** `acceptance.owner` 是 `agent` 时，「完成」也由它改。数字和状态一律不手抄。
- **一段一个提交。推上去的提交不改写。**
- **交接只放指针，不放事实。** 后面的段或后面的条目要知道的，写进那一份简报的开工前核对，标上段号，它的工单会带上。
- **要问负责人的，在规划会话里一次问完，** 每个问题带一个推荐选项和它的代价，在 `documents.open-questions` 里挂到答案写进受影响的地方为止。能撤回的事直接做，不问。

## 原则

用一个叶子技能之前先把它读完；回复里点名每一个改变了决定的叶子。叶子来自项目（vibe-harness 把大部分装在 `.agents/skills/`），或者来自这个仓。项目里没有某个叶子时，照下面那一句做，并说明缺了这个叶子。

**设计和代码**

- **code-style。** 写或重构源码。状态和归属放进类型和结构，不靠时序、约定或防御代码。
- **error-handling。** 设计失败、错误码、重试、给用户看的错误。失败有类型、有负责处理的地方、报告能照着做。
- **lifecycle-review。** 有初始化、注册、销毁的代码。每次注册都返回撤销的办法，拆除时等到静止。
- **vue-admin-conventions。** Vue 3 后台页面。一个动作入口、固定的状态名、删除和反馈的统一措辞。
- **vue-pitfalls。** 用 Element Plus、antdv-next、Vant 的 Vue 3 页面。写表格、弹窗、缓存页、清空控件之前先看验证过的陷阱。

**验证**

- **test-reliability。** 用到时钟、进程、监听端口、共享状态的用例。并发下也要结果确定。
- **perf-evidence。** 可能改变热点路径开销的改动。给出改动前后的测量。
- **self-review。** 不经拉取请求评审、直接进主干的改动。报告完成之前自己复查并处理发现。
- **pre-push-checks。** 推送或声称检查通过之前。只报真跑过的命令。

**文字和记录**

- **prose-standard。** 注释、文档、诊断信息、工具文字。写现在的约定，不写推理过程和历史。
- **docs-standard。** 新建或重组文档。一个事实一个出处，别处链过去。
- **agent-notes。** 需要长期留存的决定。写清选了什么、放弃了什么、代价是什么。
- **git-commit。** 每一条提交说明。Conventional Commits，加上项目的段标题或脚注。

**界面**

- **ui-ux-review。** 用户看得到的改动。对着设计来源看渲染出来的各种状态。
- **responsive-ui。** 不同宽度的布局、触屏、截断、悬停。

## 模型

三个角色，各一个模型：

| 角色 | 默认 |
|---|---|
| `planning` | 宿主能提供的最强模型 |
| `coding` | 中档模型 |
| `review` | 和 `coding` 不同家族的模型；每段的复查和截图评判都由它做 |

**setup-zehui-mode** 写的 `~/.cursor/rules/zehui-mode-models.mdc` 逐行覆盖默认值。规划会话和写代码的会话是负责人用对的模型开的对话；会话发现自己用错了模型，在第一条回复里说出来，然后接着做。每个子代理都显式指定它那个角色的模型。

## 子代理

- 每个子代理开场的第一行是 `Read <path>/worker.md before anything else.`，`<path>` 是这个技能目录的绝对路径。
- 开场其余部分只写目标、标准和文件指针（工单、diff、复查清单），不贴上下文，也不贴自己的推理。
- 子代理的产出归你负责：每条发现都对着代码核实，总结自己写。
- 重试或跟进交给一个新的子代理，带上原来的开场和上一个子代理的报告。

## 剧本

按任务挑一个剧本，打开它，开工前把步骤抄进待办列表。

| 剧本 | 什么时候用 |
|---|---|
| `planning-session` | `commands.next` 要求先规划，或者要加一段、重新切段 |
| `coding-segment` | `commands.next` 打出了工单 |
| `closing-a-segment` | 这一段的用例都过了、范围做完了，或者会话得提前收手 |
| `high-risk-review` | 标了 `terms.brief.high-risk-marker` 的段准备收尾；在 **closing-a-segment** 之前跑 |
| `broken-trunk` | 主干那一行或流水线说主干挂了 |
| `starting` | 仓里还没有规划文档：没有需求、验收编号、看板、简报 |
| `adopting` | profile 里没有 `## Segmented delivery` 一节而规划文档已经有了，或者这套流程在某个仓里要改样子 |

## 回复

先说结果。一段收尾时的回复只写一段话，带上它在开发记录里那一节的链接。每个说法给出证据：跑过的命令，或者写「没跑」和原因。
