# Chats from ads: Greet people who come from your ads

Someone who tapped your ad already knows the offer. They get an opener about it, two questions and your link, not a generic hello.

Works on: Instagram, WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
People who tap my ads get the same hello as everyone else. Set up how my Chatfuel assistant talks to people who come from my ads. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my channels, whether chats from ads get their own answers now, and what the assistant says to them. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: what my ads promise, the opener, the two questions to ask, the link to send, and when the chat comes to me.
3. Show me the exact instruction for chats from ads. Tell me that it covers all my ads, not one. Wait for my yes.
4. Save it. A chat from an ad can't be tried in a test chat, so tell me how to check it by tapping my own ad.
5. Tell me what you couldn't set up and what to check tomorrow.
Never promise what the ad doesn't. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill ad-clicks".
```

## Steps

1. Read your channels and what chats from ads get now. Tools: `get_bot`, `get_automation`.
2. Show the instruction for chats from ads. Wait for the user’s yes.
3. Save it for chats that come from ads. Tools: `set_instructions`, `update_automation_setting`.
4. Tap your own ad to check. The user’s turn: wait until they say it is done.

## What the user gets

The exact instruction for chats from all your ads, saved, and how to check it by tapping your own ad.

## What it changes

How the AI answers chats that come from your ads, for all your ads, after your yes.

## Limits

- One rule covers chats from all your ads. Choosing single ads is done in the Chatfuel dashboard.
