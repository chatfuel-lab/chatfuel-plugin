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

The assistant shows every change before it makes it and waits for your yes.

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
