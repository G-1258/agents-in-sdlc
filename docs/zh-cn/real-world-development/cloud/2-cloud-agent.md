---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都面临技术债务，例如尚未解决的安全问题、需要更新的旧版代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot cloud agent 可以自主执行更新代码、添加功能等任务。完成后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐的任务交给智能体，加快开发流程，并让开发人员专注于更重要的工作。

本课将介绍如何使用 Copilot cloud agent：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 编写范围明确的议题。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些需要处理的技术债务。最初承包网站开发的团队没有留下完善的文档，实际上几乎没有文档。团队希望先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验。他们希望在每款游戏的详情页中显示相关游戏，也就是同一类别下的其他游戏，方便用户继续浏览。他们暂时不需要完善的实现，只想先获得可用于验收测试 UX 的版本。这项工作目前会阻碍进度，但还有其他优先级更高的议题。

这些任务很容易被不断推迟，因此非常适合交给 Copilot cloud agent。Copilot cloud agent 可以异步处理它们，让开发人员继续完成其他工作，之后再回来审查其结果并确认一切符合预期。

## 认识 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以在后台执行任务，工作方式与人类开发人员类似。你可以通过多种方式安排工作，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始处理任务。你可以在会话执行期间或完成后查看其工作。解决方案准备好供审查时，它会在拉取请求中提及你。

## 指令需要明确界定范围

GitHub Copilot 并没有什么魔法；使用它并不意味着可以跳过思考。即使看似简单的操作，深入分析后也可能很复杂，因此[为 Copilot cloud agent 界定任务范围时要谨慎][cloud-agent-best-practices]。应将其视为 AI 结对编程伙伴：分阶段开展工作、学习、试验并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令及其如何引导 Copilot。如果已完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的作用；如果还没有，现在可以快速查看。将任务分配给 Copilot cloud agent 前，请只读浏览存储库中已有的指令文件，以便之后观察它们的影响。

在 GitHub 网页界面中打开以下文件，或在已启动的 Codespace 中查看：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 规范和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将这些指令限定为 `**/*.test.ts` 文件。

下一节将把 **Code lacks documentation** 议题分配给 cloud agent。观察生成的拉取请求是否采用了 TSDoc 文档注释、TypeScript 规范和文件注释标题；这些内容来自指令文件。之后的练习还会在审查 PR 时再次介绍这一点。

## 为 Copilot cloud agent 设置开发环境

无论由谁编写代码，通常都需要特定环境和一些设置脚本，确保一切准备就绪。向 Copilot 分配任务时也一样，因为它的工作方式与软件工程师类似。

Cloud agent 使用 [GitHub Actions][github-actions] 执行任务。你可以创建特殊的[设置工作流][setup-workflow]，并将其配置在 `.github/workflows/copilot-setup-steps.yml` 文件中，让工作流在 Copilot 开始工作前运行。这样它就能使用所需的开发工具和依赖项。本实验已预先配置好工作流，以便顺利完成实验并提供学习机会。它会为 Copilot 配置 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及供单个 Astro 应用使用的 SQLite 数据库 (含迁移和种子数据)：

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

这与其他 GitHub 工作流文件类似，但有几点值得注意：

- 其中只有一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- `workflow_dispatch` 触发条件可让你在存储库的 **Actions** 选项卡中手动运行工作流。这样可以在等待 Copilot 启动工作流之前，先确认工作流可成功运行。

## 添加文档

大家都知道文档很重要，但许多项目中的文档已经过时或完全缺失。这类技术债务经常得不到处理，会降低工作效率，也会让维护代码库或引入新团队成员更加困难。Copilot 擅长创建文档，因此非常适合将此类议题分配给 Copilot cloud agent。它会在后台生成所需文档。之后的练习将审查其成果。

1. 在新的浏览器标签页中转到 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue**，打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚生成的拉取请求 (PR)，标题类似 `[WIP]: Code lacks documentation`。如果列表中尚未出现新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，Copilot 应会在 PR 中创建待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中创建待办事项列表。它正在创建运行环境 (即运行前面介绍的工作流)、分析项目并确定合适的实现方案。

13. 检查待办列表和即将执行的任务。
14. 向下滚动 PR 时间线，应会看到 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码、了解当前状态、暂停并规划合适方案，以及编写代码。

这可能需要几分钟。Copilot cloud agent 的主要目标之一是异步执行任务，让你能专注于其他工作。我们将利用这一点：先再分配一项任务给 Copilot cloud agent，然后转而编写代码，为应用添加功能。

## 在游戏详情页中添加相关游戏部分

如前所述，GitHub Copilot cloud agent 的优势之一是可以划分工作，让你专注于一项任务，同时由它处理另一项任务。为设计团队添加相关游戏部分可能不需要很长时间，但也可以利用这段时间处理其他工作。现在将此任务分配给 Copilot cloud agent。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue**，打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，议题的第一条评论下方会出现 👀 表情，表示 Copilot 已开始处理任务。

![Copilot 使用眼睛表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项任务！Copilot cloud agent 的工作方式与软件工程师类似，因此你无需主动监控；任务完成后再审查即可。现在可以继续创建并使用自定义智能体。

## 总结与后续步骤

本课介绍了 [GitHub Copilot cloud agent][copilot-agents]。你可以将议题分配给 cloud agent，让它异步处理技术债务、构建新功能，或协助将代码从一种框架迁移到另一种框架。

本课介绍了以下概念：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 编写范围明确的议题。
- 将议题分配给 Copilot。

Copilot cloud agent 正在后台处理任务。接下来，我们将创建并使用自定义智能体。[Copilot cloud agent 也可以使用 MCP 服务器][cloud-agent-mcp]，并且能够使用前面模块介绍的自定义指令。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
