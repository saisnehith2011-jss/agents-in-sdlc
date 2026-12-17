---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并评审筛选功能、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、指令更新、技能更新、质量保证 (QA) 配置和测试都已保存在同一分支上。现在一起评审这些内容并创建拉取请求。之前，您亲自合并了星级评分拉取请求 (PR)；这次将让 **Agent Merge** 管理流程。

> [!NOTE]
> 通常会将功能、指令更新、技能更新和 QA 代理拆分为几个独立 PR。为简化本工作坊，您已将完整筛选和质量工作流保留在同一会话和分支中，所有更改都会放入此 PR。

本课将介绍如何：

- 了解 Agent Merge 以及它如何自动化合并生命周期。
- 检查完整的功能 PR 和验证证据。
- 仅在评审后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，您使用 Copilot 规划、实现并验证了功能。现在 Tailspin Toys 希望自动处理剩余 PR 工作，同时让开发者保留合并授权权。

## 了解 Agent Merge

在 GitHub Copilot app 中，**Agent Merge** 会自动处理合并拉取请求所需的剩余工作。启用后，应用会话会读取 PR 并处理阻止合并的问题，包括修复失败的持续集成 (CI) 检查、回应评审意见，以及在需要时进行变基。GitHub 允许后，它会立即合并。Agent Merge 在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

到目前为止，您一直亲自选择 **Merge pull request**。Agent Merge 可以代为处理，但它仍需要明确授权才能编辑代码和合并。授予合并权限前，请评审它可以执行的操作和已有工作。

## 使用 Agent Merge 管理 PR

代码都已创建并评审完毕。现在让 Agent Merge 管理 PR 流程。

1. 使用代理选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会变为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。仅选择下拉选项不会启动它。

Agent Merge 随即开始工作，具体会：

- 创建包含标题和说明的拉取请求。
- 如果会话从 issue 启动，则在说明正文中引用相关 issue。
- 对目标分支进行变基，或处理潜在的合并冲突。
- 监控 CI 流程，确保所有检查通过。
- 监控其他开发者或 Copilot 代码评审提供的反馈，并进行更新以解决这些意见。
- 可以选择在所有操作成功后自动合并 PR。

现在允许 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，先评审 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁有勾选标记。
8. 明确要求代理合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟踪进度并解决报告的阻塞项。继续前确认 PR 状态为 **Merged**；仅启用合并权限或代理仍在运行，都不能证明已完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或缺失的权限。请先解决这些阻塞项，再继续。

## 总结和后续步骤

您已自动处理开发流程中的多个环节，包括生成代码、测试和验证代码，以及管理拉取请求。您：

- 了解了 Agent Merge 以及它如何自动化合并生命周期。
- 检查了完整的功能 PR 和验证证据。
- 仅在评审后授权 Agent Merge，并确认 PR 已合并。

接下来，[使用现有画布并创建分类画布][next-lesson]，探索与代理一起检查、规划和可视化工作的更多方式。

## 资源

- [使用 GitHub Copilot app 管理 issue 和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
