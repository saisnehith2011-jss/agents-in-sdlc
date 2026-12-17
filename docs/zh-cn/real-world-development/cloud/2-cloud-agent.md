---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都面临技术债务问题，例如未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云代理可以自主执行更新代码和添加功能等任务。代理完成工作后，会创建一个草稿 PR，供开发者评审。这样可以将繁琐任务交给代理、加快开发流程，让开发者专注于更重要的工作。

本课程将使用 Copilot 云代理探索以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 明确限定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些需要处理的技术债务。最初创建网站的承包商没有为代码编写文档。首先，团队希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改善游戏发现体验。他们想在每款游戏的详情页显示相关游戏（同类别的其他游戏），让用户可以继续浏览。他们暂时不需要完善的实现，只需要能用于验收测试用户体验的版本。目前这项工作受阻，但有其他优先级更高的 issue。

这两项任务都可能被不断推迟，很适合交给 Copilot 云代理。云代理可以异步处理，开发者则继续其他工作，之后再回来评审 Copilot 的成果并确认一切符合预期。

## 了解 GitHub Copilot 云代理

[GitHub Copilot 云代理][copilot-agents]可以像人类开发者一样在后台执行任务。与人类开发者协作类似，您可以通过多种方式启动任务，包括[将 GitHub issue 分配给 Copilot][assign-issue]。分配后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始处理任务。您可以在会话进行中或完成后查看详情。解决方案准备好供您评审时，Copilot 会在拉取请求中提及您。

## 为云代理提供明确的任务范围

GitHub Copilot 没有魔法，您仍需思考任务内容。即使看似简单的操作，深入分析后也会发现其复杂性，因此请[谨慎限定交给 Copilot 云代理的任务范围][cloud-agent-best-practices]。将它视为 AI 结对程序员：分阶段工作、学习、试验并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令及其作用。如果您已经完成自定义指令练习，就已看到 `.github/copilot-instructions.md` 的效果；如果尚未学习，现在可以快速查看。在将工作分配给 Copilot 云代理前，以只读方式浏览存储库中已有的指令文件，稍后便能发现它们的影响。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：检查 **Code standards** 部分，尤其是 TypeScript 规范和 TSDoc 文档注释的要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将指令限定为 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` issue 分配给云代理时，注意查看生成的拉取请求是否遵循这些指令文件提供的 TSDoc、TypeScript 规范和文件注释头。稍后评审 PR 时还会再次提及这些内容。

## 为 Copilot 云代理设置开发环境

无论由谁编写代码，通常都需要准备特定环境并运行一些设置脚本，确保环境就绪。将任务分配给类似软件工程师工作的 Copilot 时也是如此。

云代理使用 [GitHub Actions][github-actions] 作为工作环境。您可以通过创建专用设置工作流来定制环境，该工作流位于 `.github/workflows/copilot-setup-steps.yml`，并会在代理开始工作前运行。这样可确保代理能够使用所需的开发工具和依赖项。实验已预先配置该工作流，方便学习。它会为单体 Astro 应用提供 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移并植入数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”选项卡中测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅设置步骤实际需要的最低权限。Copilot 会获得自己的操作令牌。
    permissions:
      # 例如，若设置步骤需要克隆存储库并安装依赖项，则需要 `contents: read` 权限。如果未在设置步骤中克隆存储库，步骤完成后 Copilot 会自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端和应用设置 — Node.js（整个应用现在是 Astro + Drizzle/libSQL）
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

      # 迁移并植入本地 SQLite 数据库，以便构建和测试时有数据可用。
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub 工作流文件类似，但有几个关键点：

- 其中仅定义了一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它允许您从存储库的 **Actions** 选项卡手动运行工作流。这样可以在实际等待 Copilot 运行之前测试工作流是否成功。

## 添加文档

大家都知道文档的重要性，但大多数项目的信息要么过时，要么完全缺失。这类技术债务常常无人处理，会拖慢效率、增加代码维护难度，也让新成员更难加入团队。幸运的是，Copilot 擅长生成文档，因此非常适合将这类 issue 分配给 Copilot 云代理。它会在后台生成所需文档。后续练习中，您会回来评审结果。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
4. 选择 **Blank issue** 创建空白 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求 (PR)，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中显示待办事项列表。它正在创建环境（运行前面介绍的工作流）、分析项目并确定最佳处理方案。

13. 查看列表和它计划完成的任务。
14. 向下滚动拉取请求时间线，查看 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 您可能需要刷新窗口才能看到更新后的指示器。

16. 浏览实时会话，了解 Copilot 如何解决问题，包括探索代码、了解当前状态、暂停思考并确定合适方案，以及编写代码。

此过程可能需要几分钟。Copilot 云代理的主要目标之一是异步执行任务，让我们可以继续处理其他工作。接下来就利用这一优势：再分配一项任务，然后编写代码为应用添加功能。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云代理的一大优势是可以拆分工作：您处理一类任务时，代理处理另一类任务。为设计团队添加相关游戏部分也许不会花太长时间，但仍可利用这段时间处理其他工作。现在将任务分配给 Copilot 云代理！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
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

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，您会在 issue 的第一条评论上看到一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求！Copilot 云代理的工作方式类似软件工程师，因此无需一直监控，完成后再评审即可。接下来了解如何创建和使用自定义代理。

## 总结和后续步骤

本课程介绍了 [GitHub Copilot 云代理][copilot-agents]。您可以将 issue 分配给云代理，让它异步处理。您可以用 Copilot 处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课程探索了以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 明确限定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

Copilot 正在后台工作。接下来，我们将了解如何创建和使用自定义代理。[Copilot 云代理也支持 MCP 服务器][cloud-agent-mcp]，并可使用自定义指令；前面的模块已经介绍过这项功能。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
