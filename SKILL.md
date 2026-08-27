---
name: ai-native-development
description: Use an Anthropic-style AI-native SDLC to carry a non-trivial software change from idea, ticket, feedback, or incident through intent.md, spec.md, plan.md, implementation, verification, review, deployment, and maintenance. Use for new product behavior, multi-file or uncertain changes, architecture/high-risk work, or when the user explicitly asks for an intent, spec, plan, or end-to-end development workflow. Do not invoke for a read-only review/diagnosis or a clearly bounded low-risk fix unless the user explicitly asks for the artifact chain.
---

# AI-Native Development

以 Anthropic 的 AI-Native SDLC 为方法源。核心不是多写文档，而是让每个被人批准、进入版本控制的产物成为下一阶段唯一输入，使 Agent 可以持续执行和自证，人只守判断与生产 Gate。

## 不变量

- Skill 维护工作流，不保存项目背景。项目事实来自最近层 `CLAUDE.md` / `AGENTS.md`、当前代码、测试、运行态和适用的组织 Skills。
- `intent.md` 必须在独立的 `Original user prompts` 区域按时间追加本次变化的全部相关用户消息原文，包括发起、澄清、约束、纠正和批准；不得用 Agent 摘要替换、改写、重排或覆盖旧输入。上方提炼区是当前可执行 Intent，原文区只作来源证据。
- 只保存实际可见的原文。上下文缺失时标注缺口和来源指针，不得凭记忆重建；凭据、敏感个人信息或受限材料不得写入 Git，改用 `[REDACTED: 原因]` 和受保护来源指针，并明确原文档案不完整。
- 每次只生成当前阶段的产物；禁止一次性创建空的 `intent.md`、`spec.md`、`plan.md`、任务表、Catalog 或验收百科。
- Agent 可以研究、起草、实现、验证和修复，但不能替人批准 Intent、设计、生产发布或不可逆动作。
- 测试、构建、截图、日志、Network/DB、CI、部署版本和真实入口才是证据；Agent 总结、checkbox 和健康状态不能替代证据。
- 低风险快车道保留：明确的小 Bug、文案、样式或局部配置修改可以直接实现并运行一个最相关验证。
- 用户只要求审查、诊断或讨论时保持只读；不要借流程之名创建文件。

## Intent 写作原则

Anthropic 对 Intent 的要求是：使用发起者自己的语言，同时人可读、机器可执行，让下一阶段知道 **要什么、为什么、影响谁、受什么约束、还有什么未知**。长度由用户实际表达和决策复杂度自然决定，不设字数、行数或条目数门槛。

- 从 `Original user prompts` 和明确来源开始写，尽量沿用用户的原词、句式、轻重缓急和不确定性；Agent 只做归类、去重和必要澄清，不润色成宏大叙事。
- 每一句提炼都必须能指回某条用户原文或明确来源。找不到依据就删除；确实需要判断但用户尚未表达的内容放进 `Open questions`，不能由 Agent 补成事实、约束、目标或成功标准。
- 用户举的例子、未来可能性和脑暴方向保持原来的语气，除非用户明确确认，不得升级为本期范围、架构原则、承诺或验收条件。
- 文章里的五个问题 `Problem`、`Proposed outcome`、`Affected users and systems`、`Constraints`、`Open questions` 是组织提示，不是填空表。`Problem` 与 `Proposed outcome` 必须有；其余没有真实内容就删掉，不写 `None`、常识或模板话。
- `Proposed outcome` 本身应可观察；明确不做什么只在用户确实强调且会改变接受判断时写成 Constraint。禁止添加“背景、目标、原则、范围、成功标准”等同义章节。
- 只写 WHAT / WHY / WHO / CONSTRAINTS / OPEN QUESTIONS。禁止写实现设计、文件清单、API/schema、任务拆解、测试矩阵、方案推演、研究过程、会议复述或 Agent 思考；它们分别属于 `spec.md`、`plan.md`、证据系统或来源链接。
- 删除套话、同义反复、抽象治理口号和从原始提示词再次扩写出的摘要。判断标准不是“够不够长”，而是这句话是否忠实保存用户意图、是否会影响产品负责人接受 Intent。
- `Original user prompts` 默认折叠呈现；完整性靠原文归档，主文可读性靠忠实提炼，不能用其中一方替代另一方。

