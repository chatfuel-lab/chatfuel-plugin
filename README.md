# Chatfuel

Chatfuel runs an AI assistant in your Instagram, WhatsApp, Facebook Messenger and TikTok DMs. This plugin lets you set it up and work with it from your AI chat: it brings the official Chatfuel connector and guided use cases built on it.

## What you can do

Just say what you need. For example:

- "Who is waiting on me in my inbox right now?"
- "Set up comment-to-DM for my next Instagram reel: they comment GUIDE and get the link."
- "People ask me the price and then disappear."
- "Send me a brief of yesterday's DMs."

The plugin has these skills:

| Skill | For |
| --- | --- |
| `getting-started` | Connect Chatfuel, create or pick your bot, connect a channel, see what to do first |
| `inbox` | Who is waiting for an answer, in what order, with a draft for each |
| `auto-replies` | How the AI answers DMs: your voice, prices, FAQ, welcome messages |
| `comments` | Comment-to-DM funnels, giveaways, waitlists, replies to every comment |
| `sales` | Selling in DMs: prices, payment links, product recommendations, follow-ups |
| `booking` | Appointments booked in the chat, calls with a brief |
| `ads` | Click-to-chat ads, comments under ads, conversion events for Meta |
| `reports` | What customers write about, missed sales, daily and weekly summaries |
| `crm-and-email` | Leads from the chats to a CRM, a sheet or email |

## What the Chatfuel connector can do

The plugin's connector reads and changes your Chatfuel account. In plain words, it can:

- **Read** your workspaces and bots, the bot's settings, knowledge base, products and services, chats and contacts, leads, bookings, your Instagram and Facebook posts and your team members.
- **Change your bot**: create a workspace and a bot, turn the AI on or off, and change how it replies (instructions, company info, FAQ, business hours, reply rules, follow-ups, handing chats to a person, collecting contacts, booking rules, comment replies, Meta conversion events).
- **Send** messages to your customers in their Instagram, WhatsApp, Messenger or TikTok chats, and WhatsApp template messages.
- **Publish** a post or a reel to your connected Instagram account.
- **Delete** products and services from your catalog, specialists, and services from your booking setup, and overwrite settings it changes.
- **Change contacts and chats**: set a lead's stage, note and contact fields, change a booking's status, take a chat over from the AI and hand it back.
- **Change access**: create a link that connects your Instagram, Facebook, WhatsApp or TikTok account to your bot. The link works for 24 hours and anyone who has it can connect their own account, so give it only to the account's owner. It does not invite people or change team roles.
- **Upload** images and files you give it, for posts, products and messages.

It does not make or take payments. It can put a payment link you give it into a message.

The assistant shows every change before it makes it and waits for your yes. A message or a post goes out only after you approve its exact text.

## Setup

1. Install the plugin. In Claude Code:

   ```
   /plugin install chatfuel --marketplace chatfuel-lab/chatfuel-plugin
   ```

2. Connect the Chatfuel connector that comes with it and sign in with your Chatfuel account. A new account can be made on the same screen.
3. Say "get started with Chatfuel" or ask for any task above.

The connector is Chatfuel's MCP server at `https://mcp.chatfuel.com/panel` with OAuth sign-in. Some use cases also use another service (Google Sheets, HubSpot, Gmail, Slack and others) through its own connector.

## Links

- Documentation: https://chatfuel.com/docs/mcp/how-to-connect-chatfuel-to-ai-assistants-with-mcp
- All use cases: https://chatfuel.com/skills
- Privacy policy: https://chatfuel.com/privacy-policy
- Terms of use: https://chatfuel.com/terms-of-use
