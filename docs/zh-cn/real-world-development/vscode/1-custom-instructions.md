---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 应该了解一些背景信息，就需要确保它能够获取这些上下文。向 Copilot 提供具体上下文的方法有多种，其中最重要的是[指令文件][instruction-files]，它们可以指导代码生成。

在本练习中，你将：

- 了解项目专属上下文、编码准则和文档标准如何通过存储库自定义指令及按路径限定范围的指令文件传递给 Copilot。
- 在现有指令生效时生成筛选功能的第一块数据切片（publishers helper）。
- 向 `.github/copilot-instructions.md` 添加一项新的存储库级标准。
- 再次运行相同提示，观察生成的代码如何采用新标准。
- 提交指令更新和筛选数据切片，供下一练习使用。

> [!CAUTION]
> 生成的代码可能与设定的某些标准不完全一致。Copilot 具有概率性。这里的目标是观察更新指令前后的*行为趋势*，而不是逐字符匹配输出。

## 指令文件

### 场景

和优秀的开发团队一样，Tailspin Toys 也有一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式，并具有现代感。
- 应以 TSDoc 文档注释的形式为代码添加文档。
- 每个文件顶部都应添加一段注释，说明该文件的作用。

通过使用指令文件，可以确保 Copilot 获得正确的信息，并按照这些实践要求完成任务。

### 自定义指令

自定义指令可向 Copilot 提供上下文和偏好，帮助它更好地理解编码风格和需求。你可以指定偏好的编码约定、库，甚至希望包含的注释类型。既可以为整个存储库创建指令，也可以为特定文件类型创建指令，以提供任务级上下文。

指令文件分为两类：

- `.github/copilot-instructions.md`：一个存储库级指令文件，会随该存储库的**每个**请求发送给 Copilot。文件应包含对大多数请求都有用的项目级信息，例如所用技术栈、项目概述、最佳实践和其他通用指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建。你可以为 TypeScript 或 Astro 等语言提供指导，也可以为创建 UI 组件或编写单元测试等任务提供指导。

