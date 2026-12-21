---
title: "A Guide to Claude Duet"
source: https://www.notion.so/composio/A-Guide-to-Claude-Duet-43af261a6dfe80ab945ef7732f59608b
notion_page_id: 43af261a-6dfe-80ab-945e-f7732f59608b
last_synced: 2026-12-21T11:26:37Z
---

On December 10, 2026, Anthropic removed [Claude Duet from research preview](https://claude.com/changelog/claude-duet-out-of-research-preview) and dropped the waitlist.

A week later, on December 17, it switched on for Team plans in supported countries, unless an owner chose to keep it off.

So many people opened Claude this week and found a proactive agent already waiting in their account.

I wanted to know how much Duet can actually automate once it is running.

- Can it keep track of a content pipeline,
- do real research,
- run on a schedule,
- and perform engineering tasks without me babysitting it? (something I often had to do with dot)

So I connected Claude Duet to [Composio](https://composio.dev/) and gave it the kind of work I want to automate. Check the results in the real-world task section if you're in a hurry, though I suggest tagging along

But before starting, let’s look at origins and understand its features, limitations, and setup for our job.

> Spoiler: Duet is built for multi task workflow, yet lot to catchup in terms of functionality.

---

## What is Claude Duet

Claude Duet is Anthropic’s app where Claude works as a proactive agent. Instead of waiting for a prompt, it checks the apps you connect, sends you a morning brief, and messages you when something needs your attention.

It runs on iPhone, Android, Mac, and the web at [ claude.ai/duet](https://claude.ai/duet). Anthropic launched it as a research preview on October 21, 2026, and removed it from preview on December 10, 2026.

By default, it runs on Anthropic’s current Opus model and sets the effort level for each task itself.

On Max, Ultra, and most Team Premium seats, you can switch to Claude Fable 5.2 or pick an effort level that uses your limits faster, or ask the main orchestrator to set it up for you.

The biggest difference from a normal Claude chat is that Duet has its own cloud computer with a browser. It keeps working when your laptop and phone are off.

But without knowing the features, you can’t leverage its full potential, so let’s look at that next.

---

## Features

These are the pieces that change how you work with it day to day.

- **Morning brief:** Each morning it sends a summary of your day and top priorities, and it can start first steps, like drafting replies for you to review.
- **Check-ins:** Every few hours, it scans your connected apps, moves work forward, and follows up on threads that went quiet. It messages you only when something needs you.
- **Channels:** Your main thread keeps the conversation in one place, and you can open separate channels for different topics. All of them share the same memory.
- **Tasks tab:** A shared to-do list with active, saved and past tasks. Anything that needs your input is highlighted.
- **Make tab:** Finished work from bigger jobs lands here, like research briefs, financial models, slide decks and dashboards, and you can review and edit it.
- **Cloud browser:** For sites without a connector, Duet uses its own browser. You can take control, finish a step yourself, and hand it back.
- **Your Claude setup carries over:** Your memory, skills and connected apps are there from the first message, and Anthropic says Duet can use over 6,000 connectors and plugins from the Claude Marketplace.
- **Routines and reminders:** You can ask for one-off reminders or recurring work, like a weekly summary on a fixed day.
- **Approvals and rules:** Duet is built to ask before important actions like sending an email or making a payment. It shows a card with its recommendation, and you can allow it once or set standing rules in Settings \> Rules. It always asks before paying.
- **Payments:** Through Link and Shop Pay, it can pay for purchases you approve with a one-time card limited to the approved amount. This works on Pro, Max and Ultra plans, with Link in six countries and Shop Pay in the US.

Some actions are off limits even with your approval, such as trading securities, moving money between accounts, or using someone else’s account. Typical Anthropic thing, as expected.

---

## How it works

Think of Duet as a loop rather than a chat.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/a-guide-to-claude-duet/01-image.png)

You connect your apps once. Every morning it reads across them and sends a brief. Throughout the day, check-ins look for anything new, push open work forward, and flag what needs your decision.

When you hand it something bigger, it becomes a task. The task runs in the background, asks you through a card when it needs a choice, and drops the finished result in the Make tab.

Two details matter here:

- **It isn’t real time.** Duet checks your accounts at set intervals, so an urgent email can sit for a while before it notices.
- **It treats what it reads as information.** Emails and web pages can carry misleading instructions (prompt injection).

Anthropic says Duet acts on your requests, not on instructions inside content, while admitting no defence is perfect. Passwords you type on a site go into a separate form, not through the chat.

---

## Availability, pricing and limits

Claude Duet offers the following availability, pricing and limits (outside EEA, UK, Switzerland):

| Category | Details |
| --- | --- |
| Plans | Pro, Max, Ultra and Team plans. Not the Free plan. |
| Countries | 153 countries, based on where your plan is billed. Not yet in the EEA, UK or Switzerland. |
| Team plans | Turned on Dec 17, 2026, unless an owner chose to keep it off. |
| Enterprise | Private beta. Ask your account team or sales. |
| Price | No extra cost on paid plans. |
| Usage | Shares your plan’s limits. Briefs and check-ins count toward the weekly limit only. |
| At a limit | Briefs and check-ins pause until your limit resets. |

It also has some clear gaps:

- It doesn’t make phone calls or send texts, though it can send email from connected accounts with your approval.
- It can’t see files on your computer unless you attach them, drop them in, or open them with the Mac app.
- Some connectors, such as Slack, have limited features.
- It can misread a thread or misjudge urgency, so review drafts before you confirm them.

---

## How to set up

### Step 1: Get the app

Download Claude Duet for iPhone, Android or Mac, or open [claude.ai/duet](https://claude.ai/duet) on the web. Sign in with your Claude account, or upgrade your Claude app; it will appear in the sidebar.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/a-guide-to-claude-duet/02-image.png)

If you own a Team plan, go to Organisation settings \> Products \> Claude Duet. Choose Enable now, or Keep disabled if you want to hold off.

Here you can also choose whether Duet can work with people’s chats, projects, Claude Code sessions and Cowork tasks.

### Step 2: Connect your everyday apps with Composio

Duet picks up connectors from your Claude account, so adding Composio there gives Duet access to the apps and tools behind it.

Add Composio as a custom connector using the URL `https://connect.composio.dev/mcp`, then sign in.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/a-guide-to-claude-duet/03-image.png)

After that, you don’t connect each app up front. When Duet needs one, Composio sends a sign-in link, and the app is ready from then on.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/a-guide-to-claude-duet/04-image.png)

### Step 3: Run a small test

Then give it one small task with a clear done condition before you hand it anything recurring.

Now that we have our setup ready, let’s look at a few use cases. The ones below are for inspiration; use them as a starting point and build your own.

---

## Real-world use cases with Composio Instant

### A morning brief for my content pipeline

You can track every post in a Notion content tracker. I wanted Duet to tell me each morning what is due, what is late, and what's stalled, without me opening Notion.

**Prompt**

```text
Goal: Give me a short brief for the composio.dev content pipeline: which blog posts are due or late this week, what's new in the news about MCP and AI agents, and how yesterday's traffic looked.

Context: Use Composio.
- Notion (my connected account): read the "Blog Posts" database (Name, Post Status, Publication Date, Person, Writers).
- Composio instant: search Google News from the last 24 hours for "MCP server", "Model Context Protocol" and "AI agent tools" with Serper on the instant account.
- Plausible (my connected account): pull yesterday's visitors, pageviews and top 5 pages for composio.dev.

Boundaries: Read only. Don't change any status, date or page in Notion. Show 5 news stories at most.

Done when: The brief lists each post due this week or past its Publication Date with its status and writer, 3 to 5 news stories with a one-line blog angle for each, and yesterday's visitors with the top 3 pages. Each late post gets one suggested next step.

Run this now.
```

**Result**

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/a-guide-to-claude-duet/05-image.png)

