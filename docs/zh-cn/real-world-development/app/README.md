---
slug: zh-cn/real-world-development/app
title: "GitHub Copilot 应用"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot 应用](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** 是基于 Copilot CLI 构建的桌面应用，将代理驱动的开发带入专注的工作区。它支持并行代理会话、可切换的会话模式、共享画布，以及原生 GitHub issue 和拉取请求管理；其中包括 **Agent Merge**，可协助拉取请求完成变基、处理评审反馈、修复持续集成 (CI) 问题并合并。

本工作坊围绕一个连续的 Tailspin Toys 工作流展开：

1. 准备项目、安装应用、连接存储库，并了解工作区和预置的待办事项。
2. 修改星级评分，在浏览器中检查更改，并手动合并第一个拉取请求 (PR)。
3. 从筛选 issue 开始，在 **Plan** 模式中确定方案，在 **Autopilot** 模式中构建，然后在 **Interactive** 模式中评审。
4. 更新存储库指令，并将其应用于筛选功能。
5. 自定义现有的 `quality-checks` 技能，并使用它运行项目检查。
6. 添加 Playwright Model Context Protocol (MCP) 服务器，并使用浏览器检查筛选行为。
7. 创建质量保证 (QA) 自定义代理，让它评审需求、覆盖范围和验证证据。
8. 评审完整的筛选功能，并使用 Agent Merge 处理第二个 PR。
9. 检查画布是否可用，然后使用 Database Explorer 创建并测试由存储库支持的分类画布。如果缺少所需功能，请记录阻碍因素，并使用只读替代方案或继续完成总结。

为保持工作坊重点清晰，您将创建两个 PR：第一个用于星级评分，第二个用于筛选功能以及指令、技能、QA 配置和测试的更新。每个 PR 都从已更新的 `main` 分支开始。筛选和质量工作流共用一个会话、worktree 和分支，以便您在探索各项工具时继续已有工作。最后的画布练习保留在自己的会话中，让您专注于创建和测试共享界面，而无需重复 PR 工作流。

## 课程

| 课程 | 主题 | 说明 |
|--------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 安装 Node.js 并创建 Tailspin Toys 项目的副本 |
| [1. 安装 Copilot 应用][ex1] | 设置 | 安装应用、连接项目并熟悉工作区 |
| [2. 添加星级评分：快速改进][ex2] | 首次更改 | 显示已有评分和空值回退，然后合并 PR 1 |
| [3. 代理模式：Plan 和 Autopilot][ex3] | 代理模式 | 根据 issue 规划功能，使用 Autopilot 构建，然后在 Interactive 模式中评审 |
| [4. 使用自定义指令引导 Copilot][ex4] | 上下文 | 探索并更新指令，然后将其应用于筛选功能 |
| [5. 自定义并使用 quality-checks 技能][ex5] | 可重复检查 | 探索现有技能、更改报告格式并运行技能 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器观察 | 通过 Customize 配置 MCP 并检查筛选行为 |
| [7. 创建并使用 QA 代理][ex7] | 需求和覆盖范围 | 创建并选择专用配置，然后收集最终验证证据 |
| [8. 创建并合并功能 PR][ex8] | 评审和合并 | 评审筛选功能、指令、技能、QA 配置和测试，然后使用 Agent Merge 合并第二个 PR |
| [9. 探索并创建画布][ex9] | 协作 | 使用 Database Explorer，然后创建并测试由存储库支持的分类画布 |
| [10. 总结和后续步骤][ex10] | 总结 | 回顾工作流、产物和更多资源 |

## 先决条件

参加本工作坊前，请确保您具备以下条件：

- [ ] 拥有有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 运行 **macOS、Linux 或 Windows** 的计算机
- [ ] 在计算机上[安装 Git][install-git]

> [!TIP]
> 没有付费计划？通过 [GitHub Education][callout-student-plan-education] 验证身份的学生可免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊使用的代理、MCP、代码评审和 Copilot CLI 功能，因此可完成所有执行环境的练习。

> [!NOTE]
> Copilot 应用运行在本机而非 codespace 中，因此[先决条件练习][ex0]会指导您安装 Node.js，并在安装应用前创建项目副本。

> [!NOTE]
> 如果您使用 Copilot Business 或 Copilot Enterprise，管理员必须启用 **GitHub Copilot 应用**策略。此策略与 Copilot CLI 策略分开。

## 开始

**[从先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
