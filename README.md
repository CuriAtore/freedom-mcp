# Freedom Storage

Freedom is persistent cloud working storage built for Claude and remote MCP workflows. It keeps files, notes, JSONL logs, screenshots, and media across sessions without ephemeral container loss.

## Highlights

- Five gigabytes of free storage with email-only sign-in
- Higher-capacity storage tiers available in the web console with zero read egress fees
- Single files up to 250 MB on the Free tier and up to 2 GB on paid tiers
- Seekable per-object AES-256-CTR encryption with HTTP 206 byte-range reads and video streaming
- Append-only JSONL and Markdown logs without full file rewrites
- Cross-vault path and full-text search across UTF-8 text, Markdown, JSON, and JSONL files
- Expiring, path-scoped read-only streaming links that can be revoked at any time
- One-click OAuth 2.1 with PKCE authentication and S3-compatible access backed by the same workspace

## Remote Service Endpoints

- Streamable HTTP MCP endpoint: [https://api.freedom.com.im/mcp](https://api.freedom.com.im/mcp)
- Legacy SSE MCP endpoint: [https://api.freedom.com.im/mcp/sse](https://api.freedom.com.im/mcp/sse)
- S3-compatible endpoint: [https://api.freedom.com.im/s3](https://api.freedom.com.im/s3)

## Included Capabilities

Freedom exposes fourteen remote MCP tools covering workspace storage and inspection:

- Write or overwrite UTF-8 text and base64 binary files in named vaults
- Append lines or binary chunks to existing JSONL, log, and Markdown files
- Read text files, native PNG/JPEG/WEBP image previews, or exact byte ranges
- Inspect object metadata including byte size, SHA-256 hash, and MIME type without downloading
- List vaults and paginate objects by folder prefix
- Search object paths and UTF-8 file contents across one or all vaults
- Copy or rename objects server-side with zero bandwidth overhead
- Delete a single object or clear a folder prefix only after explicit user confirmation
- Create and revoke expiring, path-scoped read-only HTTP 206 streaming links
- Inspect workspace storage usage, quota limits, and read-only plan tier details (never charges or changes any subscription automatically)

## Links

- [Freedom Homepage](https://freedom.com.im)
- [Freedom Web Console](https://freedom.com.im/console)
- [Client Integration Reference](https://freedom.com.im/llms.txt)
- [Glama Quality Listing](https://glama.ai/mcp/connectors/im.com.freedom.api/freedom-agentic-storage)
- [Fair Use Policy](https://freedom.com.im/fair-use)
- [Privacy Policy](https://freedom.com.im/privacy-policy)
- [Terms of Service](https://freedom.com.im/terms-of-service)
