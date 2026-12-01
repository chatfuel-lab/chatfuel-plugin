# Custom orders: Take custom orders in DMs

Every custom order starts with the same questions. The assistant asks them, suggests a tier and sends your link, and passes the unusual ones to you.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `catalog`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Set up my Chatfuel bot to take made-to-order requests in DMs: collect the details, help the person choose a tier, and send my payment link.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Check the bot is able to reply and what products or prices it already has.
2. Ask me for: what I make, the details I need for an order (for example name, size, deadline), my tiers with prices, the payment link for each, and when I want to take the chat over myself.
3. Show me everything before saving: the tiers as catalog items, the list of details the AI collects, the instruction for the order conversation, and the rule that hands the chat to me when an order is complete or unusual.
4. After my yes, save it and test the AI's answers to three sample messages: a first request, a message with the details, and a tier choice. A test chat takes one message at a time, so tell me how to walk a whole order from a second account.
Be clear about the limits: Chatfuel does not know who paid, and the order chat is led by the AI, so wording can vary. Do not change anything without my yes.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill custom-orders".
```

## Steps

1. Check your bot and the prices it already has. Tools: `diagnose_bot`, `list_catalog_items`.
2. Show the tiers, the details to collect, the order instruction and the hand-over rule. Wait for the user’s yes.
3. Save the tiers. Tools: `create_catalog_item`.
4. Collect the order details. Tools: `configure_contact_collection`.
5. Save the order instruction and when you take over. Tools: `set_instructions`, `configure_handoff`.
6. Test the answers to three messages. Tools: `test_reply`.
7. Walk a whole order from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Test answers to three sample messages. Then you walk a whole order yourself from a second account.

## What it changes

Your tiers, the details the AI collects, one instruction and one hand-over rule, after your yes.

## Limits

- A ready-made order form. The order chat is led by the AI from your instruction, so wording can vary.
- Chatfuel does not know who paid.
