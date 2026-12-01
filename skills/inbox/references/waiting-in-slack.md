# Waiting chats to Slack: Send the chats that wait for a person to Slack

Chats that need a person sit unseen until it's too late. One message in your team channel lists who is waiting, since when and what they asked.

Works on: Instagram, WhatsApp.
Also uses: Slack, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `analytics`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Chats that need a person sit in Chatfuel and my team finds out too late. Post them to our Slack. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Slack is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel and Slack are both connected here. If Slack isn't, give me the list to paste.
2. Ask me only: which channel, and how far back to look (suggest 24 hours).
3. Find the chats where the customer wrote last and nobody answered, and the chats passed to a person. Don't trust the waiting mark alone: check who wrote last. Leave out chats where the last message is only an emoji, a thank-you or a shared reel.
4. Show me the message: one line per chat with the first name, how long they have waited and what they asked. No phone numbers. Wait for my yes.
5. Post it once in that channel. Tell me how many chats you checked.
Only read in Chatfuel. Don't answer any customer. Don't post anywhere else.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill waiting-in-slack".
```

## Steps

1. Check that Chatfuel and Slack are connected. Tools: `get_bot`.
2. Find chats where the customer wrote last and nobody answered. Tools: `review_chats`, `list_chats`.
3. Show the message before it's posted. Wait for the user’s yes.
4. Post it once in the channel you name.

## What the user gets

The round-up for your yes: one line per waiting chat with the name, the wait and the question. Then one post in your Slack channel.

## What it changes

Nothing in Chatfuel. One message in your Slack channel, after your yes.

## Limits

- It runs when you ask. For a morning round-up set it as a scheduled task, if your assistant has them.
- The waiting mark in Chatfuel can stay on after your team replied, so it goes by who wrote last.
- It checks chats 100 at a time, newest first.
