# ShipLoop

**Self-Hosted Feedback Board, Public Roadmap, Changelog, Shadow DOM Widget & Remote MCP Server on Cloudflare Workers + D1 ($0/month hosting).**

![ShipLoop Cover](./assets/gumroad-cover.png)

> **Stop paying $79–$99/month ($948–$1,188/year) for Canny.**
> Buy the full TypeScript source code once (**$39**, or **$29** early-bird with code `EARLY29`), deploy to your own Cloudflare Free Tier account in under 15 minutes with Claude Code or Cursor, and own it forever.
>
> **[Get Full Source Code on Gumroad &rarr;](https://5612218286345.gumroad.com/l/shiploop)** &bull; **[Try Interactive Live Demo &rarr;](https://shiploop-demo.u9035029.workers.dev)**

---

## Why ShipLoop?

- **$0/Month Edge Hosting:** Runs 100% on Cloudflare Workers + D1 SQLite Free Tier (100,000 requests/day, 5M D1 reads/day — no Docker, no VPS, no paid Queues or Durable Objects).
- **Native Remote MCP Server (`/mcp`):** Plug your feedback board straight into **Cursor** or **Claude Code** over Streamable HTTP (protocol `2025-03-26`). Triage user requests, update roadmap statuses, post official team replies, and publish changelog releases without leaving your IDE.
- **1-Line Shadow DOM Widget (`/widget.js`):** Zero-dependency floating feedback modal that never clashes with your site's CSS.
- **Production-Grade TypeScript:** Hono + Zod validation, constant-time Bearer auth, SHA-256 voter hashing, honeypot anti-spam, RFC 4180 CSV export with formula-injection neutralization, Slack/Discord webhooks, and 20/20 automated Vitest tests.

---

## Cost Comparison

| Feature | Canny Pro | Featurebase | **ShipLoop (Self-Hosted)** |
|---|---|---|---|
| **Annual Cost** | $948 – $1,188 / yr (100 users) | $348 – $1,188+ / yr / seat | **$39 One-Time ($29 Early Bird)** |
| **Hosting Cost** | Included | Included | **$0 / mo (Cloudflare Free Tier)** |
| **Users & Seats** | Strict tracked-user tiers | Per-seat billing | **Unlimited** |
| **Remote MCP Server** | No | No | **Yes (9 Tools + 2 Resources)** |
| **Safe CSV Export** | Paid tiers | Paid tiers | **Yes (REST + MCP + Admin UI)** |
| **Source Ownership** | No | No | **100% Full TypeScript Source** |

---

## The MCP Closed Loop

![ShipLoop MCP Workflow](./assets/mcp-workflow.png)

### Try the Live MCP Playground (No Sign-Up)

Open **[https://shiploop-demo.u9035029.workers.dev](https://shiploop-demo.u9035029.workers.dev)** and click **`▶ Watch AI Ship a Feature (3-Step MCP Demo)`** to execute 3 real JSON-RPC 2.0 MCP calls directly against live Cloudflare D1 (`list_feedback` &rarr; `add_admin_comment` &rarr; `publish_changelog`) and watch the Feedback Board, Public Roadmap, and Changelog update in real time.

![ShipLoop Live MCP Playground](./assets/live-mcp-demo.png)

Add ShipLoop to `.cursor/mcp.json` or Claude Code:

```json
{
  "mcpServers": {
    "shiploop": {
      "url": "https://your-shiploop.workers.dev/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_ADMIN_API_KEY"
      }
    }
  }
}
```

### 9 Built-In MCP Tools (see [MCP_SPEC.md](./MCP_SPEC.md) for full schemas)
1. `list_feedback` — Filter by status/category/search, sort by votes or newest
2. `get_feedback_detail` — Fetch full item details and comment thread
3. `create_feedback` — Capture feedback directly from calls, emails, or IDE
4. `update_feedback_status` — Move items across roadmap statuses with optional team notes
5. `add_admin_comment` — Post an official `TEAM`-badged reply
6. `get_roadmap_summary` — Get board statistics and grouped roadmap
7. `publish_changelog` — Publish Markdown release notes & auto-mark linked items `shipped`
8. `list_changelog` — List recent published releases
9. `export_feedback_csv` — Export filtered feedback as RFC 4180 CSV with formula-injection neutralization

**Live Resources:** `shiploop://summary` &bull; `shiploop://roadmap`

---

## 1-Line Embeddable Widget

Drop a single tag into any website or web app:

```html
<script src="https://your-shiploop.workers.dev/widget.js" defer></script>
```

---

## 15-Minute AI-Assisted Setup

Every purchase includes `AI_SETUP.md` engineered for **Claude Code** and **Cursor**:
1. Download & unzip `shiploop-v1.0.0.zip` (26 clean files, zero native build deps)
2. Open in Claude Code or Cursor and say: *"Follow AI_SETUP.md to deploy ShipLoop to my Cloudflare account."*
3. Your AI runs tests, creates your D1 database, applies migrations, sets your `ADMIN_API_KEY` secret, deploys, and verifies `/api/health` and `/mcp`.

---

## License & Commercial Source

This public repository contains documentation, MCP specifications, and preview assets only (licensed under MIT — see [LICENSE](./LICENSE)).

The complete ShipLoop TypeScript source code, D1 migrations, Web UI, Shadow DOM widget, automated test suite, and `AI_SETUP.md` runbook are available via a single-buyer perpetual commercial license on **[Gumroad](https://5612218286345.gumroad.com/l/shiploop)**.
