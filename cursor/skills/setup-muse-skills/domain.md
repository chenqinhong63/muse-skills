改编自 mattpocock/skills（MIT 协议）。

# 领域文档

工程技能在探索代码库时，应该怎么消费这个仓库的领域文档。

## 探索之前先读这些

- 根目录的 **`GLOSSARY.md`**，或者
- 根目录的 **`GLOSSARY-MAP.md`**（如果有）：它指向每个上下文各一份 `GLOSSARY.md`，读跟当前话题有关的那些。
- **`docs/adr/`**：读跟要动手的那块地方有关的 ADR。多上下文仓库里，还要看 `src/<上下文>/docs/adr/` 里该上下文自己的决定。

如果这些文件不存在，**默默继续**。不要提示它们缺了，也不要建议现在就创建。`/domain-modeling` 技能（经由 `/grill-with-docs` 和 `/improve-codebase-architecture` 进入）会在术语或决定真正被确定时按需创建它们。

## 文件结构

单上下文仓库（大多数仓库）：

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-事件溯源订单.md
│   └── 0002-写模型用 Postgres.md
└── src/
```

多上下文仓库（根目录有 `GLOSSARY-MAP.md`）：

```
/
├── GLOSSARY-MAP.md
├── docs/adr/                          ← 全系统范围的决策
└── src/
    ├── ordering/
    │   ├── GLOSSARY.md
    │   └── docs/adr/                  ← 该上下文自己的决策
    └── billing/
        ├── GLOSSARY.md
        └── docs/adr/
```

## 用术语表的词汇

输出里提到领域概念时（issue 标题、重构提议、假设、测试名），用 `GLOSSARY.md` 里定义的那个词。不要滑向术语表明确不用的同义词。

需要的概念在术语表里还没有，这是个信号：要么你在发明项目不用的说法（重新想想），要么确实有个缺口（记下来，交给 `/domain-modeling`）。

## 发现 ADR 冲突要报出来

如果你的输出跟已有 ADR 矛盾，明确摆出来，而不是悄悄覆盖：

> _跟 ADR-0007（事件溯源订单）矛盾，但值得重新讨论，因为……_
