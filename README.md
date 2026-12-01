# Pinpai1 Press Release MCP Server

Remote MCP server for **Pinpai1 (品牌一号)**, a Chinese press-release distribution platform. It lets AI agents search media outlets, compare real prices, place publishing orders and track review / publication status.

- **Endpoint:** `https://www.pinpai1.com/mcp/index.php`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 (Dynamic Client Registration + PKCE S256)
- **Website:** https://www.pinpai1.com
- **Docs:** https://www.pinpai1.com/mcp/doc.php

## What it does

| Task | Tool |
| --- | --- |
| Find outlets by keyword, industry, region, price, followers, publishing speed | `search_media` |
| Inspect one outlet's examples and account-specific price | `get_media_detail` |
| List the filter dictionary (media types, industries, regions, price bands) | `list_filters` |
| Check membership level and balance | `get_my_account` |
| List submitted orders and their status | `list_my_orders` |
| Get one order's publication link or rejection reason | `get_order_detail` |
| Place a publishing order (quotes first, then confirms) | `create_order` |

## Tools

### `search_media`

Search publishable media outlets.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Free-text or keywords, e.g. `education portal high authority` |
| `nav_id` | integer | no | 46 news sites, 57 self-media, 58 WeChat accounts, 59 Weibo, 61 short video, 62 Xiaohongshu, 63 Tieba, 64 forums, 65 Q&A, 66 encyclopedia, 68 overseas |
| `class_keywords` | string[] | no | Industry filters, e.g. `["education","tech","finance"]` |
| `region` | string | no | Region, fuzzy match |
| `price_min` / `price_max` | number | no | Price range in CNY |
| `fans_min` / `yuedu_min` | integer | no | Minimum followers / reads |
| `require_geo` / `require_baidu` | boolean | no | Only outlets indexed by AI engines / Baidu |
| `sort` | string | no | `default`, `price_asc`, `price_desc`, `fans_desc`, `yuedu_desc`, `cgsj_asc` (fastest), `value_desc` |
| `limit` | integer | no | 1–50, default 20 |

Returns name, type, category, region, price (computed for the authenticated account), followers, reads, publish rate, publish speed, certification flags, AI-indexing flag and remarks. The returned `media_key` is an internal credential and must never be shown to end users.

### `get_media_detail`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `media_key` | string | no | Credential from `search_media` |
| `media_id` | integer | no | Legacy parameter, `media_key` takes priority |

### `list_filters`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `nav_id` | integer | no | Restrict the dictionary to one media type |

### `get_my_account`

No parameters. Returns membership level, spending balance, earnings balance and withdrawable amount.

### `list_my_orders`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | integer | no | 0 pending, 1 accepted, 2 published, 3 rejected |
| `date_from` / `date_to` | string | no | `YYYY-MM-DD` |
| `page` | integer | no | Default 1 |
| `page_size` | integer | no | 1–50, default 20 |

### `get_order_detail`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `order_id` | string | no | Batch order number |
| `rwid` | integer | no | Single order record id |

### `create_order`

Places a real, billable order.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `media_keys` | string[] | no | Credentials from `search_media` |
| `media_ids` | integer[] | no | Legacy parameter |
| `title` | string | **yes** | Headline, max 120 characters |
| `content` | string | **yes** | Body, HTML allowed, max 200 KB |
| `remark` | string | no | Publishing instructions |
| `fromlink` | string | no | Source link |
| `khmc` | string | no | Client name |
| `confirm` | boolean | no | `false` returns a quote only; `true` places and charges the order |
| `confirm_amount` | number | no | Total the user approved; must equal the quoted amount |
| `idempotency_key` | string | no | Reuse the same key for retries to avoid double charging |

Hard limits: **5000 CNY per order**, **10 outlets per order**, rejected when the balance is insufficient or the copy trips the sensitive-word filter.

## Authentication and scopes

OAuth 2.1 authorization-code flow with Dynamic Client Registration and PKCE (S256). Authorization is triggered on the first tool call, not at install time.

| Tool | Scope | Anonymous allowed |
| --- | --- | --- |
| `search_media` | `media:read` | yes |
| `get_media_detail` | `media:read` | yes |
| `list_filters` | `media:read` | yes |
| `get_my_account` | `order:read` | no |
| `list_my_orders` | `order:read` | no |
| `get_order_detail` | `order:read` | no |
| `create_order` | `order:write` | no |

When called anonymously, search results still return but prices are masked as `***` and flagged with `price_visible=0`, `price_hidden=1`.

## Client configuration

Most clients that support remote MCP servers can connect with the endpoint URL directly. For clients that only read JSON config:

```json
{
  "mcpServers": {
    "pinpai1": {
      "type": "streamable-http",
      "url": "https://www.pinpai1.com/mcp/index.php"
    }
  }
}
```

Clients without native remote support can bridge with `mcp-remote`:

```json
{
  "mcpServers": {
    "pinpai1": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.pinpai1.com/mcp/index.php"]
    }
  }
}
```

## Requirements

- A Pinpai1 account (sign up at https://www.pinpai1.com) for account, order and purchase tools. Search tools work anonymously with masked prices.
- Orders are billed in CNY against the account balance.

## 中文说明

品牌一号是一个中文软文发稿平台。这个 MCP 服务让 AI 助手可以检索可投稿的媒体资源、比对当前账号价格、提交稿件并跟踪审核与发布进度。

- 服务地址：`https://www.pinpai1.com/mcp/index.php`
- 鉴权方式：OAuth 2.1，首次调用工具时触发授权
- 匿名可用：`search_media`、`get_media_detail`、`list_filters`，但价格显示为 `***`
- 下单类工具需要登录账号并保证余额充足

## License

MIT — see [LICENSE](LICENSE).

## Contact

- Email: 908095773@qq.com
- Website: https://www.pinpai1.com
