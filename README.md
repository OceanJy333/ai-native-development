# AI-Native Development Skill

这是我在自己的 Vibe Coding 项目里使用的一套开发工作流 Skill。

它参考 Anthropic 的 [The AI-Native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook)，解决的不是“怎样让 Agent 多写文档”，而是一个更实际的问题：当代码生成越来越快，怎样让自己、合作方和下一次 Agent 会话知道为什么这样做、当前验证到哪里、下一步从哪里继续。

## 它会做什么

- 保留提出者的原始 Intent，不让 Agent 用自己的总结覆盖需求来源。
- 按改动的不确定性和风险判断是否需要 `spec.md`、`plan.md`，小修改继续走快车道。
- 每次只推进当前阶段的一个 Artifact，避免一开始生成一整套空文档。
- 在 Intent、Spec、Plan、PR 和 Production 之间保留人工 Gate。
- 只把测试、构建、截图、日志、真实响应和实际入口当作完成证据。
- 让 incident 重新进入新的 Intent，形成可持续的开发循环。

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

## 什么时候适合使用

- 一个 Vibe Coding 项目需要跨会话继续。
- Solo 项目开始有合作方，需要把判断和当前状态交出去。
- 改动跨多个文件、设计还不确定，或者涉及架构、权限、迁移、生产数据和发布风险。
- 你希望 Agent 持续实现和验证，但仍由人负责关键判断与生产边界。

纯审查、只读诊断，或者一句话可以描述清楚的低风险小改动，不必强行走完整 Artifact chain。

## 安装

推荐使用开放的 Agent Skills CLI。它会识别本机 Agent，并让你选择安装目标和项目级/全局范围：

```bash
npx skills add OceanJy333/ai-native-development
```

也可以指定 Agent：

```bash
# Claude Code，全局安装
npx skills add OceanJy333/ai-native-development -g -a claude-code

# Codex，全局安装
npx skills add OceanJy333/ai-native-development -g -a codex
```

### 手动安装兜底

```bash
# Claude Code
git clone https://github.com/OceanJy333/ai-native-development.git \
  ~/.claude/skills/ai-native-development

# Codex
git clone https://github.com/OceanJy333/ai-native-development.git \
  ~/.codex/skills/ai-native-development
```

安装后重启对应 Agent，或者开启一个新会话。

## 使用

正常描述开发任务即可；当任务属于非平凡软件变更时，Agent 可以自动加载该 Skill。也可以明确调用：

```text
使用 $ai-native-development，判断当前开发阶段，只推进下一份经过授权的产物。
```

这个 Skill 只维护开发工作流，不替代项目自己的 `CLAUDE.md`、`AGENTS.md`、代码、测试和运行态事实。

## 仓库结构

```text
SKILL.md                  # 入口、阶段判断和人工 Gate
references/workflow.md   # 六阶段 AI-native SDLC 工作流
references/controls.md   # CLAUDE.md、Skills、Hooks、Evals 等控制层
assets/intent.md         # 轻量 Intent 资产
assets/spec.md           # Spec 资产
assets/plan.md           # Plan 资产
agents/openai.yaml       # Codex UI 元数据
```

## 方法来源

- [The AI-Native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook)
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [Agent Skills specification](https://agentskills.io/)

当前为公开试用版。欢迎通过 Issue 提交真实使用中的问题；是否有效，以项目产物和实际验证为准。
