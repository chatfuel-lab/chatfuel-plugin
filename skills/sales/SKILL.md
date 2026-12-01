---
name: sales
description: "Sets up the Chatfuel AI assistant to sell in Instagram and WhatsApp DMs: answers 'how much' with the price and a payment link, takes people from interest to payment, membership tiers, custom orders with a quote, a shop assistant that recommends products, one matching second product, and reminders for people who went quiet. Use when the user wants to sell, take orders or payments, recommend products, upsell, or follow up with leads in DMs."
---

# Selling in DMs

Use cases that take a person from a question in the DMs to a payment.

## Before you start

- These use cases run on the Chatfuel connector of this plugin. If its tools (`list_bots`, `get_bot`) are not available, or the user has no Chatfuel bot yet, follow the getting-started skill first.
- When a use case names a Chatfuel playbook, read it with `get_playbook` before its first step.
- Before any change to the bot, any message to a customer and any write to another app, show exactly what will happen and wait for the user’s explicit yes. Reads need no yes.
- Use only what the account and the chats show. Never make up results.

## Pick the use case

| Use case | What it does | The user might say |
| --- | --- | --- |
| [Sell in DMs](references/sell-in-dms.md) | Sells your course or ticket right in DMs. Versions: Course pre-sale. | Let my DMs sell my first offer right away, no landing page. |
| [How much](references/how-much.md) | Answer “how much?” and send the link to pay. | People ask me the price and then disappear. |
| [Shop assistant](references/shop-assistant.md) | Set up a shop assistant for your store. Versions: Size and returns, Back in stock. | People ask me what to buy and I answer each one by hand. |
| [Custom orders](references/custom-orders.md) | Take custom orders in DMs. | Take custom orders in DMs |
| [Membership](references/membership.md) | Sell your membership in DMs. | I have a paid community and I want to sell it from my posts. |
| [Second product](references/second-product.md) | Suggest a second product after the first one. | People buy one thing from me in DMs and I never offer a second. |
| [Write again](references/write-again.md) | Write again when people stop replying. | People answer my first message and then go quiet. |

Pick the one closest to what the user said, open its file and follow it step by step. When two fit, ask which one in a single line. When none fits, work with the Chatfuel tools and playbooks directly and say plainly what Chatfuel can’t do yet.
