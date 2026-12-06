---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你与 GitHub Copilot 一起完成了多项任务，以改进用户体验并添加功能。你让 Copilot 为代码添加文档、构建供设计团队迭代的相关游戏功能，以及实现包含高对比度和浅色模式切换开关的辅助功能。现在一起查看代码更改；必要时向 Copilot 提供反馈，改进它的工作。完成后，再让团队其他成员开始审查。

### 场景

如前面多次强调，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循常规 DevOps 流程。因此，在开启团队审查之前，先审查 GitHub Copilot 提议的文档、相关游戏功能和辅助功能更改。

## GitHub Copilot 云智能体的安全机制

由于 Copilot 云智能体会在无人监督的情况下异步执行任务，因此设置了一些安全约束：

- Copilot 只能读取存储库，并且**只能**写入它用于开发代码的分支。
- 云智能体在 GitHub Actions 中运行，并在单独的临时环境中工作。
- 运行任何 GitHub Actions 工作流前，都需要人工批准。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 审查生成的文档

先查看 GitHub Copilot 云智能体创建的第一个拉取请求 (PR)，其中包含代码文档。使用 GitHub.com 上的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到提示，说明防火墙阻止了 GitHub Copilot。这是**预期行为**，因为 Copilot 默认只能有限地访问外部资源，包括外部 MCP 服务器。你也可以[自定义或禁用 Copilot 云智能体的防火墙][agent-firewall]。

1. 在新浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Pull Requests** 查看 PR 列表。
3. 打开标题类似 **Add missing documentation** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟；你可以稍作休息，或回顾目前学到的内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新添加了 TSDoc 文档注释和其他文档的代码。具体更改可能会有所不同。

    查看更改时，留意 TSDoc 文档注释、TypeScript 约定和文件头注释。这些要求来自你在练习 2 开始时查看的自定义指令文件。

6. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows 按钮](../../../_images/shared-approve-workflows.png)

9. 你应能在 PR 的检查区域看到工作流已加入队列。如果一切正常，单个 Astro 应用的项目检查将通过。完成检查可能需要几分钟。

## 向 GitHub Copilot 提出修改要求

与 Copilot 协作并不是单向过程。你可以像 @ 其他团队成员一样，在 PR 评论或代码行内评论中提及 Copilot。Copilot 会读取评论，并启动新的会话来处理修改。由于结果具有非确定性，我们无法提供唯一固定的提示。你可以让 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 添加评论，请求 Copilot 修改生成的文档，并像提及用户那样提及 **@copilot**。可以使用上面任意建议，也可以提出其他文档改进要求。
2. 选择 **View Session**，观察 Copilot 如何开始新的会话并进行更新。你也可以选择 **Back to pull request** 返回 PR。

    ![Back to pull request 按钮](../../../_images/ex7-back-to-pr.png)

3. Copilot 完成更改后，PR 中会出现新的提交。
4. 选择 **Files changed** 选项卡审查更改。

如果还未满意，可以继续迭代。满意后，将 PR 从草稿转换为准备审查状态，再合并到 main 分支。

![将 PR 转为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

接下来查看 Copilot 为解决“在游戏详情页显示相关游戏”议题而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流正在等待批准。
7. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows 按钮](../../../_images/shared-approve-workflows.png)

8. 你应能在 PR 的检查区域看到工作流已加入队列。如果一切正常，单个 Astro 应用的项目检查将通过。完成检查可能需要几分钟。
9. **可选：**也可以在 Codespace 中切换到该分支，手动测试相关游戏功能。打开 Codespace 终端，并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！和之前一样，你可以通过迭代让 Copilot 云智能体继续修改。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加文件头注释和 TSDoc 文档注释（请记住，分配此任务时你还没有更新自定义指令）。与前面相同，你可以在 **Conversation** 选项卡中添加评论。Copilot 会读取评论并启动新会话。

## 审查辅助功能

最后，审查通过辅助功能自定义智能体实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 中在任务控制中心提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed** 选项卡审查生成的代码。
5. 审查实现，重点检查：
   - 用于切换模式的 UI 组件。
   - 使用本地存储保存用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 辅助功能属性，例如 ARIA 标签和键盘导航。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows 按钮](../../../_images/shared-approve-workflows.png)

9. 你应能在 PR 的检查区域看到工作流已加入队列。如果一切正常，单个 Astro 应用的项目检查将通过。完成检查可能需要几分钟。
10. **可选：**你可以在 Codespace 中切换到该分支，手动测试辅助功能。打开 Codespace 终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换开关，并确认页面重新加载后仍会保留所选模式。

辅助功能自定义智能体帮助 Copilot 按照辅助功能最佳实践实现这些功能。如果发现辅助功能问题或改进点，可以像处理前面 PR 一样，在评论中提及 **@copilot** 并请求更新。

## 可选练习 — 继续委派任务

当你能把真实的待办事项交给云智能体并处理其他工作时，云智能体最能发挥作用。为了养成这种工作习惯，可以在存储库中创建更多议题并分配给 Copilot。可以尝试：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页实现分页。
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

你已完成云智能体工作坊。通过这些课程，你：

- **检查了存储库附带的自定义指令文件**，以便稍后查看这些指令对云智能体输出的影响。
- **将议题分配给 Copilot 云智能体**，观察它设置环境、制定计划并异步执行任务。
- **创建并使用辅助功能自定义智能体**，添加高对比度和浅色模式切换开关。
- **使用 Copilot agents 页面作为任务控制中心**，监控并引导辅助功能会话。
- **审查并迭代云智能体的拉取请求**，通过提及 `@copilot` 请求修改并批准工作流。

## 回顾与后续步骤

云智能体工作坊已完成。如需继续学习，其他工作坊可以补充本次实践：

- 🖥️ **[VS Code 工作坊](../../vscode/)** — 直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 工作坊](../../cli/)** — 在终端中交付两项经过审查的更改，练习 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接。

也可以在自己的存储库中尝试以下后续练习：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
