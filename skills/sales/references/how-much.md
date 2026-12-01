# How much: Answer “how much?” and send the link to pay

“How much?” is a buying question. The assistant answers it, handles the doubt that usually follows and sends the link while they still want it.

Works on: Instagram, WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `knowledge-base`.

## Task

Follow this request step by step, as if the user had typed it:

```text
People ask me the price and then disappear. Set up my Chatfuel assistant to answer price questions and send my payment link. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows about what I sell. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: what I sell and who it's for, the price, the link to pay, and the two doubts I hear most.
3. Write the answer to "how much?", the replies to those two doubts, the message with the link, and what the reminders should say when people go quiet. Reminders are on or off for all my DMs, so ask me before you turn them on. Show me everything once and wait for my yes.
4. Save it. Try three messages in a test chat: "how much?", "that's expensive", "ok, how do I pay?".
5. Remind me that you can't see who paid, and tell me where I should check.
Never make up discounts, deadlines or guarantees. Don't message anyone.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill how-much".
```

## Steps

1. Read what the AI knows about what you sell. Tools: `get_knowledge_base`.
2. Show the price answer, the replies to two doubts, the payment message and the reminders. Wait for the user’s yes.
3. Save the answers. Tools: `add_faq`, `set_instructions`.
4. Turn on reminders if you want them. Tools: `configure_follow_ups`. Wait for the user’s yes.
5. Test three messages. Tools: `test_reply`.

## What the user gets

Three test replies: to "how much?", to "that's expensive" and to "ok, how do I pay?".

## What it changes

Your price answers and one instruction for your AI, after your yes. Reminders only if you say so.

## Limits

- Chatfuel does not know who paid. You check that in your payment tool.
- Reminders are on or off for all your DMs in that channel. Chatfuel picks how many go out and when.
- The answers are written by the AI from what you saved, so wording varies. They need an active plan.
