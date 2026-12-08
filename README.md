# UNEXHub Developer Documentation

Build with the UNEXHub API, configure supported clients, review billing, or publish an Agent.

使用 UNEXHub API、配置客户端、核对计费，或发布 Agent。

**[English documentation (primary)](docs/en/README.md) · [简体中文（辅助翻译）](docs/zh-CN/README.md)**

[Chat Completions API](docs/en/chat-completions.md) · [Agent Developer Center ↗](https://unexhub.ai/agent-doc) · [UNEXHub console ↗](https://unexhub.ai/)

> English is the primary documentation language. Simplified Chinese is maintained as a companion translation.
>
> Agent tutorial status: **Mode A · Unexhub Containers uses configurable instance types and runtime-based billing. Mode B · Cloudflare Container supports the external-registry workflow. Both container modes support optional per-user PostgreSQL/MySQL databases. Model-key isolation and D1/R2 file workspaces remain pending.**

Updated / 更新: 2026-11-04

## Find the right guide / 精准查找

| Goal | English guide | 中文指南 |
| --- | --- | --- |
| Get an API key and make your first call | [Quickstart](docs/en/quickstart.md) | [快速开始](docs/zh-CN/quickstart.md) |
| Choose an API protocol and endpoint | [Protocols and endpoints](docs/en/compatibility.md) | [协议与端点](docs/zh-CN/compatibility.md) |
| Send an API request with cURL or Python | [Chat Completions API](docs/en/chat-completions.md) | [Chat Completions API](docs/zh-CN/chat-completions.md) |
| Set up Chatbox or Cherry Studio | [Client setup guides](docs/en/README.md#apps-and-editors) | [客户端配置指南](docs/zh-CN/README.md#apps-and-editors) |
| Set up Claude Code, Codex, or Aider | [Coding agent setup guides](docs/en/README.md#cli-and-coding-agents) | [编程 Agent 配置指南](docs/zh-CN/README.md#cli-and-coding-agents) |
| Review usage and export billing records | [Billing and usage](docs/en/billing.md) | [计费与用量](docs/zh-CN/billing.md) |
| Deploy a static frontend with your own backend | [Mode C deployment](docs/en/agent-development-mode-c.md) | [模式 C 部署](docs/zh-CN/agent-development-mode-c.md) |
| Read an Agent user's ID, profile, or balance | [Agent API reference](docs/en/agent-api/README.md) | [Agent API 参考](docs/zh-CN/agent-api/README.md) |
| Read/write blog articles or upload images | [Blog API](docs/en/blog-api/README.md) | [博客 API](docs/zh-CN/blog-api/README.md) |
| Troubleshoot an issue | [Troubleshooting](docs/en/faq.md) | [故障排查](docs/zh-CN/faq.md) |

## Recommended paths / 推荐路径

### API integration

1. [Choose an integration](docs/en/getting-started.md)
2. [Create a key and make a first call](docs/en/quickstart.md)
3. [Confirm protocol compatibility](docs/en/compatibility.md)
4. [Use the Chat Completions API guide](docs/en/chat-completions.md)
5. [Review billing](docs/en/billing.md)

### Agent development

| Mode | Status | Documentation |
| --- | --- | --- |
| Mode A · Unexhub Containers | **Single-container workflow with optional PostgreSQL/MySQL databases.** Choose an instance type in deployment settings; users select runtime. Split containers and idle shutdown are unavailable. | [English guide](docs/en/agent-development-mode-a.md) · [中文指南](docs/zh-CN/agent-development-mode-a.md) |
| Mode B · Cloudflare Container | **External-registry workflow and optional PostgreSQL/MySQL databases.** Long-lived model-key injection remains a barrier to safe third-party image releases; D1/R2 file workspaces are planned. | [English guide](docs/en/agent-development-upload.md) · [中文指南](docs/zh-CN/agent-development-upload.md) |
| Mode C · Frontend Proxy | **Platform-hosted frontend ZIP with a self-hosted HTTPS backend.** Agent creation and frontend uploads require administrator access. | [English guide](docs/en/agent-development-mode-c.md) · [中文指南](docs/zh-CN/agent-development-mode-c.md) |

In container modes A and B, developers select an administrator-defined instance type and users confirm runtime and the current estimate before launch. Both container modes treat files inside the container as temporary data.

Agent database setup for both container modes, injected environment variables, and backend connection examples: [English](docs/en/agent-databases.md) · [简体中文](docs/zh-CN/agent-databases.md).

For user identity and wallet queries, see the categorized Agent API reference: [English](docs/en/agent-api/README.md) · [简体中文](docs/zh-CN/agent-api/README.md).

## Browse documentation / 浏览全部文档

| Section | English | 简体中文 |
| --- | --- | --- |
| Start here | [Getting started](docs/en/getting-started.md) · [Console walkthrough](docs/en/quickstart.md) · [Compatibility](docs/en/compatibility.md) | [快速开始](docs/zh-CN/getting-started.md) · [控制台操作](docs/zh-CN/quickstart.md) · [协议兼容](docs/zh-CN/compatibility.md) |
| API and account | [Chat Completions](docs/en/chat-completions.md) · [Routing](docs/en/third-party-routing.md) · [Billing](docs/en/billing.md) · [FAQ](docs/en/faq.md) | [聊天补全](docs/zh-CN/chat-completions.md) · [路由](docs/zh-CN/third-party-routing.md) · [计费](docs/zh-CN/billing.md) · [常见问题](docs/zh-CN/faq.md) |
| Apps and editors | [Chatbox](docs/en/chatbox.md) · [Cherry Studio](docs/en/cherry-studio.md) · [Cursor](docs/en/cursor.md) · [Windsurf](docs/en/windsurf.md) | [Chatbox](docs/zh-CN/chatbox.md) · [Cherry Studio](docs/zh-CN/cherry-studio.md) · [Cursor](docs/zh-CN/cursor.md) · [Windsurf](docs/zh-CN/windsurf.md) |
| CLI and coding agents | [Aider](docs/en/aider.md) · [Claude Code](docs/en/claude-code.md) · [Codex](docs/en/codex.md) · [CC Switch](docs/en/cc-switch.md) · [openclaw-cn](docs/en/openclaw-cn.md) | [Aider](docs/zh-CN/aider.md) · [Claude Code](docs/zh-CN/claude-code.md) · [Codex](docs/zh-CN/codex.md) · [CC Switch](docs/zh-CN/cc-switch.md) · [openclaw-cn](docs/zh-CN/openclaw-cn.md) |
| Agent development | [Mode A · Unexhub Containers](docs/en/agent-development-mode-a.md) · [Mode B · Cloudflare Container](docs/en/agent-development-upload.md) · [Mode C · Frontend Proxy](docs/en/agent-development-mode-c.md) | [模式 A · Unexhub 容器](docs/zh-CN/agent-development-mode-a.md) · [模式 B · Cloudflare 容器](docs/zh-CN/agent-development-upload.md) · [模式 C · 前端代理](docs/zh-CN/agent-development-mode-c.md) |
| Reference | [Agent APIs](docs/en/agent-api/README.md) · [Chat Completions API](docs/en/chat-completions.md) · [Agent Developer Center ↗](https://unexhub.ai/agent-doc) | [Agent API](docs/zh-CN/agent-api/README.md) · [Chat Completions API](docs/zh-CN/chat-completions.md) · [Agent 开发中心 ↗](https://unexhub.ai/agent-doc) |

For the complete A–Z index and guided sequence, open the [English documentation home](docs/en/README.md) or [中文目录](docs/zh-CN/README.md).
