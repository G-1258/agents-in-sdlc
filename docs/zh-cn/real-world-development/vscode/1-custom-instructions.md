---
title: "练习 1 - 自定义指令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应该了解一些背景信息，就要确保它可以获取这些上下文。向 Copilot 提供专门上下文有多种方式，其中重要的一种是[指令文件][instruction-files]，可用来说明代码生成的要求。

本练习将介绍如何：

- 了解项目上下文、编码规范和文档标准如何通过存储库自定义指令及针对路径的指令文件传递给 Copilot。
- 在现有指令下生成第一部分筛选数据代码 (发行商辅助函数)。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 重新发送相同提示，观察生成的代码如何采用新标准。
- 将指令更新和筛选功能代码提交到 `main`，以便 Copilot 在下一课中使用更新后的指引。

> [!CAUTION]
> 生成的代码可能不完全符合某些标准。Copilot 的输出具有非确定性。本练习旨在观察更新指令后行为的*变化趋势*，而不是要求生成的内容与示例逐字一致。

## 指令文件

### 场景

Tailspin Toys 遵循一套开发规范和要求，其中包括：

- 数据层必须始终有单元测试。
- UI 应使用暗色模式，并具有现代感。
- 代码应使用 TSDoc 文档注释。
- 每个文件开头应添加一段注释，说明文件的用途。

通过指令文件，可以确保 Copilot 了解这些规范，并据此执行任务。

### 自定义指令

