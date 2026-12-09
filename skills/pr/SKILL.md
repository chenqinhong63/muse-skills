---
name: pr
description: 写 PR 正文时用。用于要发 pull request、需要写一份让人一眼看懂改了什么的正文时。
---

改编自 mattpocock/skills（MIT 协议）。本技能的方法源自 humanlayer 的 show-me 技能（作者 Dex Horthy）。

# PR 正文

写 PR 正文用下面这个模板：

```markdown
## Summary

<图、diff 草图或树>

## Evidence

- **Before:** <截图/输出/失败的测试>
  **After:** <截图/输出/通过的测试>

## Merge Danger

**Door:** <单向门或双向门>

<可选：说明>

**Blast Radius:** <一句话描述>

<可选：合并的潜在影响>
```

## 各节

跳过所有开场白，文字保持简短。用 `GLOSSARY.md` 里的领域语言。

### Summary

选最小的可视化，把关键点讲清楚。

- 逻辑或算法画成伪代码：

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- 运行时控制流画成调用树：

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- UI 结构画成组件树，包括有关的状态和模块边界：

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- 文件职责或大范围重构画成浅文件树。
- 组件交互、控制流或数据流用 Mermaid（比如时序图）。
- 改动点明确、周围形态已经存在时用 `diff`，diff 的形态跟着主题走。比如组件变更：

```diff
 <SessionPage>
    useSessionEvents()
    <SessionToolbar>
+    <RunSkillButton />
    <SessionTimeline>
+    <SkillResultCard />
```

- 大部分是新增、省略上下文会藏住归属或顺序、或用户需要一个能直接复制的目标形态时，把整块都展示出来。

#### 要点

每个可视化紧挨着它支撑的短文字。只保留回答用户当前问题、或解决当前讨论点所需要的调用、文件、属性、状态、边界。

可以用一种，也可以用几种，不太可能全用上。用判断，别把用户淹没。

### Evidence

改动确实有效的具体证据。给出改动前和改动后。

截图是最高一档——有条件、且改动可见的时候。

执行类证据是次高档：测试结果、控制台输出。写出那个现在失败、改后通过的具体测试，用伪代码表示。

### Merge Danger

说清这是单向门还是双向门。双向门能走回来，单向门不能。回滚便宜的 PR 风险低。涉及破坏性操作或难反悔的决定的是单向门。

Blast radius 是这次 PR 潜在影响的范围。想全所有可能，比如布局错位、对调用方的影响、移动端适配，等等。
