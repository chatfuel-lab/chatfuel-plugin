# Yesterday by email: Get yesterday in your DMs as one email

Know what happened in your DMs yesterday in one read: how many wrote, what they asked most, who still waits and one thing to do today.

Works on: Instagram, WhatsApp.
Also uses: Gmail or Slack, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `analytics`.

## Task

Follow this request step by step, as if the user had typed it:

```text
I want to know what happened in my DMs yesterday without opening every chat. Send me a short summary. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Gmail or Slack is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel is connected and whether Gmail or Slack is connected here. If neither is, show me the summary in this chat.
2. Read yesterday's chats. Tell me how many you checked.
3. Write the summary: how many people wrote, the three things they asked most, who is still waiting for an answer (check who wrote last, and leave out emoji, thank-yous and shared reels), and one thing I should do today. First names only, no phone numbers.
4. Show it to me. Then make it an email to myself, or a message to me in Slack. If you can only make a draft, make the draft.
5. Tell me how to get this every morning, if you can schedule tasks.
Only read in Chatfuel. Don't answer any customer. Send it to me only.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill yesterday-by-email".
```

## Steps

1. Check that Chatfuel and Gmail or Slack are connected. Tools: `get_bot`.
2. Read yesterday's chats: how many, what about, who still waits. Tools: `review_chats`, `list_chats`.
3. Show the summary.
4. Send it to you as an email, a draft or a Slack message.

## What the user gets

A summary of yesterday from your own chats: how many wrote, the top three questions, who still waits and one thing to do today. Then the same as an email or a message to yourself.

## What it changes

Nothing in Chatfuel. One email or message to yourself.

## Limits

- It runs when you ask. For every morning set it as a scheduled task, if your assistant has them.
- It checks chats 100 at a time, newest first.
- Photos and voice notes come through without their content.
