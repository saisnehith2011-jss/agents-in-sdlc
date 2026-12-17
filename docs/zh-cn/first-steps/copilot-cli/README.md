---
title: "GitHub Copilot CLI 入门"
description: "通过构建并发布太空问答应用，循序渐进地了解 GitHub Copilot CLI。"
slug: zh-cn/first-steps/copilot-cli
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

通过适合初学者的实践导览，了解 GitHub Copilot CLI。从空文件夹开始构建色彩鲜明的太空问答应用，并学习以终端为中心的工作流：在 Git 写入任何内容前构建并评审差异，在并行会话中工作，在编辑前制定计划，然后不离开 shell 即可创建并合并拉取请求。

本工作坊约需 60 至 90 分钟。项目仅使用一个 HTML 文件，不需要运行时依赖，因此您可以专注学习 CLI 及其代理工作流。

> [!NOTE]
> 本工作坊由 [James Montemagno][james] 创建，并根据 [GitHub Copilot 入门指南][source-lab]改编。原内容采用 [MIT 许可证][source-license]。

## 课程

| 课程 | 主题 | 内容 |
| ------ | ----- | ---------------- |
| [0. 先决条件和设置][lesson-0] | 设置 | 检查先决条件、安装 Copilot CLI、登录并选择模型 |
| [1. 构建问答应用][lesson-1] | 构建 | 在终端中构建问答应用并进行一项专注的更改 |
| [2. 添加项目指令][lesson-2] | 指令 | 使用 `/init` 生成并调整代理指令 |
| [3. 发布项目][lesson-3] | 发布 | 通过提示或手动方式初始化、提交并发布项目 |
| [4. 并行处理 issue][lesson-4] | 实现 | 创建待办事项，将 issue 添加到聊天中，使用 `/diff` 评审，并在 worktree 中启动第二个会话 |
| [5. 编辑前先规划][lesson-5] | 规划 | 使用 `/plan` 商定第二个 issue 的实现方案 |
| [6. 了解代理可见的内容][lesson-6] | 上下文 | 使用 `/context` 和 `/clear` 检查并重置上下文 |
| [7. 恢复会话并转到远程][lesson-7] | 恢复 | 使用 `/resume` 离开并返回会话；也可使用 `/remote` 从其他设备跟进本地会话 |
| [8. 创建、评审和合并][lesson-8] | 评审 | 使用 `/pr create` 和 `/pr agentmerge` 创建并合并拉取请求 |
| [9. 委派工作][lesson-9] | 委派 | 使用 `/delegate` 将新功能交给云代理并跟进云会话 |
| [10. 评审和后续步骤][lesson-10] | 评审 | 回顾工作流并继续学习 |

## 开始

[从第 0 课：先决条件和设置开始][lesson-0]。

[james]: https://github.com/jamesmontemagno
[source-lab]: https://github.com/jamesmontemagno/first-steps-with-github-copilot
[source-license]: https://github.com/jamesmontemagno/first-steps-with-github-copilot/blob/main/LICENSE
[lesson-0]: 0-prerequisites/
[lesson-1]: 1-build/
[lesson-2]: 2-project-instructions/
[lesson-3]: 3-publish/
[lesson-4]: 4-issues-and-sessions/
[lesson-5]: 5-plan-mode/
[lesson-6]: 6-context/
[lesson-7]: 7-resume-and-remote/
[lesson-8]: 8-pull-request/
[lesson-9]: 9-delegate/
[lesson-10]: 10-review/
