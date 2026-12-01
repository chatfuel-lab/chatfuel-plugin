# Challenge in DMs: Run a 5-day challenge in DMs

A challenge keeps people coming back, and sending each task by hand eats your week. Each day's task arrives when they say they finished the last one.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I run challenges, and sending each task by hand eats my week. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and whether reminders are on. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the number of days and each day's task, the word to comment, what proves a day is done, and when to flag someone as engaged.
3. Show me the first DM, each task and what the reminders say. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Reminders are on or off for all my DMs, so ask before you turn them on. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "CHALLENGE", "done with day 1", "I missed yesterday". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill dm-challenge".
```

## Steps

1. List your posts, comment replies and reminders. Tools: `list_posts`, `get_comment_automations`, `get_automation`.
2. Show the first DM, each task and the reminders. Wait for the user’s yes.
3. Turn it on for that post only. Tools: `setup_comment_replies`, `set_instructions`.
4. Turn on reminders if you want them. Tools: `configure_follow_ups`. Wait for the user’s yes.
5. Test three messages. Tools: `test_reply`.
6. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Three test replies: “CHALLENGE”, “done with day 1” and “I missed yesterday”. Then a live test with a real comment.

## What it changes

One comment reply on one post and one instruction with your tasks, after your yes. Reminders only if you say so.

## Limits

- Tasks don't go out by themselves each morning. The next one comes when the person replies.
