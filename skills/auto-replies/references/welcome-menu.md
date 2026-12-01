# Welcome menu: Greet first-time DMs with a short menu

“Hi” is the hardest message to answer well. A short menu shows people what you can help with, and they reply with one word.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
My DMs fill up with the same first questions. Make my Chatfuel assistant greet new people with a short menu. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows and how it is told to talk. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the four topics to offer, the answer or link behind each, my tone in two words, and when to bring me in.
3. Show me the welcome with each option as one word people reply with, like PRICES or BOOK. Numbers get lost when the list is sent, so don't use them. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "hi", "BOOK", "where is my parcel?". Show me the replies. A test chat starts fresh with every message, so tell me how to try the whole menu from a second account.
5. Tell me what to look at in my inbox tomorrow.
Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill welcome-menu".
```

## Steps

1. Read what the AI knows and how it's told to talk. Tools: `get_knowledge_base`, `get_automation`.
2. Show the welcome with a menu of reply words. Wait for the user’s yes.
3. Save the welcome and the answer behind each option. Tools: `set_instructions`, `add_faq`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

The welcome with four reply words and three test replies: “hi”, “BOOK” and a parcel question that goes to you.

## What it changes

One instruction for your AI and the answers behind the menu, after your yes.

## Limits

- The assistant writes the welcome itself each time, so the wording varies.
