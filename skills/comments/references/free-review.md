# Free review: Offer a free review in DMs

A free review wins clients, but chasing their link and email takes the time you'd spend reviewing. The assistant collects it all and hands you a ready chat.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I win clients with free reviews, and collecting what I need from each person takes forever. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me what already replies to comments, what details the assistant saves and when it passes chats to me. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: what I review (ads, a landing page, a profile), what the person must send, what to save (name, email, website), and when the chat comes to me.
3. Show me the opening DM, the questions and the message when the chat is passed to me. Wait for my yes.
4. Save it. Try three messages in a test chat, one at a time: "REVIEW", "here is my site, what do you think?", "is it really free?". Show me the replies.
5. Give me the line for my caption and what to check tomorrow.
It never gives the review itself. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill free-review".
```

## Steps

1. Read your comment replies, saved details and hand-over rules. Tools: `get_comment_automations`, `get_automation`.
2. Show the opening DM, the questions and the hand-over message. Wait for the user’s yes.
3. Save what to collect and when the chat comes to you. Tools: `setup_comment_replies`, `configure_contact_collection`, `configure_handoff`, `set_instructions`.
4. Test three messages. Tools: `test_reply`.

## What the user gets

Three test replies: “REVIEW”, a site with “what do you think?” and “is it really free?”. Then the chat comes to you with the details saved.

## What it changes

One comment reply, the details saved per contact and one hand-over rule, after your yes.

## Limits

- You do the review yourself. The assistant only collects the material and the contact.