As expected, Claude Duet pulled the data from the Notion sheet using the Composio setup, fetched news with Serper (no login), and gave the results.

This hybrid approach, using 2 Composio setups, saves a lot of setup hassle and API credits and makes me more productive.

This same idea can be extended for any other role as well such as software engineer, content creator workflow, research and so on.

Off to the next use case.

### Keyword and SERP research into a Google Doc

Before I write anything, I check what already ranks. This is slow work, so I asked Duet to run it in the background.

**Prompt**

```text
Goal: Research keywords around "MCP gateway" for composio.dev and write the findings into a new Google Doc (harsh-googledocs one) I can turn into a content plan.

Context: Use Composio.
- Composio instant: get keyword ideas, search volume and keyword difficulty for "MCP gateway" from Ahrefs through GetAnyAPI on the instant account.
- Composio instant: for the 5 keywords with the best volume-to-difficulty balance, check the top 10 Google results in the US with Serper on the instant account.
- Google Search Console (my connected account): check sc-domain:composio.dev for the last 28 days of queries containing "mcp gateway" and note where composio.dev already ranks.
- Google Docs (my connected account): write the results into the new Doc.

Boundaries: Create one new Google Doc named "MCP gateway keyword research" and don't edit any other file. Tell me the cost before making more than 20 paid Composio instant calls.

Done when: The Doc has a keyword table (keyword, volume, difficulty, intent, composio.dev's current position), a short summary of who ranks and which content format wins for each of the 5 keywords, the gaps composio.dev can fill, and 3 suggested article titles. Send me the link.
```

