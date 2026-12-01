# Restaurant questions: Answer hours, menu and delivery questions on WhatsApp

“Are you open?” and “do you deliver here?” during a busy service. The assistant answers from your hours and menu, and leaves tables and orders to you.

Works on: WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
Guests ask me about hours, the menu and delivery all day on WhatsApp. Make my Chatfuel assistant answer them. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows: my business info, my menu and my opening hours. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: opening hours with holidays, dishes with prices, the delivery area and fee, and how guests reserve a table.
3. Show me the answers guests will get. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "are you open now?", "any vegetarian options?", "do you deliver to the airport?". Show me the replies.
5. Tell me what to look at in my inbox tomorrow.
It never confirms a table or an order by itself. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill restaurant-questions".
```

## Steps

1. Read your business info, menu and hours. Tools: `get_knowledge_base`, `list_catalog_items`.
2. Show the answers guests will get. Wait for the user’s yes.
3. Save your hours, dishes and answers. Tools: `set_business_hours`, `create_catalog_item`, `add_faq`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

Your hours, dishes and answers saved, and three test replies: “are you open now?”, a vegetarian question and a delivery address outside your area.

## What it changes

Your hours, dishes with prices and answers about delivery, after your yes.

## Limits

- It never confirms a table or an order by itself. Those go to you.
- Holiday hours have to be given to it. It doesn't look them up.
- The answers are written by the AI from your menu, so wording varies. They need an active plan.
