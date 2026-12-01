# Sales signals for Meta: Tell Meta which chats turned into sales

Your ads pay for chats, and Meta can't tell a buyer from a hello. Report the chats that became leads and sales, and the ads learn from them.

Works on: Instagram, WhatsApp.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
My ads send people to my DMs and Meta has no idea which chats were worth it. Set up the events Chatfuel sends to Meta. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Look at my channels and whether events for Meta are already set up.
2. Ask me only: which ads send people to chat, what counts as a lead (like sharing a phone number) and what counts as a sale (like agreeing to buy).
3. Explain in plain words which chats will be reported and when. Wait for my yes.
4. Save it and read the saved rules back to me. Tell me how to check in Meta that the events arrive.
5. Tell me what you couldn't set up and why.
Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill meta-sales-signals".
```

## Steps

1. Read your channels and the events already set up. Tools: `get_bot`, `get_meta_events`.
2. Explain which chats will be reported and when. Wait for the user’s yes.
3. Save the events for leads and sales. Tools: `configure_meta_events`.
4. Read the saved rules back. Tools: `get_meta_events`.
5. Check in Meta that the events arrive. The user’s turn: wait until they say it is done.

## What the user gets

Your rules for a lead and a sale, saved and read back in plain words, plus where to check in Meta that events arrive.

## What it changes

Which chats Chatfuel reports to Meta as leads and sales, after your yes.

## Limits

- A sale is counted when the person agrees to buy. Chatfuel can't confirm a payment.
