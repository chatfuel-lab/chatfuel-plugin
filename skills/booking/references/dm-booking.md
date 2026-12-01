# Bookings in DMs: Take bookings in your Instagram DMs

Someone asks for Thursday morning and you answer in the evening, too late. The assistant offers free times and books the slot while they're still there.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
People ask me for a slot in my DMs and I answer when the day is already gone. Set up my Chatfuel assistant to book appointments for me. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me what services, staff and working hours are already set up. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: services with length and price, my working days and hours, how much notice I need, and whether the assistant books on its own, books and waits for my approval, or only takes requests.
3. Show me the schedule in a short table and the messages people will get. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "can you come Thursday morning?", "how long is a visit?", "I need to cancel". Show me the replies.
5. Tell me what you couldn't set up, and where I turn on the confirmation and the reminders myself.
It never confirms a time that is taken. Don't message anyone and don't delete anything.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill dm-booking".
```

## Steps

1. Read the services, staff and hours you already have. Tools: `get_bot`, `list_specialists`, `list_catalog_items`.
2. Show the schedule as a table and the messages people get. Wait for the user’s yes.
3. Save services, hours and booking rules. Tools: `setup_booking`, `set_business_hours`, `configure_booking_rules`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

Your services and hours saved, and three test replies: a booking request, a question about length and a cancellation.

## What it changes

Your services, hours and booking rules, after your yes.

## Limits

- Free times come from your schedule in Chatfuel, not from Calendly or another calendar.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Quotes for home services: Quote your packages and offer a free time

They ask the price, answer one question about the home and get the package and a time.

```text
People ask me for a cleaning quote in DMs and wait until the evening for it. Set up my Chatfuel assistant to quote my packages and offer a time. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me what services and working hours are already set up, and what the assistant knows about my prices. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: my packages with prices, the question that decides the package (like the number of rooms), the areas I cover, and my working days.
3. Show me the question, the quote people will get and the times they'll be offered. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "how much for a 2-bedroom flat?", "do you come to the north side?", "can you come this Saturday?". Show me the replies.
5. Tell me what you couldn't set up, and where I turn on the confirmation and the reminders myself.
It never quotes outside my packages. Unusual jobs come to me. Don't message anyone and don't delete anything.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill cleaning-quotes".
```

- The area check is an answer from your notes, not a map lookup.
