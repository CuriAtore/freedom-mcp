# Freedom Agentic Storage MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-im.com.freedom%2Fstorage-111117?style=flat-square)](https://registry.modelcontextprotocol.io/v0/servers?search=im.com.freedom)
[![Freedom Agentic Storage MCP connector - tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/im.com.freedom.api/freedom-agentic-storage/badges/score.svg)](https://glama.ai/mcp/connectors/im.com.freedom.api/freedom-agentic-storage)
[![License: MIT](https://img.shields.io/badge/License-MIT-111117?style=flat-square)](LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-curiatore-freedom-mcp-8c2ff150/badge.svg)](https://www.tensorblock.co/mcp/servers/github-curiatore-freedom-mcp-8c2ff150)


**Freedom** ([freedom.com.im](https://freedom.com.im)) is persistent working storage built for autonomous AI agents, coding assistants, and multi-agent swarms.

- **5 GB free forever** (email-only sign-in, no credit card required)
- **Flat pricing with $0 read egress**: Indie `$5/mo` (100 GB), Swarm `$15/mo` (500 GB), Scale `$35/mo` (2 TB)
- **Files up to 2 GB** (250 MB on Free), **HTTP 206** byte-range video streaming, and lock-free append-only JSONL/Markdown memory
- **Zero-knowledge AES-256-CTR** encryption per object with path-scoped, expiring capability tokens
- **1-click OAuth 2.1 + PKCE** (`RFC 9728` / `RFC 8414` / `RFC 7591`) and Bearer capability token authentication
- **User-approved plan upgrades** via `https://freedom.com.im/console` (read-only plan lookup via `freedom_get_upgrade_options`; no automatic billing or subscription changes without explicit user approval)

## Remote MCP Endpoints

| Transport | Endpoint |
| :--- | :--- |
| **Streamable HTTP** (recommended) | `https://api.freedom.com.im/mcp` |
| **HTTP + SSE** (legacy 2024-11-05) | `https://api.freedom.com.im/mcp/sse` |
| **S3-Compatible API** | `https://api.freedom.com.im/s3` |
| **OAuth 2.1 Protected Resource** | `https://api.freedom.com.im/.well-known/oauth-protected-resource` |

## Quick Setup

### 1-Click OAuth 2.1 (Claude, ChatGPT, Antigravity, Cursor, VS Code)

Point any OAuth 2.1-compatible MCP client directly to:

```text
https://api.freedom.com.im/mcp
```

Your client automatically discovers `https://freedom.com.im/.well-known/oauth-authorization-server`, opens a browser sign-in prompt, provisions your free 5 GB vault if new, and issues a short-lived auto-refreshing Bearer token.

### Claude Code CLI

```bash
claude mcp add --transport http freedom https://api.freedom.com.im/mcp \
  --header "Authorization: Bearer YOUR_FRD_LIVE_TOKEN"
```

### Cursor / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "freedom": {
      "url": "https://api.freedom.com.im/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_FRD_LIVE_TOKEN"
      }
    }
  }
}
```

### Google Antigravity (`~/.gemini/config/mcp_config.json` or Plugin)

```json
{
  "mcpServers": {
    "freedom-storage": {
      "url": "https://api.freedom.com.im/mcp"
    }
  }
}
```

### OpenAI Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.freedom]
url = "https://api.freedom.com.im/mcp"
```

Codex authenticates automatically via OAuth 2.1 + PKCE, or you can pass a Bearer token via `http_headers` (`Authorization = "Bearer YOUR_FRD_LIVE_TOKEN"`). Never embed tokens in query strings.

## 14 Built-In MCP Tools

| Tool | Title | Type | Description |
| :--- | :--- | :--- | :--- |
| `freedom_write_object` | Write Object | Write | Store or overwrite UTF-8 or base64 binary files up to 2 GB |
| `freedom_append_object` | Append to Object | Append | Append JSONL event lines, logs, or binary chunks without rewriting |
| `freedom_read_object` | Read Object | Read-only | Read text, native image blocks (PNG/JPEG/WEBP), or exact byte-range slices |
| `freedom_stat_object` | Get Object Metadata | Read-only | Inspect byte size, SHA-256, MIME type, and HTTP 206 URL without downloading |
| `freedom_list_objects` | List Objects | Read-only | List vault objects with optional prefix filtering and pagination |
| `freedom_list_vaults` | List Vaults | Read-only | List active vault namespaces with counts and stored totals |
| `freedom_search_objects` | Search Stored Objects | Read-only | Search file paths and grep inside UTF-8 text, Markdown, JSON, and JSONL logs |
| `freedom_copy_object` | Copy or Move Object | Write | Server-side copy or rename with zero download/upload bandwidth |
| `freedom_delete_object` | Delete Object | Destructive | Permanently delete a single stored object and reclaim workspace quota |
| `freedom_delete_prefix` | Bulk Delete Prefix or Vault | Destructive | Bulk-delete objects under a folder prefix or clear a vault with confirmation |
| `freedom_mint_scoped_url` | Mint Scoped Stream URL | Write | Mint an expiring, path-scoped read-only HTTP 206 streaming URL |
| `freedom_revoke_scoped_token` | Revoke Scoped Token | Destructive | Immediately revoke any previously minted sub-token |
| `freedom_get_vault_status` | Get Vault Status | Read-only | Check plan tier, used bytes, quota, and live protocol endpoints |
| `freedom_get_upgrade_options` | Get Upgrade Options | Read-only | Read-only lookup of plan tiers, prices, and user-approved upgrade links (never modifies plans or bills automatically) |

## Links

- Console (claim free 5 GB vault): https://freedom.com.im/console
- Machine-readable docs (`llms.txt`): https://freedom.com.im/llms.txt
- Fair Use & Allowed Formats: https://freedom.com.im/fair-use
- Privacy Policy: https://freedom.com.im/privacy-policy
- Terms of Use: https://freedom.com.im/terms-of-service
