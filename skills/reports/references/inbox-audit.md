# Inbox leaks: Shows where your DMs are losing money

One pass over your bot, your comment replies and a week of chats. You get every place where a person who wanted to buy hit a dead end.

Works on: Instagram.
It only reads the account and changes nothing.

## Task

Follow this request step by step, as if the user had typed it:

```text
Where am I losing money in my inbox right now? Check my Chatfuel bot, its comment replies and my chats from the last 7 days, and list every dead end you find. Tell me how many chats you checked. Read only: change nothing.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not.
No workspace, bot or connected Instagram account yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account. This works once chats come in.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill inbox-audit".
```

## Steps

1. Check your bot is able to reply. Tools: `diagnose_bot`.
2. Check what replies to comments. Tools: `get_comment_automations`.
3. Go through recent chats. Tools: `review_chats`.
4. Open the worst ones. Tools: `get_chat`.

## What the user gets

A list of dead ends, each with where it happens and what it costs you, plus how many chats were checked.

## What it changes

Nothing. It only reads.

## Limits

- It reads and lists. Fixing each dead end is a separate request, with your yes.
- It checks the latest chats Chatfuel returns, not your whole history.
- It can't see other apps connected to your Instagram account that also reply.
