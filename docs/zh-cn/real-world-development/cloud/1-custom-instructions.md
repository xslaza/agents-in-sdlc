---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：GitHub Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 应该了解一些背景信息，就需要确保它能够获取这些上下文。[指令文件][instruction-files]用于提供此类指导，让 Copilot 不仅了解你想让它*做什么*，还了解应该*如何*完成。

在本练习中，你将：

- 了解项目专属上下文、编码准则和文档标准如何通过存储库自定义指令及按路径限定范围的指令文件传递给 Copilot。
- 向 `.github/copilot-instructions.md` 添加一项新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作坊不同，这里不会运行前后对比提示。Copilot 云智能体在 GitHub 议题上异步工作，因此难以实时并排展示指令的影响。稍后审查云智能体创建的拉取请求时，你会看到指令文件发挥的作用。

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

- `.github/copilot-instructions.md`：一个存储库级指令文件，会随该存储库的**每个**请求发送给 Copilot。文件应包含对大多数聊天或 CLI 请求都有用的项目级信息，例如所用技术栈、项目概述、最佳实践和其他通用指导。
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
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并查看末尾。留意其中指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的指令拆分为可复用的小文件，并让 Copilot 参考具体示例。文件中的路径相对于指令文件所在目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但目前尚未要求添加代码文档。接下来要添加 TSDoc 文档注释和文件头注释规则。

## 添加新的存储库标准

接下来要做的唯一一项编辑，是添加一条项目级规则，要求代码文档使用 TSDoc 文档注释和文件头注释。云智能体稍后处理你分配的议题时会读取这项规则。

先创建一个分支（云智能体会读取议题目标分支中的指令，但仍建议干净地提交这项更新）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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

## 提交、推送并合并指令更新

云智能体会从议题目标分支创建分支。下一练习中，你会将议题分配给 Copilot，因此指令更新必须先合并到 `main`，云智能体才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求，并合并该请求。下一练习中，云智能体处理议题时就会读取这些指令。

> [!TIP]
> 如果希望直接在 `main` 分支上完成本工作坊，可以跳过创建分支，直接向 `main` 提交。这里保留分支步骤，是为了模拟真实项目的工作方式。

## 总结与后续步骤

你已了解 Copilot 如何读取指令文件，并向 `.github/copilot-instructions.md` 添加了新的存储库级标准。后续工作坊中，你会看到云智能体创建的拉取请求如何遵循该标准。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更有效 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件和其他资源合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
