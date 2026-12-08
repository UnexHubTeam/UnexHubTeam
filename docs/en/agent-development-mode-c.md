# Mode C · Frontend Proxy deployment guide

<!-- DOCS-NAV:START -->
[Documentation home](README.md) · [Chat Completions API](chat-completions.md) · [Agent Developer Center ↗](https://unexhub.ai/agent-doc) · [简体中文](../zh-CN/agent-development-mode-c.md)

**Browse** [Start here](README.md#start-here) · [API & account](README.md#api-and-account) · [Apps & editors](README.md#apps-and-editors) · [CLI & coding agents](README.md#cli-and-coding-agents) · [Agent development](README.md#agent-development) · [API reference](README.md#api-reference)
<!-- DOCS-NAV:END -->

Updated 2026-12-08 · Based on UNEXHub `dev` source at `8b5c98e72`

Mode C is designed for Agents with an existing backend. UNEXHub hosts the static frontend ZIP you upload. When users open the Agent from the marketplace, their browser sends business requests directly to your HTTPS backend. You manage the server, database, and application data. UNEXHub charges no container compute fee. Model requests that use the current user's managed key are charged to that user's wallet.

**Only administrators can create Mode C Agents and upload their frontend packages.** Other developers can choose [Mode A · UNEXHub Containers](agent-development-mode-a.md) or [Mode B · Cloudflare Container](agent-development-upload.md). Eligible users can still open published Mode C Agents from the marketplace. The source code and API represent the UI's Mode C as `deploy_mode=a`.

<!-- DOCS-TOC:START -->
## On this page

1. [Prepare the backend and frontend](#prepare)
2. [Create the Agent and upload the frontend](#upload)
3. [Configure the backend and check connectivity](#configure)
4. [Connect platform identity and the model gateway](#runtime)
5. [Submit for review and publish](#publish)
6. [Troubleshooting](#troubleshooting)
<!-- DOCS-TOC:END -->

<a id="prepare"></a>
## 1. Prepare the backend and frontend

1. Deploy the backend to a publicly reachable HTTPS address such as `https://backend.example.com`. Provide a lightweight, unauthenticated `GET /healthz` endpoint that returns `2xx` directly.
2. Use relative paths for static assets in your frontend build, such as Vite's `base: './'`. Use the full URL for business API requests, for example `https://backend.example.com/api/chat`. The saved backend URL is used for verification and review. Configure the actual request URL in your frontend as well.
3. Build the static output containing `index.html`, scripts, styles, and images. Place `index.html` at the ZIP root. Include only build output and remove source files, `.env`, secrets, symlinks, and executables. The server defaults to 300 MiB compressed, 600 MiB expanded, and at most 5,000 archive entries. The site operator can adjust the size limits.

If `npm run build` outputs to `dist/`, these commands create the archive and check its entry file. Substitute your own health endpoint URL.

```bash
npm run build
archive_dir=$(mktemp -d)
(cd dist && zip -r "$archive_dir/agent-frontend.zip" . -x '*/.DS_Store' '.DS_Store')
unzip -Z1 "$archive_dir/agent-frontend.zip" | grep -x 'index.html'
curl --fail --show-error --include https://backend.example.com/healthz
```

The platform runs the uploaded page in an isolated browser context. The page typically cannot access platform cookies, and browser requests to your API may send `Origin: null`. Handle `OPTIONS` preflights on the business endpoints and allow the actual request methods and required headers, such as `Authorization`, `X-Unex-Dev-Id`, and `Content-Type`. Verify identity on each business request. Keep persistent user data in your own backend. `localStorage` and `sessionStorage` may fall back to in-memory storage, and IndexedDB, Cache Storage, and Service Worker may be unavailable.

<a id="upload"></a>
## 2. Create the Agent and upload the frontend

1. Open [My Agents](https://unexhub.ai/console/my_agents) with an Agent developer account that has administrator privileges. Create an Agent, choose **Mode C · Frontend Proxy**, and save its basic information.
2. Open the Agent's **Edit** page and upload `agent-frontend.zip` in the frontend package section. The platform extracts and validates the ZIP on upload and reports any errors.
3. Open **Deployment configuration** and confirm it references the package you just uploaded. Check the displayed `revision`. The current package check refreshes the saved validation result. To replace the frontend, upload a new ZIP from **Edit**.

<a id="configure"></a>
## 3. Configure the backend and check connectivity

Open **Backend service configuration** under **Deployment configuration** and fill in these fields.

| Field | Example and requirements |
| --- | --- |
| Backend service URL | `https://backend.example.com`. Use a publicly reachable HTTPS URL without a username or password. |
| Health-check path | `/healthz`. Start with `/`. The path resolves from the backend origin. The probe sends `GET`, requires a direct `2xx` response, and rejects redirects. |
| Request timeout (ms) | Defaults to `5000` and accepts `1000`–`30000` for the platform health probe. Your application and backend control business request timeouts. |

Save the backend configuration and run the health check. Confirm the status and latency. Then verify asset loading, business API requests, and CORS in a browser. The health probe checks only the health endpoint. If the application uses SSE or WebSocket, test the connection, data delivery, and error handling from the hosted frontend.

<a id="runtime"></a>
## 4. Connect platform identity and the model gateway

Use this flow when the Agent relies on UNEXHub user identity and model calls. Applications with their own accounts and services can use their own authentication for business requests.

1. In the developer information area of the Agent developer console, find `UNEX_DEV_ID` and generate `DEV_SECRET`. The secret is shown only after generation or reset. Store it in your backend. A reset immediately invalidates the old secret, so update the backends that use it.
2. When a signed-in user opens the Agent from the marketplace, the platform supplies `unex_agent_token` and `unex_dev_id` in the URL fragment after `#`. Send them to your backend, for example with `Authorization: Bearer <launch_token>` and `X-Unex-Dev-Id: <unex_dev_id>` on the business request. Guests and review previews may lack a launch token. For actions that require platform identity, ask the user to sign in and reopen the Agent from the marketplace.
3. From your backend, exchange the launch token, developer ID, and server-side developer secret for a managed API key.

```http
POST /api/agents/runtime/api-key
Authorization: Bearer <launch_token>
X-Unex-Dev-Id: <unex_dev_id>
X-Unex-Dev-Secret: <DEV_SECRET>
```

Send this request to the platform site, for example `https://unexhub.ai`. Check both the HTTP status and the response's `success` field. On success, use `data.user.id` as the platform user ID and use `data.api_key` from your backend to call the [Chat Completions API](chat-completions.md). The managed key is scoped to the user and Agent. Available models depend on user entitlements and the Agent's model settings. Keep developer secrets, managed keys, and full launch tokens out of browser responses, telemetry, and logs.

<a id="publish"></a>
## 5. Submit for review and publish

1. In **Deployment configuration**, check the frontend package `revision`, backend URL, and probe result. Test static assets, real browser API requests, and the messages shown to signed-out or unauthorized users. The package preview can validate the page and its assets. Verify the full signed-in launch flow from the marketplace after publication.
2. Select **Submit for review**, check the version and release notes, and confirm. The platform probes the saved backend again at submission. Configuration is locked while review is in progress, and reviewers use the package and configuration frozen for that submission.
3. After approval, open **My Agents → Versions**, select the approved version, choose **Publish**, and confirm the release scope. After a full release, reopen the Agent from the marketplace as an eligible regular user. Verify that the expected version loads and run at least one real business request. If you use the model gateway, also verify user attribution and request logs.
4. To update the frontend, upload a new ZIP from **Edit**. To change the backend URL, save the new configuration and run the probe again. Submit changes for review and publish the approved version. Published pages still reference the static package and approved configuration for their version, so keep the backend APIs that the live frontend uses available.

<a id="troubleshooting"></a>
## 6. Troubleshooting

| Symptom | What to check |
| --- | --- |
| Mode C or the upload control is missing | Check for administrator privileges and look for the frontend package section on the Agent's **Edit** page. |
| The upload reports a missing `index.html` | Inspect the archive and repack the build output with `index.html` at the root. |
| The page is blank or static assets return 404 | Check for relative asset paths and look for the actual request paths and storage API errors in the browser console. |
| The health probe fails | Check public DNS, TLS, the health path, response status, and timeout. Have the `GET` endpoint return `2xx` directly. |
| The health probe passes but browser API calls fail | Check the backend URL in the frontend, `OPTIONS` preflights, the request `Origin`, and allowed headers. If SSE arrives in batches, check for buffering on your gateway. |
| The exchange returns `401` or `403` | For `401`, reopen the Agent from the marketplace and check the launch token, developer ID, and server-side secret. For `403`, check the user's Agent access, subscription entitlement, and the returned error code. |
| Review is approved but the marketplace still shows the old version | Publish the approved version in **My Agents → Versions**, then reopen the Agent from the marketplace. |

<!-- DOCS-PAGER:START -->

---

[← Mode B deployment guide](agent-development-upload.md) · [Agent development index](README.md#agent-development)
<!-- DOCS-PAGER:END -->
