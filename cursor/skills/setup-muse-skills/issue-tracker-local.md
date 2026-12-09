改编自 mattpocock/skills（MIT 协议）。

# Issue tracker：本地 Markdown

这个仓库的 issue 和 spec 以 Markdown 文件的形式住在 `.scratch/` 里。

## 惯例

- 一个功能一个目录：`.scratch/<功能名>/`
- spec 是 `.scratch/<功能名>/spec.md`
- 实现任务是一个 ticket 一个文件，放在 `.scratch/<功能名>/issues/<编号>-<名字>.md`，从 `01` 开始编号，不要把所有 ticket 写进一个合并文件
- 分流状态记在每个 issue 文件靠近顶部的一行 `Status:` 上
- 评论和对话记录追加到文件底部，放在 `## Comments` 标题下

## 技能说"发布到 issue tracker"时

在 `.scratch/<功能名>/` 下新建一个文件（目录不存在就先建目录）。

## 技能说"取相关 ticket"时

读指定路径的文件。用户通常会直接给路径或 issue 编号。
