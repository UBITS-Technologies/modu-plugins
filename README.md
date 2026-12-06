# Modui plugins for Claude Code and Codex

[Modui](https://modui.co) runs Discord servers, Slack workspaces and WhatsApp numbers. With this plugin your agent reads the server, plans the change and sends the plan to Modui. Modui checks every step against your plan and the platform's rules, does the work, and waits for your approval before anything destructive. Plans your agent makes use no Modui AI credits.

Modui was called Modu until December 2026. The plugin, marketplace and MCP server keep the `modu` name, so existing installs keep working.

The plugin adds:

- the `modu` MCP server (`https://modui.co/mcp/all`): Discord setup and plans, the ticket queue, Slack workspaces and WhatsApp numbers linked to your Modui plan;
- a `modu` skill that tells the agent how to plan with Modui safely.

You need a Modui account. Sign-in happens in your browser the first time the agent uses Modui; you choose what it may do.

## Claude Code

```
/plugin marketplace add UBITS-Technologies/modu-plugins
/plugin install modu@modu
```

Then type `/mcp`, pick `plugin:modu:modu` and choose **Authenticate** to sign in to Modui.

From a shell: `claude plugin marketplace add UBITS-Technologies/modu-plugins && claude plugin install modu@modu`.

## Codex

```
codex plugin marketplace add UBITS-Technologies/modu-plugins
codex plugin add modu@modu
```

Then sign in to Modui in your browser:

```
codex mcp login modu
```

## Claude (web, desktop and mobile)

No plugin needed: [add Modui to Claude](https://modui.co/go/claude) opens Claude's "Add custom connector" with Modui filled in.

## More

- All clients and options (Cursor, VS Code, ChatGPT, personal access tokens): https://modui.co/connect-ai
- Privacy: https://modui.co/privacy · Terms: https://modui.co/terms

© UBITS LIMITED. Plugin files under the MIT licence; the Modui service is covered by its own terms.
