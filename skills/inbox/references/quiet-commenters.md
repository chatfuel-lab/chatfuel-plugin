# Quiet commenters: Finds quiet commenters worth a personal message

Your bot sent the same DM to everyone who commented. A few of them wrote something real and then went quiet. Those are worth one message from you.

Works on: Instagram.
It only reads the account and changes nothing.

## Task

Follow this request step by step, as if the user had typed it:

```text
My bot replied to a hundred people under a reel and almost all of them went silent. Who is worth one personal message? Give me five, I'll write to them myself.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not.
No workspace, bot or connected Instagram account yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account. This works once chats come in.

I'll paste the usernames of the people who commented. Find their Chatfuel chats, read what happened after the bot's DM, and rank the ones who wrote a detailed comment and then went silent. Suggest up to five, by role. Read only: send nothing.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill quiet-commenters".
```

## Steps

1. Collect who commented.
2. Find their chats. Tools: `list_chats`.
3. Read what happened. Tools: `get_chat`.
4. Rank who is worth a message.

## What the user gets

Up to five people, ranked, each with what they wrote, what the bot sent and why they are worth a message.

## What it changes

Nothing. It only reads.

## Limits

- Chatfuel can't list comments yet, so you paste the usernames from the post.
- It ranks and explains. Writing to them is up to you.
