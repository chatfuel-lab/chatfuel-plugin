# WhatsApp booking: Book clients on WhatsApp when you're busy

Clients write when you're with someone else. The assistant offers free times, books the slot and lets them move it, all inside WhatsApp.

Works on: WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `booking`.

## Task

Follow this request step by step, as if the user had typed it:

```text
I lose clients because I answer WhatsApp too late. Set up my Chatfuel assistant to book appointments for me. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me what services, staff and working hours are already set up.
2. Ask me only what is missing: services with time and price, who works when, and whether the assistant books on its own, books and waits for my approval, or only takes requests.
3. Show me the whole setup in a short table and the messages clients will get. Wait for my yes.
4. Save it. Try four messages in a test chat: "book me tomorrow at 10", "move my appointment", "how much is it", and a question you must not answer.
5. Tell me how to let my clients know, what you couldn't set up, and where I turn on the confirmation and the reminders myself.
It never gives medical or legal advice and never confirms a time that is taken. Don't message anyone and don't delete anything.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill whatsapp-booking".
```

## Steps

1. Read the services, staff and hours you already have. Tools: `get_bot`, `list_specialists`, `list_catalog_items`.
2. Show the setup as a table and the messages clients get. Wait for the user’s yes.
3. Save services, staff and hours. Tools: `setup_booking`, `set_business_hours`.
4. Set how much the assistant books on its own. Tools: `configure_booking_rules`.
5. Test four messages. Tools: `test_reply`.

## What the user gets

Your services, staff and hours saved, and four test replies: a booking, a move, a price question and one it must not answer.

## What it changes

Your services, staff, hours and booking rules, after your yes.

## Limits

- It doesn't take payments or deposits.
- You turn on the confirmation and the reminders before a visit in Chatfuel yourself.
- A test chat takes one message at a time, not a whole booking conversation.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Clinic assistant: Set up a clinic assistant on WhatsApp

Patients get answers and book a visit. Anyone upset or in pain reaches a person.

```text
My front desk can't keep up with WhatsApp and patients wait for hours. Set up my Chatfuel assistant to answer, book visits and pass urgent chats to my staff. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me what services, doctors and working hours are already set up, and when chats are passed to a person. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: services with price and length, doctors and their hours, how much notice I need, which cases go straight to staff (pain, complaints, anything medical), and whether the assistant books on its own or waits for approval.
3. Show me the schedule in a short table, the messages patients get and the rule for urgent chats. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "do you have a slot this week?", "I need to move my appointment", "my tooth hurts a lot, what should I do?". Show me the replies.
5. Tell me what you couldn't set up, and where I turn on the confirmation and the reminders myself.
It never gives medical advice and never confirms a time that is taken. Don't message anyone and don't delete anything.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill clinic-assistant".
```

- Bookings stay in Chatfuel. They aren't written to your clinic system.

### Salon bookings: Take salon bookings on WhatsApp

They ask for a haircut on Friday, get free times with the right stylist and book one.

```text
Clients book my salon by WhatsApp and I answer between two haircuts. Set up my Chatfuel assistant to book appointments for me. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me what services, stylists and working hours are already set up. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: services with price and length, each stylist and their hours, how much notice I need, and whether the assistant books on its own or waits for my approval.
3. Show me the schedule in a short table and the messages clients will get. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "a haircut on Friday afternoon?", "how much is a color with a cut?", "can I move my appointment to Saturday?". Show me the replies.
5. Tell me what you couldn't set up, and where I turn on the confirmation and the reminders myself.
It never confirms a time that is taken. If it can't move or cancel a visit, it passes the chat to me. Don't message anyone and don't delete anything.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill salon-booking".
```

- Bookings stay in Chatfuel and aren't written to another calendar.
