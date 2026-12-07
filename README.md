# Matys for ChatGPT and Codex

This package connects the existing Matys remote MCP server and includes four skills: ask, dashboard, sql and context.

Use plugin.json as the Agent Plugins 1.0 manifest and mcp.json as the remote connection configuration. Authenticate through the host’s supported OAuth flow. No credentials or tokens are bundled.

The sql and context tools are deployment-dependent; their skills explain fallback behavior when unavailable. Dashboard creation/editing and context edits can persist changes and must follow the user’s instructions and permissions.

This is a draft for submission preparation, not an approved or published plugin. The OpenAI manifest includes five positive and three negative draft review cases. See the separately delivered preparation notes for unverified requirements.
