# Sell in DMs: Sells your course or ticket right in DMs

No landing page for your first offer. People comment a word, get the details, leave a contact and get your payment link, all in one chat.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `channels`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Let my DMs sell my first offer right away, no landing page.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

Set it up in my Chatfuel bot: someone comments a word, gets the details in a DM, leaves a contact and gets my payment link.
1. Check the bot is able to reply and what already replies to comments.
2. Ask me for: the product, the price, my payment link, the post and the word to comment, and whether to ask for an email before the link.
3. Show me everything before saving: the public reply, the DM, the answers about the product (price, dates, what is included), the contact question, and what the reminders say to people who went quiet. Tell me what else this turns on or off for my other comments and DMs.
4. After my yes, save it, turn it on for that post only, and test the AI's answers to three sample messages: a question about the product, a reply with an email, and "how do I pay?". Then tell me to comment the word from a second account.
Be clear about the limits: reminders are on or off for all my Instagram DMs, and Chatfuel picks how many go out and when; Chatfuel does not know who paid, so buyers get them too and I mark buyers myself. Do not change anything without my yes.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill sell-in-dms".
```

## Steps

1. Check your bot is able to reply. Tools: `diagnose_bot`, `get_comment_automations`.
2. Show the reply, the DM, the product answers, the contact question and the reminders. Wait for the user’s yes.
3. Save the product and its answers. Tools: `create_catalog_item`, `add_faq`, `set_instructions`.
4. Ask for a contact before the link. Tools: `configure_contact_collection`.
5. Turn on the comment reply and the reminders. Tools: `setup_comment_replies`, `configure_follow_ups`.
6. Test the answers to three messages. Tools: `test_reply`.
7. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Test answers to three sample messages. Then a live test: you comment the word and follow the path to your payment link.

## What it changes

One comment reply, product answers, a contact question and reminders for your Instagram DMs, after your yes.

## Limits

- Chatfuel does not know who paid. Reminders are on or off for all your Instagram DMs, so buyers get them too, and you mark buyers yourself.
- Seeing which post or comment a sale came from.
- A warning before AI credits run out mid-launch. Check your credits before you post.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Course pre-sale: Run your course pre-sale from one post

They comment EARLY and get the early price, the deadline and your link.

```text
I'm opening early sales for my course and I want them to happen in DMs. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and what the assistant knows about my course. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the course, the early price and the deadline, my payment link, the post and the word to comment (like EARLY), and one question to ask (like what result they want).
3. Write the reply under the comment, the DM with the price, the deadline and the link, and the question. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "EARLY", "what's included?", "can I pay in two parts?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Remind me that you can't see who paid, and tell me where I should check.
Never make up a discount and never move the deadline. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill course-presale".
```

- It sends your payment link. It can't take payment or tell who paid.
