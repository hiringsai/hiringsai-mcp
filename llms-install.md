# Installing Hiringsai MCP

Remote server — nothing to install or build.

1. Add the server URL `https://hiringsai.com/mcp` to your MCP client's config as a Streamable HTTP server named `hiringsai` (see README.md for per-client snippets).
2. No API key, account, environment variable, or dependency is required.
3. Verify: call the `list_tools` tool, or POST an `initialize` request to the endpoint (expect serverInfo `hiringsai` v0.1.0). Note the endpoint is POST-only — a plain GET returns 405.

Troubleshooting: the server is stateless — if a client insists on a session, ensure it supports Streamable HTTP (protocol 2025-03-26). SSE-only clients should use an `mcp-remote` bridge pointing at the same URL.
