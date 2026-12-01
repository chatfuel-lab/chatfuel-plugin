# Comments under ads: Reply to comments under your ads

You pay for every comment on an ad. Each one gets a reply under it and a DM that turns interest into a conversation.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
People comment on my ads and nobody answers them. Make Chatfuel reply under my ads and send a DM. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me whether comments under my ads get a reply now and what it says. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: what my ads sell, the reply under the comment, what the DM says and asks, and the link to send.
3. Write the reply under the comment and the DM. Tell me that it covers all my ads, not one. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Save it and turn it on. Comments under ads can't be tried in a test chat, so tell me how to check it with a real comment on an ad.
5. Tell me what to check tomorrow.
Never state a price or an offer I didn't give you. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill ad-comments".
```

## Steps

1. Read whether ad comments get a reply now. Tools: `get_comment_automations`.
2. Show the reply under the comment and the DM. Wait for the user’s yes.
3. Turn on replies to ad comments. Tools: `configure_comment_targeting`, `configure_public_reply`, `configure_private_reply`, `set_automation_enabled`.
4. Comment on your own ad from a second account. The user’s turn: wait until they say it is done.

## What the user gets

The reply and the DM for comments under all your ads, turned on, and how to check with a real comment on an ad.

## What it changes

Replies to comments under all your ads, after your yes.

## Limits

- One rule covers comments under all your ads. Choosing single ads is done in the Chatfuel dashboard.
