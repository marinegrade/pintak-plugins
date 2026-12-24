# Pintak plugins

Connect [Pintak](https://pintak.app) to your AI. Manage content reviews with your AI, from draft to sign-off.

Pintak fixes the feedback loop on anything, from anyone. Share your thoughts on a screenshot, web page, PDF, video, email or document: click the exact spot and say what you think. One link, no account needed. Your AI can use it too: it can create a review from its own work, point out where it needs you, answer comments, make the changes and bring back the next round. It hears when you comment. Every comment is tracked until it's done.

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
