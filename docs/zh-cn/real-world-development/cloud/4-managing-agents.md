---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot cloud agent 执行了三项任务，用于改进用户体验和添加功能。Cloud agent 虽然会自主异步工作，但监控任务仍然十分重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有已创建开放拉取请求 (PR) 的智能体任务。你可以了解它执行的操作，也可以在会话进行中引导它的工作。

本课将介绍如何：

- 使用智能体页面监控 cloud agent 任务。
- 在进行中的会话中提出额外功能需求，引导智能体工作。

## 场景

将高对比度模式任务分配给智能体后，团队发现也可以一并添加浅色模式。由于已经在更新网站样式并添加切换功能，因此将此功能纳入工作范围很合理。你将引导智能体同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

查看当前分配给 Copilot cloud agent 的所有任务。

1. 转到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的其他步骤。

> [!NOTE]
> 具体显示的步骤会因 Copilot 当前工作状态及其采用的方法而异。

4. 同时留意右侧显示的拉取请求 (PR) 面板。你可以在此查看 PR 和已更改文件，以便进一步监控。

## 引导 cloud agent

现在你已查看正在进行的任务。接下来，请求 Copilot 在实现高对比度模式时同时添加浅色模式切换功能。

1. 选择负责添加高对比度模式的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始实际工作。看到类似下方的消息时，说明它已经开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot 智能体任务页面的截图，其中突出显示了 steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！收到消息时，它可能正在执行某一步；完成该步骤后，就会将新要求纳入流程。

和之前一样，这需要几分钟。你可以借此暂停一下，回顾目前学习和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot cloud agent 任务的中心位置。你可以通过该任务控制中心跟踪所有正在进行和已完成的任务，审查智能体的工作，并调整正在执行的任务范围或提供额外指引。

本课介绍了以下概念：

- 使用任务控制中心和智能体页面监控 cloud agent 任务。
- 重定向正在进行的会话，要求添加额外功能。

Copilot 正在完成无障碍功能。接下来，你将[迭代审查 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
