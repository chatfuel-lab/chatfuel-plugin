# Every comment answered: Reply to every comment, weekends included

Comments that sit unanswered over a weekend are people you lose. Every comment gets a public reply and a DM, with your keyword replies still first.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `channels`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Make my Chatfuel bot reply to every comment under my Instagram posts, every day of the week: a short public reply and one DM to the commenter.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Check the bot is able to reply (switches, plan, credits, business hours or a reply schedule that could mute it on weekends) and what already replies to comments.
2. Ask me: AI-written replies or one exact text, and anything the replies must always do.
3. Show me the setup before saving: the public reply, the DM, what this turns on, and which existing keyword replies stay first.
4. After my yes, turn it on, then tell me to leave a test comment and check that both replies arrive.
5. Finish with a checklist of what is still not covered, such as ad comments or anything switched off.
You can't read the comments themselves through Chatfuel yet, so say so instead of guessing which old comments were missed. Do not change anything without my yes.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill reply-every-comment".
```

## Steps

1. Check your bot is able to reply, weekends too. Tools: `diagnose_bot`, `get_bot`.
2. Check what replies to comments now. Tools: `get_comment_automations`.
3. Show the public reply, the DM and what gets turned on. Wait for the user’s yes.
4. Turn it on for every post. Tools: `setup_comment_replies`.
5. Leave a test comment. The user’s turn: wait until they say it is done.
6. List what is still not covered.

## What the user gets

A live test: you leave a comment and get a public reply and a DM within a minute. Plus a checklist of what is still not covered.

## What it changes

Turns on replies to all comments, after your yes. Existing keyword replies stay first.

## Limits

- Reading the comments under your posts. The run can't tell you which old comments were missed.
- Sounding "like a person" is not something we have measured. You approve the reply style before it goes on.
