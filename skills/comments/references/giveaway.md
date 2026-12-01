# Giveaway: Run a comment giveaway and pick the winner yourself

Every entrant gets the rules and the date in writing, so nobody asks “did I enter?”. Picking the winner stays with you.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I'm running a giveaway and I want every entrant to get the rules. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there.
2. Ask me only: the post, the word to comment, the prize, the rules and the closing date.
3. Write the reply under the comment and the DM that confirms the entry with the rules and the closing date. Save the name on the contact. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "ENTER", "when does it close?", "do I have to follow you?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me how I get the list of entrants when it closes.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill giveaway".
```

## Steps

1. List your posts and what replies there now. Tools: `list_posts`, `get_comment_automations`.
2. Show the reply and the DM with the rules. Wait for the user’s yes.
3. Turn it on and save the entry on the contact. Tools: `setup_comment_replies`, `configure_contact_collection`, `add_faq`.
4. Test three messages. Tools: `test_reply`.
5. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Three test replies: “ENTER”, “when does it close?” and “do I have to follow you?”. Then how to get the entrants when it closes.

## What it changes

One comment reply on one post, the entry saved per contact and answers about the rules, after your yes.

## Limits

- Chatfuel doesn't draw a winner or count entries. You pick the winner by hand.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Joint giveaway: Run a joint giveaway with another creator

Entrants leave an email in DMs. It's saved as their entry on your account.

```text
I'm running a giveaway with another creator and we both want the entrants' emails. Set up my side in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there. Tell me if the giveaway post is on my account. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post, the prize, the rules and the closing date agreed with my partner, and whether an email is needed to enter.
3. Write the reply under the comment and the DM that asks for the email and confirms the entry. Save the email on the contact. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "me!", "ana@example.com", "do I have to follow both of you?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me how I get the list of entrants to share with my partner.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill joint-giveaway".
```

- Only comments on a post published from your account are covered. Your partner sets up their own side, and you pick the winner.

### Shop giveaway: Run a giveaway for shoppers who might buy

To enter they comment and answer two questions. You get entrants who match your product.

```text
My giveaways bring people who only want free stuff. Make entering take a comment and two answers in DMs, set up in Chatfuel. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post, the word to comment (like ENTER), the prize and the closing date, and two questions about what they like or need.
3. Write the reply under the comment and the DM with the questions. Save the answers on the contact and confirm the entry. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "ENTER", "I usually wear a medium and I like the linen ones", "when do you announce the winner?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me how I get the entrants and their answers when it closes.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill shop-giveaway".
```

- There is no random draw. You pick the winner from the saved entrants.
