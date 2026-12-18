# Dialhard

Dialhard gives you international phone numbers, browser calling, SMS, voicemails, and AI phone assistants.

## Open-source packages

We publish our client wrappers, embed scripts, MCP manifest, and agent skills in [dialhard/integrations](https://github.com/dialhard/integrations).

| Package | What it does | License |
|---|---|---|
| Click-to-Dial extension | Call or text `tel:` and `sms:` links from Chrome, Brave, Edge, and Firefox | MIT |
| Dialhard Callbacks | WordPress plugin for a `[dialhard_callback]` button or footer callback widget | GPL-2.0-or-later |
| `@dialhard/embed` | Shadow DOM calling-rate calculator and website callback widget | MIT |
| MCP server manifest | Official Model Context Protocol manifest (`com.dialhard/mcp`) | MIT |
| Agent skill | Installable `SKILL.md` for Claude Code, Codex, Cursor, VS Code, OpenCode, and OpenClaw | MIT |

## Connect an AI agent

For Claude Code:

```bash
claude mcp add --transport http dialhard https://mcp.dialhard.com/assistant
```

To install the agent skill:

```bash
npx skills add dialhard/integrations
```

The authenticated MCP server (OAuth 2.1 PKCE or personal access token) lives at `https://mcp.dialhard.com/assistant`. Anonymous rate, coverage, and docs lookups run at `https://mcp.dialhard.com/mcp`.

## Links

- [dialhard.com](https://dialhard.com)
- [Developer docs](https://dialhard.com/developers) and [MCP reference](https://dialhard.com/developers/mcp)
- [Agent setup guides](https://dialhard.com/developers/agent-setup)
- [Browser extension](https://dialhard.com/browser-extension)
- [Bug bounty and security](https://dialhard.com/bug_bounty.html)
