# Sort comments: Sort your comments: answer questions, thank fans, catch complaints

One reply for every comment fits nobody. Questions get an answer, praise gets a thank-you, and complaints never get a cheerful canned reply in public.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
The comments under my posts are a mix of questions, praise and complaints, and they all get the same reply. Make Chatfuel reply to each kind in its own way. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me what already replies to comments and what the assistant knows about my business. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the questions my posts usually get, what a complaint looks like to me, who takes complaints, and what must never be said in public.
3. Show me how you'd reply to a question, to praise and to a complaint, and what gets no reply. A complaint gets a sorry and a request for the order number in the DM, with no links. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Turn it on for one post first. Replies under comments can't be tried in a test chat, so tell me how to check them with real comments.
5. Tell me what to read after a day, before I turn it on for every post.
Never argue in public. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill sort-comments".
```

## Steps

1. Read what replies to comments now and what the AI knows. Tools: `get_comment_automations`, `get_knowledge_base`.
2. Show a reply to a question, to praise and to a complaint. Wait for the user’s yes.
3. Turn it on for one post first. Tools: `setup_comment_replies`.
4. Check with real comments. The user’s turn: wait until they say it is done.

## What the user gets

Sample replies to a question, to praise and to a complaint, and what gets no reply. Then real comments on one post, before you turn it on for all.

## What it changes

One AI comment reply with your rules, on one post first, after your yes.

## Limits

- It sorts by your written rules, so it can get a comment wrong.
- Nobody gets an alert about a complaint. Check the post after a day.
- Replies under comments can't be tried in a test chat. You check them with real comments.
