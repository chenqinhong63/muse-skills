# muse-skills

给 Muse 用的中文工程技能库。改编自 [mattpocock/skills](https://github.com/mattpocock/skills)（MIT License），按 Muse 的使用习惯重组并翻译成中文。

上游是 Matt Pocock 每天做真实工程用的 agent 技能。这份改编版只保留与日常开发相关的 20 个技能，删掉了 Claude Code 专属细节，对接到 SDD 开发流程（constitution / spec / plan / tasks / decisions），并加了中文说明。

## 任务 → 技能对照

| 你要做的事 | 调哪个技能 |
|---|---|
| 不知道该用哪个技能 | `ask-muse`（路由器，先问它） |
| 动手前把需求问透 | `grill-me`（轻量追问，不产文档）/ `grill-with-docs`（追问 + 建术语表 + 写 ADR） |
| 把讨论整理成规格 | `to-spec`（输出到 SDD 的 spec.md / tasks.md） |
| 按规格实施一小块 | `implement`（收尾做 code-review） |
| 整份 spec 一次做完 | `implement-spec` |
| 先写测试再写代码 | `tdd`（红绿重构） |
| 程序坏了、报错、变慢 | `diagnosing-bugs`（六阶段诊断） |
| 审一段改动 | `code-review`（规范 + 规格双轴） |
| 发 PR | `pr` |
| 优化架构、代码越来越难改 | `improve-codebase-architecture`（扫描 + 可视化报告）/ `codebase-design`（深模块原则） |
| 统一术语、记架构决策 | `domain-modeling`（GLOSSARY.md + ADR） |
| 查一个主题、核对事实 | `research`（带引用的结论文件） |
| 验证一个设计想法 | `prototype`（一次性原型） |
| 复盘一次开发 | `retro` |
| 系统学一个主题 | `teach`（一次一个点，配练习） |
| 把工作交接给另一个会话 | `handoff` |
| 写给 agent 看的文档 | `writing-for-agents` |
| 第一次在仓库里用这套技能 | `setup-muse-skills`（每个仓库跑一次） |

## 技能清单（20 个）

**核心工程（7）**：tdd、diagnosing-bugs、code-review、improve-codebase-architecture、codebase-design、grill-with-docs、to-spec

**支撑工程（9）**：domain-modeling、research、implement、implement-spec、ask-muse、setup-muse-skills、prototype、pr、retro

**效率（4）**：grill-me、handoff、teach、writing-for-agents

**暂未引入（7）**：triage、wayfinder、wizard、to-tickets、to-questionnaire、wait-what、grilling。原因：triage、wayfinder 需要 issue tracker 或超大项目才用得上；to-tickets 由 SDD 的 tasks.md 代替；其余几个是小众流程。需要时再从上游改编。

## 使用方法

- **Muse**：技能放在 `~/workspace/custom-skills/` 下对应目录，Muse 按任务自动调用。也可以直接说“用 tdd 做”“帮我 code-review”来指定。
- **每个仓库第一次用之前**：跑一次 `setup-muse-skills`，它会问你 issue tracker 用哪个、标签怎么定、文档放哪。
- **Claude Code**：这套改编版是给 Muse 的；Claude Code 请直接装上游插件 `claude plugin install mattpocock-skills@claude-plugins-official`。

## Cursor 版

本仓库的 `cursor/skills/` 就是按 Cursor 目录结构放好的 20 个技能（SKILL.md 格式与 Cursor 兼容，文件夹名即技能名）。与 Muse 版的区别只有一点：`grill-with-docs`、`improve-codebase-architecture`、`to-spec` 这 3 个只由用户主动调用的技能，在 frontmatter 里加了 `disable-model-invocation: true`，防止 Cursor 自动触发。

**全局安装（推荐，所有项目都能用）**：把 `cursor/skills/` 里的 20 个文件夹复制到 `~/.cursor/skills/`（Windows 上是 `C:\Users\<你>\.cursor\skills\`），重启 Cursor，在设置里确认技能出现（Customize → Skills），聊天里用 `/技能名` 调用，或等它按任务自动匹配。

**只给某个项目用**：复制到该项目根目录的 `.cursor/skills/`，随仓库提交，团队共用。

**更新**：改版本地改完后重新复制，或直接 `git pull` 后再复制一次。

## 来源与许可

- 上游：[mattpocock/skills](https://github.com/mattpocock/skills)，作者 Matt Pocock，MIT License。
- 本仓库是改编作品：中文翻译、按 Muse 重组、精简、对接 SDD，同样按 MIT License 发布。每个技能文件开头都注明了来源。
- 改编方式说明：只通过公开页面阅读上游纯文本，没有原样复制上游文件；可执行命令、脚本、钩子一律没有复现。
