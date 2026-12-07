# Funnel for your best reel: They comment a keyword, your link lands in DMs

The simplest funnel: one reel, one word, one link. Set up on that reel only, so the rest of your comments keep working as they do now.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, open the `comment-replies` playbook with `get_playbook`.

## Task

Follow this request step by step, as if the user had typed it:

```text
Set up a keyword comment-to-DM funnel on my best Instagram reel in Chatfuel: list my reels, pick the one that asks people to comment, check what already replies there, show me the keyword, public reply and DM, then turn it on for that reel only. Do not change anything without my yes.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill reel-funnel".
```

## Steps

1. List your reels. Tools: `list_posts`.
2. Check what already replies there. Tools: `get_comment_automations`.
3. Show keyword, reply and DM. Wait for the user’s yes.
4. Use `create_automation` with `InstagramPostComments` to create the rule off, or reuse an existing custom for that Reel only. Set the selected post ID and keyword with `configure_automation_targeting`, then save the agreed texts with `configure_public_reply` and `configure_private_reply`. Follow `comment-replies` to verify targeting and replies with `get_comment_automations` before calling `set_automation_enabled`.
5. Test with a real comment. The user’s turn: wait until they say it is done.

## What the user gets

The keyword, the public reply and the DM for your best reel, then a live test from a second account.

## What it changes

One comment reply on that reel, after your yes.

## Limits

- One reel only. To cover more posts, ask again or run Comment to DM that keeps selling.
- Checking that the person follows you before the link is not available yet.
