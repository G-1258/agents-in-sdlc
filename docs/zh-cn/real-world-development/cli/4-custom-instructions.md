---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加文档规范，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，应确保 Copilot 能获取相应指引。[指令文件][instruction-files]不仅说明需要编写什么代码，还说明代码应如何组织。现在，你已构建筛选功能，接下来将探索 Copilot 使用的指令、添加文档规范，并将其应用于代码。

本课将介绍如何：

- 探索存储库指令和针对特定路径的指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码标准。
- 了解指令文件对代码的影响。

## 场景

Tailspin Toys 遵循一套开发规范和要求，其中包括：

- 注释应解释目的和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如果存在可注入的 `db` 参数，也应说明。
- 可复用 Astro 组件应记录其 `Props` 接口契约；相关代码更改时，应同步更新注释。
- 保留现有格式和 lint 指引。

通过指令文件，可以确保 Copilot 了解这些规范，并据此执行任务。

## 指令文件

自定义指令可为 Copilot 提供上下文和偏好，帮助它更好地理解代码风格和需求。这是一种有效的引导方式，可让建议和代码片段更符合预期。你可以指定编码规范、库以及偏好的注释形式。可以为整个存储库创建指令，也可以为特定类型的文件创建任务级上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md`：一个会随存储库的**每个**请求发送给 Copilot 的指令文件。它应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导的文件。

> [!NOTE]
> 其他指令格式及其支持情况因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索此项目中的自定义指令文件

项目模板已包含一组指令文件。先了解现有内容，再进行更改并观察其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中 (而非终端中) 打开 `.github/copilot-instructions.md`。
3. 浏览文件，了解项目简介和编码指引。这些指令适用于 Copilot 在此存储库中的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中内容。这里包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意文件顶部的 `applyTo` 字段，它指定哪些文件适用这些指令。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意其中指向其他指令文件及现有项目文件的链接。这样可以将较大的指令集拆分成较小、可复用的文件，并为 Copilot 提供示例。

## 更新指令文件以符合团队规范

现有文件已经打下良好基础，但仍有遗漏。我们将更新核心 `copilot-instructions.md` 文件，要求新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，大约位于第 35 行。
2. 在该部分的最后添加以下项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 应用更新后的指引

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，以便 Copilot 在保留功能上下文的同时加载新指引。

1. 如果筛选对话仍处于打开状态，请输入 `/exit` 关闭它。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指引：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并检查已更改的 TypeScript 文件。确认新生成的 TSDoc 注释准确说明了代码。

## 总结与后续步骤

你了解了 Copilot 如何使用指令文件获取上下文，并将新标准应用于功能。本课中，你：

- 探索了存储库指令和针对特定路径的指令文件如何传递给智能体。
- 更新了指令文件，确保遵循编码标准。
- 了解了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
