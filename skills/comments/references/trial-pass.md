# Trial pass: Hand out free trial passes in DMs

A free first class works when it's easy to claim. One word gets the pass, and the answer to one question tells you what to offer next.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I offer a free first class and I want to hand out passes from my posts. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, my opening hours and what already replies to comments. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the word to comment (like TRIAL), the pass code or link, how to check in, my address and hours, and the class options.
3. Write the reply under the comment and the DM that gives the pass and asks: group or one-on-one? Save the answer on the contact. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "TRIAL", "group please", "do I need to bring anything?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill trial-pass".
```

## Steps

1. List your posts, hours and what replies there now. Tools: `list_posts`, `get_knowledge_base`, `get_comment_automations`.
2. Show the reply and the DM with the pass. Wait for the user’s yes.
3. Turn it on and save the answer on the contact. Tools: `setup_comment_replies`, `configure_contact_collection`, `add_faq`.
4. Test three messages. Tools: `test_reply`.
5. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Three test replies: to “TRIAL”, to “group please” and to “do I need to bring anything?”. Then a live test with a real comment.

## What it changes

One comment reply on one post, one saved answer per contact and short answers about the class, after your yes.

## Limits

- The pass is a code or link you supply. Chatfuel doesn't check it at your door.
