# WhatsApp to a sheet: Log new WhatsApp enquiries in a spreadsheet

Stop copying enquiries from WhatsApp by hand. Each new person becomes a row with the date and what they asked, and people already listed are skipped.

Works on: WhatsApp.
Also uses: Google Sheets, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I keep my enquiries in a spreadsheet and copy them from WhatsApp by hand. Read my recent Chatfuel chats and add the new people to my sheet. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Google Sheets is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my WhatsApp number connected or not.
No workspace, bot or connected WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my WhatsApp number. This works once chats come in.

1. Check that WhatsApp is connected in Chatfuel and that a spreadsheet is connected here. If there is no spreadsheet, say you'll give me a table to paste.
2. Ask me only: which sheet and tab, the columns (name, phone, date, first message, topic) and the time range.
3. Show me three sample rows from my recent chats. Wait for my yes.
4. Add a row for each person who wrote to me and skip people who are already listed.
5. Tell me how many rows you added and how many chats you couldn't read.
Only read in Chatfuel. Don't message anyone and don't change the assistant.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill whatsapp-to-sheet".
```

## Steps

1. Check that WhatsApp and your spreadsheet are connected. Tools: `get_bot`.
2. Read the chats where people wrote to you. Tools: `list_chats`, `get_contact_attributes`.
3. Show three sample rows. Wait for the user’s yes.
4. Add the rows in your spreadsheet.

## What the user gets

Three sample rows from your own chats before anything is written, then the new rows in your sheet and a count of what was added.

## What it changes

Nothing in Chatfuel. New rows in your spreadsheet, after your yes.

## Limits

- Rows are added when you run it, not as messages arrive.
- It reads contacts one at a time, so start with one week.
- On WhatsApp the phone number is always there. An email is there only if the person gave it.
