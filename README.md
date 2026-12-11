# Databrain for AI apps

Ask questions about your data, see the answers as charts, and build and embed Databrain dashboards, from Claude, ChatGPT, Cursor or any other MCP app.

```
https://mcp.usedatabrain.com/mcp
```

You need a [Databrain](https://www.usedatabrain.com) account. You sign in once in the browser and choose the workspaces the app may use. There is no key to copy.

## Install

| App | How |
|---|---|
| **Claude** (web and desktop) | Settings > Connectors > **Add custom connector**. Name `Databrain`, URL `https://mcp.usedatabrain.com/mcp`. |
| **Claude Code** | `claude mcp add --transport http databrain https://mcp.usedatabrain.com/mcp`, then `/mcp` to sign in. |
| **Claude Code, with the skills below** | `/plugin marketplace add databrainhq/ai`, then `/plugin install databrain@databrain`. |
| **Cursor** | [Add to Cursor](https://cursor.com/install-mcp?name=databrain&config=eyJ1cmwiOiJodHRwczovL21jcC51c2VkYXRhYnJhaW4uY29tL21jcCJ9) |
| **Codex** | `codex mcp add databrain --url https://mcp.usedatabrain.com/mcp`, then `codex mcp login databrain`. |
| **VS Code** | `code --add-mcp '{"name":"databrain","type":"http","url":"https://mcp.usedatabrain.com/mcp"}'` |
| **Self-hosted Databrain** | Use the local server: [set up your AI app](https://docs.usedatabrain.com/developer-docs/mcp-server/client-setup). |

## Start here

Two guided routes. Each one asks how you work today, checks your setup, shows the worst problem first, and fixes only what you approve.

| You use Databrain | Say this | Skill |
|---|---|---|
| **With your own team** | "Clean up our Databrain. The dashboards are a mess." | [databrain-internal](skills/databrain-internal/SKILL.md) |
| **Inside your product, for your customers** | "Check our Databrain embed and fix what is wrong." | [databrain-embedded](skills/databrain-embedded/SKILL.md) |

Nothing set up yet? Say "Set up Databrain for our team" or "Embed Databrain in our app". The same routes start from zero.

## Try it

- "What is revenue by product category?"
- "List my dashboards and open one chart from each."
- "Create an embed for the Demo Dashboard and give me the React code."
- "Check if my Databrain setup is right and tell me what to fix first."

## Skills

| Skill | What it helps with |
|---|---|
| [databrain-internal](skills/databrain-internal/SKILL.md) | Databrain for your own team: set up, clean up, fix |
| [databrain-embedded](skills/databrain-embedded/SKILL.md) | Databrain inside your product: set up, clean up, fix |
| [setup-databrain](skills/setup-databrain/SKILL.md) | Set up Databrain for the first time |
| [audit-databrain](skills/audit-databrain/SKILL.md) | Find and fix problems in a setup |
| [author-dashboard](skills/author-dashboard/SKILL.md) | Build a dashboard from a datamart |
| [embed-dashboard](skills/embed-dashboard/SKILL.md) | Put a dashboard in your app |
| [embed-appearance](skills/embed-appearance/SKILL.md) | Match the embed to your brand |
| [style-dashboard](skills/style-dashboard/SKILL.md) | Format charts |

## Your data

- The app acts as you: your role, and only the workspaces you choose at sign-in.
- Tools that change saved work are marked, so your AI app can ask you first.
- Remove access at any time in Databrain: Settings > MCP.

[Docs](https://docs.usedatabrain.com/developer-docs/mcp-server/overview) · [All tools](https://docs.usedatabrain.com/developer-docs/mcp-server/tools-reference) · [Privacy](https://www.usedatabrain.com/privacy) · [Terms](https://www.usedatabrain.com/terms) · support@usedatabrain.com

## License

[MIT](LICENSE). This covers the files in this repository. The Databrain service has its own [terms](https://www.usedatabrain.com/terms).
