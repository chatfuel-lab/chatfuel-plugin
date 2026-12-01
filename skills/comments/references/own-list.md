# Your own list: Builds your own contact list out of DMs

Followers can disappear with an algorithm change. A WhatsApp number or an email stays yours. The bot asks for one before it sends what you promised.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I want my own list, not just Instagram followers who could be gone tomorrow. Set up contact collection in my Chatfuel bot so it asks “WhatsApp or email?” before it sends the link. Tell me whether the first message in the new channel can be the file I promised. Show me the exact settings first. Do not change anything without my yes.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill own-list".
```

## Steps

1. Show the question and where it goes. Wait for the user’s yes.
2. Ask for a contact before the link. Tools: `set_instructions`, `configure_contact_collection`.

## What the user gets

The exact question the bot will ask, where the answer is saved, and what goes out in the new channel. After your yes, a test chat shows it working.

## What it changes

How the bot collects contacts, after your yes.

## Limits

- Collecting contacts works now. Sending a message to the whole list later is not ready yet.
- People can skip the question. Decide if the link still goes out when they do.
- WhatsApp needs a number connected to your Chatfuel bot to send the first message there.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Freebie for an email: Trade your freebie for an email

They comment the word, share an email and get the link in the same chat.

```text
I want my followers' emails, not just their likes. Make Chatfuel ask for an email before it sends my freebie. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and which details the assistant already saves. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the freebie (a guide, a quiz, a template or my newsletter) and its link, the post and the word to comment, and what to say if someone won't share an email.
3. Write the reply under the comment, the DM that asks for the email, and the message with the link. Save the email on the contact. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: the word, "maria@example.com", "I'd rather not share my email". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me how I get the collected emails out, and what you can't do with them.
Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill freebie-for-email".
```

- Chatfuel saves the addresses but doesn't send emails. You move them to your email tool yourself.
