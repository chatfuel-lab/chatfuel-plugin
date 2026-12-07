# Comment to DM: Comment to DM that keeps selling

Most comment-to-DM funnels stop at the link. This one asks one question after it and makes one offer that fits the answer.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, open the `comment-replies` playbook with `get_playbook`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Set up a comment-to-DM funnel in my Chatfuel bot that keeps the conversation going after the link.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. List my recent Instagram posts and what already replies to comments on them. Then ask me everything in one message: the post, the word people comment, the link or file I promised, one question to ask, one offer to make. Suggest a word and a question based on the post so I can just say ok.
2. Show me the full setup before saving anything: the keyword, a short public reply, the DM with my link and my question, and the instruction that tells the AI to make my offer once after the person answers. Tell me what else this turns on or off for my other comments and DMs.
3. After my yes, turn it on for that post only. Run a preview with a sample comment and show me the DM. Show the public reply if the preview returns one. Check the keyword and delivery with a real comment. Then test the AI's answer to a sample reply in the same sandbox chat. Then tell me to comment the word from a second account to check it live.
Tell me plainly what Chatfuel can't do here yet, for example checking that the person follows me before sending the link. Do not change anything without my yes.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill comment-to-dm".
```

## Steps

1. Check the selected bot with `diagnose_bot`. If there is no bot yet, follow `getting-started`. If Instagram needs connecting, open `connect-channel` with `get_playbook`, give the bot’s dashboard settings page, then check after the user says they connected it.
2. List your posts and what replies there now. Tools: `list_posts`, `get_comment_automations`.
3. Show keyword, public reply, DM, question and offer. Wait for the user’s yes.
4. Turn it on for that post only. Tools: `setup_comment_replies`, `set_instructions`.
5. Preview the saved automation with `test_comment_reply` and a `comment` action. Use the returned sandbox conversation ID in a `message` action of the same tool to test the AI’s next answer.
6. Comment the word from a second account. The user’s turn: wait until they say it is done.

## What the user gets

A live test: you comment the word under your reel and get a public reply and a DM with your material and a question.

## What it changes

One comment reply on one post and one instruction for your AI, after your yes.

## Limits

- Checking that the person follows you before the link is sent. In progress on the Chatfuel side.
- Reading who commented. The run can set up replies but can't list comments.
- Auto-replies to story replies in the same setup.
- The question and the offer are written by the AI from your instruction, so wording varies. They need AI replies on for Instagram DMs.

## Versions

When the user’s case matches one of these, follow its request instead of the one in "Task".

### Free guide: Send your free guide to everyone who comments

They comment the word and the guide lands in their DMs with one question.

```text
I have a free guide and I'm tired of sending the link by hand. Make Chatfuel send it to everyone who comments the word. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post, the word to comment (like GUIDE), the link to the guide, and one question to ask after it.
3. Write the reply under the comment and the DM with the link and the question. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "GUIDE", "the link doesn't open", "do you have more like this?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill free-guide".
```

- The guide goes as a link in the DM, not as a file.

### Affiliate link: Send your affiliate link when people ask for the product

They comment the word and get the product link with your short note.

```text
People ask "where did you get it?" under my reviews and I answer one by one. Make Chatfuel send my affiliate link to everyone who comments the word. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post, the word to comment (like the product name), the affiliate link, one line on why I like it, and my discount code if I have one.
3. Write the reply under the comment and the DM with the link and my note. Add a short line that it's an affiliate link, unless I tell you not to. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: the word, "is it good for sensitive skin?", "is there a discount code?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Never claim more about the product than my note says. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill affiliate-link".
```

- Clicks and sales are counted by your affiliate program, not by Chatfuel.

### Full video: Send people from your Reel to the full video

They comment the word and get the link to the full video, episode or article.

```text
My Reels are clips of longer videos and I want viewers to get the full one. Make Chatfuel send the link to everyone who comments the word. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and what already replies to comments there.
2. Ask me only: the Reel, the word to comment (like FULL), the link to the full video, episode or article, and one line on what they'll find there.
3. Write the reply under the comment and the DM with the link and that line. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "FULL", "is it on Spotify too?", "when is the next one out?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill full-video".
```

### Portfolio: Send your portfolio to people who comment WORK

They comment WORK, get your portfolio and one question about their project.

```text
I post client work and I want people who like it to get my portfolio. Make Chatfuel send it to everyone who comments the word. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts, what already replies to comments and when chats are passed to me. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the post, the word to comment (like WORK), the portfolio link, what I do in one line, and the question to ask after it.
3. Write the reply under the comment, the DM with the link and the question, and the rule that passes the chat to me when they answer. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set it up for that post only. Try three messages in a test chat, one at a time: "WORK", "I need a logo for my cafe", "what are your rates?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me the line for my caption and what to check tomorrow.
Never quote a price. Price questions come to me. Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill portfolio".
```

### Several words: Give each comment word its own reply

CALL gets your booking link, GUIDE the file, SEAT the event page.

```text
I have several offers and I want a different comment word for each. Set it up in my Chatfuel assistant. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me my latest posts and every rule that already replies to comments. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the words (up to four to start), what each one sends and its link, and which posts they work on.
3. Show me a table: the word, the reply under the comment and the DM. Each word is its own rule. Tell me what else this changes: whether other comments keep getting replies and whether the assistant starts answering my DMs. Wait for my yes.
4. Set them up for the posts I picked. Try three messages in a test chat, one at a time: "CALL", "GUIDE", "which one is free?". The reply under the comment can't be tried there, so tell me how to check it with a real comment.
5. Give me one caption line that lists the words, and what to check tomorrow.
Don't message anyone. Don't change anything that already works without asking me.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill several-words".
```

- Each word is its own rule, and Chatfuel allows 30 rules for comments.
