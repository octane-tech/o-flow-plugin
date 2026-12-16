# O-Flow

Brings the [O-Flow](https://oflow.octane-tech.io) issue tracker and its O-Docs pages into Claude. Claude can search, read, create and update issues, add comments, and read, create and edit O-Docs pages, acting as you with your own O-Flow account and permissions.

## What it contains

- **Connector `o-flow`**: a remote MCP server at `https://oflow.octane-tech.io/mcp`. You sign in with your O-Flow account through OAuth; the plugin holds no API keys or credentials.
- **Skill `o-flow`**: instructions for Claude on working in O-Flow: use each project's real statuses, issue types and people, write clear issues and bug reports, confirm before bulk changes, reassignments or closing issues, and edit O-Docs pages without touching the rest of the page.

## What it sends and where

The plugin runs no local code, hooks or scripts. The only network destination is `oflow.octane-tech.io`, which receives the requests Claude makes through the connector (searches, issue and page reads and writes) together with your sign-in token. Privacy policy: https://oflow.octane-tech.io/privacy. Terms: https://oflow.octane-tech.io/terms.

## Setup

1. Install the plugin.
2. Connect `o-flow` (in Claude: open the plugin and press Connect; in Claude Code: run `/mcp` and pick `plugin:o-flow:o-flow`), sign in to O-Flow and press Allow.

No account yet? Create one at https://oflow.octane-tech.io/signup. Disconnect anytime from your O-Flow Profile page.

## Support

Open an issue at https://github.com/octane-tech/o-flow-plugin/issues.
