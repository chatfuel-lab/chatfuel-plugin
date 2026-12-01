# Reel to calls: Get calls from your Reel

Not every commenter should get your calendar. Two questions in the DM show who fits, and only they get the booking link.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `channels`.

## Task

Follow this request step by step, as if the user had typed it:

```text
I want people who comment on my Reel to book a call with me. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and suggest one. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the word to comment (suggest CALL), my booking link, and one or two questions that show a good fit.
3. Write the reply under the comment, one first DM with those questions (Instagram allows one message until the person answers), the message with the booking link and a kind no for a bad fit. Say what else this changes: whether other comments keep getting replies and whether the assistant starts answering all my DMs. Reminders are on or off for all my DMs, so ask before you turn them on. Show me everything once and wait for my yes.
4. Set it up. Show me the first reply to a good fit, a bad fit and a price question. Tell me how to check the rest with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Never promise results or prices I didn't give you. Don't message anyone.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill reel-to-calls".
```

## Steps

1. List your posts and what replies there now. Tools: `list_posts`, `get_comment_automations`.
2. Show the reply, the DM with your questions, the booking message and the reminders. Wait for the user’s yes.
3. Turn it on for that Reel only. Tools: `create_comment_automation`, `configure_comment_targeting`, `configure_public_reply`, `configure_private_reply`, `set_automation_enabled`, `set_instructions`.
4. Turn on reminders if you want them. Tools: `configure_follow_ups`. Wait for the user’s yes.
5. Test the first reply to three people. Tools: `test_reply`.
6. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

The assistant's first reply to a good fit, a bad fit and a price question. Then a live test: you comment the word from a second account and get the DM with your questions.

## What it changes

One comment reply on one Reel and one instruction for your AI, after your yes. Reminders only if you say so.

## Limits

- If you use an outside calendar link, Chatfuel won't know who booked.
- The reply under the comment can't be tried in a test chat. You check it with a real comment.
- A test chat takes one message at a time, so the run shows first replies, not a whole conversation.
- Reminders are on or off for all your Instagram DMs. Chatfuel picks how many go out and when.
- It can't check that the person follows you before the link goes out.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Booking link for CALL: Send your booking link when someone comments CALL

They comment CALL, answer one question and get the link to book.

```text
I want people who comment CALL under my post to get my booking link. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post, the word to comment (like CALL), my booking link, who the call is for, and one question to ask before the link.
3. Write the reply under the comment, the DM with the question, and the answer that gives the link. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "CALL", "I want help with pricing my offer", "how long is the call?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Never promise a result from the call. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill call-keyword".
```

- With your own booking page, Chatfuel can't see who booked.

### Coaching spots: Fill your coaching spots from one post

They comment APPLY, get the application link and one question. Serious replies come to you.

```text
I have a few client spots open and I want applications from one post. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and when chats are passed to me. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post, the word to comment (like APPLY), my application link, how many spots are open, the one question to ask (like monthly revenue), and which answers should come to me.
3. Write the reply under the comment, the DM with the link and the question, and the rule that passes a chat to me. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "APPLY", "I make about 10k a month", "is there a payment plan?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Never promise a spot. I decide who gets one. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill coaching-spots".
```

- The assistant asks and passes the chat on. It doesn't judge who is a good fit.

### Calls from DMs: Book calls with people who message you

They write, answer two questions and pick a free time for a call.

```text
People message me about my program and I lose them before we get on a call. Set up my Chatfuel assistant to ask two questions and book the call. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me what services, staff and working hours are already set up. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: who I help and the program, the two questions to ask, the call length, my call hours, and whether the assistant books on its own or waits for my approval.
3. Show me the questions, the times people will be offered and the messages they'll get. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "how does your program work?", "I want to lose 10 kilos by summer", "can we talk on Thursday?". Show me the replies.
5. Tell me what you couldn't set up, and where I turn on the confirmation and the reminders myself.
It never confirms a time that is taken. Don't message anyone and don't delete anything.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill dm-calls".
```

- Free times come from your schedule in Chatfuel, not from Calendly or another calendar.

### Treatment promo: Book treatments from your promo post

They comment the word, pick a treatment and get your offer with a free time.

```text
I'm running an offer on a treatment and I want bookings from the post. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, my services and working hours, and what already replies to comments. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post and the word to comment, the treatments with price and length, the offer and its end date, and my working hours.
3. Write the reply under the comment, the DM that asks which treatment, and the message with the offer and free times. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: the word, "how much is the facial with the offer?", "do you have Saturday morning?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption, and tell me where I turn on the booking confirmation myself.
Never promise a medical result. Never state an offer or an end date I didn't give you. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill treatment-promo".
```

- Free times come from your schedule in Chatfuel, not from another calendar.

### Property viewings: Fill property viewings from your listing posts

They comment VIEW, say what they're looking for and pick one of two times.

```text
I post listings and I want viewings booked from the comments. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, my working hours and what already replies to comments. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the listing post and the word to comment (like VIEW), the three questions to ask (to live in or to invest, the area, when they want to move), and my viewing days and times.
3. Write the reply under the comment, the DM with the first question, and how the two times are offered. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "VIEW", "it's for my family, we want to move by June", "is the price negotiable?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Never state a price, a discount or a legal detail I didn't give you. Pass those to me. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill property-viewings".
```

- Free times come from your schedule in Chatfuel, not from another calendar.

### Empty tables: Fill empty tables from one post

They comment TABLE, say how many are coming and get tonight's open times.

```text
My slow evenings stay empty and I want to fill them from a post. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, my opening hours and what already replies to comments. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post and the word to comment (like TABLE), the times that are open tonight, the largest party I take, and how a table is confirmed (by me or by a link).
3. Write the reply under the comment, the DM that asks how many people, and the message with the open times. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "TABLE", "four people at 8", "do you have a kids menu?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
It never confirms a table by itself unless I say so. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill restaurant-tables".
```

- Open tables aren't read from your booking system. You tell the assistant which times are open.

### Demo, then a call: Send your demo video, then offer a call

They comment DEMO, get the video and one question. Good fits get your calendar link.

```text
I sell software and I want people to watch the demo before we talk. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post and the word to comment (like DEMO), the demo link, the one question to ask (like team size), who is a good fit, and my calendar link.
3. Write the reply under the comment, the DM with the demo and the question, and when the calendar link is sent. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "DEMO", "we are a team of 12", "how much does it cost?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Never state a price or a feature I didn't give you. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill demo-then-call".
```

- The video goes as a link. Chatfuel can't see who booked on your calendar.
