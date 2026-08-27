# AI-Native SDLC 工作流

## 来源与边界

方法源：

- [The AI-Native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook)
- [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices)

本文将文章的六阶段 Plays 转成可执行指令。它不要求所有小改动走完整流程，也不规定项目必须采用某种目录、编号或项目管理工具。

## Artifact chain

```text
idea / ticket / feedback / incident
  -> accepted intent.md
  -> approved spec.md
  -> approved plan.md
  -> diff + tests
  -> PR + review findings
  -> deployment + monitoring
  -> new intent.md
```

每个阶段只读取上游批准产物、必要项目上下文和直接事实。Artifact、Git/PR 记录、检查结果及人工批准共同构成审计链。

## Stage 1 — Plan: Capture as intent.md

**输入**：人的想法、Ticket、用户反馈、告警或事故。

**执行**：

1. 提出者用自己的话描述目前不能做什么、谁受影响、改善后是什么、约束和不做什么。
2. Agent 读取原始来源和必要现状，只追问会改变结果、范围、政策或验收的问题。
3. Agent 从用户原文和明确来源起草，尽量复用用户的词句，只做归类、去重和必要澄清。`Problem`、`Proposed outcome` 必须有，其他提示章节仅在有真实来源内容时保留；找不到依据的 Agent 补充要删除或改成 Open question。不提前写设计、文件、任务、测试矩阵、研究叙事或同义章节；同时把这次变化从发起到当前的全部相关用户消息原样、按序写入折叠的 `Original user prompts`。
4. 提出者纠正误解；每条后续澄清、约束、纠正和批准先追加原文，再更新上方提炼区，把 draft `intent.md` 提交到共享 home。
5. 产品负责人通过 merge/review 或等价记录接受或关闭；保存 author、time、source 和真实决定记录。原文区是 append-only 证据，不替代被批准的提炼区。

**输出**：人可读、机器可执行、自然长度的 `intent.md`；同时携带可追溯、默认折叠的用户原文附录。Anthropic 没有规定字数，不能把简洁转化成机械裁剪或新的流程指标。

若历史对话已不可见，记录缺失范围和来源指针，禁止回忆式补写。若原文含凭据、敏感个人信息或受访问控制内容，不进入版本库；保留带原因的 redaction 与受保护来源指针，并在 Review 中暴露档案不完整。

**质量信号**：从第一次讨论到 accepted Intent 的时间；进入 Design 的比例；Spec 开始后意图返工的次数。

## Stage 2 — Design: Requirements and design

**前置**：accepted Intent；当前系统可读；品牌、安全、合规、UX、API 等政策能以 Skills 或当前权威文档加载。

**执行**：

1. 读取 Intent、当前代码/契约和实际适用的政策。
2. 同一工作阶段完成 requirements + design，不做角色间的二次转述。
3. 标出互相冲突的政策、不能满足的要求、外部依赖和证据不足的假设。
4. 产品负责人检查是否解决 Intent；技术/政策 owner 处理高风险关注点。
5. 把 draft `spec.md` 作为 PR 或等价可评审记录提交；批准时记录实际应用的政策/Skill 版本或 commit。

**输出**：`spec.md`。它拥有本次需求与设计，不拥有团队全部背景。

**质量信号**：Intent 到 Spec 的耗时；Build 开始后的需求返工量。

## Stage 3 — Build: Plan before implementation

**前置**：approved Spec；仓库和测试可读。

**执行**：

1. 用 Plan Mode 或等价只读模式检查 Intent、Spec、代码、测试和直接依赖。
2. 计划列出真实文件、顺序、最高风险、关键替代方向、回滚和 Proof。
3. 工程师追问最可能破坏什么、哪个步骤风险最高、验证是否独立。
4. 工程师批准并保存 `plan.md` 后才开始非平凡实施。
5. 实现偏离 Plan 时同事务更新；若改变设计/风险/范围则重新过 Gate。

如果改动可以用一句确定的 Diff 描述且风险低，跳过 Artifact chain，直接实现并验证；不要用 Plan Mode 制造仪式。

## Stage 4 — Test: Give the Agent a feedback loop

Agent 在交给人之前必须能观察自己的工作：

```text
implement -> test/build/lint/screenshot/runtime probe -> inspect failure -> fix -> rerun
```

- Bug 能稳定复现时，优先先建立会因正确原因失败的测试，再修实现。
- 不允许通过删除、跳过或削弱失败测试制造通过；必要时用 Hook/CI/Review 保护测试基线。
- UI 使用浏览器或截图做可见反馈，不用“代码看起来正确”替代 render。
- Agent 配置变化（`CLAUDE.md`、Skills、Hooks、Prompt、模型）用真实历史任务 Evals 回归。
- 生产事故转成永久 Eval/测试，避免同类问题重新出现。

证据应保存在测试输出、CI check、截图/差异或可复核运行报告中，Agent 最终只引用和解释。

## Stage 5 — Deploy: Review and gated delivery

Review 同时核对 Intent、Spec、Plan、Diff、测试与政策，优先处理：

1. 行为/逻辑错误。
2. 安全、权限和数据隔离。
3. 与 Intent/Spec/Plan 的偏离。
4. 失败、恢复、回滚和发布风险。

AI findings 不自动批准 PR。人类 Reviewer 负责意图与风险；分支保护仍要求 Code Owner。

环境自治分级：

- Development：可在权限内自主执行。
- Staging/Test：按风险开放写能力并保留可观测证据。
- Production：Agent 准备发布、状态和回滚；具名 Release Manager 授权后才能执行。

Agent Job 使用沙箱、短期范围凭据和 allowlist 工具；不能持有默认生产权限。回滚应在测试环境预演并保持单一、明确、可判定。

## Stage 6 — Maintain: Close the loop

检测与诊断分离：

- 确定性脚本监控稳定指标和控制带，不让模型自行定义异常。
- 轻度越界只记录；中度调用 Agent 只读诊断；严重等级只允许通过 PR 或预批准 Runbook 行动。
- Agent 把异常、证据、影响系统、建议结果和未知写成新的 `intent.md`。
- Service owner/On-call 决定立即修复、排期或关闭；关闭结果反过来调优控制带。

## 手工到自动

1. 手工创建、评审和批准每个 Artifact。
2. 用 CI 验证链接、结构、测试和 Gate 记录。
3. accepted Intent 自动起草 Spec PR。
4. approved Spec 触发只读 Plan pass。
5. approved Plan 才开放实施。
6. PR 合并触发按环境分级部署。
7. 稳定监控越界创建新的 draft Intent。

自动化只取消“由人启动下一步”，不取消人的判断与责任。
