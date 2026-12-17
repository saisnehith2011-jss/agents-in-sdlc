---
title: "GitHub Copilot 应用导览"
description: "通过构建并发布太空问答应用，循序渐进地了解 GitHub Copilot 应用。"
slug: zh-cn/first-steps/copilot-app
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过适合初学者的实践导览，了解 GitHub Copilot 应用。从空文件夹开始构建色彩鲜明的太空问答应用，并完成整个开发循环，从第一个提示到经过评审的拉取请求和已上线的 GitHub Pages 网站。

本工作坊约需 60 至 90 分钟。项目仅使用一个 HTML 文件，不需要运行时依赖，因此您可以专注学习应用及其代理工作流。

> [!NOTE]
> 本工作坊由 [James Montemagno][james] 创建，并根据 [GitHub Copilot 入门指南][source-lab]改编。原内容采用 [MIT 许可证][source-license]。

## 课程

| 课程 | 主题 | 内容 |
| ------ | ----- | ---------------- |
| [0. 先决条件和设置][lesson-0] | 设置 | 检查先决条件、安装应用、选择模型并了解工作区 |
| [1. 创建工作区][lesson-1] | 创建 | 在空的本地文件夹中启动交互式会话 |
| [2. 构建并完善][lesson-2] | 构建 | 创建问答应用，并在集成浏览器中完善它 |
| [3. 检查并测试][lesson-3] | 上下文和测试 | 检查项目和使用情况，然后运行浏览器级冒烟测试 |
| [4. 添加项目指令][lesson-4] | 指令 | 使用 `/init` 生成并调整代理指令 |
| [5. 发布项目][lesson-5] | 发布 | 从本地项目创建公开的 GitHub 存储库 |
| [6. 处理 issue 和会话][lesson-6] | 实现 | 创建待办事项，在隔离的 worktree 中实现一个 issue，并评审差异 |
| [7. 编辑前先规划][lesson-7] | 规划 | 使用 Plan 模式商定第二个 issue 的实现方案 |
| [8. 完成评审循环][lesson-8] | 评审 | 打开拉取请求、处理 Copilot 评审意见，并使用 Agent Merge |
| [9. 自动分类 issue][lesson-9] | 自动化 | 安排并运行每周 issue 分类自动化 |
| [10. 远程继续会话][lesson-10] | 远程（可选） | 使用 `/remote` 从 Web 或移动设备跟进正在进行的本地会话 |
| [11. 探索 Canvas][lesson-11] | Canvas | 从 Repository Issues Kanban Canvas 开始工作 |
| [12. 使用 GitHub Pages 部署][lesson-12] | 部署 | 评审并合并 Pages 工作流，然后确认网站已上线 |
| [13. 评审和后续步骤][lesson-13] | 评审 | 回顾工作流并继续学习 |

## 开始

[从第 0 课：先决条件和设置开始][lesson-0]。

[james]: https://github.com/jamesmontemagno
[source-lab]: https://github.com/jamesmontemagno/first-steps-with-github-copilot
[source-license]: https://github.com/jamesmontemagno/first-steps-with-github-copilot/blob/main/LICENSE
[lesson-0]: 0-prerequisites/
[lesson-1]: 1-create-workspace/
[lesson-2]: 2-build-and-polish/
[lesson-3]: 3-inspect-and-test/
[lesson-4]: 4-project-instructions/
[lesson-5]: 5-publish/
[lesson-6]: 6-issues-and-sessions/
[lesson-7]: 7-plan-mode/
[lesson-8]: 8-review-loop/
[lesson-9]: 9-automations/
[lesson-10]: 10-remote/
[lesson-11]: 11-canvas/
[lesson-12]: 12-deploy-pages/
[lesson-13]: 13-review/
