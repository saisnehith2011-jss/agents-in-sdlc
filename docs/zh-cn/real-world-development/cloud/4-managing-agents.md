---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前两节练习中，您让 Copilot 云代理处理了三个旨在改善用户体验和添加功能的独立任务。云代理虽然可以异步自主工作，但监控这些任务仍然很重要。

您可以使用多种工具管理分配给云代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心中，可以查看所有有未关闭拉取请求 (PR) 的代理任务、查看已执行的操作，甚至引导进行中的会话。

本课程将学习如何：

- 使用代理页面监控云代理任务。
- 引导正在进行的会话，要求添加其他功能。

## 场景

将任务分配给代理创建高对比度模式后，团队意识到也可以加入浅色模式。既然正在更新网站样式并添加切换功能，同时实现浅色模式也很合理。您将引导代理，让它在高对比度模式之外也添加浅色模式。

## 查看 Copilot 云代理任务

查看当前分配给 Copilot 云代理的所有任务的状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的步骤，包括：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的其他步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作状态和处理方式而有所不同。

4. 同时注意右侧显示的拉取请求 (PR) 面板。您可以在这里查看 PR 和已更改的文件，以便进一步监控。

## 引导云代理

现在您已查看正在进行的任务，可以让 Copilot 在实现高对比度模式的同时，也添加浅色模式。

1. 选择与添加高对比度模式有关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始工作。此时会出现类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面中的云代理任务截图，其中突出显示了 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，然后将新请求纳入工作流程。

这同样需要几分钟。此时可以暂停一下，回顾至今所学内容。

## 总结和后续步骤

本课程介绍了 Copilot 代理页面，这是监控和引导 GitHub Copilot 云代理任务的中心。您可以跟踪所有进行中和已完成的任务、评审正在进行的工作，甚至重新引导任务以调整范围或提供补充指导。

本课程探索了以下内容：

- 使用任务控制中心和代理页面监控云代理任务。
- 引导正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能。接下来，[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
