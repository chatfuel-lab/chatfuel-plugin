# Worth a reply: Finds the people worth your personal reply

Your bot answers everyone the same way. This finds the few people who need you, not the bot: ready to pay, asking for a call, offering a partnership.

Works on: Instagram.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `clients`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Show me who wrote something worthwhile in the last 24 hours: ready to pay, wants a call, a partnership. Skip the rest. Use my Chatfuel chats. For each one tell me who they are, why they matter and what my bot sent them, and draft a reply the way I write. Send nothing and change nothing. If I want a draft sent, I will say yes to that exact text.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not.
No workspace, bot or connected Instagram account yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account. This works once chats come in.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill worth-a-reply".
```

## Steps

1. Go through recent chats. Tools: `review_chats`.
2. Find who wrote last. Tools: `list_chats`.
3. Read each chat. Tools: `get_chat`.
4. Draft a reply for each.
5. Send only what you approve. Tools: `send_chat_message`. Wait for the user’s yes.

## What the user gets

A list of 2-3 people, one line of why for each, and a draft reply.

## What it changes

Nothing, unless you say yes to a reply. Then it sends that exact text.

## Limits

- It does not run by itself each morning. You open the chat and run it.
- Chatfuel picks chats by date, not by keyword, so it reads each chat of the period. A busy week takes longer.
