---
title: "I Replaced ManyChat with Claude + Composio for Instagram Comments and DMs"
source: https://www.notion.so/composio/I-Replaced-ManyChat-with-Claude-Composio-for-Instagram-Comments-and-DMs-431f261a6dfe800893b3ca885f35bc3c
notion_page_id: 431f261a-6dfe-8008-93b3-ca885f35bc3c
last_synced: 2026-12-09T13:13:46Z
---

If you run an Instagram page, you already know how this goes. You post a reel, tell people to "comment LINK and I'll send it to you", and then spend the whole evening sending the same link to 100’s of people. 🫠

> 👀 I don't know about you, but I'm too shy to even comment "LINK" and such on any posts. I much prefer DMs, and I have covered that as well in this project.

ManyChat helps with this, but you still have to build flows with triggers, keywords, and conditions. If someone types "where do I get this?" instead of "LINK", the bot might just ignore them.

So I built my own version. You tell it what you want in plain English, Claude understands the comments and DMs, and Composio handles the Instagram side of things. It's open source, so you can run it yourself.

> ℹ️ And you know what? For such stuff, Jev handles sentence gist even better than any Claude model. But since most of us usually have Claude handy, I'm going to use it in this project.

Here's what we're going to end up with:

[![ManyChat alternative built with Claude and Composio: demo video](https://img.youtube.com/vi/pXIPyVnZKN0/hqdefault.jpg)](https://www.youtube.com/watch?v=pXIPyVnZKN0)

> Source Code: [manychat-claude-composio-alternative](https://github.com/shricodev/manychat-claude-composio-alternative)

If you're interested, let's get into it!

## What's Covered

- What this thing actually is
- Everything it can do
- How to try it in 2 minutes (no Instagram account needed)
- How to run it on your real Instagram account
- A few Instagram rules you can't ignore

## What Is It?

It's an Instagram assistant that answers your comments and DMs for you, in your own voice. There are only three parts to it:

- **Claude** - the brain. It reads the comment, understands what the person wants, and writes the reply.
- **Composio** - the body. It connects your Instagram account and does the actual reading and sending. You never touch API tokens or any Meta developer stuff.
- **You** - you approve, edit, take over, or pause everything whenever you want.

Setting up an automation is just typing what you want, like this:

> Whenever someone asks for my free template on my latest reel, send them the download link privately and leave a friendly comment letting them know. Don't message people who are just complimenting the reel.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/i-replaced-manychat-with-claude-composio-for-instagram-comments-and-dms/01-builder-start.png)

Claude turns that into an automation you can read like a normal sentence (when this happens, if the person wants this, then do that), so you always know what it's going to do before you turn it on.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/i-replaced-manychat-with-claude-composio-for-instagram-comments-and-dms/02-builder.png)

## What Can It Do?

### Comment to DM

Instead of relying on exact keyword matches, it understands what someone is asking for in a comment. So people don't necessarily have to comment "TEMPLATE" to receive your template link.

And it only posts the public reply after the DM has been successfully sent.

### Automatic DM replies

You can add information about your business, products, FAQs, and links, which the AI then uses to answer incoming DMs. It's restricted to the information you've provided, so you don't have to worry about it making up discounts, prices, or links.

### Human handoff

There are certain conversations I'd rather handle myself, and that's something I wanted to account for while building this. Refund requests, complaints, and messages asking for human support are handed back to you instead of being answered automatically.

I also tested a few prompt injections through Instagram comments. None of them triggered a reply.

### A unified inbox

You can manage both comments and DMs from the same inbox. Pending replies can be approved, edited, regenerated, or discarded.

There's also a **Take over** option that lets you continue a conversation yourself without the AI interfering.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/i-replaced-manychat-with-claude-composio-for-instagram-comments-and-dms/03-inbox.png)

### A few other useful features

- New automations require manual approval by default. You can enable automatic replies once you're comfortable with how they work.
- You can test automations with sample comments without actually sending anything.
- There's a global pause button to disable all automatic replies at once.
- The activity page keeps a record of what was sent or skipped, or what failed, along with the reason.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/i-replaced-manychat-with-claude-composio-for-instagram-comments-and-dms/04-activity.png)

## Try It in 2 Minutes (Demo Mode)

You don't need an Instagram account or a single API key for this part. You only need Node.js (version 20 or newer) and pnpm installed.

Run the following commands:

```bash
git clone https://github.com/shricodev/manychat-claude-composio-alternative
cd manychat-claude-composio-alternative
pnpm install
cp .env.example .env.local
pnpm dev
```

Now open `http://localhost:3000` and click **Explore the demo**. You get a pretend creator who sells Notion templates, with comments, DMs, and replies waiting for approval already in there. You can click **Simulate an interaction** to throw a new comment at it and watch what happens.

> ℹ️ Everything in demo mode is simulated. Nothing is sent to Instagram, and there's a banner on top so you never mix it up with the real thing.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/i-replaced-manychat-with-claude-composio-for-instagram-comments-and-dms/05-overview.png)

Feel free to play around and break things here, since it's all fake data. 🙂

## Run It on Your Real Instagram

Once you've seen the demo, here's how to run it on your own account.

### What you need

- An Instagram **Creator or Business** account. It's free, and you can switch in your Instagram settings. You don't need any paid Instagram plan.
- A [Composio API key](https://dashboard.composio.dev)
- An Anthropic API key (this is for Claude)
- A Supabase project (for sign-in and the database)
- A Trigger.dev project (this is what checks Instagram in the background)

> 💁 Personal Instagram accounts won't work. That's Instagram's rule, not mine.

### Step 1: Add your keys

Open the `.env.local` file you created earlier and fill in the keys. Every line has a small note telling you what goes where.

### Step 2: Set up the database

Run the following command:

```bash
pnpm db:migrate
```

### Step 3: Start the app

```bash
pnpm dev
```

And in a second terminal:

```bash
pnpm trigger:dev
```

The second command is what keeps checking Instagram for new comments and DMs, even when you close the tab.

### Step 4: Connect your Instagram

Create an account in the app, click **Connect Instagram**, log in, and approve. Composio handles the login for you, so for your own account, there's no Meta developer app to create.

> ⚠️ **NOTE:** Check which Instagram account you're logged into in your browser before you approve. Also, in your Instagram settings, search for "connected tools" and turn on **Allow access to messages**, or your DMs won't work.

### Step 5: Create your first automation

Save your link under **Knowledge**, describe what you want, test it with a sample comment, and turn it on. Then comment on your own reel from another account. Within about 5 minutes, the reply shows up in your **Inbox**, waiting for you to approve it. 🎊

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/i-replaced-manychat-with-claude-composio-for-instagram-comments-and-dms/06-knowledge.png)

## A Few Instagram Rules To Know

These come from Instagram itself, so every tool has to live with them.

- **It's not instant.** The app checks for new comments and DMs every 5 minutes.
- **DMs have a 24-hour window.** You can only reply to a DM within 24 hours of the person's last message.
- **One private reply per comment.** And it has to go out within 7 days of the comment.
- **Old DMs can't be answered.** Only DMs that arrive after you connect your account count. This one took me a while to figure out. 🤧
- **Other people's accounts need Meta's approval.** Running it for your own account works right away. Offering it to other creators means going through Meta's App Review.

## Conclusion

That's pretty much it. You write one sentence, Claude understands your comments and DMs, Composio does the Instagram work, and you get your time back. You're still the one in charge, though, since it asks before sending, hands you the tricky conversations, and can be paused any time.

You can find the entire source code here: [manychat-claude-composio-alternative](https://github.com/shricodev/manychat-claude-composio-alternative)

The whole thing is pretty user-friendly. I've made it in such a way that even non-technical people can easily use and configure it. Please let me know if you run into any problems. I'll help you sort them out myself. 🙌

That's all for this one. I'll see you in the next. ✌
