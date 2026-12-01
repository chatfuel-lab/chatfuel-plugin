# Your voice: Teaches your bot to write the way you write

Your AI learns your voice from the replies you already typed yourself in live chat. You see what it noticed before anything changes.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
Make my bot sound like me, not like a help desk. Read my own live-chat replies in Chatfuel from the last week, show me how I write, and draft one instruction that makes the AI answer in my voice. Test it with a real question. Do not change anything without my yes.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill your-voice".
```

## Steps

1. Read your own replies. Tools: `get_chat`.
2. Show how you write. Wait for the user’s yes.
3. Teach the bot your voice. Tools: `configure_incoming_messages`.
4. Test a reply. Tools: `test_reply`.

## What the user gets

A short description of how you write, with your own examples, and one instruction for the AI. Then a test reply to a real question, before and after.

## What it changes

One instruction for how the AI writes, after your yes.

## Limits

- It reads the replies you sent through Chatfuel's live chat.
- It changes how the AI writes, not what it knows. Prices and links come from your knowledge base.
- A week of replies is usually enough. With a handful, the result is thin.
