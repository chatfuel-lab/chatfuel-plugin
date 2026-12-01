# Quiz to consultation: Run a quiz in DMs and book the paid consultation

A few questions make people curious about their result. The result makes the consultation feel like the obvious next step.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `booking`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Set up a short quiz in my Instagram DMs with Chatfuel that ends with an offer to book my paid consultation.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Check the bot is able to reply, and what it already knows and offers.
2. Ask me for: 3 or 4 quiz questions, the results people can get, the consultation (name, length, price), my working hours, and my payment link if I take payment up front.
3. Show me everything before saving: the instruction that makes the AI ask the questions one at a time and give a result, the answers it saves about each person, the consultation as a bookable service with my hours, and the word that starts the quiz.
4. After my yes, save it and test the AI's answers to three sample messages: the word that starts the quiz, an answer to a question, and a request for a time. A test chat takes one message at a time, so tell me how to walk the whole quiz from a second account.
Be clear about the limits: this quiz is led by the AI, not a fixed flow with buttons, so wording can vary; there is no reminder before the consultation yet; Chatfuel does not know who paid. Do not change anything without my yes.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill quiz-to-call".
```

## Steps

1. Check your bot and what it already offers. Tools: `diagnose_bot`, `get_knowledge_base`.
2. Show the quiz instruction, what gets saved, and the consultation with your hours. Wait for the user’s yes.
3. Save the quiz as an AI instruction. Tools: `set_instructions`.
4. Save the answers on each contact. Tools: `configure_contact_collection`.
5. Make the consultation bookable. Tools: `setup_booking`.
6. Test the answers to three messages. Tools: `test_reply`.
7. Walk the whole quiz from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Test answers to three sample messages. Then you walk the whole quiz yourself from a second account.

## What it changes

One AI instruction, the saved answers, and one bookable consultation, after your yes.

## Limits

- A fixed quiz with buttons and branches. Those are Flows, built only in the Chatfuel dashboard. This quiz is led by the AI, so wording can vary.
- A reminder before the consultation.
- Chatfuel does not know who paid.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Quiz results: Reply to people who send you their quiz result

They DM their result, get advice that fits it and an invite to a call.

```text
People take my quiz and then nothing happens. Make my Chatfuel assistant answer each result and invite them to a call. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows and how it is told to talk. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the result types and two lines of advice for each, the word people send to start, and my booking link.
3. Show me the reply for each result and when the booking link is sent. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "I got The Builder", "what does my result mean?", "how do I book?". Show me the replies.
5. Give me the line to put at the end of my quiz, and what to check tomorrow.
Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill quiz-result-replies".
```

- Results don't arrive by themselves. The person tells the assistant what they got.
