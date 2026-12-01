# Daily check: Shows who is waiting on you, in the order to answer

For whoever answers the chats: who wrote and got no answer, in the order to answer them, until when you can still reply and a draft for each. You send the ones you approve.

Works on: Instagram, WhatsApp.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
Who is waiting on me in my inbox right now?

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

Period: since my last check, if I tell you when it was. Otherwise the last 24 hours, and on Monday the last 3 days.
1. Check that my Chatfuel bot can reply.
2. Find the chats where the customer wrote last and got no answer, and the chats handed to a person that nobody on the team has answered since, older ones still open in live chat included. Go back 100 chats at a time until the period is covered, and count each chat once. If the bot has a team, leave out the chats assigned to another teammate; if you can't tell which teammate I am, ask me once.
3. Read each one and rank them: ready to buy or book first, then people we owe something, then problems with an order or a payment, then other questions, then a greeting with no request yet. Inside each group, the reply window that closes first goes first: on WhatsApp 24 hours after the customer's last message, on Instagram 7 days. Show until when I can still reply, in the bot's time zone, and mark the chats whose window has closed (on WhatsApp they need an approved template).
4. For each person: what they want, how long they have waited, and a draft reply in their language, with a translation for me if it isn't my language. Use only facts from the chat and the bot's knowledge base; leave missing facts in [brackets].
5. List the chats that need no reply, with the reason (an auto-reply from another business, a thank-you, spam); a chat still waiting for a person after a handoff always stays in the queue. Tell me how many chats you checked and how many messages you couldn't read, like photos or voice notes.
6. Send nothing until I say yes to each exact text. If I change a draft, show me the new text and wait for my yes. If the connection is read-only, give me the drafts to copy instead.
7. After a reply goes out, tell me the chat stays with me in live chat and the AI won't answer there. When the conversation is settled, offer to hand it back to the AI, naming the chat, and warn me that the AI answers the customer's last message right away, even one I already answered.
8. If you saw the bot answer something wrong or leave a question unanswered, add one line per case at the end, for whoever looks after the bot. Don't change the bot.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill daily-check".
```

## Steps

1. Check your bot is able to reply. Tools: `diagnose_bot`.
2. Find who is waiting on you. Tools: `review_chats`, `list_chats`, `list_team_members`.
3. Read each chat, rank it and draft a reply. Tools: `get_chat`, `get_knowledge_base`.
4. Send each reply. Tools: `send_chat_message`. Wait for the user’s yes.
5. Hand the chat back to the AI. Tools: `return_chat_to_ai`. Wait for the user’s yes.

## What the user gets

Everyone waiting on you, in the order to answer them, with until when you can still reply and a draft in their language. Plus the chats that need nothing and how many photos or voice notes it couldn't open.

## What it changes

Sends only the replies you approve, one by one. Each reply moves that chat to you in live chat; it hands the chat back to the AI only when you say so.

## Limits

- It runs when you ask, for example at the start of a shift.
- Photos, voice notes and stickers can't be read. They are counted, so you know what to open yourself.
- On WhatsApp a reply can go out only within 24 hours of the customer's last message; after that it needs an approved template. On Instagram the window is 7 days.
- After you reply, the AI stops answering in that chat until it is handed back.
