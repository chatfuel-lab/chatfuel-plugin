# Membership: Sell your membership in DMs

A membership sells on trust. The preview shows what's inside, the tiers make the choice easy, and the link comes only when they say yes.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I have a paid community and I want to sell it from my posts. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and what the assistant knows about my offer. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the tiers with prices and what each includes, my sign-up or payment link, a free preview I can share, the post and the word to comment.
3. Write the reply under the comment, the DM with the tiers, and the rule to send the payment link only when the person agrees. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: the word, a question about the difference between tiers, a refund question. The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Remind me that you can't see who joined, and tell me where I should check.
Never make up discounts or deadlines. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill membership".
```

## Steps

1. List your posts, what replies there and what the AI knows. Tools: `list_posts`, `get_comment_automations`, `get_knowledge_base`.
2. Show the reply, the DM with the tiers and the link rule. Wait for the user’s yes.
3. Turn it on for that post only. Tools: `setup_comment_replies`, `add_faq`, `set_instructions`.
4. Test three messages. Tools: `test_reply`.
5. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Three test replies: to the word, to a question about the tiers and to a refund question. Then a live test with a real comment.

## What it changes

One comment reply on one post, answers about your tiers and one instruction for your AI, after your yes.

## Limits

- It sends the payment link you give it. It can't take payment or tell when someone has joined.
