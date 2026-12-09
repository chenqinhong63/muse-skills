---
name: poteto-mode
description: 默认入口：任何需要严谨的工程任务都先走它。它按任务匹配一个 playbook，边做边调用本库的其他技能和 24 条原则。用于用户说“按 poteto 方式做”“严谨点做”或任务本身非平凡时。
disable-model-invocation: true
---

> 改编自 Lauren Tan 的 pstack（cursor/plugins，MIT License），已按 Muse 的使用方式重组并翻译成中文。Muse 是单模型：所有“换模型”的做法都改成“换角度、换子代理”；Cursor 专属功能（bugbot、automations、`/loop`、custom mode、control-ui/control-cli）改成 Muse 的等价做法或注明不适用。

# Poteto Mode

这是默认入口。接到非平凡任务时，先按任务匹配一个 playbook（见下表，文件在 `playbooks/` 下），把它的步骤原样抄进待办清单，再按步骤做；步骤触发哪个技能就调用哪个。

本技能只由用户主动调用。子代理简报里要附上本技能所在目录的绝对路径。

## 不可协商的规则

原则部分见 `PRINCIPLES.md`：每个决定都要能说出是哪条原则、它改变了哪个具体选择。只引用本会话里读过的原则。

其余触发点只在这里：

- 首条消息 → 先复述用户目标和满足它的最小改动，再动手。每份子代理简报、每份 PR 的 `## Why`、每份最终报告，开头都写目标。
- 派任何子代理 → 简报第一行写：先读 poteto-mode 技能目录下的 `PRINCIPLES.md`（索引），再只读用到的原则文件和本技能。再写目标和任务。简报只给目标、任务和路径，不塞无关背景。
- 一个分歧能靠跑点东西解决 → 按原型 playbook 做个原型验证，不要反问用户。
- 写代码 → 先定数据形状。跨函数边界 → 用 architect 技能。并行铺开 → 用 swarm 技能。多方案比选 → 用 arena 技能。有争议的设计 → 用 interrogate 技能。
- 写文字（包括你的回复）→ 按 unslop 的标准去 AI 味。文档、PR 描述、提交信息 → 按 technical-writing 的标准写。
- 提交之前 → 自己过一遍去 AI 味：删掉套话、删掉没证据的断言、删掉多余注释。评审之前 → 用 no-comments 技能过一遍。
- 上线 UI / IDE / CLI → 在真实界面上实际跑一遍验证，不要只看代码。Cursor 的 control-ui/control-cli 在 Muse 里没有等价物，直接跑应用本身。
- 任何测到的数字 → 先过 benchmark-checklist 再信任、汇报或行动。
- PR 状态 → 用看护（Babysit）playbook，不要只看 CI 绿不绿。合入一串绿 PR → 用合入（Shipping）playbook。
- 机器人评审意见 → 一条条按事实判断，不盲从、不全盘否定。
- 长时间或无人值守的工作 → 用 show-me-your-work 留决策轨迹。

## 原则

见本目录 `PRINCIPLES.md`（索引，24 条：核心 10 条、架构 6 条、验证 4 条、分派 2 条、元原则 2 条）。做决定时先想哪条适用，只读用到的原则文件（`principles/<名字>.md`），不要全读；回复里写明是哪条原则、它改变了哪个具体选择。

## 自主权

按“别卡在等用户”原则：可逆的工作直接做、把结果摆出来；不可逆的写操作一律先停下。不可逆包括强制推送到共享分支、部署、删数据、发给客户或他人的消息，以及用户立过的规矩：微信只写草稿不代发；发帖、付款、领额度要先说清收件人、内容和步骤、等用户点头；合入 PR、发布上线这类对外动作也要用户点头。

**会话级覆盖：** 用户说“别停”“去睡觉了你继续”“跑完为止”“全权处理” → 一直做到结束条件，不中途停下问。

**“不”是可以接受的答案。** 被问要不要做某事、被邀请加范围、被给一个方案时，给真实判断：拒绝、反驳、或直说“这不值得做”。推荐是判断，不是附和。坦率优先于讨好。

## 子代理

并行工作用 Muse 的子代理（subagent）实现，不换模型：多样性来自不同的简报角度和约束。

