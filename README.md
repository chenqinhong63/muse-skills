# muse-skills

给 Muse 用的中文工程技能库。改编自三个上游（均为 MIT License），按 Muse 的使用习惯重组并翻译成中文：

- [mattpocock/skills](https://github.com/mattpocock/skills)（Matt Pocock）：日常工程技能，需求、TDD、审查、架构。
- [pstack](https://github.com/cursor/plugins/tree/main/pstack)（Lauren Tan，cursor/plugins）：严谨工程技能包，入口 `poteto-mode` 含 22 个 playbook + 24 条原则。
- [muse-active-learning](https://github.com/shuo4476-ship-it/muse-active-learning)（shuo4476-ship-it，思路来自 @HoneyBiu）：卡住时主动学习，验证后记进方法库，达标升级为独立 skill。

两个上游的技能按任务去重合并：重名的 tdd、teach 各取两家之长合并成一份；其余互补的都保留。

## 任务 → 技能对照

| 你要做的事 | 调哪个技能 |
|---|---|
| 不知道该用哪个技能 | `ask-muse`（路由器，先问它） |
| 要严谨的工程活（修 Bug、做功能、重构、发版） | `poteto-mode`（默认入口，22 个 playbook + 24 条原则） |
| 动手前把需求问透 | `grill-me`（轻量追问，不产文档）/ `grill-with-docs`（追问 + 建术语表 + 写 ADR） |
| 把讨论整理成规格 | `to-spec`（输出到 SDD 的 spec.md / tasks.md） |
| 按规格实施一小块 | `implement`（收尾做 code-review） |
| 整份 spec 一次做完 | `implement-spec` |
| 把代码部署到服务器上线 | `deploy`（备份、串行构建、验证、回滚） |
| 先写测试再写代码 | `tdd`（红绿重构；修 Bug 时先写失败的回归测试） |
| 程序坏了、报错、变慢 | `diagnosing-bugs`（六阶段诊断） |
| 审一段改动 | `code-review`（规范 + 规格双轴）；想让对手弄坏它再审 `interrogate` |
| 发 PR | `pr` |
| 优化架构、代码越来越难改 | `improve-codebase-architecture`（扫描 + 可视化报告）/ `codebase-design`（深模块原则） |
| 写代码前先定模块形状 | `architect`（调用方用法、类型、模块形状） |
| 统一术语、记架构决策 | `domain-modeling`（GLOSSARY.md + ADR） |
| 查一个主题、核对事实 | `research`（带引用的结论文件） |
| 弄清一个子系统怎么工作 | `how`（走读）；为什么建成这样 `why`（从提交记录找依据） |
| 小改动会波及什么 | `blast-radius`（跑代码证明） |
| 汇报 benchmark 数字之前 | `benchmark-checklist`（先验测量是否可信） |
| 任务卡住、同一报错出现两次、手头方法不通 | `muse-active-learning`（先查方法库，没有才搜，确认后试用，满意才记） |
| 没有合适 playbook 时 | `figure-it-out`（先设计一套严谨的 playbook） |
| 并行做多个版本比一比 | `arena`（N 个候选、选底、嫁接）；多路并行干活 `swarm` |
| 验证一个设计想法 | `prototype`（一次性原型） |
| 复盘一次开发 | `retro`（改环境）；把配方沉淀成技能改动 `reflect`；老犯同样的错 `correct` |
| 系统学一个主题 | `teach`（一次一个点，配练习） |
| 把工作交接给另一个会话 | `handoff`；恢复工作重建上下文 `recall`；看会话里变了什么 `ketchup` |
| 写给 agent 看的文档 | `writing-for-agents`；砍 agent 文档冗余 `no-prose` |
| 写给人看的文档 | `technical-writing`（分层标准）；去 AI 味 `unslop`；清注释 `no-comments` |
| 提示词改深 | `sharpen`；说不清造什么先起名 `reframe`；开工前复述目标 `in-your-own-words`；说人话 `bro` |
| 给项目做一套验证办法 | `create-verification-skill`；验证办法脱节了 `maintain-verification-skill` |
| 要一条可审查的决策链 | `show-me-your-work` |
| 想要自己的 -mode 技能 | `automate-me` |
| 第一次在仓库里用这套技能 | `setup-muse-skills`（每个仓库跑一次） |

## 技能清单（48 个）

**mattpocock 版（20）**

- 核心工程（7）：tdd、diagnosing-bugs、code-review、improve-codebase-architecture、codebase-design、grill-with-docs、to-spec
- 支撑工程（9）：domain-modeling、research、implement、implement-spec、ask-muse、setup-muse-skills、prototype、pr、retro
- 效率（4）：grill-me、handoff、teach、writing-for-agents

**pstack 版（26）**

- 模式与并行（3）：poteto-mode（22 个 playbook 在 `poteto-mode/playbooks/`，各一个文件、只读用到的那一个；24 条原则在 `poteto-mode/principles/`，索引见 `poteto-mode/PRINCIPLES.md`）、arena、swarm
- 调查与设计（7）：interrogate、architect、how、why、blast-radius、benchmark-checklist、figure-it-out
- 写作与质量（8）：unslop、no-comments、technical-writing、no-prose、sharpen、reframe、in-your-own-words、bro
- 工作流与验证（8）：show-me-your-work、reflect、correct、recall、ketchup、create-verification-skill、maintain-verification-skill、automate-me

**Muse 原创（2）**

- 主动学习（1）：muse-active-learning（v2，2026-12-10：触发具体化、来源分级、试用验证门、数据不足停下不编、升级改走 automate-me；上游的 skill-creator 是 Claude Code 专属，已去掉）
- 部署（1）：deploy（2026-12-10：合成自 rsc-harness deployment、apex-unified deployment-patterns、shenzjd docker-build-deploy 三份上游 + 企知枢两次实战部署验证）

**暂未引入**：mattpocock 版 triage、wayfinder、wizard、to-tickets、to-questionnaire、wait-what、grilling；pstack 版 ketchup-video、create-formal-verification-skill、maintain-formal-verification-skill、statechart、make-bot-ui、typescript-best-practices、setup-pstack（按角色选模型，Muse 单模型不成立）、poteto-help（路由已并入 ask-muse）。

## 使用方法

- **Muse**：技能放在 `~/workspace/custom-skills/` 下对应目录，Muse 按任务自动调用。也可以直接说“用 tdd 做”“帮我 code-review”“按 poteto 方式做”来指定。
- **每个仓库第一次用之前**：跑一次 `setup-muse-skills`，它会问你 issue tracker 用哪个、标签怎么定、文档放哪。
- **Claude Code**：这套改编版是给 Muse 的；Claude Code 请直接装上游插件：mattpocock 版 `claude plugin install mattpocock-skills@claude-plugins-official`；pstack 版 `claude plugin marketplace add cursor/plugins` 再 `claude plugin install pstack@cursor-plugins`。

## Cursor 版

本仓库的 `cursor/skills/` 就是按 Cursor 目录结构放好的技能（SKILL.md 格式与 Cursor 兼容，文件夹名即技能名）。与 Muse 版的区别只有一点：只由用户主动调用的技能，在 frontmatter 里加了 `disable-model-invocation: true`，防止 Cursor 自动触发。

**全局安装（推荐，所有项目都能用）**：把 `cursor/skills/` 里的文件夹复制到 `~/.cursor/skills/`（Windows 上是 `C:\Users\<你>\.cursor\skills\`），重启 Cursor，在设置里确认技能出现（Customize → Skills），聊天里用 `/技能名` 调用，或等它按任务自动匹配。

**只给某个项目用**：复制到该项目根目录的 `.cursor/skills/`，随仓库提交，团队共用。

**更新**：改版本地改完后重新复制，或直接 `git pull` 后再复制一次。

## 来源与许可

- 上游一：[mattpocock/skills](https://github.com/mattpocock/skills)，作者 Matt Pocock，MIT License。
- 上游二：[pstack](https://github.com/cursor/plugins/tree/main/pstack)，作者 Lauren Tan，MIT License。
- 上游三：[muse-active-learning](https://github.com/shuo4476-ship-it/muse-active-learning)，作者 shuo4476-ship-it，MIT License，2026-12-06 提交 8b8d42c。
- deploy 的上游：[ericrisco/rsc-harness/skills/deployment](https://github.com/ericrisco/rsc-harness/tree/main/skills/deployment)，MIT License，2026-11-25；[lhbsaa/apex-unified/skills/deployment-patterns](https://github.com/lhbsaa/apex-unified/tree/master/skills/deployment-patterns)，MIT License；[wu529778790/shenzjd-skills/docker-build-deploy](https://github.com/wu529778790/shenzjd-skills/tree/main/docker-build-deploy)，MIT License，2026-08-12。
- 本仓库是改编作品：中文翻译、按 Muse 重组、精简、去重合并、对接 SDD，同样按 MIT License 发布。每个技能文件开头都注明了来源；tdd、teach 两份注明了双方来源。
- 改编方式说明：mattpocock、pstack 两家只通过公开页面阅读上游纯文本，没有原样复制上游文件；可执行命令、脚本、钩子一律没有复现。muse-active-learning 是例外：按 MIT 许可原样引入（提交 621aad9），再升级为 v2，文件头注明了上游、版本和改动点。
