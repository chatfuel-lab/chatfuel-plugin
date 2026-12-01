# Email the freebie: Email your freebie to everyone who left an address in DMs

They got the link in the chat, and the chat gets buried. The freebie also lands in their inbox, where your next email will find them.

Works on: Instagram, WhatsApp.
Also uses: Gmail or Mailchimp or Kit, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `clients`.

## Task

Follow this request step by step, as if the user had typed it:

```text
People leave their email in my DMs to get my freebie, and then nothing arrives in their inbox. Send it by email. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Gmail, Mailchimp or Kit is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel is connected and which email tool is connected here (Gmail, Mailchimp, Kit or another). If there is none, write the email and give me the list to send myself.
2. Ask me only: the freebie and its link, the name the email comes from and the time range.
3. Find the people who wrote to me and left an email for it. Look for the email in the contact's saved fields and in the chat messages. Check whether my assistant collects contact info and has a capture for email: if not, an address typed in the chat isn't saved on the contact, so tell me and offer to add one. If nobody left an email, stop there. Show me the count, three sample rows and the email in my tone, with one line on why they get it. Wait for my yes.
4. Send it to each person once. If my tool can only make drafts, make the drafts and tell me.
5. Tell me how many went out, how many addresses looked wrong and how many chats had no email.
Only read in Chatfuel. Email only people who asked for this freebie. Don't message anyone in the DMs.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill email-the-freebie".
```

## Steps

1. Check which email tool is connected. Tools: `get_bot`.
2. Find who left an email for the freebie. Tools: `list_chats`, `get_contact_attributes`.
3. Show the count, three sample rows and the email. Wait for the user’s yes.
4. Send the email or make drafts.

## What the user gets

The count, three sample rows and the email itself for your yes. Then the freebie sent, or drafts made, and a count of what went out.

## What it changes

Nothing in Chatfuel. Emails go out from your email tool, after your yes.

## Limits

- It runs when you ask. Someone who leaves an email tonight gets it on your next run.
- For more than a few dozen people use an email tool, not Gmail.
- It reads contacts one at a time, so start with one week.
