---
name: o-flow
description: How to work with the O-Flow issue tracker and O-Docs pages through the O-Flow connector. Use when the user mentions O-Flow, O-Docs, oflow.octane-tech.io, an issue key such as ABC-123, "my tickets", "the board", "the sprint", "create a ticket/bug/story", "comment on", "move to done", or asks to find, write or update a team page or doc.
---

# O-Flow and O-Docs

O-Flow is an issue tracker at https://oflow.octane-tech.io, and O-Docs is its pages app. The O-Flow connector acts as the signed-in person, with their permissions, in the workspaces they belong to.

## Which tracker

Projects imported from Jira keep their issue keys, so the same key can exist in O-Flow and in Jira. When the user names a key without saying where, and a Jira or Atlassian connector is also on, ask which one they mean. Never write to one because the other failed.

## Finding things

- Call `list_workspaces` only when the workspace is unclear; with one workspace it can be left out.
- Use `search_issues` for lists ("my open bugs", "what's in the sprint") and `get_issue` for one key. Use `search_pages` / `get_page` for O-Docs.
- Always give the issue key and its link from the tool result, so the user can open it.
- Summarize long lists as a short table: key, title, status, assignee.

## Creating and changing issues

1. Call `describe_project` first to learn the project's real statuses, issue types, sprints and people. Use those exact names; never guess a status or a person.
2. Write titles as a short action or problem. Write descriptions in Markdown: what happens, what should happen, steps or context, and links.
3. For a bug, include steps to reproduce, expected vs actual, and where it happens.
4. Confirm with the user before anything that touches more than one issue, before reassigning someone else's issue, and before moving an issue to a done status.
5. After a change, report the key, what changed, and the link.

## Comments

Use `add_comment` in Markdown. Write it as the user would, in the language they used. Don't post a comment the user hasn't seen when the text came from somewhere other than their own words; show it first.

## O-Docs pages

- Find the space with `list_spaces` before `create_page`.
- Pages are Markdown: headings, lists, tables and links.
- To edit a page, read it with `get_page` first and change only the part asked for, keeping the rest as it is.

## When the connector isn't connected

If the O-Flow tools are missing or return an auth error, tell the user to connect O-Flow (in Claude: Settings → Connectors, or `/mcp` in Claude Code) and sign in with their O-Flow account, then press Allow. People without an account can create one at https://oflow.octane-tech.io/signup.
