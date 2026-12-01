# Friends or leads: Tells friends and partners apart from leads

Your bot sends the same offer to a partner and a stranger. One fact splits them well: whether you follow the person back.

Works on: Instagram.
It only reads the account and changes nothing.

## Task

Follow this request step by step, as if the user had typed it:

```text
Split the people in my recent chats by whether I follow them: friends and partners on one side, leads on the other. Read it from their contact attributes in my Chatfuel bot and show the split by role. Read only: change nothing.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not.
No workspace, bot or connected Instagram account yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account. This works once chats come in.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill friends-or-leads".
```

## Steps

1. Check who you follow back. Tools: `get_contact_attributes`.
2. Sort them: friends or leads.

## What the user gets

Two groups by role, friends and partners on one side, leads on the other, with counts and no names.

## What it changes

Nothing. It only reads.

## Limits

- It uses one signal: whether you follow the person. Follower counts aren't part of it.
- It sorts and reports. Teaching the bot to treat the groups differently is a separate change, with your yes.