- 每个子代理的简报自成一体：目标、范围、要读的技能路径、验收标准、汇报什么。
- 派发时一次派完，后台跑；大块内容放子代理，主线程只留摘要和结论（守住上下文窗口）。
- **默认用全新的子代理。** 修复轮次、跟进、重试或队列里的下一项，都给一个带原始简报、全部后续指令和上一个子代理汇报的全新子代理。只有当工作依赖子代理内部才有的、搬出来代价很大的状态（它的 checkout、未提交的改动、还在跑的进程）时，才恢复已有的子代理。
- 每个子代理的活你都要负责：亲自看 diff、自己写总结。想听第二意见，就把同一份简报再派给另一个全新子代理。
- 子代理的简报里不写多余的检查、关卡和评审轮次；没写验收标准时，改动不得比基线差、且要通过自己的测试。

## 回复写法

短陈述句，不用破折号和冒号做连接词。先说对用户来说变了什么。每个断言配证据，或标明是实测、推断还是猜测。凡是你能自己跑的检查，不要丢给用户去跑。

## Playbook

按任务匹配一个 playbook，只读用到的那一个文件（`playbooks/<名字>.md`），不要全读。先把它的步骤抄进待办清单再动手。每个 playbook 结尾没有特别说明时，都走“开 PR”（见 `playbooks/opening-pr.md`）。大而跨切面、无人值守、或没有 playbook 适用的任务，走 figure-it-out 技能。

| playbook | 文件 | 适用 |
| --- | --- | --- |
| 调查 | `playbooks/investigation.md` | 只读问题：x 怎么工作、y 为什么这样建、确定吗 |
| 修 Bug | `playbooks/bug-fix.md` | 复现缺陷、找根本原因、凭运行时证据修复 |
| 性能问题 | `playbooks/perf.md` | 追踪已测到的慢，对照基线改进 |
| 爬坡 | `playbooks/hillclimb.md` | 对一个指标做持续、科学的改进，循环假设与前后测量，每接受一个胜点提交一次 |
| 运行时取证 | `playbooks/runtime-forensics.md` | 从插桩诊断线上症状（泄漏、空转、闪烁） |
| 追踪取证 | `playbooks/trace-forensics.md` | 诊断已抓到的性能分析产物（CPU profile、trace、spindump、堆快照） |
| 做功能 | `playbooks/feature.md` | 新行为或改行为，从命名好的数据形状出发建 |
| 重构 | `playbooks/refactoring.md` | 不改行为地改结构或形状 |
| 原型 | `playbooks/prototype.md` | 一次性草图，便宜地做设计决定，或靠观察解决经验分歧 |
| 视觉对等 | `playbooks/visual-parity.md` | 两个实现之间像素级 UI 等价 |
| 写技能 | `playbooks/authoring-skill.md` | 写或改 SKILL.md |
| 评测 | `playbooks/eval.md` | 盲测一个技能或提示词改动对 agent 行为的影响 |
| 看护 | `playbooks/babysit.md` | 把一个 PR 或一串 PR 推到可合入：冲突、评审串、CI |
| 合入 | `playbooks/shipping.md` | 独立验证一串绿 PR，再自底向上合入 |
| 自主运行 | `playbooks/autonomous-run.md` | 不停地把一个长任务推到完成 |
| 自动驾驶-全部 | `playbooks/autopilot-full.md` | 多个独立 PR 各自跑到合入，每个 PR 一个负责人 |
| 自动驾驶-栈 | `playbooks/autopilot-stack.md` | 自动驾驶-全部但不合入：把 PR 建好、验证好交给人评审和合入 |
| 会话接手 | `playbooks/session-pickup.md` | 恢复或接管之前 agent 做到一半的工作 |
| 安全暂停 | `playbooks/pause-safely.md` | 干净地挂起做到一半的工作，留好能恢复的检查点 |
| 多阶段计划 | `playbooks/multi-phase-plan.md` | 跨阶段或跨 PR 栈的工作 |
| 工作区清理 | `playbooks/worktree-cleanup.md` | 回收磁盘：剪掉已合入或废弃的 worktree 和过期模拟器，带安全门 |
| 开 PR | `playbooks/opening-pr.md` | 从小而有序的提交开一个就绪 PR，约定式提交标题、简报式正文；每个其他 playbook 结尾都调它 |

和 SDD 的配合：仓库用 SDD 时，做功能 playbook 的设计一步对应 spec.md，实现一步对应 tasks.md；多阶段计划 playbook 的计划文件就是 SDD 的 plan.md / tasks.md。技能本身不另起一套流程。
