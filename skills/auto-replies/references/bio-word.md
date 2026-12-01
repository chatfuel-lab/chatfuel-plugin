# Word from your bio: Reply when people DM you the word from your bio

Your bio already asks people to DM you a word. Now everyone who does gets your link and one question, any time of day.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `setup`.

## Task

Follow this request step by step, as if the user had typed it:

```text
My bio tells people to DM me. I want everyone who writes to get an answer and my link. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Look at my recent chats and tell me what people usually write first. Tell me if my plan lets the assistant write replies itself.
2. Ask me only: the word I want in my bio (suggest one), what people should get when they send it, and one question to ask them.
3. Write the reply to that word: the link or answer, then the question. Add what the assistant does when someone writes something else. Show me the texts once and wait for my yes.
4. Save it. Try three first messages in a test chat: the word, "info", and "how much?".
5. Give me the line for my bio. If you can make a link that opens a chat with me, give me that too. If you can't, say so.
Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill bio-word".
```

## Steps

1. Read how people start chats with you. Tools: `list_chats`, `get_chat`.
2. Show the reply to the word and what happens with other messages. Wait for the user’s yes.
3. Save it as an instruction for your AI. Tools: `set_instructions`, `add_faq`.
4. Test three first messages. Tools: `test_reply`.
5. Add the line to your bio. The user’s turn: wait until they say it is done.

## What the user gets

Three test replies: to the word, to "info" and to "how much?". Plus the line for your bio.

## What it changes

One instruction for your AI, after your yes.

## Limits

- You add the line to your bio yourself.
- Keywords work for comments only. In DMs the AI catches the word from your instruction and writes the reply itself each time, so wording varies.
- AI replies need an active plan.
