---
name: implement
description: 按 spec 或任务单实施一小块工作，收尾做 code-review。用于按 spec.md / tasks.md 里的某个任务、或 issue tracker 里的某个 ticket 写代码时。
---

改编自 mattpocock/skills（MIT 协议）。

# 实施

按用户给的 spec 或任务单实施。

如果用户给了任务编号（tasks.md 里的 `TASK-*`，或 issue tracker 里的 ticket），先取到它的内容（和它关联的 spec，如果有的话），开工前报一下标题。如果编号有歧义，先问清楚。

如果这批任务在 tasks.md 里有确认门，先确认确认门通过了再写代码；没过就停下，告诉用户。

在事先约好的接缝处调用 tdd 技能，能用就用。

经常跑类型检查，单个测试文件经常跑，全部测试套件最后跑一次。

做完提交到当前分支（本地提交）。

然后调用 code-review 技能审这份工作，审出的问题再提交一轮修复。
