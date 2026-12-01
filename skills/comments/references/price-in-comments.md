# Price in comments: Reply with the price when someone asks under your post

“Price?” in the comments is a buyer you can lose in an hour. The price goes under the comment and the link goes to their DMs.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
People ask the price under my posts and I answer too late. Make Chatfuel reply with the price and send the link in a DM. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, my products and what already replies to comments.
2. Ask me only: which products and posts, their prices and links, and the words buyers use to ask, in any language.
3. Write the reply under the comment that states the price, and the DM with the link. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "price?", "cuanto cuesta", "do you have it in blue?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me what to check tomorrow.
Never state a price I didn't give you. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill price-in-comments".
```

## Steps

1. List your posts, products and what replies there now. Tools: `list_posts`, `list_catalog_items`, `get_comment_automations`.
2. Show the price reply and the DM with the link. Wait for the user’s yes.
3. Turn it on for that post only. Tools: `setup_comment_replies`.
4. Test three messages. Tools: `test_reply`.
5. Ask the price from a second account. The user’s turn: wait until they say it is done.

## What the user gets

The price reply and the DM for one post, three test replies (“price?”, “cuanto cuesta”, a color question), then a real comment.

## What it changes

One comment reply on one post, after your yes.

## Limits

- One reply covers one price per post. A mixed catalog needs separate posts.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Price list: Send your price list when someone comments PRICE

They comment PRICE and get your prices in a DM before a long chat starts.

```text
People ask for my prices under every post and I send the same list by hand. Make Chatfuel send it to everyone who comments the word. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the posts, the word to comment (like PRICE), my price list as text or a link, and the question to ask after it (like which service they want).
3. Write the reply under the comment and the DM with the prices and the question. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "PRICE", "how much for a full set?", "can you do a custom quote for a wedding?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Never state a price I didn't give you. Custom quotes come to me. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill price-list".
```

- Prices come only from what you give it. A custom quote still needs you.

### A pitch for "how much?": Answer "how much?" under your posts with a short pitch

The DM gives the result, the price, what's included and the link.

```text
People ask "how much?" under my posts and a bare price scares them off. Make Chatfuel answer with a short pitch in a DM. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and what the assistant knows about my offer. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the program, the result people get, the price, what's included, the link for details or booking, and the words people use to ask, in any language.
3. Write the reply under the comment and one DM: the result, the price, what's included, the link. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "how much?", "cuanto cuesta el programa", "is there a payment plan?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me what to check tomorrow.
Never promise a result or a discount I didn't give you. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill how-much-pitch".
```

- It doesn't take payment. It sends your link.
