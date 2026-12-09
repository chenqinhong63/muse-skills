# 开 PR

每个其他 playbook 结尾都调它。

在主干分出的 worktree 里工作，别把无关工作带进去。变基成小而可合入的提交。提交前自己过一遍去 AI 味（Muse 里没有 Cursor 的 `/deslop`，人工过一遍：删套话、删没证据的断言）。

标题：`type(scope): subject`，改动由某个真实符号承载时点名它。正文：40 行以内的一分钟简报，按顺序用这些 `##` 标题，空的删掉：`## Why`、`## What changed`、`## Scope`、`## Tradeoffs`（只写评审员否则会问的、被否掉的方案）、`## Blast Radius`、`## Verification`。

后续 PR 按基线分支叠起来。用 gh 开就绪 PR（不要 draft）。开 PR 不等于开始看护。

PR 正文的详细写法见本库的 pr 技能。
