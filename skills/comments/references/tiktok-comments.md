# TikTok comments: Turn TikTok comments into DMs

TikTok doesn't let a comment open a DM. The reply invites people to write to you, and the assistant answers the moment they do.

Works on: TikTok.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
People comment on my TikToks and I can't send them anything. Make Chatfuel reply under the comment and answer when they message me. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my TikTok account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My TikTok account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me whether TikTok is connected, and what already replies to comments and messages there. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the words to react to (like INFO), the reply under the comment, the link or gift to send in the chat, and what to say first when they write.
3. Write the reply under the comment that invites people to message me, and the first answer they get in the chat. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up. Try two messages in a test chat, one at a time: "INFO", "is it free?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line to say in my video and what to check tomorrow.
Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill tiktok-comments".
```

## Steps

1. Check TikTok is connected and what replies there now. Tools: `get_bot`, `get_comment_automations`.
2. Show the reply under the comment and the first answer. Wait for the user’s yes.
3. Turn on comment replies and TikTok messages. Tools: `setup_comment_replies`, `set_automation_enabled`.
4. Test two messages. Tools: `test_reply`.
5. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

The comment reply that invites people to write, the first answer in the chat, two test replies and a live test.

## What it changes

One comment reply for your TikTok videos and AI answers to TikTok messages, after your yes.

## Limits

- On TikTok a comment can't open a DM. The reply invites people to write first, and one rule covers all your videos.
