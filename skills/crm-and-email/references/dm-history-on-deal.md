# DM history on the deal: Put the DM history on the deal before a call

Your call starts warm when the deal shows what the person already said. Five lines from the chat land on each deal, and nothing else in the CRM changes.

Works on: Instagram, WhatsApp.
Also uses: HubSpot or Pipedrive, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `clients`.

## Task

Follow this request step by step, as if the user had typed it:

```text
My sales calls start cold because the DM history never reaches the CRM. Put a note on each deal. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If HubSpot or Pipedrive is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel and my CRM are both connected here. If my CRM isn't, give me the notes to paste.
2. Ask me only: which deals or people (a stage, a list or names), and where the note should go.
3. Find each person in my Chatfuel chats by phone or name. Say plainly when you're not sure it's the same person. Show me the notes, five lines each: what they asked, what I offered, what they doubted, what was agreed and the next step. Wait for my yes.
4. Add the notes in the CRM.
5. Tell me who you couldn't find.
Only read in Chatfuel. Don't change stages, owners or amounts in the CRM. Don't message anyone.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill dm-history-on-deal".
```

## Steps

1. Check that Chatfuel and your CRM are connected. Tools: `get_bot`.
2. Find each person's chat and sum it up in five lines. Tools: `list_chats`, `get_chat`.
3. Show the notes before anything changes. Wait for the user’s yes.
4. Add the note on the deal or the person in your CRM.

## What the user gets

For each deal, five lines from the person's chat: what they asked, what you offered, what they doubted, what was agreed and the next step. Then the notes in your CRM.

## What it changes

Nothing in Chatfuel. One note per deal in your CRM, after your yes.

## Limits

- Chats are found by name or phone, not by email.
- It runs when you ask. Nothing happens by itself.
- Photos and voice notes come through without their content.
