---
title: "How to automate posting on TikTok, Instagram, and YouTube from One Connector from Claude, ChatGPT, Grok"
source: https://www.notion.so/composio/How-to-automate-posting-on-TikTok-Instagram-and-YouTube-from-One-Connector-from-Claude-ChatGPT-G-443f261a6dfe806cab3ac8ec7fb4452e
notion_page_id: 443f261a-6dfe-806c-ab3a-c8ec7fb4452e
last_synced: 2026-12-31T07:07:47Z
---

Posting the same video to TikTok, Instagram, and YouTube is boring. Even posting to a single platform feels like too much manual work considering how much we're automating nowadays.

You upload it three times, write three captions, and click through three different apps. Every single time.

In this guide, I will share the process for doing all of that from a single prompt, using [Composio](https://composio.dev/) as the only connector. You can post to just one platform or all three. It works with Claude, ChatGPT, Codex, OpenCode, Cursor, and pretty much anything that supports MCP.

So, let's begin.

[![Watch on YouTube](https://img.youtube.com/vi/kf_Fb8-MkPs/hqdefault.jpg)](https://www.youtube.com/watch?v=kf_Fb8-MkPs)

## How it works

You add Composio to your AI tool once. After that, you just tell it what to post and where, and it takes care of the rest.

Composio handles the login for each platform, so you don't need to create a developer app on any of them to get started.

## Before you start

You'll need:

- A [Composio account](https://dashboard.composio.dev/)
- A vertical video in Google Drive, up to 3 minutes long
- An account on whichever platform you want to post to:
  - A TikTok account
  - An Instagram **Business** or **Creator** account
  - A YouTube channel

> 💁 **NOTE:** Personal Instagram accounts won't work here. You can switch to a professional account from the Instagram settings.

## Step 1: Add Composio to your AI tool

Every tool uses the same Composio account. Pick the one you use and skip the rest.

For most of them, all you need is this MCP URL:

```text
https://connect.composio.dev/mcp
```

### Claude (Web, Desktop, and Cowork)

1. Open [this link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Composio&connectorUrl=https:%2F%2Fconnect.composio.dev%2Fmcp). It opens the connector dialog with everything already filled in.
2. Click **Add**, then **Connect**, and sign in to Composio.

If the link doesn't work for you, go to **Customize -\> Connectors**, click **+**, select **Add custom connector**, and enter `Composio` as the name with the URL above.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-automate-posting-on-tiktok-instagram-and-youtube/01-image.png)

### ChatGPT

Install the [Composio plugin](https://chatgpt.com/plugins/plugin_asdk_app_6a58503580c08191b78cc5bdaf4eba6e) and click **Allow access** when it asks you to authenticate.

Then start your prompts with `@Composio`.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-automate-posting-on-tiktok-instagram-and-youtube/02-image.png)

### Claude Code

```bash
claude mcp add --scope user --transport http composio https://connect.composio.dev/mcp
```

Then run `/mcp` inside Claude Code, select `composio`, and authenticate.

Prefer the CLI? Paste this into Claude Code instead, and it'll set everything up for you:

```text
Install the Composio CLI: curl -fsSL https://composio.dev/install | sh, then run composio login.
```

### Codex

```bash
codex mcp add composio --url https://connect.composio.dev/mcp
```

This should open your browser to sign in. If it doesn't, run `codex mcp login composio`.

The CLI prompt from the Claude Code section works here too.

### OpenCode

```bash
opencode mcp add composio --url https://connect.composio.dev/mcp
opencode mcp auth composio
```

### Cursor

Install the [Composio plugin](https://cursor.com/marketplace/composio) from the Cursor marketplace and authorize it in your browser.

If you'd rather do it manually, add this to `~/.cursor/mcp.json`, then log in to Composio from Cursor's MCP settings:

```json
{
  "mcpServers": {
    "composio": {
      "url": "<https://connect.composio.dev/mcp>"
    }
  }
}
```

### Anything else

If your tool supports remote MCP servers with OAuth, paste the same URL and you're good. [OpenClaw](https://composio.dev/toolkits/tiktok/framework/openclaw) and [Grok Bot](https://composio.dev/toolkits/tiktok/framework/grok-bot) have their own Composio plugins.

## Step 2: Connect your accounts

From here on, everything is the same no matter which tool you picked.

I'll use all three platforms in the examples below, but if you only want to post to YouTube, for example, just connect YouTube and Google Drive.

Ask:

> Connect my TikTok, Instagram, YouTube, and Google Drive accounts using Composio. Give me the authorization links.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-automate-posting-on-tiktok-instagram-and-youtube/03-image.png)

Open each link, sign in, and approve the permissions. The connections persist, so you don't have to repeat this every time.

Now, make sure you've connected the right accounts:

> Check my TikTok, Instagram, and YouTube connections. Show me the account name for each one, and the privacy levels TikTok allows. Don't post anything.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-automate-posting-on-tiktok-instagram-and-youtube/04-image.png)

If you're using TikTok, keep an eye on the privacy levels. If you only see `SELF_ONLY`, you can't post publicly to TikTok straight from the prompt. No worries, we'll use drafts for that.

## Step 3: Post your video

Here's the prompt. Just remove the platforms you don't want to post to:

```text
Take this video from my Google Drive: [DRIVE_LINK]

Post it to:
- TikTok, as a draft
- Instagram, as a Reel
- YouTube, as a private Short

Write a separate caption for each platform. For YouTube, write a title and description too.

Show me everything first, and don't upload anything until I approve.
```

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-automate-posting-on-tiktok-instagram-and-youtube/05-image.png)

Read through the captions, ask for changes if something sounds off, and approve it.

> ⚠️ **NOTE:** Instagram has no draft or private option here. Once you approve, the Reel goes live. If you're just testing, use a test account.

Videos take a little while to process, so once it's done, ask for the final status:

> Check if all the uploads went through. Give me the links for Instagram and YouTube.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-automate-posting-on-tiktok-instagram-and-youtube/06-image.png)

To finish the TikTok one, open the TikTok app, find the video in your inbox, paste the caption, and post it. The caption doesn't carry over with drafts, so copy it from the chat.

And once you're happy with the YouTube one, just switch it to public.

## What about photos?

This guide is mostly about videos, but photos work too. Well, on some of them.

**Instagram** is the easy one. You can post a single photo, or a carousel with 2 to 20 of them:

```text
Post these photos from my Google Drive to Instagram as a carousel: [DRIVE_FOLDER_LINK]

Write a caption, and show me the order and the caption before posting.
```

Just make sure they're JPEGs. For carousels, keep the aspect ratio between 4:5 and 1.91:1.

**TikTok** is a bit annoying. It only accepts photos from a domain you've verified with TikTok, so a Google Drive link won't work. The easier way is to turn your photos into a short vertical slideshow and post it as a video, using the same prompt from Step 3. I wouldn't bother.

And **YouTube**... come on, it's YouTube. 😏

## What each platform allows

This is the part that can trip you up, so here's a quick look:

| Platform | Can you keep it private? | Photos? | Good to know |
| --- | --- | --- | --- |
| TikTok | Yes, as a draft or private | Only from a verified domain | Public posting only works if TikTok has audited the app you're connected through |
| Instagram | No, it goes live right away | Yes, up to 20 in a carousel | Business and Creator accounts only |
| YouTube | Yes, private or unlisted | Nope | Vertical or square videos up to 3 minutes become Shorts |

> ℹ️ YouTube also locks uploads to private if they come from an API project it hasn't verified. If you can't switch your video to public, that's most likely why. In that case, you'll need [your own OAuth app](https://composio.dev/auth/youtube) that has passed Google's audit.

## Put it on autopilot (Optional)

If your AI tool supports scheduled tasks, you can run the same thing every day.

Create a **Ready to Post** folder in Google Drive, drop your videos there, and schedule this (again, only include the platforms you use):

```text
Every day at 10 AM, take the oldest video from my "Ready to Post" folder in Google Drive.

Send it to my TikTok drafts and upload it to YouTube as private. Write a caption for each, plus one for Instagram.

Don't post to Instagram. Send me the captions and wait for my approval.

Once the uploads go through, move the video to my "Posted" folder.
```

I'd leave Instagram out of the automatic part, since the Reel goes live right away. 👀

## FAQ

### Do I need a developer account on each platform?

No. Composio provides managed OAuth for all three. You can still bring your own OAuth app if you need it.

### Why is my TikTok post only visible to me?

TikTok only allows private `SELF_ONLY` posts from apps it hasn't audited. Send the video to your drafts and post it from the TikTok app instead.

### Can I use a video from my computer?

The easiest way is to put it in Google Drive first, since that way the prompt stays the same in every tool.

### Can I post photos too?

On Instagram, yes. For TikTok, turn them into a slideshow video first.

### Can I post to just one or two platforms?

Yes. Just remove the ones you don't want from the prompt.

---

And that's it! One connector, one prompt, and your video is on whichever platforms you want. 🎉
