# Before each call: See what each person wrote in DMs before your call

You don't remember every chat, and they expect you to. Each of tomorrow's calls gets five lines from the person's chat with you, and a question to open with.

Works on: Instagram, WhatsApp.
Also uses: Calendly or Google Calendar, through its own connector in this conversation.
It only reads the account and changes nothing.
Before you start, read `get_playbook` with the domain `clients`.

## Task

Follow this request step by step, as if the user had typed it:

```text
I get on calls without remembering what the person wrote to me in DMs. Brief me before each call. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Calendly or Google Calendar is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel is connected and that Calendly or Google Calendar is connected here.
2. Read my calls for tomorrow: the time, the person's name and anything they filled in when they booked. Ask for one day, don't list my whole calendar.
3. Find each person in my Chatfuel chats by name, or by phone if you have it. Chats can't be searched by email. Say plainly when you're not sure it's the same person.
4. For each call give me five lines: who they are, what they asked, what I offered, what they doubted, and one question to open with.
5. Tell me who you couldn't find in the chats.
Only read, in both places. Don't message anyone and don't change any booking.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill before-each-call".
```

## Steps

1. Check that Chatfuel and your calendar are connected. Tools: `get_bot`.
2. Read tomorrow's calls: time, name, what they filled in.
3. Find each person's chat and sum it up in five lines. Tools: `list_chats`, `get_chat`.
4. Show the briefs.

## What the user gets

For each of tomorrow's calls, five lines from the person's own chat with you: who they are, what they asked, what you offered, their doubt and a question to open with.

## What it changes

Nothing. It only reads.

## Limits

- People are matched by name or phone. Chats can't be searched by email, so a common name may match the wrong chat.
- It runs when you ask. Nothing happens by itself.
- Photos and voice notes come through without their content.
