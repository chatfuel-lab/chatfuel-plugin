---
name: booking
description: "Sets up booking in Chatfuel chats and prepares for calls: customers pick a service and a time in WhatsApp or Instagram DMs, a quiz or a reel that leads the people who fit to a consultation, who booked through Calendly and who did not, and a short brief from the chat before each call in Calendly or Google Calendar. Use when the user mentions appointments, bookings, scheduling, free slots, consultations, discovery calls, or Calendly."
---

# Bookings and calls

Use cases for appointments booked in the chat and calls that start with a brief.

## Before you start

- These use cases run on the Chatfuel connector of this plugin. If its tools (`list_bots`, `get_bot`) are not available, or the user has no Chatfuel bot yet, follow the getting-started skill first.
- When a use case names a Chatfuel playbook, read it with `get_playbook` before its first step.
- Before any change to the bot, any message to a customer and any write to another app, show exactly what will happen and wait for the user’s explicit yes. Reads need no yes.
- Use only what the account and the chats show. Never make up results.

## Pick the use case

| Use case | What it does | The user might say |
| --- | --- | --- |
| [WhatsApp booking](references/whatsapp-booking.md) | Book clients on WhatsApp when you're busy. Versions: Clinic assistant, Salon bookings. | I lose clients because I answer WhatsApp too late. |
| [Bookings in DMs](references/dm-booking.md) | Take bookings in your Instagram DMs. Versions: Quotes for home services. | People ask me for a slot in my DMs and I answer when the day is already gone. |
| [Reel to calls](references/reel-to-calls.md) | Get calls from your Reel. Versions: Booking link for CALL, Coaching spots, Calls from DMs, Treatment promo, Property viewings, Empty tables, Demo, then a call. | I want people who comment on my Reel to book a call with me. |
| [Quiz to consultation](references/quiz-to-call.md) | Run a quiz in DMs and book the paid consultation. Versions: Quiz results. | Run a quiz in DMs and book the paid consultation |
| [Calendly: who booked](references/calendly-who-booked.md) | See who got your Calendly link and never booked. | I send my Calendly link in DMs and I never know who actually booked. |
| [Before each call](references/before-each-call.md) | See what each person wrote in DMs before your call. | I get on calls without remembering what the person wrote to me in DMs. |

Pick the one closest to what the user said, open its file and follow it step by step. When two fit, ask which one in a single line. When none fits, work with the Chatfuel tools and playbooks directly and say plainly what Chatfuel can’t do yet.
