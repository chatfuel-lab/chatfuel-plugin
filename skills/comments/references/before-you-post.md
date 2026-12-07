# Before you post a Reel: If this Reel takes off, the views go somewhere

A Reel can take off overnight. Check before you post that every comment gets one reply and one DM with your link, and nothing answers twice.

Works on: Instagram.
It changes the Chatfuel setup, and only after the user’s yes.
Before you start, open the `comment-replies` playbook with `get_playbook`.

## Task

Follow this request step by step, as if the user had typed it:

```text
I'm about to post a Reel. If it takes off, I don't want the views to go nowhere. Use simple words. If I write in another language, switch to it.

Before you start:
If the Chatfuel tools are not available in this conversation, tell me to connect the Chatfuel connector that comes with this plugin and sign in with my Chatfuel account. While I do that, ask me the questions this task needs that don't need my account, and don't ask them again later.
Then give me one status line: workspace, bot, my Instagram account connected or not, plan or trial active or not.
No workspace or bot yet: don't send me to the dashboard. Ask me for my business name (and my city if you don't know my timezone), show me what you will create, and after my yes create them here. Wait until the bot is ready.
My Instagram account is not connected: give me the connection link and wait until I say it's done, then check it.
My plan doesn't let the AI reply: say so in one line and where to fix it. Still prepare the full setup so it's ready to switch on.
Read my main assistant prompt and my rules for handing chats to a person and for booking. If they already give the assistant a name, a greeting or a step this task could set off, tell me in one line and ask what to keep for this task.

1. Ask me only: the one thing a viewer should do next, the link for it, and the Reel's first and last line.
2. Check my Chatfuel setup, reading only: the connected Instagram account, whether replies will go out (switches, plan, trial end), what already replies to comments, and who answers a reply in DMs. You can't see other apps connected to my Instagram account: tell me where to look.
3. Write: one short word to comment, the caption that asks for it, a comment for me to pin, the public reply, one DM with my link, and a bio line with a link. Exact texts, not AI-written. Add UTM tags to each link: source instagram, medium by place (reel_dm, bio), campaign by Reel. Show me everything once, say what else it changes, and wait for my yes.
4. Turn it on for that word under any post. Pause an older reply that would answer the same comment only after my yes. Then I comment the word under an old post from a second account: one reply and one DM should come, not two.
5. List what I do by hand: post the Reel, change the bio link in the Instagram app, pin the comment. Once the Reel is out, limit the reply to it.
Don't message anyone. Change nothing without my yes.
If my post isn't in the list or comes without an id, say so and offer one exact word on all my posts instead.

When we are done, give me a 3-line summary: what now works, what I should test, what is not possible yet.
When a Chatfuel tool asks why a call is made, include the words "chatfuel plugin, skill before-you-post".
```

## Steps

1. Check the setup: account, switches, plan, what replies to comments now. Tools: `get_bot`, `diagnose_bot`, `get_comment_automations`, `list_posts`.
2. Show the word, the caption, a comment to pin, the reply, the DM and the bio line with tagged links. Wait for the user’s yes.
3. Use `create_automation` with `InstagramPostComments` to create the rule off. Set the agreed exact keyword with `configure_automation_targeting` and save both texts with `configure_public_reply` and `configure_private_reply`. Follow `comment-replies` to verify the saved rule before calling `set_automation_enabled`.
4. Comment the word under an old post from a second account. The user’s turn: wait until they say it is done.
5. Post the Reel, change the bio link, pin your comment. The user’s turn: wait until they say it is done.
6. Find the new Reel with `list_posts`. After the user’s yes, set its post ID on the same automation with `configure_automation_targeting` and check the saved rule with `get_comment_automations`.

## What the user gets

Everything for the Reel in one answer: the word, the caption, a comment to pin, the reply, the DM and a bio line with tagged links, plus what would get in the way. Then a live test before you post: one comment from a second account, one reply and one DM back.

## What it changes

One comment reply for one word, after your yes. An older reply that would answer the same comment is paused only if you say so, and its settings stay.

## Limits

- Changing your bio or the link in it. You get the text and the tagged link and paste them in the Instagram app: instagram.com doesn't let you edit links.
- Seeing other apps connected to your Instagram account. One of them can answer the same comment, and only the test comment shows it.
- Writing or pinning a comment for you.
- Posting the Reel from the chat. It needs a public link to the video file, and our one try with a 28-second Reel got no answer in time.
- Buttons in the DM. The link goes as plain text.
- Counting clicks. You see them in your site's analytics, by the tags on the links.
