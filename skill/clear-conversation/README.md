# clear-conversation skill for Cherry Studio agents

Lets a Cherry Studio **agent** reset the conversation when you ask in plain words, for example:

> clear everything above, then explain merge sort

## What it does

| | Stock Cherry Studio | Cherry Studio clear-context build |
|---|---|---|
| What the agent does | Ignores everything before your request (soft reset) | Calls `clear_conversation`, which inserts a divider |
| Saves tokens | No, the old messages are still sent | Yes, the next turn starts a fresh transcript |
| What you see | "Context reset." plus a tip to start a new session or use `/compact` | "Context cleared." and a divider |

A skill on its own cannot remove messages, because only the app decides what it sends to the model. The clear-context build is the fork at
[William20100221/cherry-studio, branch `feature/clear-context-tool`](https://github.com/William20100221/cherry-studio/tree/feature/clear-context-tool).

Chats (not agents) do not load skills. For chats, use the [MCP server](../../mcp-server/README.md) instead.

## Install

1. **Add the skill.** Pick one:
   - **From GitHub:** open **Library → Skills**, choose **Install from GitHub**, and paste
     `https://github.com/William20100221/cherry-studio-clear-conversation/blob/main/skill/clear-conversation/SKILL.md`
   - **From a ZIP:** download `clear-conversation.zip` from the [latest release](https://github.com/William20100221/cherry-studio-clear-conversation/releases/latest), then open **Library → Skills → Local import** and pick it.
2. **Turn it on.** Open the agent's settings, go to **Skills → Manage Skills**, and enable **clear-conversation**.

## Use

Ask for a clear, then add your next request in the same message.

**Phrases that work:**
- "clear everything above", "clear the context", "clear the chat"
- "forget the previous chat", "start over", "reset the conversation"
- "/clear" on its own line
- Other languages too, such as 清空上下文 or 重新开始

**Phrases that will not clear:**
- "clear my schedule", "can you clear up what you meant"
- "forget it, let's move on"
- "how do I clear the context?" (it explains instead)
- "let's talk about something else" (it may ask you first)

## Limits

- During the turn that asked for the clear, the agent can still see the old messages. It is told to ignore them.
- A soft reset depends on the model following instructions. For a guaranteed clean slate, start a new session.
- Nothing is ever deleted unless you confirm a delete in the clear-context build.
