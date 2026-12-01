---
name: ads
description: "Connects Meta ads with Chatfuel chats: a reply and a DM for comments under ads, an opener for people who tap a click-to-WhatsApp or click-to-Instagram ad, conversion events that send leads and sales from the chats back to Meta, and ad copy written from the phrases customers use in DMs. Use when the user mentions Facebook or Instagram ads, click-to-chat or click-to-WhatsApp ads, the Meta pixel or Conversions API, comments under ads, or ad copy."
---

# Ads and chats

Use cases for chats that start from Meta ads and for ads that learn from the chats.

## Before you start

- These use cases run on the Chatfuel connector of this plugin. If its tools (`list_bots`, `get_bot`) are not available, or the user has no Chatfuel bot yet, follow the getting-started skill first.
- When a use case names a Chatfuel playbook, read it with `get_playbook` before its first step.
- Before any change to the bot, any message to a customer and any write to another app, show exactly what will happen and wait for the user’s explicit yes. Reads need no yes.
- Use only what the account and the chats show. Never make up results.

## Pick the use case

| Use case | What it does | The user might say |
| --- | --- | --- |
| [Comments under ads](references/ad-comments.md) | Reply to comments under your ads. | People comment on my ads and nobody answers them. |
| [Chats from ads](references/ad-clicks.md) | Greet people who come from your ads. | People who tap my ads get the same hello as everyone else. |
| [Sales signals for Meta](references/meta-sales-signals.md) | Tell Meta which chats turned into sales. | My ads send people to my DMs and Meta has no idea which chats were worth it. |
| [Ad copy from chats](references/ad-copy-from-chats.md) | Write your ad copy from the words customers use. | My ads sound like marketing, and my customers describe their problem in other words. |

Pick the one closest to what the user said, open its file and follow it step by step. When two fit, ask which one in a single line. When none fits, work with the Chatfuel tools and playbooks directly and say plainly what Chatfuel can’t do yet.
