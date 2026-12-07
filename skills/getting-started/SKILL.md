---
name: getting-started
description: Starts work with Chatfuel, the AI assistant for Instagram, WhatsApp, Facebook Messenger and TikTok DMs. Checks that the Chatfuel connector is connected and signed in, finds or creates the workspace and the bot, connects the channel, checks that the AI can reply, then offers the use cases that fit the business. Use when the user is new to Chatfuel, has just installed this plugin, asks what Chatfuel can do or how to start, or when another Chatfuel skill finds no Chatfuel tools or no bot.
---

# Get started with Chatfuel

Chatfuel runs an AI assistant in a business's Instagram, WhatsApp, Facebook Messenger and TikTok chats. This plugin brings the Chatfuel connector (tools such as `list_bots`, `get_bot` and `get_playbook`) and the use cases built on it. Talk to the user in their language.

## 1. Check the connector

Call `list_bots`.

- **The tool is not available.** The Chatfuel connector of this plugin is not connected yet. Tell the user to connect it and sign in with their Chatfuel account; a new account can be made on the same sign-in screen. Wait until they say it is done, then call `list_bots` again. Do not try to reach Chatfuel any other way.
- **The call fails with a sign-in or permission error.** Ask the user to reconnect Chatfuel and sign in again, then try once more.
- **It works.** Go on.

While the user connects, ask what the business does and what it wants from its DMs, so you can pick the use case later without asking again.

## 2. Workspace, bot and channel

Read `get_playbook` with the domain `setup` and follow its onboarding:

- Pick the bot. With several bots, ask which one; never guess.
- No workspace or bot yet: ask for the business name (and the city, for the timezone), show what you will create, and create it here only after the user's yes. Wait until `get_bot` says the bot is ready.
- For a channel the user wants to connect, open `get_playbook` with `name: "connect-channel"`. Use the selected bot ID to give the dashboard settings page. Wait for the user to connect their account there, then check the channel with `get_bot`.
- Check whether the AI can reply (`diagnose_bot`). If the plan does not let it reply, say so in one line and carry on.

Before any change, show exactly what will change and wait for an explicit yes.

## 3. Offer what to do next

Give one status line: workspace, bot, connected channels, whether the AI can reply.

Then offer 3 use cases that fit what the user told you, one line each, from the skills below. If they told you nothing, offer a daily check of unanswered chats (inbox), a comment-to-DM funnel for their next post (comments) and teaching the AI their prices and common questions (auto-replies).

| Skill | Use it for | For example |
| --- | --- | --- |
| inbox | Who to answer in your DMs | Daily check, Worth a reply, Brand deals |
| auto-replies | How the AI answers your DMs | Your voice, Daily questions, Shipping and returns |
| comments | Comments to DMs | Comment to DM, Before you post a Reel, Funnel for your best reel |
| sales | Selling in DMs | Sell in DMs, How much, Shop assistant |
| booking | Bookings and calls | WhatsApp booking, Bookings in DMs, Reel to calls |
| ads | Ads and chats | Comments under ads, Chats from ads, Sales signals for Meta |
| reports | Reports from your chats | DM brief, Inbox leaks, Missed revenue |
| crm-and-email | Chats to your CRM, sheet and email | WhatsApp to a sheet, WhatsApp to your CRM, DM history on the deal |

When the user picks one, use that skill. When nothing fits, work with the Chatfuel tools and playbooks directly, and say plainly what Chatfuel can't do yet.
