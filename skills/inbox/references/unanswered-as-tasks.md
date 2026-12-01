# Unanswered as tasks: Turn unanswered enquiries into tasks with an owner

An enquiry with no owner is an enquiry nobody answers. Each one becomes a task for a named person, with what the customer asked.

Works on: Instagram, WhatsApp.
Also uses: Asana or ClickUp or Pipedrive, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `clients`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Enquiries get lost because nobody on my team owns them. Turn the unanswered ones into tasks. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Asana, ClickUp or Pipedrive is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel and my task tool are both connected here. If my task tool isn't, give me the list to paste.
2. Ask me only: who takes which kind of enquiry, the project or list for the tasks, and how far back to look (suggest 3 days).
3. Find the chats where the customer wrote last and nobody answered. Check who wrote last, don't trust the waiting mark alone. Leave out chats where the last message is only an emoji, a thank-you or a shared reel. Show me the tasks: a title, what the person asked, how long they have waited and the owner. Wait for my yes.
4. Create the tasks. Skip chats that already have one.
5. Tell me how many you made.
Only read in Chatfuel. Don't answer any customer and don't close any chat.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill unanswered-as-tasks".
```

## Steps

1. Check that Chatfuel and your task tool are connected. Tools: `get_bot`.
2. Find chats where the customer wrote last and nobody answered. Tools: `review_chats`, `list_chats`.
3. Show the tasks with owners. Wait for the user’s yes.
4. Create one task per chat in your task tool.

## What the user gets

The tasks for your yes: a title, what the person asked, how long they've waited and the owner. Then the tasks in your tool, and how many were made.

## What it changes

Nothing in Chatfuel. New tasks in your task tool, after your yes.

## Limits

- It runs when you ask, not when a chat goes unanswered.
- The waiting mark in Chatfuel can stay on after your team replied, so it goes by who wrote last.
- A task doesn't close by itself when someone answers the chat.
