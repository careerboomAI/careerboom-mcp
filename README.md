# CareerBoom MCP

Official remote connector for [CareerBoom](https://careerboom.ai), an AI job search workspace.

This repository publishes the connection details. The server source stays private.

[![CareerBoom MCP on Glama](https://glama.ai/mcp/connectors/ai.careerboom/careerboom/badge)](https://glama.ai/mcp/connectors/ai.careerboom/careerboom)

## Endpoint

| | |
| --- | --- |
| URL | `https://mcp.careerboom.ai` |
| Transport | Remote Streamable HTTP (stateless) |
| Auth | OAuth 2.1 + PKCE S256 + Dynamic Client Registration |
| Registry | `ai.careerboom/careerboom` |

Docs: https://careerboom.ai/en/us/features/mcp-connect

Privacy: https://careerboom.ai/en/privacy

Terms: https://careerboom.ai/en/terms-of-use

## What it does

93 tools for job search, ATS resume and cover letter tailoring, application tracking, interview calendars, a job-search mailbox, and Auto Apply.

A free CareerBoom plan is available. Autopilot unlocks the `@inbox.careers` mailbox and Auto Apply.

## Connect

Claude Code:

```bash
claude mcp add --transport http careerboom https://mcp.careerboom.ai
```

`mcp.json`:

```json
{
  "mcpServers": {
    "careerboom": {
      "url": "https://mcp.careerboom.ai"
    }
  }
}
```

Gemini CLI: install this repository as an extension. The manifest is `gemini-extension.json`.

The client opens CareerBoom's OAuth consent screen. Sign in with a CareerBoom account.
