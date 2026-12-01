# WhatsApp welcome: Reply at once on WhatsApp and offer a booking

The first reply decides if they wait or go elsewhere. A greeting with three clear options comes at once, and booking happens in the same chat.

Works on: WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
New people write to me on WhatsApp and wait hours for the first reply. Make my Chatfuel assistant greet them and offer a booking. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me the services, staff, working hours and booking rules that are already set up. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: my services with price and length, my working hours, how far ahead people can book, and what the greeting should say.
3. Show me the greeting with each option as one word people reply with, like BOOK, PRICES or WHERE, not numbers, and the booking steps. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "hello", "do you have a slot on Friday afternoon?", "I need to cancel my appointment". Show me the replies. A test chat starts fresh with every message, so tell me how to walk a whole booking from a second account.
5. Tell me what you couldn't set up, and where I turn on the confirmation and the reminders myself.
It never confirms a time that is taken. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill whatsapp-welcome".
```

## Steps

1. Read your services, staff, hours and booking rules. Tools: `list_specialists`, `list_catalog_items`, `get_bot`.
2. Show the greeting and the booking steps. Wait for the user’s yes.
3. Save the greeting, services and booking rules. Tools: `set_instructions`, `setup_booking`, `configure_booking_rules`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

The greeting with its options and three test replies: “hello”, a Friday afternoon slot and a cancellation.

## What it changes

The greeting as an instruction for your AI, your services and booking rules, after your yes.

## Limits

- You turn on the confirmation and the reminders before a visit in Chatfuel yourself.
- Options are words in the text, not buttons.
- It never confirms a time that is taken.
