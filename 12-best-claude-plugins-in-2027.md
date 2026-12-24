---
title: "12 Best Claude Plugins in 2027, With Alternatives to Each"
last_synced: 2026-12-24T07:38:46Z
---

I use Claude Code every day, and I always use a plugin when I work with it. A good plugin gives Claude the instructions for a task, so you do not have to repeat them each time.

In this guide, we show you 12 plugins for design, marketing, writing, video, code, games, and small businesses. For each one, we tell you what it does and how you can install it, and we give you alternatives if it does not fit your work.

## Key points

- Start with one plugin that helps you with a frequent task, and add more only when you need them.
- You can add 11 of these plugins from the Claude directory, and you can add Composio from its own marketplace.
- The plugins are free to install, but some of them use a service that has its own paid plans.
- Read the limits of each plugin before you install it, because some plugins can make changes in your accounts or files.

## The 12 best Claude plugins at a glance

| # | Plugin | Use it to | Price | Made by |
| --- | --- | --- | --- | --- |
| 1 | Composio | Do tasks in many apps, and use paid tools from one wallet | Free plan and paid plans | Composio (our product) |
| 2 | Design | Get design feedback and prepare your designs for developers | Free | Anthropic |
| 3 | Small Business | Manage your cash, invoices, sales, and daily tasks | Free | Anthropic |
| 4 | Marketing | Plan campaigns, write content, and report results | Free | Anthropic |
| 5 | Humanizer | Make AI text sound natural | Free | blader (community) |
| 6 | Canva | Create and edit Canva designs | Free, but some functions need a paid Canva plan | Canva |
| 7 | Engineering | Write standup updates, manage incidents, and record decisions | Free | Anthropic |
| 8 | Social Media Skills | Plan and write posts for each social platform | Free | social-media-skills (community) |
| 9 | Vercel | Build and deploy web apps | Free, but business use needs a paid Vercel plan | Vercel |
| 10 | Telegram | Send messages to Claude Code from your phone | Free | Anthropic |
| 11 | Remotion | Make videos with code | Free for individuals and companies of up to 3 people | Remotion (community) |
| 12 | Unity | Build Unity games | Free, but larger companies need a paid Unity plan | Unity |

## How we chose these plugins

We chose plugins for different types of work, so you can find one for design, text, software, video, games, or business. Each plugin has a public source and clear install steps, and it helps you with a task that people do frequently.

Composio is our product and we put it first, so we also show you its limits and its alternatives.

We used the official documentation, the source files, and the price pages, and we checked them on December 23, 2026. We did not compare the quality of the results, so try a plugin on a real task before you decide to keep it.

## How to install Claude plugins

You can install a plugin in Claude or in Claude Code, and the steps are different for each one.

**In Claude on the web or desktop:** Open the link for the plugin in its section below, and then select **Add**. You can use the plugin directory if you have a Pro, Max, Team, or Enterprise plan, but your organization can limit the plugins that you add. Claude saves the plugin to your account, so you can also use it in Cowork and Claude Code.

**In Claude Code:** Start a session, and then run the commands that we show for the plugin. If you install a plugin this way, it stays on that computer.

## 1. Composio: best for tasks in many apps

*Composio is our product.*

**What it does**

Composio lets Claude Code do tasks in the apps that you use, such as Slack, GitHub, Gmail, Notion, Linear, and Jira. It finds the correct tool for each request and it manages the sign-in for each app, so you can use one plugin for all of them.

It helps you most when one task uses more than one app. For example, you can tell it:

> Take the latest merged PR, open a Linear issue with a summary of it, and post the link to #eng in Slack.

**Composio Instant: paid tools without separate accounts**

