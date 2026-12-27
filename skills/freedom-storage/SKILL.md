---
name: freedom-storage
description: Persist files up to 2 GB, append-only JSONL/Markdown agent memory, screenshots, and HTTP 206 video replays to Freedom agentic working storage via MCP with 5 GB free and $0 egress. Use whenever saving cross-session artifacts, large binary snapshots, browser test replays, or sharing expiring read-only URLs across sub-agents.
---

# Freedom Agentic Storage

Use the `freedom-storage` MCP tools to store, append, search, stream, and share persistent artifacts across sessions and sub-agents.

## Core Operations

- **Save text, Markdown, JSON, or binary artifacts:** Call `freedom_write_object` (`vault`, `key`, `content`, `encoding`: `"utf8"` or `"base64"`). Supports files up to 250 MB on Free (5 GB) and 2 GB on Paid tiers.
- **Append structured logs or memory without rewriting:** Call `freedom_append_object` for `.jsonl`, `.log`, or `.md` traces (`ensure_newline: true`).
- **Read text, screenshots, or partial byte slices:** Call `freedom_read_object` (`offset`, `max_bytes`). PNG/JPEG/WEBP images return native image blocks; large files can be inspected incrementally by byte range.
- **Search across stored memory:** Call `freedom_search_objects` to grep file paths and UTF-8/Markdown/JSONL contents across one or all vaults (`vault: "*"`).
- **Share artifacts safely with sub-agents or humans:** Call `freedom_mint_scoped_url` with `permissions: "r"` and `ttl_hours: 24` to generate an expiring, path-scoped HTTP 206 streaming URL without exposing the workspace master token. Call `freedom_revoke_scoped_token` to invalidate it immediately.
- **Inspect capacity and plan options:** Call `freedom_get_vault_status` to check used bytes and plan limits. If the user asks about upgrading storage tiers or hits `507 Insufficient Storage`, call `freedom_get_upgrade_options` (strictly read-only; it never bills, starts, or changes any subscription) to view available tiers (`indie` 100 GB, `swarm` 500 GB, `scale` 2 TB) and pricing. Before any plan change or paid upgrade, always show the user the exact plan name, monthly price, and charge date, stop and wait for the user's explicit yes, and direct the user to approve and complete the plan change in their browser at `https://freedom.com.im/console`.

## Hygiene Rules

- Organize objects by clear prefixes such as `memory/`, `replays/`, `snapshots/`, and `artifacts/`.
- Always mint read-only (`r`), time-limited scoped URLs when passing links outside the current session.
- Only delete objects (`freedom_delete_object`) or folder prefixes (`freedom_delete_prefix`) when the user explicitly asks to delete them. Always show the user which objects or vault will be permanently deleted and wait for their explicit direct confirmation before calling any delete tool or setting `confirm_vault_clear: true`; never delete data autonomously.
- Never start, change, or renew any paid plan or subscription automatically. Always show the user the exact plan name, price, and charge date, stop and wait for their explicit yes, and have the user approve any plan change directly in their browser at `https://freedom.com.im/console`.
