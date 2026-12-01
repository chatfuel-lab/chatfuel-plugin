---
name: reports
description: "Reads Chatfuel chats and reports what is in them: a DM brief for the owner, an audit of dead ends and missed revenue, a brand report of interest, questions and objections, friends versus leads, audience groups, content ideas from DM questions (to Notion or Google Sheets), a weekly sheet of chats, and yesterday's summary by email or Slack. Use when the user asks what customers write about, how the inbox or the bot is doing, or for a report, summary, analytics or insights from DMs."
---

# Reports from your chats

Use cases that read the chats and tell the owner what is in them.

## Before you start

- These use cases run on the Chatfuel connector of this plugin. If its tools (`list_bots`, `get_bot`) are not available, or the user has no Chatfuel bot yet, follow the getting-started skill first.
- When a use case names a Chatfuel playbook, read it with `get_playbook` before its first step.
- Before any change to the bot, any message to a customer and any write to another app, show exactly what will happen and wait for the user’s explicit yes. Reads need no yes.
- Use only what the account and the chats show. Never make up results.

## Pick the use case

| Use case | What it does | The user might say |
| --- | --- | --- |
| [DM brief](references/dm-brief.md) | Shows what needs you in your DMs, on one page. | Brief me on my DMs. |
| [Inbox leaks](references/inbox-audit.md) | Shows where your DMs are losing money. | Where am I losing money in my inbox right now? |
| [Missed revenue](references/missed-revenue.md) | Counts the money you left in DMs this week. | Don't tell me about leaks. Tell me how much money I left on the table in my inbox this week. |
| [Brand report](references/brand-report.md) | Builds a brand report from your DMs. | Find every mention of price, refunds and competitors. Build a brand report: what people said about the product in DMs. |
| [Friends or leads](references/friends-or-leads.md) | Tells friends and partners apart from leads. | Split the people in my recent chats by whether I follow them: friends and partners on one side, leads on the other. |
| [Audience groups](references/audience-groups.md) | Splits everyone who wrote you into groups. | Split everyone who wrote to me into groups and tell me what to do with each. |
| [Content ideas from DMs](references/content-ideas-from-dms.md) | Turn what people ask into next week's content ideas. | I run out of post ideas while my DMs are full of questions. |
| [Weekly sheet](references/weekly-chat-sheet.md) | Turn the week's chats into a sheet by topic. | I want to see what my customers asked about this week without reading every chat. |
| [Yesterday by email](references/yesterday-by-email.md) | Get yesterday in your DMs as one email. | I want to know what happened in my DMs yesterday without opening every chat. |

Pick the one closest to what the user said, open its file and follow it step by step. When two fit, ask which one in a single line. When none fits, work with the Chatfuel tools and playbooks directly and say plainly what Chatfuel can’t do yet.