自定义指令可为 Copilot 提供上下文和偏好，帮助它更好地理解代码风格和需求。这是一种有效的引导方式，可让建议和代码片段更符合预期。你可以指定编码规范、库以及偏好的注释形式。可以为整个存储库创建指令，也可以为特定类型的文件创建任务级上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md`：一个会随存储库的**每个**请求发送给 Copilot 的指令文件。它应包含适用于大多数 Copilot 请求的项目级上下文，例如所用技术栈、项目概述、最佳实践和全局指引。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型创建的指令文件。可用于提供 TypeScript 或 Astro 等语言的规范，也可用于创建 UI 组件或单元测试等任务。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用存储库级指令，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 此外，Copilot [还支持其他标准格式的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

完整介绍如何创建指令文件超出了本工作坊范围。示例项目展示了一种常见做法，基本原则如下：

- 让 `copilot-instructions.md` 专注于项目级指引，例如项目说明、结构和全局编码标准。
- 使用 `*.instructions.md` 文件为文件类型 (单元测试、Astro 组件、数据层) 或特定任务提供专门指令。
- 使用自然语言，让指引清楚易懂，并提供代码示例说明应如何编写。

创建指令文件没有唯一正确的方法，使用 AI 也是如此。通过实践可以找到最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有一套完善的指令文件。浏览此项目中的指令时，你会看到其中包括[更新 UI][ui-instructions]和 [Astro][astro-instructions] 等任务。
>
> Copilot 也可以帮你生成指令文件。不同环境的入口各不相同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。当前环境的课程会在相关位置介绍具体方法。
>
> 需要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索此项目中的自定义指令文件

花点时间阅读存储库中已有的指令文件，包括一个核心 `copilot-instructions.md` 和一组针对不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下还有 **GitHub Actions Workflows** 指引。这些内容适用于与 Copilot 的各类交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。这里包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意文件顶部的 `applyTo` 字段，它指定相对于存储库根目录的 glob，用于确定指令适用范围。此处任何符合 `**/*.test.ts` 的 TypeScript 测试文件都会匹配。
5. 查看专门用于为项目创建单元测试的指令。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。留意其中指向其他指令文件 (如 `unit-tests.instructions.md`) 及项目现有文件的链接。这样可以将较大的指令集拆分成较小、可复用的文件，并为 Copilot 提供代码示例。(其中的路径相对于指令文件，而不是存储库根目录。)

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码规范，但尚未要求添加代码文档。下一步将添加 TSDoc 文档注释和文件注释标题的规则。

## 为更改创建分支

按照最佳实践，为更改创建一个分支。

1. 返回上一练习中的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd> (Mac) 或 <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) 打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前，先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新的对话。每个练习使用的模式和模型可能不同，相关步骤会说明具体设置。

为了解自定义指令的影响，先使用现有指令文件发送提示。稍后更新指令文件后，再发送相同提示并比较结果。

1. 关闭之前练习中打开的编辑器标签页，确保 Copilot 只获取需要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**，让 Copilot 可以应用文件更改。

   ![显示 Chat 视图智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时更改辅助函数文件及其测试。
6. 请注意，建议的辅助函数是类型化函数，首个参数是 `db` 客户端，并返回类型化的发行商数组。这些模式来自 `.github/instructions/drizzle.instructions.md` 中应用于 `src/lib/*.ts` 的数据层规范。
7. 请注意，生成的代码**缺少** TSDoc 文档注释和文件级注释标题。

> [!CAUTION]
> Copilot 的输出具有概率性，因此它也可能在未明确要求的情况下添加文档注释。如果发生这种情况也没关系；本练习的重点仍然是观察更新指令后行为的一致性变化。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于提供项目级信息。添加编码标准可以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，大约位于第 27 行。注意其中记录了项目编码规范，但尚未规定代码文档要求，因此生成的辅助函数没有文档注释。
3. 在现有规范下方添加以下 Markdown，要求 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在存储库级别 (`.github/copilot-instructions.md`) 创建全局指引，也可以使用 `*.instructions.md` 文件为特定语言、文件类型或任务提供指引。存储库级文件适合放置刚添加的文档注释规则等项目级标准。

## 重新发送提示并观察变化

1. 返回 Copilot Chat，选择 **New Chat** 清空上下文。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确文件。
3. 发送与之前**相同的提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 请注意，生成的文件现在开头会有类似以下的注释块：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 请注意，生成的函数现在会包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将其应用于真实代码，下一练习将在此基础上继续。

## 提交指令并推送分支

指令文件和存储库中的其他文件一样，需要使用源代码管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd> (Mac) 或 <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) 打开新终端窗口。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改均已存在：

   ```bash
   git status
   ```

3. 在终端中暂存并提交指令更新，以及 Copilot 为辅助函数基础代码更改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 在终端中将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送。现在创建拉取请求，并将其关联到待办事项中的文档标准议题。我们可以手动完成，也可以让 Copilot 查找议题、创建用于关闭议题的 PR，并合并 PR。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上执行操作。项目模板已将 GitHub 工具连接到工作区，无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示登录 GitHub。按照提示完成授权。之后的课程将介绍此连接如何工作 (模型上下文协议)。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) 或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) 打开 Copilot Chat 视图，并确认智能体选择器中选中了 **Agent**。
3. 要求 Copilot 查找与更新指令文件相关的议题，并根据当前分支创建 PR；PR 描述应同时提及指令更新和新增的发行商辅助函数基础代码：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找议题并创建 PR。
5. Copilot 请求**允许**代表你执行 GitHub 操作时，请审查命令并酌情选择 **Allow**。
6. PR 创建后，使用以下提示要求 Copilot 合并 PR 并将分支切回 `main`：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot 请求**允许**代表你执行 GitHub 操作和运行 shell 命令时，请审查命令并酌情选择 **Allow**。

现在你已使用 GitHub Copilot 创建并合并了拉取请求。

## 总结与后续步骤

你了解了 Copilot 如何使用此项目的指令文件获取上下文，并在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示，观察 Copilot 在*现有*指令下的输出。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 重新发送相同提示，观察生成的代码如何采用新标准。
- 将指令更新和辅助函数基础代码提交到 `main`，以便下一练习使用。

接下来，Copilot 会在[智能体模式][next-lesson]中应用这些指令，在代码库中添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
