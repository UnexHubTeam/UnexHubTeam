# 博客 API

[文档首页](../README.md) · [English](../../en/blog-api/README.md)

通过 API 读取文章、同步草稿、提交发布和管理图片素材。

## 开始使用

1. 打开[我的创作 → API 密钥](https://blog.unexhub.ai/user/api-keys)。
2. 创建密钥，选择工具需要的权限并保存。完整密钥只显示一次。
3. 每次请求携带 `Authorization: Bearer <BLOG_API_KEY>`。

博客密钥以 `uhb_` 开头，与模型调用密钥、Agent 密钥不通用。

**接口地址：**`https://blog.unexhub.ai/api/v1`

```bash
export BLOG_API_KEY='uhb_你的密钥'
export BLOG_API_BASE='https://blog.unexhub.ai/api/v1'

curl "$BLOG_API_BASE/me" -H "Authorization: Bearer $BLOG_API_KEY"
```

不要把密钥放进公开文章、前端代码、URL 或代码仓库。不再使用时，在同一页面撤销。更换密钥时，先创建新密钥并更新工具，再撤销旧密钥。

## 权限

| 权限           | 允许的操作                                     |
| -------------- | ---------------------------------------------- |
| `posts:read`   | 读取自己的文章、公开文章、分类、标签和可选模型 |
| `posts:write`  | 创建和更新自己的文章、提交审核、撤回发布       |
| `posts:delete` | 删除自己的文章                                 |
| `media:read`   | 查看自己的图片、素材信息和存储用量             |
| `media:write`  | 上传图片                                       |
| `media:delete` | 删除自己的图片                                 |

写入、删除权限包含同类资源的读取权限。删除权限需要单独选择。个人文章和素材管理操作仅作用于当前账号。

## 接口一览

以下路径接在接口地址后面。`{id}` 为接口返回的数字 ID，`{slug}` 为公开文章的 slug。

| 请求                         | 用途                             | 所需权限／参数                                         |
| ---------------------------- | -------------------------------- | ------------------------------------------------------ |
| `GET /me`                    | 验证连接，查看当前账号和密钥权限 | 任意有效博客密钥                                       |
| `GET /posts`                 | 我的文章列表                     | `posts:read`；可选 `q`、`status`、`skip`、`limit`      |
| `GET /posts/{id}`            | 完整文章与审核状态               | `posts:read`                                           |
| `POST /posts`                | 创建草稿                         | `posts:write`；JSON 文章字段                           |
| `PATCH /posts/{id}`          | 修改指定字段                     | `posts:write`；JSON 中只传要改的字段                   |
| `POST /posts/{id}/submit`    | 提交审核／发布                   | `posts:write`；无需请求体                              |
| `POST /posts/{id}/unpublish` | 撤回发布，转为草稿               | `posts:write`；无需请求体                              |
| `DELETE /posts/{id}`         | 永久删除文章                     | `posts:delete`                                         |
| `GET /public/posts`          | 浏览已发布文章                   | `posts:read`；可选 `q`、`category_id`、`skip`、`limit` |
| `GET /public/posts/{slug}`   | 读取一篇公开文章                 | `posts:read`                                           |
| `GET /categories`            | 获取可选分类 ID                  | `posts:read`                                           |
| `GET /tags`                  | 获取可选标签 ID                  | `posts:read`；可选 `q`、`skip`、`limit`                |
| `GET /models`                | 获取文章可关联的模型 ID          | `posts:read`；可选 `skip`、`limit`                     |
| `GET /media`                 | 我的图片列表与存储用量           | `media:read`；可选 `skip`、`limit`                     |
| `GET /media/{id}`            | 获取图片地址、尺寸和大小         | `media:read`                                           |
| `POST /media`                | 上传一张图片                     | `media:write`；multipart 文件字段 `file`               |
| `DELETE /media/{id}`         | 永久删除图片                     | `media:delete`                                         |

分页使用 `skip=0` 和 `limit`。`limit` 最大为 `100`；文章列表默认 `20`，其他分页列表默认 `50`。列表返回 `items` 与 `total`，不包含文章正文；正文通过文章详情接口读取。

文章状态筛选：`draft`（草稿）、`pending_review`（审核中）、`needs_manual_review`（待人工审核）、`published`（已发布）、`rejected`（未通过）。

### 创建和修改文章

创建时只需 `title` 和 `content`。`PATCH` 只传需要修改的字段。

| 字段          | 含义／限制                                                         |
| ------------- | ------------------------------------------------------------------ |
| `title`       | 创建必填，最多 200 个字符                                          |
| `content`     | 创建必填，最多 60,000 个 UTF-8 字节                                |
| `is_markdown` | `true` 为 Markdown（默认），`false` 为 HTML                        |
| `summary`     | 摘要，最多 500 个字符；`null` 清空                                 |
| `keywords`    | 关键词，最多 200 个字符；`null` 清空                               |
| `thumbnail`   | HTTP(S) 图片地址或上传返回的 `/static/uploads/…` 路径；`null` 清空 |
| `category_id` | 有效分类 ID；`null` 清空                                           |
| `tag_ids`     | 最多 5 个已有标签 ID；`[]` 清空                                    |
| `model_ids`   | 最多 3 个可选模型 ID；`[]` 清除自己选择的关联                      |
| `time_tag`    | 可选时间标签，最多 50 个字符                                       |
| `submit`      | `true` 表示保存后立即提交审核，默认 `false`                        |

```bash
# 创建草稿，保存返回的 data.id。
curl "$BLOG_API_BASE/posts" \
  -H "Authorization: Bearer $BLOG_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"title":"我的第一篇 API 文章","content":"# 你好\n来自我的写作工具。","is_markdown":true}'

# 修改 ID 为 123 的文章。
curl -X PATCH "$BLOG_API_BASE/posts/123" \
  -H "Authorization: Bearer $BLOG_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"summary":"更新后的摘要"}'

# 提交审核。
curl -X POST "$BLOG_API_BASE/posts/123/submit" \
  -H "Authorization: Bearer $BLOG_API_KEY"
```

创建、修改默认保存为草稿。修改已发布文章会先下线，需要重新提交。提交请求成功不代表已经发布，请检查 `data.workflow_status`；只有 `published` 表示公开可见，其他审核状态需要等待或修改内容。文章 ID、slug、作者和审核／发布状态由服务返回。

### 上传图片

```bash
curl "$BLOG_API_BASE/media" \
  -H "Authorization: Bearer $BLOG_API_KEY" \
  -F 'file=@./cover.png'
```

将 `data.asset.url` 用于正文图片或 `thumbnail`。相对地址接在博客域名 `https://blog.unexhub.ai` 后面。

每次上传一张 JPEG、PNG、WebP 或 GIF。默认单文件上限 **20 MiB**、总像素上限 **2500 万**、单边上限 **16,384 像素**。`GET /media` 可查看存储配额、已用空间和单文件上限。图片地址可直接访问，请勿上传保密图片；删除图片可能导致已有文章中的链接失效。

## 限流和报错

| 操作                        | 每把密钥／分钟 | 同账号合计／分钟 |
| --------------------------- | -------------- | ---------------- |
| 所有 API 请求               | 120            | 240              |
| 文章修改、删除等写入        | 30             | 60               |
| 图片上传                    | 10             | 20               |
| 提交审核，含 `submit: true` | 5              | 10               |

请求也可能受到来源地址限流。遇到 `429`，按响应头 `Retry-After` 等待后再试；`X-RateLimit-Remaining` 和 `X-RateLimit-Reset` 表示剩余额度与重置时间。写入超时后先检查文章／图片列表，避免盲目重试造成重复。

成功返回 `{"status":"success","data":…}`；创建成功为 `201`，其他成功操作为 `200`。错误提示统一为英文：

```json
{
  "status": "error",
  "error": {
    "code": "insufficient_scope",
    "message": "This operation requires: posts:write. Create a key with the required permissions."
  },
  "request_id": "..."
}
```

| HTTP 状态           | 处理方式                                                            |
| ------------------- | ------------------------------------------------------------------- |
| `400`／`415`／`422` | 检查请求体、Content-Type、ID 和字段限制；字段错误见 `error.details` |
| `401`               | 检查 Bearer 密钥；过期或撤销后需更换                                |
| `403`               | 使用包含所需权限的密钥                                              |
| `404`               | 检查 ID／slug，以及资源是否属于当前账号或已公开                     |
| `413`               | 减小请求／图片，或释放存储空间                                      |
| `429`               | 按 `Retry-After` 等待                                               |
| `5xx`               | 稍后再试；联系支持时提供 `request_id`                               |
