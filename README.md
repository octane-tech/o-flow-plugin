# O-Flow plugin for Claude

Brings the [O-Flow](https://oflow.octane-tech.io) issue tracker and its O-Docs pages into Claude: find, create and update issues, comment, and read or write pages, as you, with your own O-Flow account.

## What's inside

- **Connector**: `https://oflow.octane-tech.io/mcp`. You sign in with your O-Flow account (OAuth); no API keys.
- **Skill `o-flow`**: how Claude should work in O-Flow: use each project's real statuses and people, write clear issues and bugs, confirm before bulk or closing changes, and edit O-Docs pages without touching the rest.

## Install

**Claude (desktop / claude.ai):** Plugins → Add → add from GitHub → `octane-tech/o-flow-plugin`. Then open the plugin and press **Connect** on `o-flow`, sign in to O-Flow and press **Allow**.

**Claude Code:**

```
/plugin marketplace add octane-tech/o-flow-plugin
/plugin install o-flow@o-flow
```

Then run `/mcp`, pick `plugin:o-flow:o-flow` and sign in.

**Just the connector:** in Claude, Settings → Connectors → Add custom connector, URL `https://oflow.octane-tech.io/mcp`.

No O-Flow account yet? Create one at https://oflow.octane-tech.io/signup.

You can disconnect Claude anytime from your O-Flow Profile page.
