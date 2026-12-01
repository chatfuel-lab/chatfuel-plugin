# Webinar sign-up: Sign people up for your webinar in DMs

A comment is the easiest yes. The DM brings the date in their time zone and the link, and answers the usual questions about the event.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I'm hosting a webinar and I want everyone who comments to get the sign-up link. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the event name, date, time and time zone, the time zones my audience is in, the sign-up link, the post and the word to comment, and whether it's free or paid.
3. Write the reply under the comment, one DM with the date, time and link, and short answers about the event. Write the time out in each of my audience's time zones, so the assistant never converts it itself. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: the word, a question about time zones, a question about a recording. The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Never promise a recording or a price I didn't give you. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill webinar-signup".
```

## Steps

1. List your posts and what replies there now. Tools: `list_posts`, `get_comment_automations`.
2. Show the reply, the DM and the answers about the event. Wait for the user’s yes.
3. Turn it on for that post only. Tools: `setup_comment_replies`, `add_faq`.
4. Test three messages. Tools: `test_reply`.
5. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Three test replies: to the word, to a time zone question and to a question about a recording. Then a live test with a real comment.

## What it changes

One comment reply on one post and short answers about your event, after your yes.

## Limits

- It can't confirm who signed up, and it can't write to the sign-ups again on the day of the event.
