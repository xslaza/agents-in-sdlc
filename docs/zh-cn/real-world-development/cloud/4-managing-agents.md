---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几项练习中，你让 Copilot 云智能体处理了三个不同任务，以改进用户体验并添加功能。云智能体会异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有创建了未关闭拉取请求 (PR) 的智能体任务，了解它执行的操作，也可以引导正在运行的会话。

在本课程中，你将：

- 查看智能体页面并监控云智能体任务。
- 在会话运行期间提出新要求，引导智能体完成更多功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到也可以同时添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，加入这项功能很合理。现在引导智能体同时实现浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

先查看分配给 Copilot 云智能体的所有任务当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务。你应能看到分配给 Copilot 的任务，包括：
   - 为代码库补充文档。
   - 为游戏创建 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 的工作状态和执行方式而变化。

4. 留意右侧显示的 PR 面板。你可以在这里查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

现在你已了解如何查看正在执行的任务。接下来，在 Copilot 实现高对比度模式的同时，让它也添加浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。会话标题会根据 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的辅助功能会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。此时会出现类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面上突出显示引导活动会话对话框的云智能体任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。它会先完成发送消息时正在执行的步骤，再将新要求加入工作流程。

这同样需要几分钟。你可以利用这段时间回顾目前学到和探索的内容。

## 总结与后续步骤

本课程介绍了 Copilot agents 页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。在这个任务控制中心，你可以跟踪所有活动和已完成的任务、审查正在进行的工作，还可以重定向执行中的任务以调整范围或补充指导。

你了解了：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向正在运行的会话并要求添加其他功能。

Copilot 正在完成辅助功能。接下来，[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
