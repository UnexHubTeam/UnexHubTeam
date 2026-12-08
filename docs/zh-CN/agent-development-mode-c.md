# 模式 C · 前端代理部署指南

<!-- DOCS-NAV:START -->
[English (primary)](../en/agent-development-mode-c.md) · [中文目录](README.md) · [聊天补全 API](chat-completions.md) · [Agent 开发中心 ↗](https://unexhub.ai/agent-doc)

**目录**　[开始使用](README.md#start-here) · [API 与账户](README.md#api-and-account) · [客户端与编辑器](README.md#apps-and-editors) · [命令行与编程 Agent](README.md#cli-and-coding-agents) · [Agent 开发](README.md#agent-development) · [API 参考](README.md#api-reference)
<!-- DOCS-NAV:END -->

更新日期 2026-12-08 · 对照 UNEXHub `dev` 源码 `8b5c98e72`

模式 C 适合已有后端服务的 Agent。UNEXHub 托管你上传的前端静态 ZIP，用户从市场打开应用后，浏览器直接请求你的 HTTPS 后端。服务器、数据库和应用数据由你管理。平台不收取容器算力费。若后端使用当前用户的托管密钥调用 UNEXHub 模型网关，模型用量计入该用户的钱包。

**当前仅管理员可创建模式 C Agent 和上传前端包。** 普通开发者可选择[模式 A · UNEXHub 容器](agent-development-mode-a.md)或[模式 B · Cloudflare 容器](agent-development-upload.md)。有权限的用户仍可从市场使用已发布的模式 C Agent。源码和接口把界面上的模式 C 记为 `deploy_mode=a`。

<!-- DOCS-TOC:START -->
## 本页目录

1. [准备后端和前端](#prepare)
2. [创建 Agent 并上传前端包](#upload)
3. [配置后端并验证连通性](#configure)
4. [接入平台用户和模型网关](#runtime)
5. [提交审核并发布](#publish)
6. [常见问题](#troubleshooting)
<!-- DOCS-TOC:END -->

<a id="prepare"></a>
## 1. 准备后端和前端

1. 将后端部署到公网可达的 HTTPS 地址，例如 `https://backend.example.com`。提供一个轻量的 `GET /healthz`，无需登录，直接返回 `2xx`。
2. 在前端构建配置中使用相对静态资源路径，例如 Vite 的 `base: './'`。业务 API 使用自有后端的完整 URL，例如 `https://backend.example.com/api/chat`。平台保存的后端地址用于探测和审核，前端仍需配置实际请求地址。
3. 生成包含 `index.html`、脚本、样式和图片的静态构建产物。优先把 `index.html` 放在 ZIP 根目录。归档只包含构建产物，移除源码、`.env`、密钥、软链接和可执行文件。服务端默认限制为压缩后 300 MiB、解压后 600 MiB、最多 5,000 个归档条目。站点可调整体积限制。

如果你的项目用 `npm run build` 生成 `dist/`，可用以下命令打包，并检查入口文件。将健康检查地址替换为自己的地址。

```bash
npm run build
archive_dir=$(mktemp -d)
(cd dist && zip -r "$archive_dir/agent-frontend.zip" . -x '*/.DS_Store' '.DS_Store')
unzip -Z1 "$archive_dir/agent-frontend.zip" | grep -x 'index.html'
curl --fail --show-error --include https://backend.example.com/healthz
```

平台把上传的页面放在隔离的浏览器环境中。页面通常无法访问平台 Cookie，浏览器发往你的 API 的请求可能携带 `Origin: null`。在业务端点上处理 `OPTIONS` 预检，允许实际请求方法和所需请求头，例如 `Authorization`、`X-Unex-Dev-Id` 和 `Content-Type`。后端应在每次业务请求中独立验证身份。应用需要持久化的用户数据应存到自有后端。页面中的 `localStorage` 和 `sessionStorage` 可能退回到内存实现，IndexedDB、Cache Storage 和 Service Worker 也可能不可用。

<a id="upload"></a>
## 2. 创建 Agent 并上传前端包

1. 用具有管理员权限的 Agent 开发者账号进入 [我的 Agent](https://unexhub.ai/console/my_agents)。新建 Agent，在部署模式中选择**模式 C · 前端代理**，填写并保存基础信息。
2. 打开该 Agent 的**编辑**页，在**前端代码包（版本制品）**上传 `agent-frontend.zip`。平台接收 ZIP 后立即解压并校验，有问题会返回原因。
3. 打开**部署配置**，确认页面引用的是刚上传的包，核对显示的 `revision`。**检测当前前端包**用于刷新并确认已保存的校验结果。要替换前端，回到**编辑**页上传新的 ZIP。

<a id="configure"></a>
## 3. 配置后端并验证连通性

在**部署配置 → 后端服务配置**填写下表中的信息。

| 表单字段 | 示例与要求 |
| --- | --- |
| 后端服务地址 | `https://backend.example.com`。填写可从公网访问的 HTTPS 地址，URL 内不带用户名和密码。 |
| 健康检查路径 | `/healthz`。以 `/` 开头，从后端域名根路径解析。平台用 `GET` 请求，要求直接返回 `2xx`，探测不会跟随重定向。 |
| 请求超时（ms） | 默认 `5000`，可设置 `1000`–`30000`，用于平台健康探测。业务请求的超时由应用和自有后端设置。 |

点击**保存后端配置**，再点**探测健康检查接口**，确认状态和延迟。然后在浏览器中验证页面资源、业务 API 和 CORS。健康探测只检查健康端点。应用使用 SSE 或 WebSocket 时，从实际托管页面验证连接、数据到达和错误处理。

<a id="runtime"></a>
## 4. 接入平台用户和模型网关

如果 Agent 使用 UNEXHub 用户身份和模型调用，按下面的流程接入。只使用自有账号和服务的应用可按自己的认证流程处理业务请求。

1. 在 Agent 开发平台的开发者信息区取得 `UNEX_DEV_ID`，使用**生成密钥**取得 `DEV_SECRET`。明文仅在生成或重置后可查看。把 `DEV_SECRET` 存在自有后端。重置会立即使旧密钥失效，需同步更新使用它的后端。
2. 登录用户从市场打开应用时，平台通过 URL 的 `#` 片段交给前端 `unex_agent_token` 和 `unex_dev_id`。前端把二者发给自己的后端，例如在业务请求中设置 `Authorization: Bearer <launch_token>` 和 `X-Unex-Dev-Id: <unex_dev_id>`。访客或审核预览可能没有启动令牌。需要平台身份的操作应提示用户登录后从市场重新进入。
3. 自有后端用启动令牌、开发者 ID 和保存在服务端的开发者密钥向 UNEXHub 换钥。

```http
POST /api/agents/runtime/api-key
Authorization: Bearer <launch_token>
X-Unex-Dev-Id: <unex_dev_id>
X-Unex-Dev-Secret: <DEV_SECRET>
```

这个请求发往平台站点，例如 `https://unexhub.ai`。同时检查 HTTP 状态与响应的 `success` 字段。成功时读取 `data.user.id` 作为平台用户标识，并用 `data.api_key` 从后端调用[聊天补全 API](chat-completions.md)。托管密钥按用户和 Agent 绑定，可用模型受用户权益与 Agent 的模型范围约束。开发者密钥、托管密钥和完整启动令牌都应从浏览器响应、遥测和日志中排除。

<a id="publish"></a>
## 5. 提交审核并发布

1. 在**部署配置**核对前端包 `revision`、后端地址和探测结果。测试静态资源、真实浏览器里的 API 请求，以及未登录或未授权时的提示。前端包预览适合验证页面与资源。带平台用户身份的完整链路要在发布后从市场入口验证。
2. 点击**提交上架审核**，检查版本与更新说明后确认。平台提审时会重新探测已保存的后端。审核期间配置锁定，审核使用本轮冻结的前端包和配置。
3. 审核通过后，从**我的 Agent → 版本**选择已批准的版本，点击**发布**并确认发布范围。全量发布后，用有访问权限的普通用户账号从市场重新打开 Agent，验证加载的是预期版本，并测试至少一次实际业务请求。若接入了模型网关，同时核对用户归属和调用记录。
4. 更新前端时，在**编辑**页上传新 ZIP。更新后端地址时，保存新的配置并重新探测。变更需重新提审和手动发布。已发布页面仍引用它所属版本的静态包与已批准配置，因此请保持线上前端所调用的后端 API 可用。

<a id="troubleshooting"></a>
## 6. 常见问题

| 表现 | 检查与处理 |
| --- | --- |
| 看不到模式 C 或上传入口 | 核对账号是否有管理员权限，并从 Agent 的**编辑**页进入**前端代码包（版本制品）**。 |
| 上传提示缺少 `index.html` | 打开 ZIP 检查构建产物，重新打包，使 `index.html` 位于归档根目录。 |
| 页面白屏或静态资源返回 404 | 检查构建资源是否使用相对路径，并在浏览器控制台核对实际加载路径和存储 API 报错。 |
| 健康探测失败 | 核对公网 DNS、TLS 证书、健康路径、状态码和超时。让 `GET` 健康检查直接返回 `2xx`。 |
| 探测通过，业务请求在浏览器里失败 | 检查前端的后端 URL、`OPTIONS` 预检、`Origin` 和允许的请求头。SSE 若积攒成一批返回，检查自有网关是否缓冲。 |
| 换钥返回 `401` 或 `403` | `401` 时，从市场重新进入并核对启动令牌、开发者 ID 与后端密钥。`403` 时检查该用户的 Agent 访问权限、订阅权益或返回的错误码。 |
| 审核已通过，市场仍显示旧版本 | 在**我的 Agent → 版本**发布已批准的版本，再从市场重新打开确认。 |

<!-- DOCS-PAGER:START -->

---

[← 模式 B 部署指南](agent-development-upload.md) · [Agent 开发目录](README.md#agent-development)
<!-- DOCS-PAGER:END -->
