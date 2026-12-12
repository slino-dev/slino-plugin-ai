# Slino for Claude

Ask Claude to save the decisions from a chat in [Slino](https://slino.app)
and turn the next steps into tasks. Track them on a board by status or see
due dates on a calendar. You and Claude edit the same Pages, so you can
pick up where you left off in a later chat.

## Try asking Claude

- “Save our launch plan in Slino and put the tasks on a board grouped by status.”
- “Which launch tasks in Slino are overdue, and who owns them?”
- “Turn my Spanish vocabulary list in Slino into a flashcard quiz.”

## How it works

The plugin contains:

- A connection to Slino's hosted MCP server.
- The `slino` skill, which teaches Claude how to keep a workspace organized.

The plugin runs no code on your machine. Claude sends tool requests only to
`https://slino.app/mcp`. File uploads go to Slino, either through the server
or through a single-use upload link.

## What it can do

- Search and read Pages and the files they reference.
- Create and update Pages, Types, and saved Views.
- See who changed a Page and restore an earlier version from its history.
- Move Pages to the trash. This is reversible; only you can delete permanently,
  in the Slino app.

## Account and permissions

A free Slino account is enough. You choose which workspaces Claude can
access and whether it can only read or also make changes. Claude acts with
your permissions. You can revoke access at any time under **Connections**
in Slino's account menu.

## Privacy

Slino's [privacy policy](https://slino.app/privacy) covers what Slino collects,
how it is used and stored, which providers process it, how long it is kept, and
how to reach us. Claude handles what it receives under Anthropic's terms.

## Support

See [slino.app/support](https://slino.app/support) or email
[support@slino.app](mailto:support@slino.app).
