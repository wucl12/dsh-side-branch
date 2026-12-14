# 安全说明

[English](../SECURITY.md) · 简体中文 · [README](./README.zh-CN.md)

本插件的核心承诺是**执行层只读**：侧枝会话可以调用六个只读工具，其余工具在**执行层**被拒绝
（`ctx.tools.guard()`，判据是插件级常量 `ALLOWED_TOOLS` 的名字白名单，失配方向 fail-closed）。

## 报告安全问题

用 GitHub 私有安全通告提交：<https://github.com/wucl12/dsh-side-branch/security/advisories/new>

请不要为**绕过只读**类问题开公开 issue。会在 7 天内回应。

## 算安全问题的

- **guard 绕过**：任何能让侧枝会话执行白名单外工具（写文件、跑命令、开孙子会话、改宿主）
  的路径，包括 `run_code`（PTC）与 `mcp__*` 工具。
- **答案回流**：任何能让侧枝会话的回答进入主会话模型上下文的路径。
- **宿主路由绕过**：未经鉴权就访问 `/side-branch/*` —— DSH ≤ 0.2.x 是不经过 `ctx.connection.requestRejection`，DSH ≥ 0.3.0 是不经过 webserver 路由层鉴权（`WebRoute.auth`，插件显式注册为 `required`）—— 或客户端能让宿主执行未校验输入（问题长度、模型标识、`conversationId` 归属）。
- **客户端 XSS / 注入**：渲染答案或引用原文时执行脚本。

## 不算安全问题的（设计上就是这样）

这些在 README 的「只读不等于无害」和 [`AGENTS.md`](../AGENTS.md) 的「为什么这样做」里都写了：

- 放行的六个工具本身的能力：`web_fetch` / `web_search` 是**网络出口**（分支里的敏感内容可以被发出去）、
  `lsp` 会**起语言服务器进程**、`read` / `glob` / `grep` 能读**进程权限范围内的任意路径** ——
  没有按分支划分的沙箱。
- 引用原文与工具取回的外部内容里的提示词注入。插件做了反注入声明，但那是**提示词层**的约束，
  不是执行层的。
- 放行名单不可配置（要收窄只能改代码）。这是刻意的取舍，理由同上。

## 支持的版本

只对最新发布版本提供修复。插件在 README 声明的 DSH 版本上验证过。