Many tools need a paid account or an API key before Claude can use them. With [Composio Instant](https://composio.dev/instant), you have one Composio wallet, and it pays for each tool only when Claude uses it. You can use it to:

- Search the web and read pages, with tools such as Parallel and Firecrawl
- Find leads and company information, with tools such as Apollo
- Get Google results and SEO data
- Create audio and video

You can also use Instant and your own apps in the same task. For example, you can tell Claude:

> Find 10 CTOs at software companies, put them in a Google Sheet, and write a draft email to each one.

The wallet pays for the list of CTOs, and [Composio gives $1 as the price](https://composio.dev/blog/composio-instant) for a list of this type. The Google Sheet and the email drafts use your own accounts.

We also used Instant in Claude when we made this guide. We checked four Google searches and one AI Overview, and the five checks cost $0.00165 in total.

To use Instant:

1. Open your [Composio dashboard](https://dashboard.composio.dev/) and turn on Instant.
2. Connect Composio to Claude with the connector address in the install steps below.
3. Ask Claude to do a task. If you connected your own account for a tool, Claude uses it, and if you did not, the wallet pays.

**Good points**

- You can use one plugin for many apps, and you can connect each app when you need it.
- It manages the sign-in for each app, so you do not have to paste API keys.
- Instant shows you the cost of each use, and Composio does not add a markup to it.

**Limits**

- You need a Composio account, and your requests to the apps go through Composio.
- It can make changes in your apps, so connect only the apps that you need and check important actions.
- Instant does not have a built-in spending limit, so ask Claude for the price before you start a large task.
- Instant sends your request to the company that makes the tool, so use your own account for private data.

**Price:** Composio has a free plan with a monthly limit, and it also has paid plans. You pay for Instant separately each time you use it, and a new account gets $2 of credit. You can compare them on the [pricing page](https://composio.dev/pricing).

**How to install it**

In Claude Code, run these commands:

```
/plugin marketplace add ComposioHQ/composio-plugin-cc
/plugin install composio@composio
```

Then ask Claude to do a task in one of your apps. The first time that you use it, it asks to install the Composio command line tool, and then it helps you sign in and gives you a link to connect the app. You can find all the steps in the [Composio plugin guide](https://docs.composio.dev/docs/claude-code-plugin).

If you use Claude on the web or desktop, add Composio as a custom connector with this address: `https://connect.composio.dev/mcp`.

**Alternatives to Composio**

- **[Zapier](https://github.com/zapier/zapier-mcp/tree/main/plugins/zapier):** Use it if you have a Zapier account and you want Claude to use its actions.
- **[GitHub](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/github):** Use it if GitHub is the only app that you want to connect.
- **[Slack](https://github.com/slackapi/slack-mcp-plugin):** Use it if Slack is the only app that you want to connect.

**It is not for you if** you need only one app. The plugin for that app is easier to set up.

## 2. Design: best for design feedback and handoff

**What it does**

Design examines your work and gives you clear feedback, and it also helps you prepare your designs for developers. You can use it to:

- Examine a design for usability, visual hierarchy, and consistency
- Check if a design agrees with the WCAG 2.1 AA accessibility rules
- Write button labels, error messages, and other text for your interface
- Write specifications for developers, with measurements, states, and edge cases
- Find themes in your interviews and survey results, and get recommendations from them

![A checkout screen with five numbered feedback notes about small buttons, a missing label, light gray text, a clear total, and two buttons that look the same](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/12-best-claude-plugins-in-2027/01-design-feedback.webp)

*Example feedback on a sample checkout screen that we made. We used the review steps from the Design plugin.*

**Good points**

- You can start with a screenshot or a description, and you do not have to connect a tool.
- If you connect Figma, Claude can open the design and get the exact measurements from it.

**Limits**

- If you do not connect Figma, Claude can examine only the images and details that you give it.
- It gives you feedback, text, and specifications, but it does not create the graphics for you.

**Price:** The plugin is free, but Figma has its own plans if you connect it.

**How to install it**

In Claude, [open Design](https://claude.ai/plugins/id/afe29730-8d0c-470c-801a-a52a510c0510%40anthropic-plugin-directory) and select **Add**. In Claude Code, run these commands:

```
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install design@knowledge-work-plugins
```

**Alternatives to Design**

- **[Figma](https://github.com/figma/mcp-server-guide):** Use it if you want to change your Figma files into code.
- **[Frontend Design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design):** Use it if you want Claude to build a high-quality interface for you.
- **[Superdesign](https://github.com/superdesigndev/superdesign-skill):** Use it if you want to create different design drafts and compare them.

**It is not for you if** you want finished graphics. Canva can create them for you.

## 3. Small Business: best for business owners

**What it does**

Small Business gives Claude 44 skills for finance, sales, marketing, operations, and hiring. You tell it about your problem in your own words, and it selects the correct skill for you. For example, you can ask it “Who owes me money?” or “Can I make payroll?”

It can make a cash forecast, write reminders for unpaid invoices, prepare proposals, sort your email, and examine job applications.

**Good points**

- It asks for your approval before it sends, posts, or pays anything.
- You can connect it to your business tools, or you can give it a spreadsheet, a PDF, or the text of an email.

**Limits**

- It does not give you financial, tax, legal, or HR advice, so ask a professional to check important results before you use them.
- It has many skills, so it can be more than you need if you want help with only one task.

**Price:** The plugin is free, but the business tools that you connect have their own plans.

**How to install it**

In Claude, [open Small Business](https://claude.ai/plugins/id/dab4db2f-d14c-4d0a-80d8-66f3f8b59717%40anthropic-plugin-directory) and select **Add**. In Claude Code, run these commands:

```
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install small-business@knowledge-work-plugins
```

After you install it, tell Claude “get me started”, and it will start a 15-minute setup with you.

**Alternatives to Small Business**

- **[Intuit QuickBooks](https://github.com/intuit/quickbooks-claude-plugin):** Use it if you keep your accounts in QuickBooks and you want Claude to work with them.
- **[Finance](https://github.com/anthropics/knowledge-work-plugins/tree/main/finance):** Use it if you want help with reconciliations, the month-end close, and audits.
- **[Sales](https://github.com/anthropics/knowledge-work-plugins/tree/main/sales):** Use it if you want help with your accounts, calls, and sales pipeline.

**It is not for you if** you have a finance team that closes the books each month. The Finance plugin can help them more.

## 4. Marketing: best for campaigns and content

**What it does**

Marketing helps you with a full campaign, and it can work with you from the first brief to the final report. You can use it to:

- Write blog posts, landing pages, emails, and press releases
- Plan a campaign with its channels, content calendar, and success metrics
- Check if your content agrees with your brand voice and style guide
- Research your competitors and compare their messages with yours
- Do an SEO audit and write a performance report

**Good points**

- It helps you with the full campaign, so you can use one plugin for the plan, the content, and the report.
- It can connect to HubSpot, Ahrefs, Canva, Klaviyo, Notion, and other tools, and then it can work with your real data.

**Limits**

- It needs your data for a performance report, so you must connect a tool or give it a file.
- It writes drafts, so check the facts and the brand voice before you publish them.

**Price:** The plugin is free, but the marketing tools that you connect have their own plans.

**How to install it**

In Claude, [open Marketing](https://claude.ai/plugins/id/88ac0c0d-7278-4d4b-8f03-55180b9dbc05%40anthropic-plugin-directory) and select **Add**. In Claude Code, run these commands:

```
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install marketing@knowledge-work-plugins
```

**Alternatives to Marketing**

- **[SearchFit SEO](https://github.com/searchfit/searchfit-seo):** Use it if you want people to find you more easily in search engines and AI tools.
- **[Adspirer Ads Agent](https://github.com/amekala/adspirer-mcp-plugin):** Use it if you want to manage your ads on Google, Meta, TikTok, and LinkedIn.
- **[Brand Voice](https://github.com/anthropics/knowledge-work-plugins/tree/main/partner-built/brand-voice):** Use it if you want to write brand guidelines and check your content against them.

**It is not for you if** you only write social posts. Social Media Skills gives you more help with each platform.

## 5. Humanizer: best for AI text that does not sound natural

**What it does**

Humanizer rewrites English text that sounds like AI, and it makes the text clear and natural. It looks for 26 patterns that are common in AI text and it removes unnecessary words, but it does not change a draft that is already good.

**Good points**

- It can use your style if you paste two or three paragraphs of your own text with the draft.
- You can ask it for feedback only, and it will keep your text as it is.

**Limits**

- It can add details that were not in your draft, so check the facts before you publish the text. If you want it to use only your facts, tell it before it starts.
- It is made for English text.

**Price:** The plugin is free and open source.

**How to install it**

In Claude, [open Humanizer](https://claude.ai/plugins/id/8522bbee-a491-445e-9400-615770e76ef5%40anthropic-plugin-directory) and select **Add**. If you have Claude Code 2.1.142 or a later version, run these commands:

```
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer
```

**Alternatives to Humanizer**

- **[Brand Voice](https://github.com/anthropics/knowledge-work-plugins/tree/main/partner-built/brand-voice):** Use it if you want your text to agree with the voice of your company.
- **[Skill Creator](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator):** Use it if you have your own rules for text and you want to make a skill from them.

**It is not for you if** your text must follow a company style guide. Brand Voice can help you with that.

## 6. Canva: best for social and marketing graphics

**What it does**

The Canva plugin lets Claude create and edit designs in your Canva account. It can make flyers, Instagram posts, YouTube thumbnails, and full social campaigns, and it can also change their size for different platforms.

It can also fill many templates at the same time, apply your feedback, and check if a design agrees with your brand.

![An example request next to a finished flyer for the Maple Street Night Market, with string lights and three market stalls](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/12-best-claude-plugins-in-2027/02-canva-flyer.webp)

*An example of a request and the type of flyer that you can ask for. We made this image for the guide, and we did not use Canva to create it.*

**Good points**

- It gives you a Canva design that you can edit, so you can complete the details yourself.
- When it edits a design, it saves the changes only after you approve them.

**Limits**

- Some functions, such as resize and template autofill, need a paid Canva plan.
- It cannot make all types of changes through Canva, but it tells you which changes you must make yourself.

**Price:** You can use it with a free Canva account, but you need a [paid Canva plan](https://www.canva.com/en_in/ai-connector/) for some functions.

**How to install it**

In Claude, [open Canva](https://claude.ai/plugins/id/49fb5376-75c1-49c8-89cc-c3a3cc576efa%40anthropic-plugin-directory) and select **Add**, and then connect your Canva account. In Claude Code, run this command:

```
/plugin install canva@claude-plugins-official
```

**Alternatives to Canva**

- **[Adobe for Creativity](https://github.com/adobe/skills/tree/main/plugins/creative-cloud/adobe-for-creativity):** Use it if you want to edit photos, remove backgrounds, or create vector images.
- **[Superdesign](https://github.com/superdesigndev/superdesign-skill):** Use it if you want to see different versions of a graphic or an interface.
- **[Figma](https://github.com/figma/mcp-server-guide):** Use it if your team keeps its product designs in Figma.

**It is not for you if** your team does its design work in Figma or Adobe apps. Use the plugin for the app that you have.

## 7. Engineering: best for daily team tasks

**What it does**

Engineering helps you and your team with the tasks that you do before and after you write code. You can use it to:

- Write a standup update from your commits, pull requests, and tickets
- Examine code for security, performance, and correctness
- Find the cause of a bug, one step at a time
- Compare your options and record an architecture decision
- Manage an incident from the first report to the postmortem
- Make a checklist before you deploy

**Good points**

- You can paste your information into Claude, so you can use it before you connect a tool.
- If you connect GitHub, Linear, Datadog, or PagerDuty, it can find the information for you.

**Limits**

- It cannot write a standup update from your recent work until you connect your tools or tell it what you did.
- Anthropic made it mainly for Cowork, but it also works in Claude Code.

**Price:** The plugin is free, but the tools that you connect have their own plans.

**How to install it**

In Claude, [open Engineering](https://claude.ai/plugins/id/2da0c8d9-1e96-4394-b0f4-3249613186f8%40anthropic-plugin-directory) and select **Add**. In Claude Code, run these commands:

```
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install engineering@knowledge-work-plugins
```

**Alternatives to Engineering**

- **[Superpowers](https://github.com/obra/superpowers):** Use it if you want Claude to make a plan and write tests before it writes the code.
- **[Code Review](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review):** Use it if you want Claude to examine your pull requests.
- **[incident.io](https://github.com/incident-io/skills/tree/main/plugins/incident-io):** Use it if your team manages its incidents and on-call schedule in incident.io.

**It is not for you if** you want help only when you write code. Superpowers can help you more with that.

## 8. Social Media Skills: best for social media accounts

**What it does**

Social Media Skills is a free set of 106 skills, and you can use them for LinkedIn, Instagram, TikTok, YouTube, X, Facebook, Pinterest, and Threads. They help you with strategy, content calendars, captions, video scripts, thumbnails, replies, and analytics.

**Good points**

- It asks about your brand and your voice first, and then it uses your answers in its other skills.
- It asks for your approval before it posts anything.

**Limits**

- It cannot publish posts until you connect a scheduling tool.
- It has 106 skills, so start with the skills for one platform and add the others later.

**Price:** The plugin is free and open source, but your scheduling tool can have its own price.

**How to install it**

In Claude, [open Social Media Skills](https://claude.ai/plugins/id/eda94773-d1e0-45d9-a7c9-874c3180538e%40anthropic-plugin-directory) and select **Add**. In Claude Code, run these commands:

```
/plugin marketplace add social-media-skills/skills
/plugin install social-media-skills@social-media-skills
```

**Alternatives to Social Media Skills**

- **[Postiz](https://github.com/gitroomhq/postiz-agent):** Use it if you want to schedule posts and see their results on more than 28 platforms.
- **[Marketing](https://claude.ai/plugins/id/88ac0c0d-7278-4d4b-8f03-55180b9dbc05%40anthropic-plugin-directory):** Use it if your social posts are part of a larger campaign.
- **[Canva](https://claude.ai/plugins/id/49fb5376-75c1-49c8-89cc-c3a3cc576efa%40anthropic-plugin-directory):** Use it if you have the text and you need the graphics.

**It is not for you if** you have your posts and you only want to schedule them. Postiz can do that for you.

## 9. Vercel: best for web apps

**What it does**

The Vercel plugin gives Claude 41 skills for Vercel products, the Vercel command line, and common tasks. It helps you start a project, build with the AI SDK, manage your environment settings, and deploy your app.

**Good points**

- It connects to your Vercel account, so Claude can read your projects and logs when you have a problem.
- Claude can also create a deployment for you, so you can stay in the same session.

**Limits**

- The connection can change your data, so give it access only to the teams that it needs.
- You need Node.js 18 or a later version, and you also need Bun.

**Price:** The plugin is free. Vercel has a free Hobby plan for personal projects, and the Pro plan costs [$20 each month for each member](https://vercel.com/pricing).

**How to install it**

In Claude, [open Vercel](https://claude.ai/plugins/id/833bb33c-76b0-42dd-ac4a-913788404db2%40anthropic-plugin-directory) and select **Add**. In Claude Code, run this command:

```
/plugin install vercel@claude-plugins-official
```

When it asks you to sign in to Vercel, sign in with the account that you want to use.

**Alternatives to Vercel**

- **[Netlify](https://github.com/netlify/context-and-tools):** Use it if you host your site and functions on Netlify.
- **[Cloudflare](https://github.com/cloudflare/skills):** Use it if you build with Workers or Durable Objects.
- **[Railway](https://github.com/railwayapp/railway-skills/tree/main/plugins/railway):** Use it if you want to run your apps and databases in one place.

**It is not for you if** you host your apps with a different company. Look for a plugin from that company first.

## 10. Telegram: best for messages from your phone

**What it does**

Telegram connects a Telegram bot to a Claude Code session on your computer. You send a message to the bot, and Claude does the task and sends you a reply in the chat. It can also send you files, react to your messages, and receive your photos.

![A phone chat with a bot next to a Claude Code session that runs tests, fixes a rounding error, and sends replies to the chat](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/12-best-claude-plugins-in-2027/03-telegram-claude-code.webp)

*This illustration shows how your phone and your Claude Code session work together. The real screens look different.*

**Good points**

- You can give Claude a task when you are away from your computer.
- You can make a list of the people who can use the bot, and it will ignore other people.

**Limits**

- Your Claude Code session must be open, or the bot cannot reply to you.
- The bot can read a message only when it arrives, so Claude cannot search your old Telegram messages.

**Price:** The plugin is free.

**How to install it**

This plugin has more steps than the others, and you need Claude Code and [Bun](https://bun.sh) before you start.

1. In Telegram, open a chat with [@BotFather](https://t.me/BotFather) and send `/newbot`.
2. Answer its questions, and then copy the token that it gives you.
3. In Claude Code, run `/plugin install telegram@claude-plugins-official`.
4. Run `/telegram:configure` with your token after it.
5. Close Claude Code, and then start it again with `claude --channels plugin:telegram@claude-plugins-official`.
6. Send a message to your bot, and it will send you a code.
7. In Claude Code, run `/telegram:access pair` with the code after it.
8. Run `/telegram:access policy allowlist`, so that other people cannot ask for access.

Keep the token private, because a person who has it can control your bot. You can also [see Telegram in the plugin directory](https://claude.ai/plugins/id/48211653-bd08-4a51-a798-0fc56c2d1794%40anthropic-plugin-directory).

**Alternatives to Telegram**

- **[Discord](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/discord):** Use it if you want to send messages to Claude Code from Discord.
- **[iMessage](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/imessage):** Use it if you have a Mac and you want to use the Messages app.
- **[Slack](https://github.com/slackapi/slack-mcp-plugin):** Use it if you want Claude to search and read the messages of your team.

**It is not for you if** you do not use Claude Code, because the bot sends your messages to a Claude Code session.

## 11. Remotion: best for videos that you make with code

**What it does**

Remotion lets Claude make videos with React code. You can ask it for a promo video, or you can ask it to add captions to a clip or put your recordings on a timeline.

![A five-second promo clip for a record store, with a vinyl record that turns and the words New Records Every Friday](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/12-best-claude-plugins-in-2027/04-remotion-clip.webp)

*We made this five-second clip with Remotion code for a record store that is not real.*

**Good points**

- The video is code, so you can use the same design again and make many versions of it.
- You can start with your own recordings, or you can ask Claude to make a new video.

**Limits**

- Claude can add files, install packages, and change the settings of your project, so we recommend that you start in a new folder.
- If you want to edit the code yourself, you must know React.

**Price:** It is free for individuals and companies of up to 3 people, but larger companies need a [Company License](https://www.remotion.dev/docs/license/pricing).

**How to install it**

In Claude, [open Remotion](https://claude.ai/plugins/id/c21dd3e3-2c37-4d53-a75a-a465de3f3f6e%40anthropic-plugin-directory) and select **Add**. In Claude Code, run these commands:

```
/plugin marketplace add remotion-dev/claude-code-plugin
/plugin install remotion@remotion
```

After you install it, tell it about the video that you want. For example, you can write `/remotion-create Make me a promo video for a record store`.

**Alternatives to Remotion**

- **[HyperFrames](https://github.com/heygen-com/hyperframes):** Use it if you know HTML and you want to make videos with it.
- **[Runway API](https://github.com/runwayml/skills):** Use it if you want to add AI video to your own app.

**It is not for you if** you want AI to create realistic video scenes. Look at Runway for that.

## 12. Unity: best for Unity games

**What it does**

This is the official plugin from Unity, and it gives Claude the practices that Unity recommends in its documentation. It helps you with project setup, interfaces, 2D sprites, physics, audio, graphics, multiplayer, in-app purchases, and ads.

**Good points**

- It comes from Unity, so Claude uses the practices that Unity recommends.
- Claude reads only the instructions that it needs for your request.

**Limits**

- It gives instructions to Claude, but it does not include a tool that controls the Unity Editor.
- It helps you only with Unity projects.

**Price:** The plugin is free. Unity Personal is free if your revenue and funding are below $200,000, and Unity Pro costs [$2,310 each year for each seat](https://unity.com/products/pricing-updates).

**How to install it**

In Claude, [open Unity](https://claude.ai/plugins/id/169de6c5-81d7-4fa0-bead-b376a5fa2550%40anthropic-plugin-directory) and select **Add**. In Claude Code, run this command:

```
/plugin install unity@claude-plugins-official
```

**Alternatives to Unity**

- **[Unreal Engine Skills](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin):** Use it if you want Claude Code to control the Unreal Editor.
- **[Skill Creator](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator):** Use it if you have a different game engine and you want to write your own instructions for it.

**It is not for you if** you use a different game engine, because its instructions are only for Unity.

## Other plugins that can help you

Many developers also use these plugins, and you can install all of them from the official Claude Code marketplace.

- **[Frontend Design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design):** It helps Claude build interfaces that look original and complete.
- **[Superpowers](https://github.com/obra/superpowers):** It helps Claude make a plan, write tests, and find the cause of a bug.
- **[Playwright](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/playwright):** It lets Claude use a browser, so it can test your pages and take screenshots.
- **[Context7](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/context7):** It gives Claude the current documentation for the code libraries that you use.
- **[Code Review](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review):** It examines your pull requests with more than one agent.

## How to choose a Claude plugin

Think about the task that you do most frequently, and install one plugin that helps you with it.

- **Design:** Use Design if you want feedback, or use Canva if you want graphics.
- **Marketing and social media:** Use Marketing for a campaign, or use Social Media Skills for your posts.
- **Text:** Use Humanizer if your drafts sound like AI.
- **Business:** Use Small Business for your cash, sales, and daily tasks.
- **Software:** Use Engineering for team tasks, Vercel for web apps, or Unity for games.
- **Video:** Use Remotion if you want to make videos with code.
- **Many apps:** Use Composio if your tasks use more than one app, or if you want to use paid tools without a separate account for each one.

Use the plugin for one week on real tasks. If it helps you, keep it, but if it does not, remove it before you try a different one.

## Check a plugin before you install it

A plugin gives instructions to Claude, and some plugins can run code on your computer or make changes in your accounts. Before you install one, do these checks:

- **Find out who made it.** The Claude directory shows a community label on Humanizer, Social Media Skills, and Remotion.
- **Look at its contents.** Look for connectors, hooks, and other parts that run on your computer.
- **Limit its access.** Connect only the accounts and teams that it needs.
- **Check its work.** Read the result before you let it send, publish, deploy, or pay for anything.

## Frequently asked questions

### What plugins should I get for Claude?

Get the plugin that helps you with your most frequent task. You can use Design or Canva for design, Marketing or Social Media Skills for marketing, Small Business for your company, and Engineering or Vercel for software. If your tasks use more than one app, you can use Composio.

### How do I install a Claude plugin?

In Claude on the web or desktop, open the plugin in the directory and select **Add**. In Claude Code, run `/plugin install` with the name of the plugin and its marketplace after it, such as `/plugin install canva@claude-plugins-official`.

### Do Claude plugins work in Cowork and Claude Code?

Yes, they do. If you add a plugin to your Claude account, you can use it in chat, Cowork, and Claude Code, but some of its functions work only in some of these apps. If you install it from the Claude Code command line, it stays on that computer.

### Are Claude plugins free?

Some plugins are free, but they can connect to a service that needs its own account or a paid plan. You also need a Pro, Max, Team, or Enterprise plan if you want to use the plugin directory in Claude.

### What is the difference between a Claude plugin and a connector?

A connector gives Claude access to an app or a data source. A plugin is a package, and it can include connectors, skills, commands, and agents.

### Are Claude plugins safe?

Anthropic examines the plugins in its directory, but it does not examine the plugins that you upload or add from a different marketplace. Install plugins only from sources that you trust, and check what they can access.
