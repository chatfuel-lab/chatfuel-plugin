# Unanswered questions to a doc: Collect what the assistant couldn't answer and approve new answers

Every question your assistant passes on is an answer it's missing. You fix them in one doc, and it learns only the ones you approve.

Works on: Instagram, WhatsApp.
Also uses: Google Docs or Notion, through its own connector in this conversation.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `analytics`.

## Task

Follow this request step by step, as if the user had typed it:

```text
My assistant passes too many questions to me because it doesn't know the answers. Collect them and teach it. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Google Docs or Notion is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account or WhatsApp number is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Check that Chatfuel is connected and that my doc tool is connected here (Google Docs or Notion). If it isn't, show me the list in this chat.
2. Read the chats from the last 14 days where the assistant passed the chat to a person or said it didn't know. Tell me how many you checked.
3. Group the questions and skip comment words, quick replies like Interested and greetings. For each write: the question in the customer's words, how many times it came up, and a draft answer taken from my own replies when I gave one. Mark the drafts you guessed.
4. Put the list in a doc for me to edit. Wait until I say it's approved.
5. Read the doc again and save only the approved answers. Try two of them in a test chat, one at a time.
Only read in Chatfuel until I approve. Never save a guessed answer. Don't message anyone.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill unanswered-to-doc".
```

## Steps

1. Check that Chatfuel and your doc tool are connected. Tools: `get_bot`.
2. Find the questions it passed on or couldn't answer. Tools: `review_chats`, `get_chat`.
3. Put them in a doc with draft answers.
4. You edit and approve the doc. Wait for the user’s yes.
5. Save the approved answers and test two. Tools: `get_knowledge_base`, `add_faq`, `test_reply`.

## What the user gets

A doc with the questions your assistant could not answer, how often each came up and a draft answer. After you approve, the answers are saved and two are tried in a test chat.

## What it changes

A new doc for you to edit. New answers for the assistant, only after you approve them.

## Limits

- It checks chats 100 at a time, newest first.
- The summary's list of questions without an answer also holds comment words and greetings. Those are left out.
- A draft answer comes from your own replies in those chats. Where you gave none, it is marked as a guess.
- A test chat takes one message at a time.
