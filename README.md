# AGENTS.md 模板：给 AI 编程智能体一份能执行的「项目说明书」

一个最小、可直接复制的 `AGENTS.md` 模板，适用于 Claude Code、Codex、OpenCode、CodeBuddy 等 AI 编程智能体。

配套文章（完整用法、常见误区、维护节奏）：[一次 init，多处复用：AI 编程智能体的项目记忆](https://www.duskjoy.com/2026/11/ai-agent-project-memory-init/)

A minimal, copy-paste `AGENTS.md` template for AI coding agents. Works with Claude Code, Codex, OpenCode, CodeBuddy and any agent that reads project-level instruction files. See [the article](https://www.duskjoy.com/2026/11/ai-agent-project-memory-init/) for the reasoning behind each section.

## 为什么需要

AI 模型不包含你项目的任何信息。每次新会话，它都不知道项目怎么启动、测试命令是什么、哪些目录不能碰。`AGENTS.md` 的作用，是把这些隐含规则写成智能体能直接读取的文件，减少反复解释和误改。

判断标准只有一条：**项目结构有没有变**。换账号、换工具、换模型，通常都不需要重写这份文件。

## 包含什么

- `AGENTS.md`：完整模板（项目概览、技术栈、命令、目录、约定、禁区、完成标准、已知坑）
- `examples/AGENTS.min.md`：10 行最小版，适合小项目或老项目起步
- `LICENSE`：MIT，可自由使用和修改

## 怎么用

1. 复制 `AGENTS.md` 到你的项目根目录。
2. 把方括号里的内容替换成真实信息；不需要的章节直接删。
3. 命令一定自己跑一遍，确保能复制执行。
4. 提交到 git，让团队成员和智能体共用同一份上下文。
5. 新开一个会话，让智能体复述启动命令、三条禁区和完成标准；答不全就继续改文件。

## 维护建议

- 改目录、改命令、改依赖时，顺手更新文件。
- 同类错误出现第二次，补进「已知坑」。
- 每 30 天审计一次：删过时条目，验证命令是否还能跑。
- 密钥、内网地址、客户数据不要写进去，只写环境变量名。

## 许可

MIT License，见 [LICENSE](LICENSE)。
