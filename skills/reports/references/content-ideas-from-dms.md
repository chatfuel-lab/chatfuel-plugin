# Content ideas from DMs: Turn what people ask into next week's content ideas

Your DMs are full of the questions your next posts should answer. They come grouped by topic, in people's own words, with a post idea for each.

Works on: Instagram, WhatsApp.
Also uses: Notion or Google Sheets, through its own connector in this conversation.
It reads the account, then sends a message or saves to another app, as "What it changes" says, and only after the user’s yes.
Before you start, read `get_playbook` with the domain `analytics`.

## Task

Follow this request step by step, as if the user had typed it:

```text
I run out of post ideas while my DMs are full of questions. Turn them into content ideas. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Notion or Google Sheets is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel is connected and that my content plan is connected here (Notion or Google Sheets). If it isn't, give me the list in this chat.
2. Read the chat summaries from the last 7 days. Then open up to 20 recent chats, one at a time, and keep the ones where people wrote more than a keyword. Tell me how many you checked and opened.
3. Group what people asked into topics and skip comment words and greetings. For each topic give me: how many asked, their own words in one short line with no names, and one post or Reel idea with a comment word that fits.
4. Show me the ten best. Wait for my yes.
5. Add them to my content plan as new rows or pages. Tell me which topic came up most.
Only read in Chatfuel. No names or contacts in the plan. Don't message anyone.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill content-ideas-from-dms".
```

## Steps

1. Check that Chatfuel and your content plan are connected. Tools: `get_bot`.
2. Read the week's chats and group the questions. Tools: `review_chats`, `list_chats`, `get_chat`.
3. Show the ten best ideas. Wait for the user’s yes.
4. Add them to your content plan.

## What the user gets

Ten post ideas from your own DMs: the topic, how many people asked, their words and a comment word for each. Then the same in your content plan.

## What it changes

Nothing in Chatfuel. New rows or pages in your content plan, after your yes.

## Limits

- The summary lists the messages people send most. On a comment funnel those are your own keywords, so the real wording comes from chats opened one by one.
- It checks chats 100 at a time, newest first. With about 100 chats a day, each round covers one day.
- Photos and voice notes come through without their content.
- It runs when you ask. Nothing happens by itself.
