# UNEXHub Developer Documentation

[Repository home](../../README.md) · English (primary) | [简体中文](../zh-CN/README.md)

[Chat Completions API](chat-completions.md) · [Agent Developer Center ↗](https://unexhub.ai/agent-doc) · [UNEXHub console ↗](https://unexhub.ai/)

> Use this page as the documentation map. Press `Ctrl+F` or `⌘+F` to find a product, protocol, task, or error code.

Updated: 2026-11-04

## Find the right guide

| Goal | Direct entry | What you will finish |
| --- | --- | --- |
| Make a first API call | [Console walkthrough](quickstart.md) | Create a key, choose a model, call it, and find the charge |
| Choose a protocol | [Protocol compatibility](compatibility.md) | Match Chat Completions, Responses, or Messages to your tool |
| Use cURL or Python | [Chat Completions](chat-completions.md) | Send an authenticated request to an exact model ID |
| Configure a desktop client | [Chatbox](chatbox.md) · [Cherry Studio](cherry-studio.md) | Add UNEXHub as an OpenAI-compatible provider |
| Configure an editor | [Cursor](cursor.md) · [Windsurf](windsurf.md) | Check whether the current version accepts a custom gateway |
| Configure a coding agent | [Claude Code](claude-code.md) · [Codex](codex.md) · [Aider](aider.md) | Select the correct protocol and Base URL |
| Review or export charges | [Billing records](billing.md) | Find requests, review Final Charge, and export records |
| Read an Agent user's ID, profile, or balance | [Agent API reference](agent-api/README.md) | Read runtime identity and query the user's profile or wallet |
| Diagnose a failure | [FAQ](faq.md) | Work through 401, 404, 429, 5xx, model, and path issues |

## Suggested reading order

1. [Getting started — choose an integration](getting-started.md)
2. [Console walkthrough — create a key and first call](quickstart.md)
3. [Protocol compatibility](compatibility.md)
4. [Chat Completions API](chat-completions.md)
5. [Third-party routing](third-party-routing.md)
6. [Billing records and exports](billing.md)
7. [FAQ and troubleshooting](faq.md)

Then jump to the client, editor, coding agent, or Agent deployment guide you need. Every topic page includes a visible documentation map, an on-page table of contents, and Previous/Next links.

<a id="start-here"></a>
## Start here

1. [Getting started — choose an integration](getting-started.md)
2. [Console walkthrough — create a key and first call](quickstart.md)
3. [Protocol compatibility](compatibility.md)

<a id="api-and-account"></a>
## API and account

4. [Chat Completions API](chat-completions.md)
5. [Third-party routing](third-party-routing.md)
6. [Billing records and exports](billing.md)
7. [FAQ and troubleshooting](faq.md)

<a id="apps-and-editors"></a>
## Apps and editors

8. [Chatbox](chatbox.md)
9. [Cherry Studio](cherry-studio.md)
10. [Cursor](cursor.md)
11. [Windsurf](windsurf.md)

<a id="cli-and-coding-agents"></a>
## CLI and coding agents

12. [Aider](aider.md)
13. [Install Claude Code](claude-code-install.md)
14. [Claude Code](claude-code.md)
15. [Claude Code in VS Code](vscode-claude-code.md)
16. [Install Codex](codex-install.md)
17. [Codex](codex.md)
18. [CC Switch](cc-switch.md)
19. [CC MAX compatibility checklist](cc-max.md)
20. [openclaw-cn](openclaw-cn.md)

<a id="agent-development"></a>
## Agent development

| Mode | Status | Entry |
| --- | --- | --- |
| Mode A · Unexhub Containers | **Single-container workflow.** Configurable instance types and runtime billing; split containers are unavailable; idle shutdown defaults to 15 minutes and can be disabled with 0. | 21. [Unexhub Containers development guide](agent-development-mode-a.md) |
| Mode B · Cloudflare Container | **External-registry workflow and optional PostgreSQL/MySQL databases.** Long-lived model-key injection remains a barrier to safe third-party image releases; D1/R2 file workspaces are planned. | 22. [Development and upload guide](agent-development-upload.md) |
| Mode C · Frontend Proxy | **Platform-hosted frontend ZIP and a self-hosted HTTPS backend.** Agent creation and frontend uploads require administrator access. | 23. [Frontend Proxy deployment guide](agent-development-mode-c.md) |

The Mode A guide covers external image submission, topology limits, and administrator-defined instance types and runtime-based billing. The Mode B guide covers a single external image, six instance types locked at version publication, Cloudflare image transfer and runtime deployment, and current model-key limits. Both container modes support optional per-user SQL databases. Both guides distinguish working configuration paths from planned upload, model-proxy, and file-workspace capabilities; container files remain temporary in both modes.

For container Agents in either mode, see [database configuration and injected variables](agent-databases.md), with [PostgreSQL](agent-databases.md#postgresql-example) and [MySQL](agent-databases.md#mysql-example) backend examples.

For runtime integration, use the [Agent API reference](agent-api/README.md): [user ID and profile](agent-api/users.md) · [wallet balance](agent-api/wallet.md).

<a id="api-reference"></a>
## API reference

- [Blog API](blog-api/README.md) — articles, publishing, and images
- [Agent APIs by capability](agent-api/README.md) — [User identity](agent-api/users.md) · [Wallet](agent-api/wallet.md)
- [Chat Completions API guide](chat-completions.md)
- [Client and protocol compatibility](compatibility.md)
- [Agent Developer Center ↗](https://unexhub.ai/agent-doc)
- [UNEXHub model marketplace ↗](https://unexhub.ai/market?tab=models)
- [Request logs ↗](https://unexhub.ai/console/log)
- [Funds account ↗](https://unexhub.ai/console/topup)

## A–Z index

[Agent APIs](agent-api/README.md) · [Aider](aider.md) · [Billing](billing.md) · [CC MAX](cc-max.md) · [CC Switch](cc-switch.md) · [Chatbox](chatbox.md) · [Chat Completions](chat-completions.md) · [Cherry Studio](cherry-studio.md) · [Claude Code](claude-code.md) · [Claude Code installation](claude-code-install.md) · [Codex](codex.md) · [Codex installation](codex-install.md) · [Compatibility](compatibility.md) · [Cursor](cursor.md) · [FAQ](faq.md) · [Getting started](getting-started.md) · [Mode A Agent development](agent-development-mode-a.md) · [Mode B Agent development](agent-development-upload.md) · [Mode C Agent development](agent-development-mode-c.md) · [openclaw-cn](openclaw-cn.md) · [Quickstart](quickstart.md) · [Third-party routing](third-party-routing.md) · [VS Code](vscode-claude-code.md) · [Windsurf](windsurf.md)
