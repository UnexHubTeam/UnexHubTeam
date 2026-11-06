# Blog API

[Documentation home](../README.md) · [简体中文](../../zh-CN/blog-api/README.md)

Use the Blog API to read articles, sync your drafts, publish through review, and manage images.

## Start here

1. Open [My writing → API keys](https://blog.unexhub.ai/user/api-keys).
2. Create a key, select the permissions your tool needs, and save it. The complete key is shown only once.
3. Send `Authorization: Bearer <BLOG_API_KEY>` with each request.

Blog keys start with `uhb_`. Use a blog key here; model API keys and Agent keys are not interchangeable.

**Base URL:** `https://blog.unexhub.ai/api/v1`

```bash
export BLOG_API_KEY='uhb_your_key'
export BLOG_API_BASE='https://blog.unexhub.ai/api/v1'

curl "$BLOG_API_BASE/me" -H "Authorization: Bearer $BLOG_API_KEY"
```

Keep keys out of public posts, frontend code, URLs, and repositories. Revoke unused keys from the same page. To replace a key, create a new one, update your tool, then revoke the old one.

## Permissions

| Permission     | Allows                                                                         |
| -------------- | ------------------------------------------------------------------------------ |
| `posts:read`   | Read your articles, published articles, categories, tags, and available models |
| `posts:write`  | Create/edit your articles, submit for review, or unpublish                     |
| `posts:delete` | Delete your articles                                                           |
| `media:read`   | List and inspect your uploaded images and storage usage                        |
| `media:write`  | Upload images                                                                  |
| `media:delete` | Delete your uploaded images                                                    |

Write/delete permissions include the corresponding read permission. Delete permissions are optional and separate. Private article and media-management operations apply only to your account.

## Endpoints

All paths below are relative to the base URL. `{id}` is the numeric ID returned by the API. `{slug}` is a published article's slug.

| Method and path              | Purpose                                            | Permission / input                                         |
| ---------------------------- | -------------------------------------------------- | ---------------------------------------------------------- |
| `GET /me`                    | Check the connection, account, and key permissions | Any valid blog key                                         |
| `GET /posts`                 | List your articles                                 | `posts:read`; optional `q`, `status`, `skip`, `limit`      |
| `GET /posts/{id}`            | Get your complete article and review status        | `posts:read`                                               |
| `POST /posts`                | Create a draft                                     | `posts:write`; JSON article fields                         |
| `PATCH /posts/{id}`          | Update selected fields                             | `posts:write`; JSON fields to change                       |
| `POST /posts/{id}/submit`    | Submit an article for review/publication           | `posts:write`; no body needed                              |
| `POST /posts/{id}/unpublish` | Take an article offline and return it to drafts    | `posts:write`; no body needed                              |
| `DELETE /posts/{id}`         | Permanently delete your article                    | `posts:delete`                                             |
| `GET /public/posts`          | Browse published articles                          | `posts:read`; optional `q`, `category_id`, `skip`, `limit` |
| `GET /public/posts/{slug}`   | Read one published article                         | `posts:read`                                               |
| `GET /categories`            | Find valid category IDs                            | `posts:read`                                               |
| `GET /tags`                  | Find valid tag IDs                                 | `posts:read`; optional `q`, `skip`, `limit`                |
| `GET /models`                | Find available model IDs for article links         | `posts:read`; optional `skip`, `limit`                     |
| `GET /media`                 | List your images and storage usage                 | `media:read`; optional `skip`, `limit`                     |
| `GET /media/{id}`            | Get an image's URL, dimensions, and size           | `media:read`                                               |
| `POST /media`                | Upload one image                                   | `media:write`; multipart field `file`                      |
| `DELETE /media/{id}`         | Permanently delete an image                        | `media:delete`                                             |

Pagination uses `skip=0` and `limit`. The maximum `limit` is `100`; article lists default to `20`, other paginated lists to `50`. Lists return `items` and `total`. Article lists omit the body; request the article by ID for full content.

Article status filters: `draft`, `pending_review`, `needs_manual_review`, `published`, `rejected`.

### Create or update an article

Only `title` and `content` are required when creating. `PATCH` accepts just the fields you want to change.

| Field         | Meaning / limit                                                          |
| ------------- | ------------------------------------------------------------------------ |
| `title`       | Required when creating; up to 200 characters                             |
| `content`     | Required when creating; up to 60,000 UTF-8 bytes                         |
| `is_markdown` | `true` for Markdown (default); `false` for HTML                          |
| `summary`     | Up to 500 characters; `null` clears it                                   |
| `keywords`    | Up to 200 characters; `null` clears it                                   |
| `thumbnail`   | HTTP(S) image URL or returned `/static/uploads/…` path; `null` clears it |
| `category_id` | An active category ID; `null` clears it                                  |
| `tag_ids`     | Up to 5 existing tag IDs; `[]` clears them                               |
| `model_ids`   | Up to 3 available model IDs; `[]` removes your selections                |
| `time_tag`    | Optional label, up to 50 characters                                      |
| `submit`      | `true` to submit for review immediately; defaults to `false`             |

```bash
# Create a draft. Save data.id from the response.
curl "$BLOG_API_BASE/posts" \
  -H "Authorization: Bearer $BLOG_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"title":"My first API post","content":"# Hello\nWritten from my tool.","is_markdown":true}'

# Update article 123.
curl -X PATCH "$BLOG_API_BASE/posts/123" \
  -H "Authorization: Bearer $BLOG_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"summary":"An updated introduction"}'

# Submit article 123 for review.
curl -X POST "$BLOG_API_BASE/posts/123/submit" \
  -H "Authorization: Bearer $BLOG_API_KEY"
```

Creating or editing saves a draft. Editing a published article takes it offline until it is submitted again. A successful submission request does not always mean the article is published: inspect `data.workflow_status`. Only `published` is public; other review states require waiting or revising the content. Article IDs, slugs, authors, review decisions, and publication flags are supplied by the service.

### Upload an image

```bash
curl "$BLOG_API_BASE/media" \
  -H "Authorization: Bearer $BLOG_API_KEY" \
  -F 'file=@./cover.png'
```

Use `data.asset.url` in the article body or as `thumbnail`. Relative image URLs use the blog origin, `https://blog.unexhub.ai`.

Upload exactly one JPEG, PNG, WebP, or GIF per request. Default limits are **20 MiB per file**, **25 million pixels**, and **16,384 pixels per edge**. `GET /media` reports your storage quota, current usage, and maximum file size. Uploaded image URLs can be opened directly; do not upload confidential images. Deleting an image can break links in existing articles.

## Limits and errors

| Operation                                    | Per key / minute | Across your account / minute |
| -------------------------------------------- | ---------------- | ---------------------------- |
| All API requests                             | 120              | 240                          |
| Article changes and deletes                  | 30               | 60                           |
| Image uploads                                | 10               | 20                           |
| Review submissions, including `submit: true` | 5                | 10                           |

Requests can also be limited by source address. On `429`, wait for the `Retry-After` response header before retrying. `X-RateLimit-Remaining` and `X-RateLimit-Reset` show the remaining budget and its reset time. Avoid retrying writes blindly after a timeout; check your article/image list first.

Successful requests return `{"status":"success","data":…}`. Creation returns `201`; other successful operations return `200`. Errors use English messages:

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

| HTTP status           | What to do                                                                                     |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| `400` / `415` / `422` | Check the body, content type, IDs, and field limits; validation errors include `error.details` |
| `401`                 | Check the Bearer key; replace it if expired or revoked                                         |
| `403`                 | Create a key with the required permissions                                                     |
| `404`                 | Check the ID/slug and whether the resource belongs to your account or is published             |
| `413`                 | Reduce the request/image size or free up storage                                               |
| `429`                 | Wait for `Retry-After`                                                                         |
| `5xx`                 | Retry later; include `request_id` when contacting support                                      |
