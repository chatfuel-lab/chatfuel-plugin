# Pass to a person: Pass tough chats to a person

An angry customer shouldn't get another cheerful AI reply. You decide which chats need a person, and the assistant says so and steps back.

Works on: Instagram, WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
Some chats need a person, and my assistant keeps answering them. Set up when my Chatfuel assistant passes a chat to my team. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Look at my channels, the rules for passing chats that I already have, and who is on my team.
2. Ask me only: which situations need a person (refunds, complaints, custom quotes), who takes them, and what the assistant says when it passes the chat.
3. Show me the rules in plain words and the exact message customers will see. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: an angry complaint, a refund request, and a normal price question it should still answer. Show me the replies.
5. Tell me where my team sees the chats that were passed to them.
Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill pass-to-teammate".
```

## Steps

1. Read your channels, hand-over rules and team. Tools: `get_bot`, `get_automation`, `list_team_members`.
2. Show the rules and the message customers see. Wait for the user’s yes.
3. Save when the chat goes to a person. Tools: `configure_handoff`, `set_instructions`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

Your hand-over rules in plain words and three test replies: a complaint and a refund that go to a person, and a price question the assistant still answers.

## What it changes

When the assistant passes a chat and what it says, after your yes.

## Limits

- Your team sees passed chats inside Chatfuel. Alerts to Slack or email are not set up from here.
