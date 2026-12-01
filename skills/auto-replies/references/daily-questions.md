# Daily questions: Answer the questions you get every day

The five questions you answer every day, answered by your assistant in your tone. When it doesn't know, it passes the chat to you.

Works on: Instagram, WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `knowledge-base`.

## Task

Follow this request step by step, as if the user had typed it:

```text
People ask me the same questions every day and I can't keep up. Make my Chatfuel assistant answer them the way I would. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows and how it is told to talk, plus up to 20 recent chats where I answered myself. Tell me the five questions people ask most and how I usually write. Tell me if my plan lets the assistant write replies itself.
2. Ask me only what is missing: answers you couldn't find, what it must never say, and when to pass the chat to me.
3. Show me the answers and three sample replies in my tone. Wait for my yes.
4. Save it. Try three messages in a test chat: an easy question, one it can't answer, and someone ready to buy. Show me the replies.
5. Tell me what to look at in my inbox tomorrow.
When it doesn't know, it says so and passes the chat to me, without "maybe" or "it may be possible". It never makes up prices or promises. Don't message anyone.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill daily-questions".
```

## Steps

1. Read what the AI knows and how it is told to talk. Tools: `get_knowledge_base`, `get_automation`.
2. Read chats where you answered yourself. Tools: `list_chats`, `get_chat`.
3. Show the answers and three sample replies. Wait for the user’s yes.
4. Save the answers and when the chat goes to you. Tools: `add_faq`, `set_instructions`, `configure_handoff`.
5. Test three messages. Tools: `test_reply`.

## What the user gets

Three test replies from your assistant: to an easy question, to one it can't answer, and to someone ready to buy.

## What it changes

Your answers, one instruction for your AI and one hand-over rule, after your yes.

## Limits

- The answers are written by the AI from what you saved, so wording varies.
- AI replies need an active plan.
- A test chat takes one message at a time, not a whole conversation.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Fans, in your voice: Let the assistant answer fans in your voice

Fans get a warm reply in your tone. Brand and personal messages wait for you.

```text
I can't reply to every fan and I don't want a robot voice in my DMs. Teach my Chatfuel assistant to answer fans the way I do. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read how the assistant is told to talk and up to 20 recent chats where I answered myself. Tell me how I usually write. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: five replies or captions that sound like me, the links fans ask for most, and which messages must wait for me (brands, press, friends).
3. Show me the voice in three sample replies and the rule for messages that wait for me. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "I loved your last video!", "where can I buy your preset pack?", "we'd like to send you our product for a collab". Show me the replies.
5. Tell me what to look at in my inbox tomorrow.
It never agrees to a deal and never claims to be me in person. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill fans-in-your-voice".
```

### Course support: Answer your students' access questions

"I can't log in" gets the right guide. Tough cases come to you.

```text
My students DM me "I can't log in" all day. Make my Chatfuel assistant send the right guide and pass tough cases to me. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows: answers, links and instructions. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the common problems (login, downloads, refunds), the answer and link for each, and which cases must come to me.
3. Show me the answers students will get and the rule that passes a chat to me. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "I can't log in", "where do I download the workbook?", "I want a refund". Show me the replies.
5. Tell me what to look at in my inbox tomorrow.
It never promises a refund. Refund requests come to me. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill course-support".
```

### Your rules: Make the assistant follow your rules in DMs

Short answers in your tone. What you've banned goes to a person.

```text
My assistant goes off script and says things I'd never say. Give my Chatfuel assistant rules it follows in every reply. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read the instructions the assistant already has and how it is told to talk.
2. Ask me only: my tone in two words, the longest reply I accept, the topics it must never discuss, and what it says when it meets one.
3. Show me the rules in plain words, and which old instructions you'd change or remove. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: a question on a banned topic, a normal price question, a rude message. Show me the replies.
5. Tell me what to look at in my chats after a week.
Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill assistant-rules".
```

### Shop on WhatsApp: Answer your shop's WhatsApp messages

Hours, prices and stock questions get an answer. Tricky ones wait for you.

```text
My shop's WhatsApp rings all day with the same questions. Make my Chatfuel assistant answer them from my details. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows: my business info, products and opening hours. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: opening hours, the address, my best sellers with prices, how to order or pay, and which questions must wait for me.
3. Show me the answers customers will get and what it says when it can't help. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "are you open on Sunday?", "how much is the large one?", "my order came broken". Show me the replies.
5. Tell me what to look at in my inbox tomorrow.
It never promises stock or a delivery date I didn't give you. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill whatsapp-shop-replies".
```

### Price and location: Answer price, booking and location questions in your DMs

They get the price and your address, then say which service and day.

```text
My studio's DMs are the same three questions: how much, where and when. Make my Chatfuel assistant answer them. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows: my services, prices, address and hours. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: my price list, the address and how to get there, opening hours, and how people book (in the chat, by a link or by phone).
3. Show me the answers people will get and the question it asks next. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "how much is a haircut?", "where are you?", "can I come on Saturday?". Show me the replies.
5. Tell me what to look at in my inbox tomorrow.
It never confirms a time unless booking is set up. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill price-location-answers".
```

### Help links: Answer common questions with a link to the fix

A short answer and the matching help article. Odd cases go to a person.

```text
Customers ask how to fix the same things, and the answers are already in my help pages. Make my Chatfuel assistant answer with the right link. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read what the assistant already knows and which answers have links. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the ten most common questions, the help link for each, and when a person must take over.
3. Show me the answers with their links and the rule that passes a chat to a person. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "how do I reset my password?", "it still doesn't work", "I was charged twice". Show me the replies.
5. Tell me what to look at in my inbox tomorrow.
When it doesn't know, it says so. It never invents a fix. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill faq-help-links".
```
