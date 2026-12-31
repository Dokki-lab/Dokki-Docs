---
title: "第三课：用好 AI 幕僚长与专职 Agent，管住权限和预算"
canonical: "https://dokki.one/pub/docs/quickstart-agents"
source_url: "https://dokki.one/pub/docs/quickstart-agents"
updated_at: "2026-12-31T02:59:22.172055+00:00"
generated_by: Dokki
---

# 第三课：用好 AI 幕僚长与专职 Agent，管住权限和预算

用好 Dokki 里的 AI，需要分清默认 AI 幕僚长与专职 Agent 的分工，再用权限、确认卡和预算管住行动边界。 AI Chief of Staff vs Dedicated Agents and three safety boundaries 左图是 AI 幕僚长和专职 Agent 的分工，右图是管住 AI 行动范围的三道边界。 临时和跨事协调找 AI 幕僚长，固定重复的工作建专职 Ag

Canonical source: [https://dokki.one/pub/docs/quickstart-agents](https://dokki.one/pub/docs/quickstart-agents)

用好 Dokki 里的 AI，需要分清默认 AI 幕僚长与专职 Agent 的分工，再用权限、确认卡和预算管住行动边界。

*左图是 AI 幕僚长和专职 Agent 的分工，右图是管住 AI 行动范围的三道边界。*

## 临时和跨事协调找 AI 幕僚长，固定重复的工作建专职 Agent

打开右侧 AI 面板发起新对话时，默认回答的是你的 **AI 幕僚长**（**Dokki**）。个人账户和每个组织里，你都各有一个独立的 Dokki。

如果有一件事要按固定标准重复执行，例如每周五 17:00 读取任务表写周报，或者按员工手册回答请假和报销问题，新建一位专职 **Agent** 更合适。把固定做法写成一份说明挂给它，这份说明叫 **技能**（**Skill**）。再给它配上参考资料、长期记忆和定时任务，到点它就会按要求执行。

| 你想做的事 | 用谁 |
| --- | --- |
| 提出一个想法，拆成计划或协调多件事 | 默认的 **AI 幕僚长**（Dokki） |
| 汇总其他 Agent 做了什么、哪些事等你处理 | 默认的 **AI 幕僚长**（Dokki） |
| 让 AI 帮你新建、改设置或暂停某个 Agent | 默认的 **AI 幕僚长**（Dokki） |
| 一件固定的事，按固定做法和排班反复执行 | 新建 **专职 Agent** |
| 做成一个给同事或全公司共用的助手 | 新建专职 Agent 后分享给同事，或发布为 **组织 Agent**（默认 Dokki 不能分享） |

点击左侧主导航的 **Agents**，默认进入像素风格的 **办公室**，可以看到每位 Agent 正在忙什么、有几件事等你处理。切换到 **团队** → **组织图**，能直接看到你、AI 幕僚长和各专职 Agent 的汇报关系。

详细操作见 [认识你的 AI 幕僚长](https://dokki.one/pub/docs/%E8%AE%A4%E8%AF%86%E4%BD%A0%E7%9A%84-ai-%E5%B9%95%E5%83%9A%E9%95%BF)、[认识 Agents](https://dokki.one/pub/docs/agents)、[创建 Agent](https://dokki.one/pub/docs/install-and-customize)、[技能与记忆](https://dokki.one/pub/docs/memory-skills-and-connections)、[让 Agent 定时工作](https://dokki.one/pub/docs/runs-and-schedules)、[分享 Agent](https://dokki.one/pub/docs/%E5%88%86%E4%BA%AB-agent) 和 [认识组织 Agent](https://dokki.one/pub/docs/organization-agents)。实战示例见 [建一个每周写周报的 Agent](https://dokki.one/pub/docs/%E5%BB%BA%E4%B8%80%E4%B8%AA%E6%AF%8F%E5%91%A8%E5%86%99%E5%91%A8%E6%8A%A5%E7%9A%84-agent)。

## 权限、确认卡和预算上限管住 AI 的行动边界

1. **权限和人一致。** Agent 只能访问你本人有权打开的内容。在群聊里使用组织 Agent 时，默认只读取公司配给它的共享资料，不会把你的私人文档带进群里。
2. **关键动作前先等你确认。** 删除资源、对外寄信，或你要求先核对的决定，Agent 都会在对话里弹出确认卡，写明问题、推荐选项和理由。同一条请求会同步出现在左侧 **待办** 的 **给我的** → **要你决定** 下（标为 **待你批准**、**需要你补充** 或 **待你评审**），你确认后它才继续执行。
3. **预算上限可控，文档改动可回退。** AI 消耗的用量点数叫 **Credits**。在 **Agents** → **预算** 里可以给每位 Agent 单独设每日、每周或每月的 Credits 上限，到达上限自动暂停。AI 修改过的文档会留在版本历史里，随时可以还原。

> **注意：** AI 写入普通文档和表格时会直接保存，不会逐行弹窗确认。重要表格或正式对外文档在交由 AI 批量修改前，先让它列出修改清单给你核对，或在改完后检查一遍。

详细操作见 [目标、值守与预算](https://dokki.one/pub/docs/%E7%9B%AE%E6%A0%87-%E5%80%BC%E5%AE%88%E4%B8%8E%E9%A2%84%E7%AE%97)、[待办](https://dokki.one/pub/docs/%E5%BE%85%E5%8A%9E)、[权限如何生效](https://dokki.one/pub/docs/how-permissions-are-decided) 和 [模型与额度](https://dokki.one/pub/docs/models-and-usage)。

上一课：[第二课](https://dokki.one/pub/docs/quickstart-create) · 下一课：[第四课：把开会、沟通和旧工具接进工作区](https://dokki.one/pub/docs/quickstart-meetings-and-connect)

---

*适用版本：v1.114.0 · 最后核对：2026-12-31*

---

Published from Dokki.
