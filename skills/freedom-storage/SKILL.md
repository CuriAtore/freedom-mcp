---
name: freedom-storage
description: Persist files up to 2 GB, append-only JSONL and Markdown notes, screenshots, and HTTP 206 video replays in Freedom cloud working storage over MCP with zero read egress. Use whenever saving cross-session work, large binary snapshots, media replays, or sharing expiring read-only links.
---

# Freedom Storage

Use the Freedom Storage MCP tools to store, append, read, search, stream, and share persistent files across sessions.

## Core Workflows

- Save text, Markdown, JSON, or binary files with the write object tool by specifying vault, key, content, and encoding (utf8 or base64). Files up to 250 MB are supported on the Free tier (5 GB) and up to 2 GB on paid tiers.
- Append structured logs or notes without rewriting the entire file using the append object tool for JSONL, log, or Markdown files.
- Read text, native PNG/JPEG/WEBP images, or exact byte slices using the read object tool with optional offset and max_bytes parameters.
- Inspect object size, SHA-256 digest, and MIME type without downloading using the stat object tool.
- Search across stored notes by filename or UTF-8 text content across one or all vaults using the search objects tool.
- Share a file safely with collaborators by creating a time-limited, read-only, path-scoped streaming link using the mint scoped URL tool, and invalidate it immediately with the revoke tool when no longer needed.
- Check workspace storage usage and limits using the vault status tool. If the user asks about larger storage tiers or reaches storage quota limits, call the upgrade options tool (strictly read-only; it never bills, starts, changes, or renews any plan) to display tier sizes and monthly pricing.

## Safety and Approval Rules

- Organize files cleanly by folder prefixes such as memory, replays, snapshots, and artifacts.
- Prefer read-only, expiring, path-scoped links whenever sharing files outside the current session.
- Only delete an object or folder prefix when the user explicitly requests deletion. Always show the user exactly which object, prefix, or vault will be permanently deleted and wait for their explicit direct confirmation before calling any delete operation or confirming a vault clear. Never delete files automatically.
- Never start, change, or renew any paid plan or subscription automatically. Always show the user the exact plan name, monthly price, and charge date, stop and wait for the user's explicit yes, and direct the user to review and approve any plan change directly in the Freedom web console.
