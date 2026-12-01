---
name: auto-replies
description: "Sets up how the Chatfuel AI assistant answers DMs on Instagram, WhatsApp and Facebook Messenger: replies in the owner's own voice, the daily questions learned from past chats, shipping and returns, restaurant hours, dishes and delivery area, a WhatsApp welcome with options, a welcome menu of reply words, a word from the Instagram bio, and a doc of the questions the AI could not answer. Use when the user wants the bot to answer customers, sound like them, answer FAQs, greet new chats, or fix wrong or missing answers."
---

# How the AI answers your DMs

Use cases that teach the AI assistant what to answer and how it should sound.

## Before you start

- These use cases run on the Chatfuel connector of this plugin. If its tools (`list_bots`, `get_bot`) are not available, or the user has no Chatfuel bot yet, follow the getting-started skill first.
- When a use case names a Chatfuel playbook, read it with `get_playbook` before its first step.
- Before any change to the bot, any message to a customer and any write to another app, show exactly what will happen and wait for the user’s explicit yes. Reads need no yes.
- Use only what the account and the chats show. Never make up results.

## Pick the use case

| Use case | What it does | The user might say |
| --- | --- | --- |
| [Your voice](references/your-voice.md) | Teaches your bot to write the way you write. | Make my bot sound like me, not like a help desk. |
| [Daily questions](references/daily-questions.md) | Answer the questions you get every day. Versions: Fans, in your voice, Course support, Your rules, Shop on WhatsApp, Price and location, Help links. | People ask me the same questions every day and I can't keep up. |
| [Shipping and returns](references/shipping-returns.md) | Answer shipping and returns questions in your DMs. | Shoppers ask me the same things about shipping and returns all day. |
| [Restaurant questions](references/restaurant-questions.md) | Answer hours, menu and delivery questions on WhatsApp. | Guests ask me about hours, the menu and delivery all day on WhatsApp. |
| [WhatsApp welcome](references/whatsapp-welcome.md) | Reply at once on WhatsApp and offer a booking. | New people write to me on WhatsApp and wait hours for the first reply. |
| [Welcome menu](references/welcome-menu.md) | Greet first-time DMs with a short menu. | My DMs fill up with the same first questions. |
| [Facebook page messages](references/messenger-replies.md) | Answer your Facebook page messages. | My Facebook page gets messages at night and they sit there until morning. |
| [Word from your bio](references/bio-word.md) | Reply when people DM you the word from your bio. | My bio tells people to DM me. I want everyone who writes to get an answer and my link. |
| [Unanswered questions to a doc](references/unanswered-to-doc.md) | Collect what the assistant couldn't answer and approve new answers. | My assistant passes too many questions to me because it doesn't know the answers. |

Pick the one closest to what the user said, open its file and follow it step by step. When two fit, ask which one in a single line. When none fits, work with the Chatfuel tools and playbooks directly and say plainly what Chatfuel can’t do yet.
