# Brand deals: Find the brand deals you missed in your DMs

Brand offers get buried between fan messages and spam. Pull them out, see which are real and answer the ones worth it.

Works on: Instagram.
It only reads the account and changes nothing.
Before you start, read `get_playbook` with the domain `clients`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Brands and partners write to me and I miss it. Go through my recent Chatfuel chats and find messages about working together. Use simple words. If I write in another language, switch to it. Only read. Don't change or send anything.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not.
No workspace, bot or connected Instagram account yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account. This works once chats come in.

1. Read my newest chats, as many as you can in a few minutes. Tell me how many you read and how many messages you couldn't read, like photos, voice notes and shared posts.
2. List every message that looks like a brand, a collaboration, press or a business offer. For each: who wrote, what they offer, when, and whether I answered.
3. Mark which ones look real and which look like spam, and say why.
4. Write a short reply for the real ones, in my tone.
5. Ask if I want the assistant to answer messages like these with my rates from now on.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill brand-deals".
```

## Steps

1. Go through recent chats. Tools: `review_chats`, `list_chats`.
2. Read the ones about working together. Tools: `get_chat`.
3. Mark real offers and spam.
4. Draft a reply for the real ones.

## What the user gets

A list of messages from brands and partners in your recent chats: who wrote, what they offer, whether you answered, and a draft reply for the real ones.

## What it changes

Nothing. It only reads.

## Limits

- It can't tell which Instagram folder a message is in.
- Photos, voice notes and shared posts come through without their content.
- It reads your latest chats one at a time. With a big inbox you get a sample.
