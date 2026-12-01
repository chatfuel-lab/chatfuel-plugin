# Missed revenue: Counts the money you left in DMs this week

Not a list of problems, a number. People who wanted to buy and didn't get the right next step, counted at your own prices.

Works on: Instagram.
It only reads the account and changes nothing.

## Task

Follow this request step by step, as if the user had typed it:

```text
Don't tell me about leaks. Tell me how much money I left on the table in my inbox this week. Use my Chatfuel chats from the last 7 days and my price list: count the people my bot didn't offer the right next step to, and what those steps cost. Give an upper bound in dollars and say clearly it is not a forecast. Read only: change nothing.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not.
No workspace, bot or connected Instagram account yet, or no chats to read: say so plainly and don't make up results. Offer to set it up here: ask me for my business name, after my yes create the workspace and bot, then give me the link to connect my Instagram account. This works once chats come in.

When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill missed-revenue".
```

## Steps

1. Find who is worth a reply. Tools: `review_chats`, `list_chats`, `get_chat`.
2. Find the dead ends. Tools: `diagnose_bot`, `get_comment_automations`.
3. Read your prices. Tools: `list_catalog_items`.

## What the user gets

A dollar figure for the week, the people behind it by role, and what each should have been offered. Marked clearly as an upper bound, not a forecast.

## What it changes

Nothing. It only reads.

## Limits

- The figure is an upper bound: it assumes each person would have bought the right offer.
- It needs your prices, from your Chatfuel catalog or typed in the chat.
- It reads the latest chats Chatfuel returns for the week, not older history.
