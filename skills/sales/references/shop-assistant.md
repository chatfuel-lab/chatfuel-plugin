# Shop assistant: Set up a shop assistant for your store

“What should I buy?” deserves a real answer. The assistant asks who it's for and the budget, then suggests items from your own products.

Works on: Instagram, WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
People ask me what to buy and I answer each one by hand. Turn my Chatfuel assistant into a shop assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read my products, my business info and the instructions the assistant already has. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: my best sellers and who buys them, the two questions to ask before recommending, what to do with sold-out items, and what it must never promise.
3. Show me the new instructions and the products you'd add. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "I need a gift under 50 dollars", "do you have this in blue?", "what is the difference between these two?". Show me the replies.
5. Tell me what to look at in my chats after a week.
It never invents a product or a price. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill shop-assistant".
```

## Steps

1. Read your products, business info and instructions. Tools: `list_catalog_items`, `get_knowledge_base`.
2. Show the new instructions and products to add. Wait for the user’s yes.
3. Save the products and how it recommends. Tools: `create_catalog_item`, `set_instructions`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

Three test replies: a gift under $50, a color question and a comparison of two items, all from your products.

## What it changes

One instruction for your AI and any missing products, after your yes.

## Limits

- Your products are entered in the chat and are not synced with your store. It can't take payment.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Size and returns: Send the size chart or the return steps for one word

They comment or DM SIZE, RETURNS or NEW and get the right answer.

```text
Shoppers ask about sizes and returns under every product post. Make Chatfuel answer SIZE, RETURNS and NEW with the right message. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and what the assistant knows about sizes and returns. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: my size chart, the return steps, the new arrivals link, and the posts these words work on.
3. Show me a table: the word, the reply under the comment and the DM. Each word is its own rule. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set them up for the posts I picked. Try three messages in a test chat, one at a time: "SIZE", "what if it doesn't fit?", "NEW". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
It never approves a return by itself. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill size-returns-words".
```

- Under posts each word is its own rule. In DMs the assistant reads the word from your instructions.

### Back in stock: Collect contacts for when an item is back

They ask for a sold-out item and leave a name and a contact. You write to them first.

```text
My best items sell out and I forget who asked for them. Make my Chatfuel assistant take a name and a contact for sold-out items. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read my products and which details the assistant already saves. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: which items are sold out and when they might return, what to save (name, phone or email, the item), and what it says about timing.
3. Show me the message people get and what is saved on the contact. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "is the green jacket back?", "yes, note me down: Ana, ana@example.com", "when exactly will it arrive?". Show me the replies.
5. Tell me how I get the list when the item is back.
Never promise a restock date I didn't give you. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill back-in-stock".
```

- Nothing goes out by itself when stock returns. You read the list and write to people yourself.
