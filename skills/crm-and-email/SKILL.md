---
name: crm-and-email
description: "Moves people from Chatfuel chats into other tools: new WhatsApp contacts into a Google Sheet or into HubSpot or Pipedrive, the DM history as a note on the CRM deal, the freebie sent again by Gmail, Mailchimp or Kit, a personal email for people the bot can no longer message, and an email draft for each lead. Use when the user wants leads from Instagram or WhatsApp in a CRM or a spreadsheet, or followed up by email."
---

# Chats to your CRM, sheet and email

Use cases that carry people from the chats into a CRM, a sheet or an inbox.

## Before you start

- These use cases run on the Chatfuel connector of this plugin. If its tools (`list_bots`, `get_bot`) are not available, or the user has no Chatfuel bot yet, follow the getting-started skill first.
- When a use case names a Chatfuel playbook, read it with `get_playbook` before its first step.
- Before any change to the bot, any message to a customer and any write to another app, show exactly what will happen and wait for the user’s explicit yes. Reads need no yes.
- Use only what the account and the chats show. Never make up results.

## Pick the use case

| Use case | What it does | The user might say |
| --- | --- | --- |
| [WhatsApp to a sheet](references/whatsapp-to-sheet.md) | Log new WhatsApp enquiries in a spreadsheet. | I keep my enquiries in a spreadsheet and copy them from WhatsApp by hand. |
| [WhatsApp to your CRM](references/whatsapp-to-crm.md) | Add new WhatsApp enquiries to your CRM. | New enquiries sit in WhatsApp and never reach my CRM. |
| [DM history on the deal](references/dm-history-on-deal.md) | Put the DM history on the deal before a call. | My sales calls start cold because the DM history never reaches the CRM. |
| [Email the freebie](references/email-the-freebie.md) | Email your freebie to everyone who left an address in DMs. | People leave their email in my DMs to get my freebie, and then nothing arrives in their inbox. |
| [Carry on by email](references/carry-on-by-email.md) | Carry on by email when the DM window closes. | People go quiet in my DMs, the window to message them closes, and the lead is gone. |
| [Email draft per lead](references/email-draft-per-lead.md) | Draft a personal email for every warm enquiry. | Good enquiries come in through DMs and I never get to write them a proper follow-up. |

Pick the one closest to what the user said, open its file and follow it step by step. When two fit, ask which one in a single line. When none fits, work with the Chatfuel tools and playbooks directly and say plainly what Chatfuel can’t do yet.
