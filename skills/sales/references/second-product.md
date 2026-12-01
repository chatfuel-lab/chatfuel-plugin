# Second product: Suggest a second product after the first one

The easiest second sale is right after the first. One matching item, one line on why, offered once and never pushed after a no.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
People buy one thing from me in DMs and I never offer a second. Make my Chatfuel assistant suggest one matching item. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read my products and the instructions the assistant already has. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: which products go together, a one-line reason for each pair, and when not to suggest anything (an upset customer, a returns question).
3. Show me the pairs and the exact instruction. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "I will take the linen shirt", "no thanks, just the shirt", "where is my previous order?". Show me the replies.
5. Tell me what to look at in my chats after a week.
One suggestion per chat. It never pushes after a no. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill second-product".
```

## Steps

1. Read your products and the AI's instructions. Tools: `list_catalog_items`, `get_knowledge_base`.
2. Show the pairs and the exact instruction. Wait for the user’s yes.
3. Save the pairs and the rule. Tools: `create_catalog_item`, `set_instructions`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

Your product pairs and the instruction, then three test replies: a purchase, a no thanks and an order question where it suggests nothing.

## What it changes

One instruction for your AI and any missing products, after your yes.

## Limits

- Your products are entered by hand and are not synced with your store. Stock is not tracked.
