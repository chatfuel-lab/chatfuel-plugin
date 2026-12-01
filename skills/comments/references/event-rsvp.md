# Event RSVPs: Collect RSVPs for your event in DMs

Likes don't tell you who's coming. A comment opens the DM, the details go out and a clear yes or no is saved on the person.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.

## Task

Follow this request step by step, as if the user had typed it:

```text
I'm hosting an event and I need to know who is coming. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post, the word to comment (like GOING), the date, the place and what to bring, and whether there is a cap.
3. Write the reply under the comment and the DM that confirms the details, asks the name and asks yes or no. Save both on the contact. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "GOING", "can I bring a friend?", "where do I park?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Tell me how I see the list of people who said yes.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill event-rsvp".
```

## Steps

1. List your posts and what replies there now. Tools: `list_posts`, `get_comment_automations`.
2. Show the reply and the DM that asks yes or no. Wait for the user’s yes.
3. Turn it on and save the name and the answer. Tools: `setup_comment_replies`, `configure_contact_collection`, `add_faq`.
4. Test three messages. Tools: `test_reply`.
5. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

Three test replies: to “GOING”, to “can I bring a friend?” and to a parking question. Then how to see who said yes.

## What it changes

One comment reply on one post, the name and the answer saved per contact, and answers about the event, after your yes.

## Limits

- No calendar invites and no ready guest list. You ask for a chat review to see who said yes.
