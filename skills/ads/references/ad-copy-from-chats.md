# Ad copy from chats: Write your ad copy from the words customers use

Customers describe their problem in words your ads don't use. Those words, counted, become five ad texts that sound like the people you want.

Works on: Instagram, WhatsApp.
Also uses: Meta Ads, through its own connector in this conversation.
It only reads the account and changes nothing.
Before you start, read `get_playbook` with the domain `analytics`.

## Task

Follow this request step by step, as if the user had typed it:

```text
My ads sound like marketing, and my customers describe their problem in other words. Write ad copy from what they say in my chats. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
If Meta Ads is not connected in this chat either, tell me how to turn it on too, or what we can do without it.
Then give me one status line: workspace, bot, my Instagram account or WhatsApp number connected or not.
No workspace, bot or connected Instagram account or WhatsApp number yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account or WhatsApp number. This works once chats come in.

1. Check that Chatfuel is connected. If my Meta ads account is connected here too, read the texts of my running ads.
2. Read the chat summaries from the last 7 days. Then open up to 30 recent chats, one at a time, and keep the ones where people wrote more than a keyword. Tell me how many you checked and opened.
3. Show me the words people use, with no names: how they describe the problem, what they ask before buying and what stops them. Skip comment words and greetings. Give each a count.
4. Write five ad texts from these words: a first line, two sentences and a call to message me. If you read my running ads, put the new ones next to them.
5. Tell me which objection I should answer in the ad itself.
Only read. Don't create, change or launch any ad. Never quote a customer by name.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill ad-copy-from-chats".
```

## Steps

1. Check that Chatfuel is connected, and your ads account if you have it. Tools: `get_bot`.
2. Read the chats and collect the words customers use. Tools: `review_chats`, `list_chats`, `get_chat`.
3. Show the words and five ad texts. Wait for the user’s yes.
4. Put them next to your running ads, if connected.

## What the user gets

The words your own customers use, with counts, and five ad texts written from them. Next to your running ads, if your ads account is connected.

## What it changes

Nothing. It only reads.

## Limits

- It writes texts. It does not create or launch ads.
- The summary lists the messages people send most. On a comment funnel those are your own keywords, so the real wording comes from chats opened one by one.
- It checks chats 100 at a time, newest first. With about 100 chats a day, each round covers one day.
- Photos and voice notes come through without their content.
