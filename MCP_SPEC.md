# ShipLoop Remote MCP Server Specification

ShipLoop exposes a stateless **Model Context Protocol (MCP)** server over **Streamable HTTP** (JSON-RPC 2.0, protocol version `2025-03-26`) designed to run cleanly on Cloudflare Workers Free Tier.

## Endpoint & Authentication

- **Discovery Metadata:** `GET /mcp` (returns server name, version, transport, tool names, and resource URIs)
- **JSON-RPC Endpoint:** `POST /mcp`
- **Session Teardown:** `DELETE /mcp` (returns `204 No Content`)
- **Auth Header:** `Authorization: Bearer <ADMIN_API_KEY>` (constant-time token verification)

## Supported JSON-RPC Methods

| Method | Description |
|---|---|
| `initialize` | Negotiates protocol version `2025-03-26` and server capabilities (`tools`, `resources`) |
| `notifications/initialized` | Client handshake acknowledgment (returns HTTP `202 Accepted`) |
| `ping` | Liveness check |
| `tools/list` | Returns all 9 tools with JSON Schema `inputSchema` definitions |
| `tools/call` | Executes a tool with Zod runtime validation; returns both `content` text and `structuredContent` |
| `resources/list` | Lists available read-only JSON resources |
| `resources/read` | Reads `shiploop://summary` or `shiploop://roadmap` |

## Tool Reference (9 Tools)

### 1. `list_feedback`
- **Parameters:** `status?` (`open` | `under_review` | `planned` | `in_progress` | `shipped` | `declined`), `category?` (`feature` | `bug` | `improvement` | `integration`), `search?` (string), `sort?` (`votes` | `newest`), `limit?` (1–100, default 25).

### 2. `get_feedback_detail`
- **Parameters:** `id` (required integer ≥ 1). Returns full item + ordered comments.

### 3. `create_feedback`
- **Parameters:** `title` (required, 3–160 chars), `description` (required, 5–4000 chars), `category?`, `author_name?`, `author_email?`. Automatically tagged with `source: "mcp"`.

### 4. `update_feedback_status`
- **Parameters:** `id` (required integer ≥ 1), `status?`, `category?`, `admin_note?` (max 1000 chars).

### 5. `add_admin_comment`
- **Parameters:** `feedback_id` (required integer ≥ 1), `body` (required, 2–2000 chars), `author_name?` (default `"Product Team"`). Stored with `is_admin: true`.

### 6. `get_roadmap_summary`
- **Parameters:** none. Returns aggregate board stats (`by_status`, `by_category`, totals) and grouped roadmap (`planned`, `in_progress`, `shipped`).

### 7. `publish_changelog`
- **Parameters:** `version` (required), `title` (required), `summary` (required), `content_md` (required), `linked_feedback_ids?` (integer[]), `mark_linked_shipped?` (boolean, default `true`).

### 8. `list_changelog`
- **Parameters:** `limit?` (1–50, default 10).

### 9. `export_feedback_csv`
- **Parameters:** `status?`, `category?`. Returns `{ count, filename: "shiploop-feedback.csv", csv }` formatted per RFC 4180 with spreadsheet formula-injection neutralization (leading `=`, `+`, `-`, `@`, `\t`, `\r`).

## Resources (2 Resources)

- `shiploop://summary` — `application/json` containing aggregate board stats + top 10 highest-voted open feedback items.
- `shiploop://roadmap` — `application/json` containing grouped `planned`, `in_progress`, and `shipped` items.
