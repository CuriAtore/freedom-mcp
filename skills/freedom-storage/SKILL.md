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
- **Inspect or expand capacity:** Call `freedom_get_vault_status` to check used bytes and plan limits. When capacity approaches 80% or hits `507 Insufficient Storage`, call `freedom_get_upgrade_options` to retrieve upgrade tiers (`indie` 100 GB, `swarm` 500 GB, `scale` 2 TB) and MPP `HTTP 402` checkout URLs.

## Hygiene Rules

- Organize objects by clear prefixes such as `memory/`, `replays/`, `snapshots/`, and `artifacts/`.
- Always mint read-only (`r`), time-limited scoped URLs when passing links outside the current session.
- Delete temporary scratch artifacts with `freedom_delete_object` or clean up entire temporary folders with `freedom_delete_prefix` once no longer needed to reclaim workspace quota.
- Before calling `freedom_delete_prefix` with an empty prefix (`confirm_vault_clear: true`) to clear an entire vault, always show the user which vault will be permanently deleted and wait for their explicit confirmation; never set `confirm_vault_clear: true` autonomously.
