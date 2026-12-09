---
name: setup-muse-skills
description: 给仓库配好工程技能要用的配置：issue tracker、领域文档布局。每个仓库第一次用工程技能之前跑一次。
---

改编自 mattpocock/skills（MIT 协议）。

# 配置 Muse 技能

搭好工程技能假设的每个仓库的配置：

- **Issue tracker**：任务住在哪（默认 GitHub；本地 Markdown 也支持）
- **领域文档**：`GLOSSARY.md` 和 ADR 住哪，以及消费它们的规则

这是个提示驱动的技能，不是确定性脚本。先探索，把发现摆出来，跟用户确认，再写。

注意：本技能库没有 triage 技能，所以不设 triage 标签那一节。

## 流程

### 1. 探索

看当前仓库的起点状态。有什么读什么，别假设：

- git remote 和 `.git/config`：这是不是 GitHub 仓库？是哪个？
- 仓库根目录的 `AGENTS.md`：有没有？里面有没有 `## Agent skills` 一节？
- 根目录的 `GLOSSARY.md` 和 `GLOSSARY-MAP.md`，以及旧的 `CONTEXT.md` / `CONTEXT-MAP.md`。如果有旧文件，提议把它重命名为 `GLOSSARY` 的名字，并在 `docs/agents/domain.md` 里同步改名。
- `docs/adr/` 和 `src/*/docs/adr/` 目录
- `docs/agents/`：这个技能以前的输出是不是已经有了？
- `.scratch/`：说明本地 Markdown issue tracker 的惯例已经在用了
- DDD 意义上的限界上下文（Bounded context）。几乎每个仓库都只有一个。

### 2. 摆出发现、提问

总结有什么、缺什么。然后按顺序过各节。一次一节，答完再下一节。

每节先给推荐答案，用户一个词就能接受；只有选择真会分叉时才给一句解释；探索已经定下来的节直接跳过（只有一个限界上下文时跳过领域文档那节）。

**A 节：Issue tracker。**

> 解释：issue tracker 是任务住的地方。to-spec、implement 这些技能要读写它，得知道是调 GitHub 命令行、写 `.scratch/` 下的 Markdown，还是按你描述的其它流程。选你实际用来跟踪这个仓库工作的地方。

默认倾向：这些技能按 GitHub 设计。如果 git remote 指向 GitHub，推荐 GitHub；指向 GitLab（gitlab.com 或自建），推荐 GitLab；否则（或用户更喜欢）提供：

- **GitHub**：任务住在仓库的 GitHub Issues 里（用 gh 命令行）
- **GitLab**：任务住在仓库的 GitLab Issues 里（用 glab 命令行）
- **本地 Markdown**：任务以文件形式住在仓库的 `.scratch/<功能>/` 下（适合个人项目或没有远端的仓库）
- **其它**（Jira、Linear 等）：请用户用一段话描述流程，技能把它原样记成自由文本

选择记在 `docs/agents/issue-tracker.md` 里。GitHub 和 GitLab 的模板带一个"是否把 PR 当作需求入口"的开关，默认**关**。想让外部 PR 进分流队列的用户以后可以在文件里自己打开。

选 GitHub 或 GitLab 的 tracker 需要一个能连上的仓库。用户选了，但没有 git remote 指向那个平台时，问用户要仓库地址并接好（需要时初始化仓库、添加 remote），直到能在目录里查看到该项目；连不上就停下，告诉用户缺什么。

**B 节：领域文档。** 默认**单上下文**（根目录一个 `GLOSSARY.md` + `docs/adr/`），适合绝大多数仓库；不用问，直接写。

只有探索发现多个限界上下文时，才提供**多上下文**（根目录一个 `GLOSSARY-MAP.md`，指向各上下文的 `GLOSSARY.md`），然后确认用户要哪种布局。

### 3. 确认再写

给用户看一份草稿：

- 要加进 `AGENTS.md` 的 `## Agent skills` 块（选文件规则见第 4 步）
- `docs/agents/issue-tracker.md` 和 `docs/agents/domain.md` 的内容

让用户先改，改完再写。

### 4. 写

**选要改的文件：** 改仓库根目录已有的 `AGENTS.md`；如果没有，就创建一个 `AGENTS.md`。Muse 只用 `AGENTS.md`，不用 `CLAUDE.md`。

如果 `## Agent skills` 块已经存在，就地更新内容，不要重复追加。不要覆盖用户对周围章节的修改。

块的内容：

```markdown
## Agent skills

### Issue tracker

[一句话：任务在哪跟踪]。见 `docs/agents/issue-tracker.md`。

### Domain docs

[一句话：布局是"单上下文"还是"多上下文"]。见 `docs/agents/domain.md`。
```

然后用本技能文件夹里的种子模板写 docs 文件：

- [issue-tracker-github.md](./issue-tracker-github.md)：GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md)：GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md)：本地 Markdown issue tracker
- [domain.md](./domain.md)：领域文档消费规则 + 布局

选"其它" issue tracker 时，按用户的描述从头写 `docs/agents/issue-tracker.md`。

### 5. 完成

告诉用户配置完成了。以后可以直接改 `docs/agents/*.md`；只有想换 issue tracker 或从头再来时才需要重跑这个技能。
