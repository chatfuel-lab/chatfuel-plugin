# Write again: Write again when people stop replying

People go quiet for a hundred reasons, and most still want what they asked about. A second message with something useful brings many of them back.

Works on: Instagram, WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `setup`.

## Task

Follow this request step by step, as if the user had typed it:

```text
People answer my first message and then go quiet. Turn on reminders in Chatfuel. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Look at a few recent chats that went quiet and tell me where people stop.
2. Tell me how reminders work in Chatfuel: how many it sends and when. Ask me only what useful thing I can offer the second time (an answer, an example, a free slot).
3. Write what the reminders should say. Each one has to give the person something. No "checking in" messages. Reminders are on or off for a whole channel, so tell me which chats this will touch. Show me the text and wait for my yes.
4. Save it and show me the final settings.
5. Tell me what to check in a week.
Don't message anyone now.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill write-again".
```

## Steps

1. Read chats that went quiet. Tools: `list_chats`, `get_chat`.
2. Explain how reminders work and which chats they touch. Tools: `get_automation`, `get_automation_policy`.
3. Show what the reminders say. Wait for the user’s yes.
4. Turn reminders on and read the settings back. Tools: `configure_follow_ups`, `get_automation`.

## What the user gets

Reminders turned on for one channel, with the text they follow and the list of chats they touch.

## What it changes

Turns reminders on for one channel and saves what they say, after your yes.

## Limits

- Chatfuel picks how many reminders go out and when. You only write what they say.
- Reminders are on or off for a whole channel, not for one post or one offer.
- It reaches only people who replied at least once.
