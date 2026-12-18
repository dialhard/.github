# Dialhard

Real international phone lines, browser calling, SMS, voicemails, website callbacks, and AI phone assistants — built for humans and AI agents.

## Open-source integrations

All public Dialhard wrappers, clients, and agent skills live in [**dialhard/integrations**](https://github.com/dialhard/integrations):

| Package | What it does | License |
|---|---|---|
| **Click-to-Dial Extension** | Call or text `tel:` / `sms:` links and selected numbers from Chrome, Brave, Edge, and Firefox | MIT |
| **Dialhard Callbacks (WordPress)** | Add a `[dialhard_callback]` button or footer callback widget to any WordPress site | GPL-2.0-or-later |
| **`@dialhard/embed`** | Shadow DOM calling-rate calculator and website callback widget SDK | MIT |
| **MCP Server Manifest** | Official Model Context Protocol manifest (`com.dialhard/mcp`) for `https://mcp.dialhard.com` | MIT |
| **Agent Skills** | Installable `SKILL.md` guides for Claude Code, Codex, Cursor, VS Code, OpenCode, and OpenClaw | MIT |

## Connect your AI agent

- **Claude Code:** `claude mcp add --transport http dialhard https://mcp.dialhard.com/assistant`
- **Agent skills:** `npx skills add dialhard/integrations`
- **Public MCP (no auth):** `https://mcp.dialhard.com/mcp`
- **Authenticated MCP (OAuth 2.1 PKCE / PAT):** `https://mcp.dialhard.com/assistant`

## Links

- Website: [dialhard.com](https://dialhard.com)
- Developer & MCP docs: [dialhard.com/developers](https://dialhard.com/developers) · [MCP reference](https://dialhard.com/developers/mcp)
- Agent setup guides: [dialhard.com/developers/agent-setup](https://dialhard.com/developers/agent-setup)
- Browser extension: [dialhard.com/browser-extension](https://dialhard.com/browser-extension)
- Security & bug bounty: [dialhard.com/bug_bounty.html](https://dialhard.com/bug_bounty.html)
