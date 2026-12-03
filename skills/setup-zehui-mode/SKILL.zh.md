# 设置 zehui-mode

> 中文阅读版，与 [SKILL.md](SKILL.md) 章节一一对应。agent 读取 `SKILL.md`；两者不一致时以 `SKILL.md` 为准。

写 `~/.cursor/rules/zehui-mode-models.mdc`：一条始终生效的用户规则，写明 zehui-mode 每个角色用哪个模型。模型取决于各人的宿主和套餐，所以不写进项目的 profile。

## 步骤

1. **探测模型。** 列出这个会话能传给子代理的模型名，这是最靠得住的来源。一个都探测不到，就请用户贴出能用的模型名。没确认过的模型名不写。`inherit-parent` 总是有效：这个角色用对话本身的模型。
2. **读现有选择。** 规则已经存在，就把里面每个角色那一行当作现有选择；不存在，从 [zehui-mode](../zehui-mode/SKILL.zh.md#模型) 的默认值起步。
3. **给出建议。**
   - `planning`：探测到的最强模型，推理档位开到最高。
   - `coding`：探测到的中档模型，推理档位开高。
   - `review`：和 `coding` 不同家族的模型里最强的那个。探测到的全是一个家族时写 `none`，并说明高风险段的复查会记「没跑」。
4. **确认。** 把每个角色和对应模型列出来，用 AskQuestion 问照用还是改哪个角色，选项给探测到的模型名和 `inherit-parent`。规划会话和写代码的会话是用户自己开的对话，所以这两行是告诉用户开对话时选哪个模型；复查那一行原样传给子代理。
5. **校验。** 写下的每个模型名都在探测到的范围里，或者是 `inherit-parent`、`none`；`review` 和 `coding` 不是同一家族。不满足就重新问。
6. **写规则**，整份覆盖，重跑结果不变：

   ```
   ---
   description: zehui-mode per-role models (overrides the skill defaults)
   alwaysApply: true
   ---
   # zehui-mode models. One line per role; delete a line to fall back to the skill default.
   # planning and coding: the model to start that session's chat on. review: passed to the reviewing subagent.
   planning: <slug>
   coding: <slug>
   review: <slug or none>
   ```

7. **报告**：规则从新开的对话起生效，重跑这个技能可以改。
