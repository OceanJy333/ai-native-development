# 团队上下文与确定性控制

## 来源

- [Extend Claude Code](https://code.claude.com/docs/en/features-overview)
- [Automate workflows with hooks](https://code.claude.com/docs/en/hooks-guide)
- [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees)
- [Code Review](https://code.claude.com/docs/en/code-review)

只在用户要求搭建或调整团队开发基础设施时读取本文；普通实现不需要预读。

## 各层只承担一种职责

| 层 | 用途 | 不适合 |
| --- | --- | --- |
| `CLAUDE.md` / `AGENTS.md` | 每次会话都需要的命令、架构、约定和常犯错误 | 长手册、当前任务状态、经常漂移的数据 |
| Skills | 需要按任务加载、需要推理应用的政策与工作流 | 必须 100% 阻断的安全边界 |
| Hooks / Permissions | 每次匹配事件必须一致执行的限制与自动化 | 需要复杂业务判断的开放任务 |
| MCP / Tools | 外部系统和明确操作面 | 隐式扩大 Agent 权限 |
| Subagents | 独立上下文、重复检查、减少主上下文污染 | 默认仪式或共享文件并行编辑 |
| Worktrees | 隔离独立文件修改 | 有共享文件/状态依赖却强行并行 |

常驻上下文保持短、稳定、可审查。详细政策进入按需 Skill；强制规则进入 Hook/权限/CI。Skill 是 advisory，Hook 是 deterministic enforcement。

## Hooks

适合：

- 禁止读取密钥或修改保护路径。
- Agent 修改实现时保护基线测试。
- 文件编辑后运行快速 formatter/linter。
- 未获发布授权时阻止生产命令。
- 在 Artifact/Plan Gate 前阻止对应执行能力。

不适合把完整测试套件放进每次文件编辑 Hook；重检查放在 commit/PR。阻断信息必须说明原因和获得授权的路径。

## Permissions and sandbox

- 预批准安全内循环命令，减少无意义 Approval fatigue。
- 密钥、凭据、生产网络和受保护路径默认不可见。
- OS 级沙箱补足工具级 deny 无法覆盖的 shell/network 边界。
- Agent Job 使用短期、最小范围身份，日志区分 Agent 和触发者。
- 生产发布、回滚和状态工具按环境显式 allowlist。

## Continuous evals

1. 从近期真实任务收集代表性输入和被接受结果，不先用合成题替代。
2. 检查代码行为、测试、lint、策略遵守和关键错误状态，而非匹配 Agent 文案。
3. `CLAUDE.md`、Skills、Hooks、Prompt 或模型变化时运行；可根据成本在 PR/定期离线执行之间选择。
4. 配置改变导致通过率下降时阻止合并或进入人工复核。
5. 每次生产事故成为持久回归案例。

## Review

Repo 可用 `REVIEW.md` 说明 Review passes、严重度和排除项。AI Review 先覆盖逻辑、安全、合规和 Artifact 一致性；生成路径和 CI 已确定性检查的样式问题不重复报告。Code Owner 仍批准 PR。

## Parallel work

- 独立任务才并行；共享文件、共享状态或顺序依赖留在同一会话。
- 每个写任务使用独立 Worktree，避免文件碰撞和污染用户 WIP。
- Subagent 适合大量搜索、验证或专门 Review；它不应成为普通任务的强制步骤。
- 并行度提升后，用 Rework、Review 质量和变更失败率一起衡量，不只看输出数量。
