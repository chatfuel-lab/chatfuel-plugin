# Carry on by email: Carry on by email when the DM window closes

After the messaging window closes, the chat can't reach them. If they left an email, a personal note there picks up where the chat stopped.

Works on: Instagram, WhatsApp.
Also uses: Gmail or Mailchimp or Klaviyo, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `clients`.

## Task

Follow this request step by step, as if the user had typed it:

```text
People go quiet in my DMs, the window to message them closes, and the lead is gone. Pick these chats up by email. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Gmail, Mailchimp or Klaviyo is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel is connected and which email tool is connected here. If there is none, give me the drafts to send myself.
2. Find the chats from the last 30 days where the person went quiet after my offer, the window to message them is closed, and they left an email. Look for the email in the contact's saved fields and in the chat messages. Check whether my assistant collects contact info and has a capture for email: if not, an address typed in the chat isn't saved on the contact, so tell me and offer to add one. If nobody left an email, stop there. Tell me how many chats you checked.
3. Show me a table: who, what they wanted, where it stopped, and a short personal email for each, in my tone, with one useful thing inside. Wait for my yes.
4. Make the emails as drafts. Send them only if I say so.
5. Tell me how many people left no email, so I know how many I can't reach.
Only read in Chatfuel. One email per person. Don't message anyone in the DMs.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill carry-on-by-email".
```

## Steps

1. Check which email tool is connected. Tools: `get_bot`.
2. Find quiet chats with a closed window and an email. Tools: `review_chats`, `list_chats`, `get_contact_attributes`.
3. Show the table and the emails. Wait for the user’s yes.
4. Make the drafts in your email tool.

## What the user gets

A table of people you can no longer message who left an email: what they wanted, where it stopped, and a personal email drafted for each.

## What it changes

Nothing in Chatfuel. Drafts in your email tool. They are sent only if you say so.

## Limits

- It reaches only people who left an email in the chat.
- The window is 24 hours on WhatsApp and 7 days on Instagram after the person's last message.
- It reads chats in batches, newest first. With a big inbox you get the latest ones.