**Result**

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/a-guide-to-claude-duet/06-image.png)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/a-guide-to-claude-duet/07-image.png)

Duet used Composio Instant for search (no login again) and connected a Google Docs account using Composio.

The best part of Claude Duet was its task-based approach.

Given the task, it broke the task into multiple steps, created a separate thread, started working on it, and finally merged it into Google Docs.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/a-guide-to-claude-duet/08-image.png)

While doing so, it never missed the section and formatting I expected. Other agents tend to forget this, especially dots. Grokbot adds extra colours and tight spacing, which are usually unnecessary.

Off to the final one.

### A weekly content performance routine

This is the one I care about most, because it shows whether Duet can run on its own on a schedule.

**Prompt**

```text
Goal: Every [day] at [time], tell me how composio.dev content did last week compared with the week before, and which posts need attention.

Context: Use Composio.
- Google Search Console (my connected account): pull clicks, impressions, CTR and average position by page and by query for sc-domain:composio.dev, for the last 7 complete days and the 7 days before.
- Plausible (my connected account): pull visitors and top pages for composio.dev for the same two weeks.
- Composio instant: take the 10 queries with the most clicks last week and check their current Google US ranking with Serper on the instant account.

Boundaries: Read only. Don't change anything in any app.

Done when: The report shows the week's totals with the change from the week before, the 3 pages that grew most and the 3 that dropped most, any of the top 10 queries that moved 3 or more places, and one suggested action for each dropping page.

once done, only give me one word - done.
```

**Result**

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/a-guide-to-claude-duet/09-image.png)

For this demo, I kept the **day **as today and the **time **as 10 minutes later than the time of writing. And it all worked out nicely.

This was expected, as normal chat and cowork also handled the cron job quite well, but I liked that Duet even followed my instruction to say only "done.” Great instruction following.

With all the back-and-forth testing with Duet, these are my personal thoughts.

### My Personal Thoughts

For a single run, Duet and a normal Claude chat do the same job. The difference shows up when the work repeats or needs follow-up.

**Where Duet is ahead for these three:**

- **It runs without you.** The weekly report runs every Saturday on its own. In a normal chat, you have to paste the prompt each week.
- **Each workstream has its own place.** Your brief, keyword research and weekly report each live in a channel, so their history stays separate. Nice for an organised session
- **Work can be checked across channels.** I just read all three channels from main (Everything) chat to enquire where they stand. A normal chat can't see your other chats' results that way.
- **Results get tracked.** The keyword research became a task with its Doc attached, so you can find it later.

**Where a normal chat is good:**

- For deep back-and-forth on one piece, like rewriting the MCP gateway post, a normal chat is the more focused place.

**One rough edge I noticed:** the weekly channel posted its report twice, then a "corrected" version, plus three copies of the cost line. A normal chat gives you one answer, and that's cleaner to read and less token-heavy (reducing cost)

**So my take**: use Duet for the brief and weekly report, since they repeat, and normal chat for one-off research. Opus 5.5 is just too good to ignore.

---

## Tips for getting more out of Duet

- **Tell it what you want to hear about.** Duet messages you based on what it thinks you want, so say what matters and how often you want to hear from it.
- **Write outcomes, not steps.** The Goal, Context, Boundaries, and Done when shape what matters.
- **Set rules early.** Standing rules in Settings \> Rules save you from approving the same kind of step again and again.
- **Review before you confirm.** It can misjudge urgency or misread a thread, so read drafts before they go out.
- **Watch your usage.** Background work counts toward your weekly limit. If you’re close to your limit, turn off check-ins or pause routines for a day.

These were a few tips from my personal experience, and here is my final conclusion

---

## Conclusion

Claude Duet turns Claude from something you open into something that comes to you. It reads your apps, briefs you in the morning, and carries tasks in the background until you need to decide.

It doesn’t cost extra on paid plans, but it draws from the same limits, so background work still costs something.

Connecting it to Composio made it useful for my work because the apps I rely on were all within reach with one connection.

By 2027, agents will handle most tasks; knowing how to use them matters more now, so fire up Duet, use Composio for a hassle-free experience, and automate your 1st task this week.

---

<details>
<summary><strong>Sources</strong></summary>

- Anthropic, Introducing Claude Duet: https://www.claude.com/resources/articles/claude-duet
- Claude changelog, Claude Duet is out of research preview (December 10, 2026): https://claude.com/changelog/claude-duet-out-of-research-preview
- Claude Help Centre, Get started with Claude Duet: https://support.claude.com/en/articles/17631495-get-started-with-claude-duet
- Composio docs, Composio Connect: https://docs.composio.dev/docs/composio-connect

</details>

---