> [!NOTE]
> 在 IDE 中工作时，指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一次编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级指令文件以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 此外，Copilot [还支持采用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md 文件。

### 管理指令文件的最佳实践

完整讨论如何创建指令文件超出了本工作坊范围。不过，示例项目展示了一种具有代表性的做法。总体而言：

- 将 `copilot-instructions.md` 中的指导聚焦于项目级信息，例如项目结构、构建内容和全局编码标准。
- 使用 `*.instructions.md` 文件为特定文件类型（例如单元测试、Astro 组件和数据层）或任务提供具体指导。
- 使用自然语言，保持说明清晰，并提供代码应该如何编写以及不应该如何编写的示例。

创建指令文件没有唯一正确的方法，就像使用 AI 也没有唯一正确的方法一样。通过实验，你会找到最适合项目的做法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应该有一组完善的指令文件。浏览项目文件时，你会看到用于[更新 UI][ui-instructions]、处理 [Astro][astro-instructions] 等任务的指令。
>
> Copilot 也可以帮你生成指令文件。不同产品界面的操作各不相同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。对应工作坊会在适用时介绍这些功能。
>
> 想寻找模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中收录了指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义指令文件

花些时间查看本存储库附带的指令文件：一个核心 `copilot-instructions.md` 文件，以及一组适用于不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 下，留意嵌套的 **GitHub Actions Workflows** 指导。这些内容适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并查看其中内容。里面包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段；它设置相对于存储库根目录的 glob，用于确定指令适用的文件。这里会匹配 TypeScript 测试文件，例如符合 `**/*.test.ts` 的文件。
5. 查看该文件中关于如何为项目创建单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md`，查看它指向的其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件。这样可以将较大的指令拆分为可复用的小文件，并让 Copilot 参考具体示例。文件中的路径相对于指令文件所在目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但目前尚未要求添加代码文档。接下来要添加 TSDoc 文档注释和文件头注释规则。

## 为更改创建分支

现在按照最佳实践为更改创建分支。

1. 返回前一练习中使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新对话。不同练习所需的模式和模型可能不同；每个步骤会在适用时说明。

为了观察自定义指令的影响，先在当前指令文件生效时发送提示。稍后更新指令后，再次发送相同提示并比较结果。

1. 关闭之前练习中打开的编辑器选项卡，确保 Copilot 只获取需要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道 helper 应放在哪里。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，让 Copilot 可以修改文件。

   ![Chat 视图中的智能体选择器截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改 helper 文件及其测试。
6. 留意生成的 helper 是一个类型化函数：它将 `db` 客户端作为第一个参数，并返回类型化的 publisher 数组。这些约定来自适用于 `src/lib/*.ts` 的 `.github/instructions/drizzle.instructions.md`。
7. 留意生成的代码**缺少** TSDoc 文档注释和文件头注释。

> [!CAUTION]
> Copilot 具有概率性，因此它偶尔也可能在没有明确要求时添加文档注释。即使如此也没有关系；这里要观察的是更新指令后行为的一致性是否有所改善。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。添加编码标准可以改善代码建议。

1. 再次打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。查看其中描述项目编码标准的内容；它目前还没有代码文档要求。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件头注释和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如前一课所示，可以在存储库级文件 `.github/copilot-instructions.md` 中设置全局指导，也可以使用 `*.instructions.md` 文件指导特定语言、文件类型或任务。对于文档注释等项目级标准，应使用存储库级文件。

## 再次运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat**，清空对话上下文。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 关注正确的文件。
3. 再次发送之前使用的**相同提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意现在生成的文件是否以类似以下内容的注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 留意生成的函数现在是否包含类似以下内容的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

现在，你已引导 Copilot 遵循新的项目标准，并将其应用到真实代码中；下一练习会在此基础上继续构建。

## 提交并推送指令和分支

指令文件与其他项目文件一样，通过源代码管理流程进行维护。现在将指令更新和 helper 提交并推送到存储库。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），打开新终端。
2. 在终端中运行以下命令，确认指令和 helper 更改已经存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新，以及 Copilot 为 helper 基础实现修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他支持性更改（例如测试），也要添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送，现在需要创建拉取请求并关联待办列表中的文档标准议题。你可以手动创建，也可以让 Copilot 使用已连接到项目的 GitHub 工具查找议题、创建并合并 PR。

> [!NOTE]
> 这是第一个让 Copilot 代表你操作 GitHub 的练习。项目模板已配置好工作区中的 GitHub 工具，无需额外设置。Copilot 首次使用其中一个工具时，VS Code 可能会提示你登录 GitHub。按照提示完成授权即可。后续模块会介绍这种连接如何工作（Model Context Protocol）。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保智能体选择器中选中 **Agent**。
3. 让 Copilot 查找与更新指令文件相关的议题，并从当前分支创建 PR，说明指令更新和新的 publishers helper 基础实现：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找议题并创建 PR。
5. 如果 Copilot 请求你**允许**它代表你执行 GitHub 操作，请先检查操作，再按需选择 **Allow**。
6. PR 创建后，要求 Copilot 合并 PR，并将本地分支切回 main：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 如果 Copilot 请求你**允许**它执行 GitHub 操作和 shell 命令，请先检查命令，再按需选择 **Allow**。

现在，你已借助 GitHub Copilot 创建并合并拉取请求。

## 总结与后续步骤

你了解了 Copilot 如何读取指令文件，并使用 Copilot Chat 在 VS Code 中：

- 发送代码生成提示，并观察现有指令下 Copilot 生成的结果。
- 向 `.github/copilot-instructions.md` 添加新的存储库级标准。
- 再次发送相同提示，观察生成代码如何遵循新标准。
- 提交指令更新和 helper 基础实现，并将它们合并到 `main`，供下一练习继续使用。

接下来，让 Copilot 在[智能体模式][next-lesson]中运用这些指令，在整个代码库中添加新功能。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更有效 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件和其他资源合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
