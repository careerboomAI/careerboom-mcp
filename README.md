# CareerBoom MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-ai.careerboom%2Fcareerboom-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=ai.careerboom)
[![Glama MCP Connector](https://glama.ai/mcp/connectors/ai.careerboom/careerboom/badges/score.svg)](https://glama.ai/mcp/connectors/ai.careerboom/careerboom)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=CareerBoom&config=%7B%22url%22%3A%22https%3A//mcp.careerboom.ai%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **[CareerBoom](https://careerboom.ai)** — your AI-powered job search workspace.

Connect Claude, ChatGPT, Cursor, Claude Code, Gemini CLI, VS Code, or any MCP-compatible client to manage your entire job search without installing anything locally.

- **Endpoint:** `https://mcp.careerboom.ai`
- **Transport:** Remote Streamable HTTP (stateless)
- **Authentication:** OAuth 2.1 with PKCE (`S256`) and RFC 7591 Dynamic Client Registration (`/register`)
- **Official MCP Registry ID:** `ai.careerboom/careerboom`
- **Documentation:** [https://careerboom.ai/en/us/features/mcp-connect](https://careerboom.ai/en/us/features/mcp-connect)

---

## Capabilities (93 Tools across 10 Domains)

1. **Career Profile** — Read and edit personal details, contacts, work experience, education, skills, languages, driving licence, and import from text or LinkedIn.
2. **Job Search** — Search live jobs with filters, inspect full job descriptions, compute match scores against your profile, and save searches.
3. **Apply Tracker** — Track jobs across pipeline stages (`SAVED`, `APPLIED`, `INTERVIEWING`, `OFFER`, etc.), manage notes, timelines, contacts, and application stats.
4. **Resumes** — Create, tailor, edit, design, translate, version, analyze, and download ATS-ready resumes.
5. **Cover Letters** — Create, tailor, edit, design, translate, version, analyze, and download cover letters.
6. **Interview Calendar** — List, create, update, and delete interview events and event types (including events automatically detected from emails).
7. **Job-Search Mailbox** *(Autopilot plans)* — Read, organize, tag, draft, and send emails from your dedicated `@inbox.careers` address.
8. **Auto Apply** *(Autopilot plans)* — Configure preferences, answer application questions, review prepared documents, approve or skip applications, and manage Auto Apply runs.
9. **Application Preferences** — Manage job search preferences, document defaults, DEI answers, and reusable answer library.
10. **Account & Billing** — Check monthly feature usage, plan limits, subscription details, and billing portal link.

Every tool includes a human-readable `title` along with `readOnlyHint` and `destructiveHint` annotations.

---

## Quick Setup

### Claude Code

```bash
claude mcp add --transport http careerboom https://mcp.careerboom.ai
```

### Cursor / VS Code / Generic `mcp.json`

```json
{
  "mcpServers": {
    "careerboom": {
      "url": "https://mcp.careerboom.ai"
    }
  }
}
```

### Claude.ai / ChatGPT / Web Clients

Add `https://mcp.careerboom.ai` as a custom remote MCP connector and sign in with your CareerBoom account via OAuth 2.1 when prompted.

### Kiro

[Add CareerBoom to Kiro](https://kiro.dev/launch/mcp/add?name=CareerBoom&config=%7B%22url%22%3A%22https%3A//mcp.careerboom.ai%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D). Kiro opens the OAuth consent screen for `https://mcp.careerboom.ai`.

### Gemini CLI

```bash
gemini extensions install https://github.com/careerboomAI/careerboom-mcp
```

---

## Privacy, Terms & Support

- **Privacy Policy:** [https://careerboom.ai/en/privacy](https://careerboom.ai/en/privacy)
- **Terms of Use:** [https://careerboom.ai/en/terms-of-use](https://careerboom.ai/en/terms-of-use)
- **MCP Connect Docs:** [https://careerboom.ai/en/us/features/mcp-connect](https://careerboom.ai/en/us/features/mcp-connect)
- **Support:** [support@careerboom.ai](mailto:support@careerboom.ai)

---

## License

This documentation and connector manifest repository is licensed under the [MIT License](LICENSE). The hosted CareerBoom service is governed by the [CareerBoom Terms of Use](https://careerboom.ai/en/terms-of-use).
