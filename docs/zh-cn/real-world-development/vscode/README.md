---
slug: zh-cn/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code 中的 **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** 将 GitHub Copilot 集成到您日常使用的代码编辑器中。在 Visual Studio Code 和 GitHub Codespaces 中，您可以通过代理模式使用 Copilot Chat、通过 MCP 连接外部工具，并使用自定义代理；整个过程都在 IDE 中完成，Copilot 可以查看您的文件、终端和问题。

您将先添加自定义指令并观察 Copilot 如何遵循指令，然后使用代理模式跨界面、数据层和测试构建筛选功能。接下来，连接 Playwright MCP 服务器，让 Copilot 驱动浏览器，在创建拉取请求前测试功能。最后，评审并使用自定义代理处理无障碍工作，再在编辑器中监控、引导并迭代 Copilot 的更改。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 自定义指令][ex1] | 上下文 | 在 VS Code 中添加并验证自定义指令 |
| [2. 代理模式][ex2] | 代码生成 | 使用代理模式构建筛选功能 |
| [3. 使用 Playwright 的 MCP][ex3] | 外部工具 | 使用 Playwright MCP 服务器在浏览器中测试功能 |
| [4. 自定义代理][ex4] | 专用代理 | 评审并使用自定义代理 |
| [5. 管理代理][ex5] | 监控 | 监控并引导代理会话 |
| [6. 迭代改进][ex6] | 评审 | 在本地评审 Copilot 的工作并选择后续步骤 |
| [可选：集成 Foundry][foundry-toolkit] | AI 代理 | 使用 VS Code 和 Foundry Toolkit 准备模型、部署代理并将其连接到网站，分为三个模块 |

## 先决条件

参加本工作坊前，请确保您具备以下条件：

- [ ] 拥有有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 有权访问 GitHub Codespaces

> [!TIP]
> 没有付费计划？通过 [GitHub Education][callout-student-plan-education] 验证身份的学生可免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊使用的代理、MCP、代码评审和 Copilot CLI 功能，因此可完成所有执行环境的练习。

[callout-student-plan-education]: https://github.com/education/students

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
