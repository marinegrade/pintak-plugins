# Pintak plugins

Connect [Pintak](https://pintak.app) to your AI. Manage content reviews with your AI, from draft to sign-off.

Pintak runs the whole review loop with your AI. Connect Claude, ChatGPT or another AI client through MCP, and it puts its work up for review with its questions pinned where it needs you. Comment on the exact spot, decide each point and press Submit. It makes the changes and brings back the next round. Every question and decision stays in one organized view. Use it for anything you want reviewed, especially work that needs a detailed explanation or a visual reference: content, legal documents, website design, screenshots, PDFs and videos. Share one link, and anyone can comment with no account.

This repository holds only the plugin settings for each app. They all point at Pintak's hosted MCP server:

```
https://pintak.app/api/mcp
```

You sign in to Pintak and press Allow the first time. No API key needed.

## Install

| App | How |
|---|---|
| Claude (claude.ai, Desktop) | Settings → Connectors → Add custom connector, paste the URL above |
| Claude Code | `claude mcp add --transport http pintak https://pintak.app/api/mcp`, then `/mcp` → Authenticate. Or `/plugin install pintak --marketplace jtoberbauer/pintak-plugins` |
| ChatGPT | Settings → Apps & Connectors → Advanced settings → Developer mode → Create, paste the URL above, choose OAuth |
| Cursor, VS Code | The Add to Cursor and Add to VS Code buttons in Pintak, Settings → Agents |
| Gemini, Antigravity | Install this repository as a plugin |

Full guide: https://pintak.app/help/connect-an-agent

## Plans

Connecting Claude, ChatGPT and other agents is part of Pintak Pro. Every new account starts with 14 days of Pro, no card needed. See https://pintak.app/pricing.

A connected app works through Pintak's tools; it can't delete anything. Disconnect it any time in Settings → Agents.

## Files

| File | Read by |
|---|---|
| `plugin.json`, `mcp.json` | [Agent Plugins 1.0](https://agent-plugins.org) clients |
| `.cursor-plugin/plugin.json` | Cursor |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code |
| `.gemini-plugin/plugin.json`, `.mcp.json` | Gemini |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Antigravity |

Support: hello@marinegrade.io. Privacy: https://pintak.app/privacy. Terms: https://pintak.app/terms.

Pintak is a Marinegrade product.
