# Comment gap: Finds people who commented but got no DM

When a post takes off, some comments slip past your rules. Paste who commented and see who never got a conversation, so you can write to them yourself.

Works on: Instagram.
It only reads the account and changes nothing.

## Task

Follow this request step by step, as if the user had typed it:

```text
My reel took off and it's full of comments. Who never got to talk to me? Give me the list, I'll write to them myself.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not.
No workspace, bot or connected Instagram account yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account. This works once chats come in.

I'll paste the usernames of the people who commented. Look each one up in my Chatfuel chats and list the ones who commented but never got a conversation. Tell me how many you checked. Read only: send and change nothing.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill comment-gap".
```

## Steps

1. Collect who commented.
2. Look each one up in your chats. Tools: `list_chats`.

## What the user gets

A list of commenters with no chat, the count checked, and which of your posts the comment rule doesn't cover.

## What it changes

Nothing. It only reads.

## Limits

- Chatfuel can't list comments yet, so you paste the usernames from the post.
- It finds people with no chat at all. Someone who got the DM and never answered is in Finds quiet commenters.
