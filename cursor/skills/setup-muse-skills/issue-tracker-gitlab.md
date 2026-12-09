改编自 mattpocock/skills（MIT 协议）。

# Issue tracker：GitLab

这个仓库的 issue 和 spec 住在 GitLab Issues 里。所有操作都用 glab 命令行。

## 惯例

- **创建 issue**：用 glab 命令行创建，带上标题和描述；多行描述用 heredoc 传，或传一个参数打开编辑器写。
- **读一个 issue**：用 glab 命令行查看，带上评论；需要机器可读的输出时用 JSON 格式。
- **列出 issue**：用 glab 命令行列出，按需要加标签过滤。
- **评论**：用 glab 命令行给指定编号的 issue 写 note。GitLab 把评论叫"note"。
- **加标签 / 去标签**：用 glab 命令行更新指定编号的 issue；多个标签可以用逗号分隔或重复写这个参数。
- **关闭**：用 glab 命令行关闭指定编号的 issue。关闭时不能附带说明文字，所以先发一条解释的 note，再关闭。
- **合并请求**：GitLab 把 PR 叫"合并请求（merge request）"。用 `glab mr` 的对应操作（创建、查看、写 note 等），形态跟 GitHub 的 `gh pr` 一样，只是名字按 GitLab 的叫法换。

仓库从 git remote 推断；glab 在仓库目录里运行时会自动识别。

## 合并请求是否作为需求入口

**合并请求作为需求入口：否。**（如果这个仓库把外部合并请求当作功能需求来处理，改成 `是`。triage 技能会读这个开关；本技能库暂未引入 triage，这个开关目前只做记录。）

设为 `是` 时，合并请求走跟 issue 同样的标签和状态，用 `glab mr` 的对应操作来读、列出、评论、打标签、关闭。

GitLab 的 issue 和合并请求编号是分开的，所以知道是哪个入口之后，`#42` 没有歧义。

## 技能说"发布到 issue tracker"时

创建一个 GitLab issue。

## 技能说"取相关 ticket"时

按上面"读一个 issue"的做法读它。
