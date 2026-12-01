# Audience groups: Splits everyone who wrote you into groups

Freebie hunters, serious buyers, partners, vendors, friends. See who actually writes to you and what each group should get.

Works on: Instagram.
It only reads the account and changes nothing.

## Task

Follow this request step by step, as if the user had typed it:

```text
Split everyone who wrote to me into groups and tell me what to do with each. Use my recent Chatfuel chats and contact attributes. Describe each group by role, no names. Read only: change nothing.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not.
No workspace, bot or connected Instagram account yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account. This works once chats come in.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill audience-groups".
```

## Steps

1. Go through recent chats. Tools: `review_chats`.
2. Read the chats. Tools: `get_chat`.
3. Check who you follow back. Tools: `get_contact_attributes`.
4. Label the groups. Wait for the user’s yes.

## What the user gets

Up to five groups by role, how many people in each and one next step per group. No names.

## What it changes

Nothing. It only reads.

## Limits

- Groups are described by role, never by name.
- Labels are only suggested. Saving them on contacts happens after your yes.
- It reads recent chats, not your whole history.
