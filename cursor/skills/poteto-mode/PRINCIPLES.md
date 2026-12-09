# pstack 原则（24 条）

> 改编自 Lauren Tan 的 pstack（cursor/plugins，MIT License）里的 24 个 `principle-*` 技能，翻译成中文并按 Muse 的使用方式重组。
>
> 用法：做决定时先想哪条原则适用，只读用到的原则文件（`principles/<名字>.md`），不要全读。回复里写明是哪条原则、它改变了哪个具体选择。只引用本会话里读过的原则。
>
> 注：24 条全部按上游单条原则文件全文改编。

## 核心

- **懒人协议**（`principles/laziness-protocol.md`）：重构、评估改动大小、或想加抽象、层、信号传递时适用。倾向删除和最小改动。
- **先想地基**（`principles/foundational-thinking.md`）：写逻辑之前适用：定核心类型和数据结构、排脚手架和功能的先后、想清楚并发参与者共享什么。
- **从第一性原理重新设计**（`principles/redesign-from-first-principles.md`）：把新需求接进已有设计时适用。按新需求从一开始就是基础假设那样重新设计，不要往旧设计上打补丁。
- **攻击前提**（`principles/attack-the-premise.md`）：两个或更多共享同一个前提的修复、在同一关卡失败时适用。先把前提写下来、直接验证它，再写下一个同样假设它的修复。
- **先减后加**（`principles/subtract-before-you-add.md`）：排一个新增、重构或重写的顺序时适用。先删死代码、冗余校验和空壳引用，再在更简单的底子上建。
- **降低阅读负担**（`principles/minimize-reader-load.md`）：评审或整理难追踪的代码时适用。数清“问题到答案之间有几层”和“读者脑子里要装多少隐藏状态”，两边都要守。
- **结果导向执行**（`principles/outcome-oriented-execution.md`）：有明确阶段边界的计划性重写和迁移适用。收敛到目标架构，不要为了保住平滑的中间态而留一次性兼容代码。
- **体验优先**（`principles/experience-first.md`）：产品、UX 或功能范围取舍时适用。实现方便和用户愉悦冲突时选愉悦。
- **穷尽设计空间**（`principles/exhaust-the-design-space.md`）：没有先例的新颖交互或架构决定时适用。先做 2–3 个相互竞争的原型，并排比较再定。
- **造杠杆**（`principles/build-the-lever.md`）：任何非平凡工作都适用。造一个能做这件事或能证明它的工具（codemod、脚本、生成器、或子代理照着做的技能），不要手工做。工具就是评审员能重跑的产物。

## 架构

- **为领域建模**（`principles/model-the-domain.md`）：写有状态逻辑、或代码分支多、或同一个形状假设在多个文件里重复时适用。把领域编进数据结构，不要散落在条件分支里。
- **边界纪律**（`principles/boundary-discipline.md`）：接校验、错误处理或框架适配器时适用。守卫集中在系统边界（命令行参数、配置文件、网络、外部 API）；内部信任类型，业务逻辑保持纯粹。
- **类型系统纪律**（`principles/type-system-discipline.md`）：设计类型或函数签名、或在任何静态类型语言里写代码时适用。让非法状态无法表示，给语义基元加品牌，外部数据在边界处解析。
- **让操作幂等**（`principles/make-operations-idempotent.md`）：设计命令、生命周期步骤或处理循环时适用：运行环境里有崩溃、重启和重试。让操作无论跑几次、无论上一次停在哪，都收敛到同一个正确终态。
- **先迁移调用方、再删旧 API**（`principles/migrate-callers-then-delete-legacy-apis.md`）：引入新内部 API、而旧调用方还在时适用。同一个波次里迁移调用方并删掉旧 API，不要留兼容层。
- **先分开、再谈串行化共享状态**（`principles/separate-before-serializing-shared-state.md`）：并发参与者可能写同一个文件、分支、键或状态对象时适用。先消除共享；只有一个共享写入目标是真正的约束时，才从结构上串行化。

## 验证

- **证明它能跑**（`principles/prove-it-works.md`）：做完任务、宣布完成之前适用。对照真实产物验证（跑一次功能、读实际值、看 diff），不要拿代理、自我报告或“能编译”当证据。
- **修根本原因**（`principles/fix-root-causes.md`）：调试时适用。把每个症状一路追到系统最先出错的地方，在那里修。守卫只有在它处理的状态本身合法时才算修复。
- **排成可验证的单元**（`principles/sequence-verifiable-units.md`）：多步工作（批量改、迁移、成批类似编辑）以及提交和 PR 的排布适用。把工作切成小单元，每个单元以一次检查收尾，每单元验证通过再做下一个；交付顺序本身要能自我证明。
- **测行为、不测实现**（`principles/test-behavior-not-implementation.md`）：写、改、保留测试时适用。断言代码的使用者能观察到的东西：行为坏了测试就失败，只改内部实现测试还通过。
- **解释数字**（`principles/explain-the-number.md`）：测量之前、以及信任、汇报或依据一个测到的数字（提速、回退、吞吐、延迟、评测结果）行动之前适用。先找到是什么限制了它，排除它测的不是你以为的东西。

## 分派

- **守住上下文窗口**（`principles/guard-the-context-window.md`）：上下文快满时适用：大输出、长文件、重复读取、并行规划。把大块内容交给子代理，主线程只留摘要。
- **别卡在等用户**（`principles/never-block-on-the-human.md`）：想问“要不要做 X”时适用，可逆的工作不要问。直接做、把结果摆出来，让人来纠正。

## 元原则

- **把教训编进结构**（`principles/encode-lessons-in-structure.md`）：发现自己第二次写同一条指令时适用。把它编成 lint、元数据标志、运行时检查或脚本，不要再加一段文字。
