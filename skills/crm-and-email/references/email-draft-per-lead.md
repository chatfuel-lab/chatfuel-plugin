# Email draft per lead: Draft a personal email for every warm enquiry

A good follow-up picks up the person's own question. Each warm enquiry gets a short draft in your Gmail, and you decide what goes out.

Works on: Instagram, WhatsApp.
Also uses: Gmail, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `clients`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Good enquiries come in through DMs and I never get to write them a proper follow-up. Draft the emails for me. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Gmail is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel and Gmail are both connected here. If Gmail isn't, give me the texts to copy.
2. Ask me only: what counts as a warm enquiry for me, and the time range (suggest the last 7 days).
3. Find the chats that fit and where the person left an email. Look for the email in the contact's saved fields and in the chat messages. Check whether my assistant collects contact info and has a capture for email: if not, an address typed in the chat isn't saved on the contact, so tell me and offer to add one. If nobody left an email, stop there. Show me the list: who, what they asked and where it stopped. Wait for my yes.
4. Make one draft per person in Gmail: short, in my tone, picking up their own question, with one clear next step. Drafts only.
5. Tell me how many drafts you made and how many warm people left no email.
Only read in Chatfuel. Don't send any email and don't message anyone.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill email-draft-per-lead".
```

## Steps

1. Check that Chatfuel and Gmail are connected. Tools: `get_bot`.
2. Find warm enquiries that left an email. Tools: `list_chats`, `get_chat`, `get_contact_attributes`.
3. Show the list. Wait for the user’s yes.
4. Make one Gmail draft per person.

## What the user gets

The list of warm enquiries for your yes: who, what they asked and where it stopped. Then one Gmail draft per person, and how many left no email.

## What it changes

Nothing in Chatfuel. Drafts in your Gmail. Nothing is sent.

## Limits

- It works only for people who left an email in the chat.
- It makes drafts. You send them yourself.
- It reads contacts one at a time, so start with one week.