## 先判断当前阶段

1. **没有已接受 Intent**：先读来源和现状，与提出者讨论到问题、结果、约束和未知足够具体；优先复用用户原话生成自然长度的 draft `intent.md`，把本次变化全部相关用户消息逐条原样收入折叠的 `Original user prompts`。由提出者纠正误解，再由产品负责人通过 merge/review 或等价记录接受或关闭。
2. **Intent 已接受，设计未批准**：读取 Intent、当前系统和适用政策，生成需求与设计合一的 `spec.md`，显式列出冲突、关注点和无法证明的假设。
3. **Spec 已批准，实施计划未批准**：在 Plan Mode 或等价只读模式中检查仓库，生成包含文件、顺序、风险、回滚和 Proof 的 `plan.md`。
4. **Plan 已批准**：持续实施，不再等待逐编辑确认；给 Agent 测试、构建、截图或真实响应反馈环。实质偏离 Plan 时同事务更新，并在范围、风险或设计改变时退回相应人工 Gate。
5. **实现完成**：运行最接近受影响逻辑的检查；用户可见、跨层、权限、外部依赖或发布变更增加真实入口与高风险错态证据。
6. **Review / Deploy**：Review 同时核对 Intent、Spec、Plan、Diff 与证据。Agent 可以工作到生产 Gate，具名人类批准具体版本和环境后才能越过。
7. **Maintain**：由确定性监控检测控制带越界；Agent 按权限分级诊断或走预批准路径行动，并把发现写成新的 Intent，闭环重启。

执行或评审任一完整阶段时，读取 [references/workflow.md](references/workflow.md)。只有在配置团队级 `CLAUDE.md`、Skills、Hooks、权限、Evals、Worktrees、CI/CD 或生产闭环时，再读取 [references/controls.md](references/controls.md)。

## 人工 Gate

| Gate | 人只判断什么 |
| --- | --- |
| Intent | 这是不是要解决的真实问题、期望结果和边界？ |
| Spec | 设计是否解决 Intent，政策冲突是否已处理或升级？ |
| Plan | 改动范围、风险、回滚和 Proof 是否可信？ |
| PR | 实现是否符合三个批准产物，残余风险是否可接受？ |
| Production | 是否授权这个确切版本进入这个确切环境？ |

优先用 merge/review 记录批准。没有 PR 流程时，记录明确批准人、时间和来源；不能把 Agent 自写的 `status: approved` 当成人工证据。用户在当前对话中的明确批准有效，但要准确标注“对话确认”，不得伪装成 commit 或 PR approval。

## Artifact home

先遵循项目已有约定。项目没有约定时，使用仓库内 `intent/<change-slug>/`，让 `intent.md`、随后批准生成的 `spec.md` 和 `plan.md` 相邻保存。`<change-slug>` 只是本 Skill 的轻量存放默认，不是 Anthropic 规定的目录标准。

按当前阶段复制并压缩对应资产：

- [assets/intent.md](assets/intent.md)
- [assets/spec.md](assets/spec.md)
- [assets/plan.md](assets/plan.md)

保留字段语义，不为填满模板制造内容。没有意义的可选项直接删除；会改变范围或验收的未知必须显式保留。

Intent 创建后，每条新的相关用户输入先追加到原文区，再更新提炼区。若新输入改变已接受的结果、范围、约束或验收，立即把 Intent 退回 draft 并重新经过人工 Gate；Spec 和 Plan 不得只吸收新对话而绕过 Intent 修订记录。

## Legacy 与外部系统

- Jira、飞书、PRD、旧 Spec、ADR 或合规系统可以继续存在；每一种 artifact 只能指定一个权威写源，其他位置只放链接或工作副本。
- 新链路不要自动迁移或重写历史文档。只读取与当前变化直接相关的材料，并明确它是当前权威、历史基线还是未验证输入。
- 若批准 artifact 与现有系统冲突，暂停并暴露冲突；不得静默选择一个版本。
- 现有测试、发布、数据调查、安全等专用 Skills 继续负责其领域。本 Skill 只编排阶段，不复制它们。

## 完成输出

结论优先报告：Intent 是否接受、Spec 是否批准、Plan 是否批准、实现状态、实际验证、部署状态、真实入口状态、剩余人工 Gate。严格区分 planned、drafted、saved、implemented、committed、deployed 和 independently verified。
