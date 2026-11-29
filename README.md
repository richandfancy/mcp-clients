# mcp-clients

Public OAuth Client ID Metadata Documents (CIMD) for MCP clients.

## Requirements (Auth0 / Artlist)

- Served over HTTPS as `Content-Type: application/json` (use GitHub Pages, not `raw.githubusercontent.com`)
- `client_id` equals the document URL exactly
- Loopback redirects need `"application_type": "native"`

## Clients

- [Artlist MCP](./artlist-mcp-client.json) — `https://richandfancy.github.io/mcp-clients/artlist-mcp-client.json`
