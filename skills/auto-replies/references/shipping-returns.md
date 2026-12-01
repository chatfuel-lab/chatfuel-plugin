# Shipping and returns: Answer shipping and returns questions in your DMs

“How long is delivery?” and “can I return it?” fill your inbox. The assistant answers from your rules and sends damaged orders and odd cases to you.

Works on: Instagram, WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
Shoppers ask me the same things about shipping and returns all day. Make my Chatfuel assistant answer them from my rules. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows: answers, products and instructions. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: shipping times and costs, the return policy, which countries I ship to, and which questions must come to me.
3. Show me the answers shoppers will get. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "how long does delivery take?", "can I return it if it doesn't fit?", "my order arrived damaged". Show me the replies.
5. Tell me what to look at in my inbox tomorrow.
When it doesn't know, it says so and passes the chat to me. It never makes up delivery dates. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill shipping-returns".
```

## Steps

1. Read what the AI knows: answers, products, instructions. Tools: `get_knowledge_base`, `list_catalog_items`.
2. Show the answers shoppers will get. Wait for the user’s yes.
3. Save the answers and when the chat comes to you. Tools: `add_faq`, `set_instructions`, `configure_handoff`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

Three test replies: delivery time, a return that doesn't fit and a damaged order that goes to you.

## What it changes

Your shipping and returns answers, one instruction and one hand-over rule, after your yes.

## Limits

- It doesn't track orders. “Where is my order?” goes to you or to your shop's tracking page.
- The answers are written by the AI from your rules, so wording varies. They need an active plan.
