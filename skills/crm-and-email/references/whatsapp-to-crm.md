# WhatsApp to your CRM: Add new WhatsApp enquiries to your CRM

Enquiries that stay in WhatsApp never get followed up. Each new person becomes a CRM contact with their first question as a note, and existing contacts are skipped.

Works on: WhatsApp.
Also uses: HubSpot or Pipedrive, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
New enquiries sit in WhatsApp and never reach my CRM. Read my recent Chatfuel chats and add the new people to my CRM. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If HubSpot or Pipedrive is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my WhatsApp number connected or not.
No workspace, bot or connected WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my WhatsApp number. This works once chats come in.

1. Check that WhatsApp is connected in Chatfuel and that my CRM is connected here. If there is no CRM, say you'll give me a list to paste.
2. Ask me only: which CRM and pipeline, the fields to fill (name, phone, first message, date) and the time range.
3. Show me three sample contacts from my recent chats. Wait for my yes.
4. Add the people who wrote to me and skip those who are already in the CRM.
5. Tell me how many you added and how many chats you couldn't read.
Only read in Chatfuel. Don't message anyone and don't change the assistant.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill whatsapp-to-crm".
```

## Steps

1. Check that WhatsApp and your CRM are connected. Tools: `get_bot`.
2. Read the chats where people wrote to you. Tools: `list_chats`, `get_contact_attributes`.
3. Show three sample contacts. Wait for the user’s yes.
4. Add the new contacts in your CRM.

## What the user gets

Three sample contacts from your own chats before anything is written, then the new contacts in your CRM and a count of what was added.

## What it changes

Nothing in Chatfuel. New contacts in your CRM, after your yes.

## Limits

- It runs when you ask, not as chats start.
- People are looked up by phone or email. Someone saved under another number is added again.
- It reads contacts one at a time, so start with one week.
