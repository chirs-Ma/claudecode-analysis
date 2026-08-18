

# Claude Code 架构分析报告

这是一个基于静态 HTML 的分析站点，聚焦 Claude Code CLI 的架构拆解与可复用设计模式总结。

## 新增内容概览

- 新增总览首页：`index.html`
- 新增 6 个专题页面（含总览页在内共 7 个文件）
- 提炼 18 个可复用设计模式，覆盖任务框架、上下文管理、工具权限、状态与命令系统、Bridge 远程控制

## 页面结构

- `index.html`：报告总览入口，包含模式总表与专题导航
- `claude-code-architecture.html`：Claude Code 架构全景
- `agent-task-framework.html`：Agent 任务框架与生命周期
- `context-management.html`：上下文压缩与记忆管理
- `tool-system-permissions.html`：Tool 系统与权限安全管道
- `state-command-skills.html`：状态管理、命令系统、技能与钩子
- `bridge-architecture.html`：Bridge 远程会话控制

## 核心主题

- Agent 即工具：统一执行抽象与编排能力
- 上下文治理：多层 compact 策略与 token 预算控制
- 安全模型：多级权限门控、沙箱安全、发布级别裁剪
- 系统工程：极简状态存储、命令装配范式、跨端 Bridge 通信

## 本地查看方式

直接在浏览器打开 `index.html` 即可浏览全部内容（无需构建或本地服务器）。
