# Weekly sheet: Turn the week's chats into a sheet by topic

See what customers asked about this week without reading every chat. One row per chat, sorted by the topics you care about.

Works on: Instagram, WhatsApp.
Also uses: Google Sheets, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I want to see what my customers asked about this week without reading every chat. Read this week's Chatfuel chats and add them to my sheet by topic. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Google Sheets is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that a spreadsheet is connected here. If there is none, say you'll give me a table to paste.
2. Ask me only: which sheet and tab, the topics I care about (price, delivery, complaints), and the dates.
3. Show me five sample rows and the count for each topic. Wait for my yes.
4. Add a row for each chat where the customer wrote and skip chats that are already listed.
5. Tell me how many chats you read, how many you couldn't read, and the top three topics.
Only read in Chatfuel. Don't message anyone and don't change the assistant.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill weekly-chat-sheet".
```

## Steps

1. Check that your spreadsheet is connected. Tools: `get_bot`.
2. Read this week's chats. Tools: `review_chats`, `list_chats`.
3. Show five sample rows and the count for each topic. Wait for the user’s yes.
4. Add the rows in your spreadsheet.

## What the user gets

Five sample rows and a count for each topic, then this week's rows in your sheet and the top three topics.

## What it changes

Nothing in Chatfuel. New rows in your spreadsheet.

## Limits

- You run it each week. It doesn't run by itself.
- It checks chats 100 at a time, newest first, so a busy week takes several passes.
- Photos and voice notes come through without their content.
