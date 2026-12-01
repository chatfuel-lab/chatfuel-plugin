# Your own group: Move your Instagram audience into your own group

A group you own reaches people when the algorithm doesn't. The word brings your invite link and one offer straight to their DMs.

Works on: Instagram, WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `channels`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Set up my Chatfuel bot to move my Instagram audience into my own group: someone comments or sends the word "group" and gets my invite link in a DM with one offer.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Check the bot is able to reply and what already replies to comments.
2. Ask me for: the invite link to my group (WhatsApp or another), the word, which posts it applies to, and the one offer to add.
3. Show me everything before saving: the public reply, the DM with the link and the offer, and the answer the AI gives when someone asks for the group in DMs. Tell me what else this turns on or off for my other comments and DMs.
4. After my yes, turn it on and tell me to send the word from a second account to check it.
Be clear about the limits: I create the group and its link myself, Chatfuel can't add people to a WhatsApp group or see who joined, and inviting my existing contacts in bulk is not available through this connector. Do not change anything without my yes.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill group-invite".
```

## Steps

1. Check your bot is able to reply. Tools: `diagnose_bot`, `get_comment_automations`.
2. Show the public reply, the DM with the link and the offer, and the answer in DMs. Wait for the user’s yes.
3. Turn on the comment reply. Tools: `setup_comment_replies`.
4. Teach the AI to send the link when asked in DMs. Tools: `add_faq`.
5. Send the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

A test: the word "group" gets a DM with your link and one offer.

## What it changes

One comment reply and one answer for your AI, after your yes.

## Limits

- You create the group and its invite link yourself. Chatfuel can't add people to a WhatsApp group or see who joined.
- Inviting your existing contacts in bulk is not available through the connector.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### VIP club: Welcome your most active fans into a VIP club

They comment or DM VIP and get the club link. You see who writes to you most.

```text
I have fans who write to me all the time and I want them in one place. Set up a VIP welcome in Chatfuel and show me who my most active fans are. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Read my recent chats and tell me who wrote to me most. Show me what already replies to comments. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: what VIP members get, the link to the club or group, the post and the word (like VIP).
3. Write the reply under the comment and the DM with the welcome and the link. Save a VIP mark on the contact. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "VIP", "what do I get in the club?", "is it free?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and the list of my most active fans.
Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill vip-club".
```

- It can't write first to fans who haven't messaged you. The invite goes out through your posts.
