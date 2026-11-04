# cherry-studio-clear-conversation

**Say "clear everything above" in Cherry Studio and the old turns stop costing tokens.**

[![Cherry Studio](https://img.shields.io/badge/Cherry%20Studio-v2-e0245e)](https://github.com/CherryHQ/cherry-studio)
[![MCP server](https://img.shields.io/badge/MCP-server-1f2937)](mcp-server)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

Every Cherry Studio request resends the whole conversation, so long chats get slow and expensive, and old topics leak into new answers.
Cherry Studio already has a "new context" divider (Ctrl+K). This project lets you place it just by asking, mid-conversation:

What a chat looks like (illustrative):

```text
You:      My favourite colour is green. Now help me name a cat.
Cherry:   How about "Basil"?

You:      Clear everything above, then tell me a joke.
Cherry:   [clear_conversation]  Context cleared.
          Why don't skeletons fight? They don't have the guts.

You:      What's my favourite colour?
Cherry:   I don't know. You haven't told me in this conversation.
```

## Pick your piece

| You use | Install | Real clear (saves tokens) |
|---|---|---|
| **Chats** in stock Cherry Studio | [MCP server](mcp-server/README.md) | Yes |
| **Agents** in stock Cherry Studio | [Skill](skill/clear-conversation/README.md) | No, a soft reset: the agent ignores the old turns |
| **Chats and agents**, every feature | The [clear-context build](https://github.com/William20100221/cherry-studio/tree/feature/clear-context-tool) | Yes, plus delete mode, Ctrl+L while streaming, queued clears, Undo and settings |

## Quick start: chats

1. Download `clear-conversation-mcp-server.zip` from the [latest release](https://github.com/William20100221/cherry-studio-clear-conversation/releases/latest) and unzip it, for example to `C:\Tools\clear-conversation`.
2. Check your setup:

   ```sh
   node C:\Tools\clear-conversation\mcp-server\server.mjs --check
   ```

3. In Cherry Studio, open **Settings → MCP Servers → Import from JSON** and paste:

   ```json
   { "mcpServers": { "clear-conversation": { "command": "node", "args": ["C:\\Tools\\clear-conversation\\mcp-server\\server.mjs"] } } }
   ```

4. Turn on **Auto Approve** for the `clear_conversation` tool, and add the server to your assistant under **Library → your assistant → Tools**.

Full steps, safety rules and troubleshooting are in the [MCP server README](mcp-server/README.md).

## Features

- **Ask naturally.** "Clear everything above", "forget the previous chat", "start over", 清空上下文, in any language.
- **Keeps your request.** "Clear, then do X" still does X: the divider goes directly above your message.
- **Uses Cherry Studio's own divider.** The same marker Ctrl+K inserts. Click it to undo.
- **Hard to trigger by accident.** Casual phrases like "forget it, let's move on" are ignored.
- **Careful with your data.** The MCP server backs up the database before its first change, adds only one divider row, and refuses to write to a database layout it does not recognise.
- **Update reminders.** `--check` and the tool tell you when a newer release exists.

## FAQ

**Does it delete my messages?** No. Messages above the divider stay visible; Cherry Studio just stops sending them.

**Why doesn't the MCP server work in agents?** An agent's memory lives in Claude's own transcript inside Cherry Studio, which nothing outside the app can reset. Use the skill for a soft reset, or the clear-context build for a real one.

**Will this become part of Cherry Studio?** It is proposed upstream as a design Spec: [CherryHQ/cherry-studio#23329](https://github.com/CherryHQ/cherry-studio/pull/23329). The clear-context build is the reference implementation.

**Is the MCP server safe for my chats?** It edits Cherry Studio's database from outside the app, so it is built defensively (see the README), and it only touches your own local database. Test it first on a throwaway chat.

## Repository layout

| Path | What it is |
|---|---|
| [`mcp-server/`](mcp-server) | Zero-dependency MCP server for stock Cherry Studio chats (Node.js 22.13+) |
| [`skill/clear-conversation/`](skill/clear-conversation) | Agent Skill for Cherry Studio agents |
| [`docs/clear-context-design.md`](docs/clear-context-design.md) | The original design for the clear-context build |

## Development

```sh
node --test mcp-server/server.test.mjs
```

The tests run on a throwaway copy of a Cherry Studio database, never your real one.

## Related

Using DeepSeek Harness instead? See [dsh-clear-conversation](https://github.com/William20100221/dsh-clear-conversation), a native dsh plugin.

## License

MIT. The clear-context build of Cherry Studio is a separate fork under Cherry Studio's AGPL-3.0 license.
