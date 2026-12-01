---
name: inbox
description: "Finds the Chatfuel chats on Instagram, WhatsApp and Messenger that wait for a person and drafts the replies: a daily check of unanswered DMs, the few people worth a reply today, brand and partner messages, commenters who never got a DM, people who went quiet, passing a chat to a teammate, and the waiting list posted to Slack or turned into Asana, ClickUp or Pipedrive tasks. Use when the user asks who is waiting for an answer, which chats to reply to first, about unanswered or missed messages, live chat, or handing a customer to a person."
---

# Who to answer in your DMs

Use cases for whoever answers the chats: who is waiting, in what order, and a draft for each.

## Before you start

- These use cases run on the Chatfuel connector of this plugin. If its tools (`list_bots`, `get_bot`) are not available, or the user has no Chatfuel bot yet, follow the getting-started skill first.
- When a use case names a Chatfuel playbook, read it with `get_playbook` before its first step.
- Before any change to the bot, any message to a customer and any write to another app, show exactly what will happen and wait for the user’s explicit yes. Reads need no yes.
- Use only what the account and the chats show. Never make up results.

## Pick the use case

| Use case | What it does | The user might say |
| --- | --- | --- |
| [Daily check](references/daily-check.md) | Shows who is waiting on you, in the order to answer. | Who is waiting on me in my inbox right now? |
| [Worth a reply](references/worth-a-reply.md) | Finds the people worth your personal reply. | Show me who wrote something worthwhile in the last 24 hours: ready to pay, wants a call, a partnership. Skip the rest. |
| [Brand deals](references/brand-deals.md) | Find the brand deals you missed in your DMs. | Brands and partners write to me and I miss it. |
| [Comment gap](references/comment-gap.md) | Finds people who commented but got no DM. | My reel took off and it's full of comments. Who never got to talk to me? Give me the list, I'll write to them myself. |
| [Quiet commenters](references/quiet-commenters.md) | Finds quiet commenters worth a personal message. | My bot replied to a hundred people under a reel and almost all of them went silent. Who is worth one personal message? Give me five, I'll write to them myself. |
| [Pass to a person](references/pass-to-teammate.md) | Pass tough chats to a person. | Some chats need a person, and my assistant keeps answering them. |
| [Waiting chats to Slack](references/waiting-in-slack.md) | Send the chats that wait for a person to Slack. | Chats that need a person sit in Chatfuel and my team finds out too late. |
| [Unanswered as tasks](references/unanswered-as-tasks.md) | Turn unanswered enquiries into tasks with an owner. | Enquiries get lost because nobody on my team owns them. |

Pick the one closest to what the user said, open its file and follow it step by step. When two fit, ask which one in a single line. When none fits, work with the Chatfuel tools and playbooks directly and say plainly what Chatfuel can’t do yet.
