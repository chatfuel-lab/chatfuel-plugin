# Every commenter: Send your offer to everyone who comments on one post

Not everyone types the keyword. On your best post, any comment gets a short reply and your offer in a DM.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I want everyone who comments on one post to get my offer in a DM. Set it up in Chatfuel for that post only. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments, so nothing is doubled.
2. Ask me only: which post, what the DM offers, the link, and whether to reply under the comment too.
3. Write the reply under the comment and one DM with the link and a question at the end. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "love this", "how do I get it", "link please". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me what to check tomorrow.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill dm-every-commenter".
```

## Steps

1. List your posts and what replies there now. Tools: `list_posts`, `get_comment_automations`.
2. Show the reply under the comment and the DM. Wait for the user’s yes.
3. Turn it on for that post only. Tools: `setup_comment_replies`, `add_faq`.
4. Test three messages. Tools: `test_reply`.
5. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

The reply and the DM for one post, three test replies (“love this”, “how do I get it”, “link please”), then a real comment.

## What it changes

One comment reply on one post, after your yes.

## Limits

- Someone who comments twice may get the DM twice.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### You take over: Start a chat from a comment, then take over yourself

They comment, get one friendly question, and when they answer the chat waits for you.

```text
I like to talk to people myself, but I never get to everyone who comments. Make Chatfuel open the chat with one question and then leave it to me. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and when chats are passed to me. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post, the one question to ask (like their main goal), and whether to reply under the comment too.
3. Write the DM with the question and the rule that passes the chat to me as soon as they answer. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "great post", "I want to get stronger for hiking", "how much are your sessions?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me where I see the chats that are waiting for me.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill comment-to-chat".
```

- Nobody gets an alert. You check the waiting chats in Chatfuel.
