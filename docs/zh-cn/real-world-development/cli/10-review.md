---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的连续开发工作流。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目，并找到了预置的筛选功能议题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中确定方案，在 Autopilot 模式中实现功能，并在 Interactive 模式中审查结果。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加了 Playwright 模型上下文协议 (MCP) 服务器，并通过真实浏览器探索筛选功能。
- 创建并选用了质量保证 (QA) 自定义智能体，用于评估需求、覆盖范围、技能结果和浏览器证据。
- 审查了完整的筛选功能更改，并授权 Agent Merge 合并筛选功能 PR。
- 探索了用于上下文、模型、共享和可选云端委派的斜杠命令。

## 你交付的成果

本工作坊包含两个 PR 里程碑，分别从更新后的 `main` 分支创建：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating`，并明确显示尚无评分的状态。
2. **筛选和质量工作流：** 实现筛选、更新指令并应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR，你一直使用同一会话和分支。为了简化工作坊，我们将这些更改放在同一个 PR 中。

## 不同类型的验证

你通过多种方式检查了代码：自动化测试、亲自在浏览器中检查，以及通过 MCP 使用 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新的格式报告结果。QA 智能体在 PR 前汇总这些结果，并审查需求和测试覆盖范围。

添加的测试应弥补实际缺口；如果 QA 检查后确认无需添加测试，也可能是合理的。授权合并前，请审查代码和证据。更改后，应重新收集受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。本工作坊中，你更新了指令、自定义了技能、创建了 QA 配置文件并配置了 MCP 服务器。可在多个会话中复用这些自定义项，并根据团队需求调整。指令规定标准，技能说明可重复执行的任务，自定义智能体定义专业角色，MCP 服务器连接外部工具。请审查实际更改和工具结果，不要只看智能体摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 在开始构建前思考方案，使用 **Interactive** 在小范围更改中保持协作，使用 **Autopilot** 处理范围明确的任务。日常编辑可选择速度更快的模型，复杂工作则选择能力更强的模型。

上下文和基础设施同样重要。清楚说明要构建的**内容**、**原因**和**方式**，会显著影响输出。

## 更多探索

你已学习核心工作流。还可以了解以下 CLI 功能：

- 使用 `/review` 让代码审查智能体分析更改。
- 使用 `/rubber-duck` 梳理问题并获取另一种看法。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务委派给 Copilot cloud agent。

## 后续步骤

提升工具使用能力的最佳方式就是持续使用它！可将 Copilot 用于生产代码、个人项目，或多年间一直想做却未实现的小应用。与团队分享经验，也向团队学习。别忘了继续查阅文档。

如果想在终端中扩展 Tailspin Toys，可继续学习可选的 [Foundry Backer Concierge 系列][foundry]。如需比较其他环境，可探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
