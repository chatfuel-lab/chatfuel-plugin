# Calendly: who booked: See who got your Calendly link and never booked

You send the booking link and lose track. See who booked and who didn't, and nudge the second list while the chat is still open.

Works on: Instagram, WhatsApp.
Also uses: Calendly, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `clients`.

## Task

Follow this request step by step, as if the user had typed it:

```text
I send my Calendly link in DMs and I never know who actually booked. Compare my Chatfuel chats with my Calendly bookings. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Calendly is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel and Calendly are both connected here. If Calendly isn't, say what you can still do from the chats alone.
2. Ask me only: which event type and the time range (suggest the last 14 days).
3. Find the chats where my booking link was sent. Look each person up in Calendly by email, then by name. Search person by person, don't list every meeting.
4. Show me two lists: who booked, with the date, and who got the link and didn't. For the second list write a short nudge in my tone for the people I can still message.
5. Tell me how many you couldn't match and why. Ask before you send anything, one message at a time.
Only read in Calendly. Don't change or cancel any booking. Don't message anyone without my yes.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill calendly-who-booked".
```

## Steps

1. Check that Chatfuel and Calendly are both connected. Tools: `get_bot`.
2. Find the chats where your booking link went out. Tools: `list_chats`, `get_chat`.
3. Look each person up in Calendly by email, then by name.
4. Show who booked and who did not, with a nudge for the second list. Wait for the user’s yes.
5. Send the nudge to the people you pick. Tools: `send_chat_message`. Wait for the user’s yes.

## What the user gets

Two lists from your own chats: who booked, with the date, and who got the link and did not. Plus a short nudge for the ones you can still message.

## What it changes

Nothing by itself. A nudge goes out only after your yes to that exact text.

## Limits

- People are matched by email or name. Someone who booked with another email shows as not booked.
- Messages go out one at a time, after your yes, and only while the chat is open: 7 days on Instagram, 24 hours on WhatsApp.
- It runs when you ask. Nothing happens by itself when someone books.
