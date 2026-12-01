# Survey in DMs: Ask your community for feedback in DMs

Before you build the next product, ask the people who'd buy it. A few questions in the chat, and every answer is saved where you can read it.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I want to know what my audience needs before I make the next thing. Run a short survey in my DMs with Chatfuel. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and which details the assistant already saves. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: three or four questions, the post that invites people, the word to comment, and whether to ask permission to quote a good answer.
3. Show me the questions as they will be asked and what gets saved. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "SURVEY", all the answers in one message, "can I skip a question?". A test chat starts fresh with every message, so tell me how to walk the whole survey from a second account. The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me how I read the answers when enough people have replied.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill dm-survey".
```

## Steps

1. List your posts, comment replies and saved details. Tools: `list_posts`, `get_comment_automations`, `get_contact_attributes`.
2. Show the questions and what gets saved. Wait for the user’s yes.
3. Turn it on and save each answer on the contact. Tools: `setup_comment_replies`, `configure_contact_collection`, `set_instructions`.
4. Test three messages. Tools: `test_reply`.
5. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Your questions as people will see them, three test replies, and how to read the answers once enough people replied.

## What it changes

One comment reply on one post, one instruction with your questions and the answers saved per contact, after your yes.

## Limits

- It reaches only people who comment or message you first, not your whole audience.
