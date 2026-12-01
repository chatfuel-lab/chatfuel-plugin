# DM brief: Shows what needs you in your DMs, on one page

For owners and managers: one page from your WhatsApp, Instagram and Messenger chats with what needs you today, what money is moving, what your team promised and whether the bot is doing its job. It changes nothing.

Works on: WhatsApp, Instagram, Messenger.
It only reads the account and changes nothing.
Before you start, read `get_playbook` with the domain `analytics`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Brief me on my DMs.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my WhatsApp number, Instagram account or Facebook page connected or not.
No workspace, bot or connected WhatsApp number, Instagram account or Facebook page yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my WhatsApp number, Instagram account or Facebook page. This works once chats come in.

Read my chats in Chatfuel and give me one page I can read in a minute: what needs me today, what money is moving in the chats, what we promised, how my team is doing and whether the bot is doing its job. Only read. Don't answer any customer and don't change the bot.
Period: since my last brief, if I tell you when it was. Otherwise the last 24 hours, and on Monday the last 3 days.
1. Check that the bot can reply, and how much of the plan's AI credits are used.
2. Review the chats from the period, 100 at a time, until the whole period is covered.
3. Open the chats where the customer wrote last and got no answer, the chats handed to a person, and the ones that mention money or a promise.
4. Write the brief in this order, one line per item, first names only, no phone numbers:
- The one thing that needs me most today, and why.
- Needs a person: the five most important chats where a customer is waiting for us, handoffs nobody picked up included. Ready to buy or book first, then people we owe something, then problems with an order or a payment, then other questions. For each: who, what they want, how long they have waited, and until when we can still reply, in the bot's time zone (WhatsApp: 24 hours after their last message; Instagram and Messenger: 7 days). Mark the ones whose window has closed. Then say how many more are waiting.
- Money: who says they paid or sent a receipt, who asked how to pay or how to cancel, who has a problem with a payment or an order.
- Promises: what the bot or the team promised, such as a call back, a price or a reply within an hour, and hasn't done yet.
- Team, if there is one: for each person, how many chats are open with them and in how many the customer wrote last.
- The bot: how many chats got no reply from it, and up to three things to fix, such as a wrong answer, a link that doesn't work or a promise the team can't keep. Give each fix as exact text: an FAQ entry or one line for the instructions.
- In numbers: chats in the period, chats that need nothing (auto-replies from other businesses, thank-yous, tests, spam), and photos or voice notes you couldn't read.
5. Keep it to one page. End with "Covered up to:" and the time of the latest message you read.
6. After the brief, offer to draft replies for the people waiting and to write out the fixes. Don't send or change anything in this task.
7. If you can schedule tasks, offer to run this brief every morning at a time I pick. A scheduled run only reads and skips the offers in steps 6 and 7.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill dm-brief".
```

## Steps

1. Check your bot is replying and how many AI credits are used. Tools: `diagnose_bot`.
2. Review the chats from the period. Tools: `review_chats`.
3. Open the chats that need a person or mention money or a promise. Tools: `get_chat`, `get_knowledge_base`.
4. Write the one-page brief.
5. Offer to run it every morning.

## What the user gets

One page: the one thing to do today, who needs a person and how long they can still wait, money and promises in the chats, how your team is doing, and up to three fixes for the bot.

## What it changes

Nothing. It only reads. Drafts and fixes are only written out for you; nothing is sent or changed.

## Limits

- It reads 100 chats at a time and goes back for more until the period is covered.
- Photos, voice notes and stickers come through without their content. A receipt sent as a photo is noted, not read.
- It knows about a payment only from what the customer wrote, not from your payment system.
- It doesn't reply to anyone. To answer the people in the brief, run Daily check.
