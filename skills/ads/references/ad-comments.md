# Comments under ads: Reply to comments under your ads

You pay for every comment on an ad. Each one gets a reply under it and a DM that turns interest into a conversation.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, open the `comment-replies` playbook with `get_playbook`.

## Task

Follow this request step by step, as if the user had typed it:

```text
People comment on my ads and nobody answers them. Make Chatfuel reply under my ads and send a DM. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Show me the ad posts you can find and whether they get a reply now. Tell me if my plan lets the assistant write replies itself.
2. Ask me which ad posts to cover, what my ads sell, what the public reply and the DM should say, and what link to send.
3. Write the public reply and the DM. Show which ad posts it will cover, whether other comments keep getting replies, and whether the assistant starts answering my DMs. Wait for my yes.
4. Save it for the agreed ad posts and turn it on only after checking the saved settings. Then tell me how to verify it with a real comment.
5. Tell me what to check tomorrow.
Never state a price or an offer I didn't give you. Don't message anyone. Don't change anything that already works without asking me.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill ad-comments".
```

## Steps

1. Check with `get_bot` that Instagram is connected. Use `list_posts` with `kind: "ads"` to find the Instagram media IDs, then read the current rules with `get_comment_automations`.
2. Confirm the ad posts, public reply and DM with the user. Get their yes before saving.
3. Use `create_automation` with `InstagramPostComments` to create the rule off, or reuse an existing custom for exactly those ad posts. Use `configure_automation_targeting` with the selected media IDs in `postIDs`. Save the replies with `configure_public_reply` and `configure_private_reply`. Follow `comment-replies` to verify the saved rule before calling `set_automation_enabled`.
4. Comment on your own ad from a second account. The user’s turn: wait until they say it is done.

## What the user gets

The reply and the DM for the agreed ad posts, plus a live check with a real comment.

## What it changes

Replies to comments on the ad posts you approved.

## Limits

- The rule covers the Instagram ad posts you select. If an ad has no available media ID, leave it out and tell the user. New ad posts need to be added to the rule.
