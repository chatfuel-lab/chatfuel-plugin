# Facebook page messages: Answer your Facebook page messages

Messages that arrive at night wait until morning, and some people don't. Hours, services and prices get an answer at once, special requests wait for you.

Works on: Messenger.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
My Facebook page gets messages at night and they sit there until morning. Make my Chatfuel assistant answer them. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Facebook page connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Facebook page is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me whether my Facebook page is connected and what the assistant already knows about my business. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: opening hours, services with prices, the address, and which requests must wait for me (dates, custom quotes).
3. Show me the answers people will get and what it says when a request waits for me. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "are you open tomorrow?", "how much is a family photo session?", "can you do 14 June?". Show me the replies.
5. Tell me what to look at in my inbox tomorrow.
It never confirms a date or a custom price by itself. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill messenger-replies".
```

## Steps

1. Check your Facebook page and what the AI knows. Tools: `get_bot`, `get_knowledge_base`.
2. Show the answers and what it says when a request waits. Wait for the user’s yes.
3. Save your hours, services and when the chat comes to you. Tools: `set_business_hours`, `add_faq`, `configure_handoff`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

Your hours, services and prices saved, and three test replies: “are you open tomorrow?”, a price question and a date request that waits for you.

## What it changes

Your hours, answers and one hand-over rule, after your yes.

## Limits

- Chats that wait for you are seen inside Chatfuel. Nobody gets an alert.
