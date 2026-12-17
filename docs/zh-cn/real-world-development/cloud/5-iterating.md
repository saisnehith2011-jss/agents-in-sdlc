---
title: "练习 5：迭代优化 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 评审工作

在本实验中，您与 GitHub Copilot 协作完成了多项旨在改善用户体验和添加功能的任务。您要求 Copilot 为代码添加文档、为设计团队构建可供迭代的相关游戏功能，以及实现包括高对比度和浅色模式切换在内的无障碍功能。现在查看代码更改；如有必要，向 Copilot 提供反馈，进一步完善工作。

### 场景

正如前面多次强调的，引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要评审生成的代码，并遵循正常的 DevOps 流程。接下来，在为团队其他成员开启评审前，先评审 GitHub Copilot 为代码文档、相关游戏功能和无障碍功能创建的建议。

## 安全和 GitHub Copilot 云代理

由于 Copilot 云代理会在没有监督的情况下异步执行任务，因此设置了一些安全限制，以确保操作安全：

- Copilot 对存储库只有读取权限，对代码只有写入它将使用的分支的权限。
- 云代理在 GitHub Actions 中运行，并在单独的临时环境中工作。
- 任何 GitHub Actions 工作流都必须经过人工批准后才能运行。
- [默认情况下，外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 评审生成的文档

先查看 GitHub Copilot 云代理创建的第一个拉取请求 (PR)，它为代码添加了文档。您将通过 GitHub.com 上的标准 PR 界面完成此操作。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云代理的防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟，可以休息一下或回顾至今所学内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并评审更改。

    ![“Files changed”选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新添加的 TSDoc 文档注释和其他文档。具体更改会有所不同。

    浏览更改时，留意 TSDoc 文档注释、TypeScript 规范和文件注释头。这些内容来自您在练习 2 开始时查看的自定义指令文件。

6. 完成评审并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 您应会看到某些工作流正在等待批准的提示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 您应会看到工作流进入拉取请求的检查队列。如果一切正常，单体 Astro 应用的项目检查将通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作并非单向过程。您可以像在拉取请求中提及其他团队成员一样，在评论或代码行内评论中提及 Copilot。Copilot 会读取这些评论，并启动新会话来处理请求。由于结果具有非确定性，我们无法提供固定的请求文本。可以要求 Copilot 完成以下更新：

- 在每个代码文件开头添加简短说明文件用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用结构。

1. 添加评论，请求修改生成的文档，并像提及其他用户一样标记 **@copilot**。可以使用上述建议，也可以提出其他希望为代码库添加的文档要求。
2. 选择 **View Session**，查看 Copilot 如何执行任务。注意 Copilot 会启动新会话进行更新。
3. 选择 **Back to pull request** 可返回拉取请求。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中应会出现新的提交。
5. 选择 **Files changed** 选项卡，评审更改。

可以继续迭代，直到满意为止。完成后，可以将 PR 从草稿状态改为准备评审，然后合并到 main 分支。

![将 PR 标记为准备就绪](../../../_images/ex7-ready-for-review.png)

## 评审相关游戏功能

接下来返回 Copilot 为解决“在游戏详情页显示相关游戏” issue 创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，评审生成的代码。
5. 完成评审并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
6. 您应会看到某些工作流正在等待批准的提示。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 您应会看到工作流进入拉取请求的检查队列。如果一切正常，单体 Astro 应用的项目检查将通过。此过程可能需要几分钟。
9. **可选：** 您也可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 和终端，运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，您可以通过迭代请求更新。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加文件注释头和 TSDoc 文档注释（请记住，分配此任务时，您还未更新自定义指令！）。与之前一样，可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 评审无障碍功能

最后，评审通过无障碍自定义代理实现的功能。此 PR 应同时包含您在练习 3 中分配的高对比度模式，以及在练习 4 的任务控制中心中提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。请等待 Copilot 完成。这可能需要几分钟。

4. 选择 **Files changed** 选项卡，评审生成的代码。
5. 查看实现时，重点关注：
   - 用于切换模式的 UI 组件。
   - 使用本地存储来保留用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 用于管理模式切换的 JavaScript/TypeScript 代码。

6. 完成评审并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 您应会看到某些工作流正在等待批准的提示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 您应会看到工作流进入拉取请求的检查队列。如果一切正常，单体 Astro 应用的项目检查将通过。此过程可能需要几分钟。
10. **可选：** 您可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开 Codespace 和终端，运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，并确认偏好设置在重新加载页面后仍然保留。

注意无障碍自定义代理如何引导 Copilot 遵循无障碍最佳实践来实现这些功能。如果发现任何无障碍问题或改进点，可以像处理之前的 PR 一样，在评论中标记 **@copilot** 请求更新。

## 可选练习 — 继续委派任务

云代理最适合处理真实的待办事项，让您可以转而处理其他工作。可以在自己的存储库中创建几个 issue 并分配给 Copilot，以培养这种工作方式。以下是一些建议：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

您已完成云代理实验。在这些课程中，您：

- **检查了存储库附带的自定义指令文件**，以便之后观察云代理输出受到的影响。
- **将 issue 分配给 Copilot 云代理**，并查看它如何设置环境、制定计划并异步执行任务。
- **创建并使用自定义代理**实现无障碍功能，添加高对比度和浅色模式切换。
- **使用 Copilot 代理页面作为任务控制中心**，监控并引导进行中的无障碍会话。
- **评审并迭代优化云代理创建的拉取请求**，通过 `@copilot` 请求更改并批准工作流。

## 回顾和后续步骤

您已完成云代理实验。如果想继续探索，其他工作坊可以补充您在此处练习的内容：

- 🖥️ **[VS Code 实验][vscode-workshop]** — 在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 实验][cli-workshop]** — 在终端中交付两项经过评审的更改，体验 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云代理连接。

在自己的存储库中，可以尝试以下后续任务：

- 将重构或测试覆盖率 issue 分配给云代理。
- 为其他领域创建自定义代理。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
[vscode-workshop]: ../../vscode/
[cli-workshop]: ../../cli/
