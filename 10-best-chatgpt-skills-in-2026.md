---
title: "10 Best ChatGPT Skills in 2026"
source: https://www.notion.so/composio/10-Best-ChatGPT-Skills-in-2026-438f261a6dfe804aa7dffd1378d4dc36
notion_page_id: 438f261a-6dfe-804a-a7df-fd1378d4dc36
last_synced: 2026-12-21T11:17:09Z
---

Every time I ask ChatGPT to review a blog post, I give it almost the same instructions. Check the product names, verify the numbers, link to the original sources and keep the language simple. By the time I finish typing, I’ve usually remembered two more things I want it to check.

That’s the kind of work I’d turn into a ChatGPT skill. You describe the process once, give it a few examples and use it again when you have another draft.

If you used a custom GPT for similar work, you have another reason to look at skills. [OpenAI retired custom GPTs](https://help.openai.com/en/articles/8554407-gpts-in-chatgpt) for most users on December 11, 2026. FedRAMP workspaces and Enterprise workspaces with an approved extension have until February 28, 2027.

So what should you use now? I’d start with the part of the job you repeat most often. Here are ten picks for writing, research, reporting and the work you do across your apps.

## TL;DR — Best ChatGPT Skills

| My pick | Best for | How you get it |
| --- | --- | --- |
| 1. [Composio](https://chatgpt.com/plugins/plugin_asdk_app_6a58503580c08191b78cc5bdaf4eba6e) | Researching companies and working across apps | Install the plugin |
| 2. [Skill Creator](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) | Turning a task you repeat into a skill | Included on eligible accounts |
| 3. [Notion](https://chatgpt.com/plugins/notion) | Preparing for meetings and saving decisions | Install the plugin |
| 4. [Canva](https://chatgpt.com/plugins/canva) | Making branded social posts and thumbnails | Install the plugin |
| 5. [Data](https://chatgpt.com/plugins/Plugin_fc9843a6fb34819195d6c7802398a8a7) | Finding out why a metric changed | Install the plugin |
| 6. [Humanizer](https://github.com/blader/humanizer) | Editing a draft that sounds generic | Review and upload the GitHub skill |
| 7. [Marketing Skills](https://github.com/anthropics/knowledge-work-plugins/blob/main/marketing/README.md) | Planning campaigns and reviewing copy | Adapt individual GitHub skills |
| 8. [Brand Guidelines](https://github.com/anthropics/skills/blob/main/skills/brand-guidelines/SKILL.md) | Applying your fonts, colors and layout rules | Customize the template |
| 9. [Spreadsheets](https://learn.chatgpt.com/use-cases/consolidate-spreadsheets) | Building workbooks with formulas you can check | Look for Spreadsheets in Plugins |
| 10. [Presentations](https://learn.chatgpt.com/docs/use-cases/generate-slide-decks) | Turning a report into a PowerPoint deck | Use @Presentations in the desktop app where available |

If you only want one recommendation, I’d start with **Skill Creator**. If you already know the steps and spend most of your time collecting information from different apps, I’d start with **Composio**.

## What are ChatGPT skills?

A [ChatGPT skill](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) gives ChatGPT a set of instructions for a task you do often. It can also include examples, reference files and code.

Say you send your team a report every Friday. You want signups by channel, a comparison with the previous week and a short explanation of anything that changed. You can put those instructions in a skill and give ChatGPT the latest numbers each Friday.

If you keep the numbers in a spreadsheet, you can upload it. If you want ChatGPT to get them from another service, you’ll need to connect an app that can read them.

### How do skills, apps, plugins and custom GPTs differ?

| Feature | What it does | Example |
| --- | --- | --- |
| Skill | Tells ChatGPT how to do a task | Compare two complete weeks and flag missing data |
| App | Gives ChatGPT access to a service and the actions you allow | Read a spreadsheet from Google Drive |
| Plugin | Can include skills, apps or both | Install Notion to get its app and meeting prep skill |
| Custom GPT | Let you configure a separate assistant with its own instructions, knowledge and actions | A reporting assistant you previously opened from your GPT list |

If you’re replacing a custom GPT, list what it used to do. You can put its reporting instructions in a skill, add a sample report as a reference and connect the apps it needs. Check which actions the new setup supports before you depend on it.

[OpenAI’s plugin guide](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) explains how access varies by plan, workspace, role and region. You may see a plugin in the directory even if your account can’t use every feature.

## How I picked these skills

I looked at five things. How often would I use it? Can I use it in ChatGPT? How much setup does it need? Can I check the output? Which accounts and permissions does it need?

I gave preference to skills that produce something you can check, such as a report with source links or a workbook with formulas. I also included a few GitHub skills because you can read the instructions and change them to fit your work.

I used the plugin listings, product documentation and source files to compare these picks. The prompts below are examples you can try. Some features depend on your account and the apps you connect.

## 1. [Composio](https://dashboard.composio.dev/): Connect your work apps to ChatGPT

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/01-image.png)

**Best for** tasks that need information from several apps.

If I need a summary of one email thread, I’d use the Gmail app. If I need to check what a customer asked for in Gmail, find the team’s answer in Slack and update the customer’s page in Notion, I’d use [Composio](https://composio.dev/).

Composio supports [more than 2,000 apps](https://composio.dev/toolkits). Its skill helps ChatGPT choose and use the tools it needs. You decide which accounts to connect and what access to give them.

Here’s how I’d use it to follow up with a customer.

- Search [Gmail](https://composio.dev/toolkits/gmail) for the customer’s latest question and check whether anyone has replied.
- Find the related discussion in [Slack](https://composio.dev/toolkits/slack) and check which details the team confirmed.
- Draft a reply and prepare an update for the customer’s [Notion](https://composio.dev/toolkits/notion) page. Show both to me before you send or save anything.

### How to install Composio in ChatGPT

1. Open the [Composio plugin](https://chatgpt.com/plugins/plugin_asdk_app_6a58503580c08191b78cc5bdaf4eba6e) and select **Install plugin**.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/02-image.png)

1. Sign in to your Composio account when ChatGPT asks you to connect it.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/03-image.png)

1. Review the access request and select **Allow access**.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/04-image.png)

1. Return to ChatGPT and type `@Composio` followed by your request. Connect any additional accounts you need when ChatGPT asks.

```text
@Composio Find customer emails from the last seven days that still
need a reply. Check the whole thread, including my sent messages.
Give me the customer’s name, their question and a link to the thread.
Draft replies for me to review. Don’t send them.
```

You can also follow the [step-by-step ChatGPT setup guide](https://composio.dev/toolkits/composio/framework/chatgpt).

#### Use Composio Instant for research without separate API keys

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/05-image.png)

I don’t want to sign up for a monthly plan with every research tool I use a few times a month. With [Composio Instant](https://composio.dev/instant), you can use more than 1,500 tools from one balance. Composio gives new accounts \$2 in credit and adds no markup to the provider’s price.

For example, you can use [Exa](https://composio.dev/toolkits/exa) to find product announcements and [Firecrawl](https://composio.dev/toolkits/firecrawl) to extract the details. You can then use your own Notion and Slack accounts to share the research.

**Try it**

```text
@Composio Use Exa through Composio Instant to find product updates
from Pipedream, Zapier and n8n in the last 30 days. Search their
official blogs and release notes.

Use Firecrawl to read the relevant pages. Give me one row per update
with the company, release date, feature, who can use it, any pricing
change and a source link. If the source gives no price, say so.

Show me the table first. After I approve it, save it to the
Competitor Research page in Notion and draft a Slack summary.
Let me review the draft before you post it.
```

Check the execution logs after the first run. They show which Instant tools ran and what each call cost. Composio checks your balance in the background, so it can take time to register that you’ve used all your credit. Your balance doesn’t set a strict limit on each call.

### What can your team control?

With [Composio’s governance controls](https://composio.dev/solutions/ai-agent-governance), admins can restrict individual actions and review tool calls. For example, a support team might need to look up a Stripe payment while only the finance team can issue a refund.

If your team enables [Firewall’s experimental prompt injection check](https://docs.composio.dev/docs/firewall), it can block suspicious results from selected tools before ChatGPT reads them. It checks the result after the tool runs, so it can’t reverse an action. Set permissions for sensitive actions first.

**Start for free**: [dashboard.composio.dev](http://dashboard.composio.dev)

## 2. [Skill Creator](https://github.com/openai/skills/tree/main/skills): Build your own skills

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/06-image.png)

**Best for** turning instructions you keep typing into a reusable skill.

Eligible accounts include OpenAI’s `skill-creator`. You can describe your process in a chat, and ChatGPT will help you turn it into a skill. You can also open **Plugins → Skills → Add → Create with chat**.

The part I’d spend the most time on is the description. ChatGPT uses it to decide when the skill applies. “Reviews reports” gives it very little to work with.

I’d use something more specific.

```text
Review weekly marketing reports for missing metrics, unsupported
claims, inconsistent dates and unclear next steps. Use this skill
when I ask you to check a marketing report before I share it.
```

**Try it**

```text
Create a skill called Weekly Marketing Review. Use the description
above. Check each percentage against the source numbers, compare
complete weeks and flag any claim that needs evidence. Give me a
table with the original claim, the issue and your suggested fix.
Ask me for missing data before you calculate anything.
```

Try it on a report you’ve already reviewed. If it misses an issue you caught, add that example to the skill. I’ll show you another example using this article below.

## 3. [Notion Skills](https://github.com/openai/plugins/tree/main/plugins/notion): Prepare meetings, save decisions and research your workspace

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/07-image.png)

**Best for** preparing for meetings and keeping track of what your team decided.

The [Notion plugin](https://chatgpt.com/plugins/notion) currently lists 12 skills. I’d start with four of them.

- **Meeting prep** helps you find earlier discussions, open questions and the decisions you need to make.
- **Knowledge capture** turns a conversation into a page your team can refer to later.
- **Research documentation** brings information from several pages into one document.
- **Weekly project digest** helps you summarize what changed across a project during the week.

The one I’d use most is Meeting prep. Before a pricing discussion, I want to know which options we already ruled out and why. A summary of the last meeting often leaves that out.

### How to install

Open [Notion in ChatGPT](https://chatgpt.com/plugins/notion), install the plugin and connect the workspace that contains your project notes.

**Try it**

```text
@Notion Prepare a one-page brief for Thursday’s pricing meeting.
Find the last two pricing discussions and the current quarterly goals.
List what we agreed on, which options we ruled out and why, and what
we still need to decide. Link each decision to the original page.
If two pages disagree, show me both.
```

## 4. [Canva Skills](https://openai.com/business/plugins/canva/): Check, edit and resize your designs

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/08-image.png)

**Best for** creating several social posts from one piece of content.

If you publish a blog post and then promote it on Instagram and YouTube, you’ll need different copy and layouts for each channel. The [Canva plugin](https://chatgpt.com/plugins/canva) currently lists four skills for this type of work.

| Skill | What I’d use it for |
| --- | --- |
| `canva-apply-brand` | Apply the brand’s visual style to a design |
| `canva-instagram-post` | Turn a tip from an article into an Instagram post |
| `canva-social-media-campaign` | Create a set of social assets from a campaign brief |
| `canva-thumbnail-maker` | Make a YouTube thumbnail for a product walkthrough |

### How to install

Install [Canva](https://chatgpt.com/plugins/canva) and connect the account that has your designs and brand assets. Check which brand features your Canva plan includes.

**Try it**

```text
@Canva Turn the attached product announcement into a five-slide
Instagram carousel. Start with the problem customers have, use
the next three slides to show how the feature works and end with
one action they can take. Use our brand colors and the screenshots
I attached. Keep each slide under 20 words.
```

Open the design on your phone before you publish it. Check whether you can read the text in the screenshots without zooming in.

## 5. [Data Skills](https://openai.com/business/plugins/data/): Report on metrics and make business decisions

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/09-image.png)

**Best for** investigating a change in a metric before you explain it to your team.

OpenAI’s [Data plugin](https://chatgpt.com/plugins/Plugin_fc9843a6fb34819195d6c7802398a8a7) includes 20 skills. I’d start with **Metric Diagnostics** when something changes and **KPI Reporting** when it’s time to write the update.

**Product and Business Analysis** helps you compare options and decide what to do next. **Market Sizing** helps you estimate the size of a market and explain the assumptions behind the estimate.

### How to install

Install [Data](https://chatgpt.com/plugins/Plugin_fc9843a6fb34819195d6c7802398a8a7) and upload a spreadsheet or connect a data source you can access. You can also paste a small table like this one.

| Signup channel | Previous week | Last week | Change |
| --- | --- | --- | --- |
| Organic search | 500 | 350 | −150 |
| Paid search | 300 | 280 | −20 |
| Referrals | 200 | 190 | −10 |
| **Total** | **1,000** | **820** | **−180** |

**Try it**

```text
Use Metric Diagnostics to check the change in signups. Calculate
each channel’s share of the decline. Write a three-sentence update
for our weekly review. Separate what the numbers show from what
we still need to investigate.
```

Here’s what I’d expect from those sample numbers.

> Signups fell 18% last week, from 1,000 to 820. Organic search accounted for 150 of the 180 lost signups, or about 83% of the decline. Check organic traffic and signup conversion rates by landing page to see which changed.

The table tells you where the decline occurred. You still need traffic and conversion data to explain why.

## 6. [Humanizer](https://github.com/blader/humanizer): Remove AI writing patterns

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/10-image.png)

**Best for** editing a draft that says very little in too many words.

[Humanizer](https://github.com/blader/humanizer) checks for 26 writing patterns. Its author drew on Wikipedia’s [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and examples from actual edits.

The most useful part for me is the review. When a sentence calls a feature “a major step forward,” I want to know what changed for the person who uses it.

Here’s a sample edit.

**Before**

> Our powerful new reporting feature significantly streamlines the process of preparing weekly reports by automatically combining data from three different spreadsheets.

**After**

> The new reporting feature combines three spreadsheets into one weekly report.

### How to install

Download the [Humanizer repository](https://github.com/blader/humanizer), extract the files and read [SKILL.md](https://github.com/blader/humanizer/blob/main/SKILL.md). Upload the skill through **Plugins → Skills → Add → Upload from your computer** if your workspace allows it.

**Try it**

```text
Read these two paragraphs from an article I wrote, then review the
draft below. Flag vague claims and phrases I wouldn’t normally use.
Show me the five edits that would make the biggest difference.
Keep all quotes, numbers, product names and links unchanged.
```

I’d review the suggested edits before accepting them. A shorter sentence can lose an important condition, especially when you write about pricing or product access.

## 7. [Marketing Skills](https://github.com/anthropics/knowledge-work-plugins/tree/main/marketing/skills): Plan campaigns and review content

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/11-image.png)

**Best for** planning a campaign and reviewing the copy before you publish it.

Anthropic’s [Marketing Skills collection](https://github.com/anthropics/knowledge-work-plugins/blob/main/marketing/README.md) covers several tasks you might do for the same launch. I’d start with these three.

- [Campaign Plan](https://github.com/anthropics/knowledge-work-plugins/blob/main/marketing/skills/campaign-plan/SKILL.md) helps you choose an audience, plan the channels, assign owners and decide how to measure results.
- [Competitive Brief](https://github.com/anthropics/knowledge-work-plugins/blob/main/marketing/skills/competitive-brief/SKILL.md) compares how competitors describe their products and which customer problems they address.
- [Brand Review](https://github.com/anthropics/knowledge-work-plugins/blob/main/marketing/skills/brand-review/SKILL.md) checks your copy against your messaging and voice guidelines.

### How to install

Download the [repository](https://github.com/anthropics/knowledge-work-plugins) and open the folder for the skill you want. Anthropic wrote these instructions for Claude, so check which files and tools they reference. If a step needs a CRM you haven’t connected, give ChatGPT an export or use Skill Creator to adapt that step.

**Try it**

```text
Use Campaign Plan to prepare a six-week launch for our analytics
dashboard. We sell to operations leads at mid-sized software
companies. We have $40,000 for LinkedIn, email and one webinar.

Show the budget by channel and check that it adds up. Give each
week a deliverable, an owner and one metric. Flag any assumptions
you need me to confirm before we commit the budget.
```

I’d use Brand Review once the team has a landing page and a few emails ready. That gives it actual copy to check against the campaign brief.

## 8. [Brand Guidelines](https://github.com/anthropics/skills/tree/main/skills/brand-guidelines): Use your brand the same way each time

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/12-image.png)

**Best for** keeping the same fonts, colors and layout across documents and presentations.

Anthropic’s [Brand Guidelines skill](https://github.com/anthropics/skills/blob/main/skills/brand-guidelines/SKILL.md) contains Anthropic’s own visual rules. If you upload it unchanged, you’ll give ChatGPT the wrong colors and fonts for your company.

I’d use it as a template. For example, if I were creating a skill for Composio, I’d start with the [Composio brand guide](https://brand.composio.dev/) and a deck that the design team has already approved.

### How to set it up

Give Skill Creator the template, your brand guide and a sample document. Include the logo files if you want ChatGPT to use them.

**Try it**

```text
Create a Brand Guidelines skill for our company. Use the attached
brand guide as the source for colors, fonts, spacing and logo rules.
Use the sample deck to show how we apply those rules.

List approved font substitutes. If you can’t find a rule or an
asset, ask me for it. Check the finished file against the guide
and list anything you couldn’t verify.
```

I’d use **Brand Review** from the previous section to check what the copy says, **Brand Guidelines** to define how the document looks and **Canva** to create the social designs.

## 9. [Spreadsheets](https://openai.com/business/plugins/spreadsheets/): Create and edit spreadsheets

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/13-image.png)

**Best for** creating a workbook that someone else can inspect and update.

I’d use Data to investigate why a number changed. I’d use Spreadsheets when the finance team needs a workbook they can update next month.

For example, if you give ChatGPT a budget and an expense export, ask it to keep both source sheets, match the categories and use formulas for the differences. That way, anyone who opens the workbook can check the calculations.

### How to get started

Look for Spreadsheets in the [ChatGPT plugin directory](https://chatgpt.com/plugins) and upload your files. OpenAI also has a [guide to consolidating spreadsheets](https://learn.chatgpt.com/use-cases/consolidate-spreadsheets). If you prefer to work inside an open workbook, see [ChatGPT for Excel and Google Sheets](https://chatgpt.com/apps/spreadsheets/).

**Try it**

```text
Create an Excel workbook from the attached budget and expense files.
Keep the original data on separate sheets. On a summary sheet, show
budget, actual spend, variance and percentage variance by category.

Use formulas. Define variance as actual spend minus budget. Flag
expenses that don’t match a category and any category with a zero
budget. Check that the totals agree with the original files.
```

For a quick check, enter a budget of \$1,000 and actual spend of \$1,200. The workbook should show a \$200 overspend and a 20% variance. Change actual spend to \$900 and check that both formulas update.

## 10. [Presentations](https://openai.com/business/plugins/presentations/): Turn a report into a meeting deck

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-chatgpt-skills-in-2026/14-image.png)

**Best for** turning a report into a short deck for a meeting.

When I have ten minutes to present a weekly update, I usually need three things from the report. What changed? What do we know about it? What decision do we need from the team?

OpenAI’s [Presentations guide](https://learn.chatgpt.com/docs/use-cases/generate-slide-decks) explains how to create or revise a PowerPoint file in the ChatGPT desktop app. You can start with your report or give ChatGPT an existing deck to edit.

### How to get started

Open the desktop app, select `@Presentations` if your account has access and attach your report. Include a sample deck if you want to follow your team’s layout.

**Try it**

```text
@Presentations Turn the signup report above into a four-slide
PowerPoint deck for our weekly growth meeting.

1. Show total signups for both weeks and the percentage change.
2. Compare the three channels in a bar chart.
3. Explain what we know and what data we still need.
4. List the next checks and leave room for us to assign owners.

Use the figures from the report and add a source note to each chart.
Give me an editable PowerPoint file.
```

I’d check the chart labels first. Organic search accounted for 83% of the decline in our example. Its own signups fell by 30%. Those numbers answer different questions, and a slide title should make that clear.

## How to install ChatGPT skills

The easiest way to add a skill depends on where you found it. Open **Plugins** in the sidebar and select **Skills** to see what you already have.

| What you want to do | Where to go |
| --- | --- |
| Describe a workflow in your own words | Skills → Add → Create with chat |
| Write or edit the instructions yourself | Skills → Add → Create with editor |
| Upload a skill you downloaded | Skills → Add → Upload from your computer |
| Install a skill a teammate shared | Skills → Shared with me → ••• → Install |
| Install a skill from your workspace | Skills → Shared by your workspace → ••• → Install |
| Get the skills that come with a plugin | Plugins → Search for the plugin → Install plugin |

If you don’t see one of these options, check [OpenAI’s current access requirements](https://help.openai.com/en/articles/20001066-skills-in-chatgpt). Workspace admins can control who can create, upload, share and install skills. Availability and syncing can also vary between products and devices.

### What to check before you upload a GitHub skill

Start with the `SKILL.md` file. It tells you what the skill does and when ChatGPT should use it. Then check any scripts, reference files and external services it mentions.

The [Agent Skills standard](https://agentskills.io/specification) gives developers a common way to package these instructions. A skill that needs a local terminal, a particular app or another agent’s tools may need changes before you can use it in ChatGPT.

ChatGPT scans uploaded skills. If you see **Needs Review**, read the warning before you continue. If ChatGPT marks a skill **Blocked**, you can’t use it. I’d still check the files myself and try the skill with sample data first.

## How to create your own ChatGPT skill

Here’s a task I’d turn into a skill for every article we update.

A check of the original Markdown for this post found **11 image placeholders**, four embedded screenshots and one numbered section that used an H3 while the other nine used H2s. The draft also listed several resources without clickable text links.

Those are easy things to miss when you’re busy checking whether a product has changed. Here’s how I’d ask Skill Creator to handle them.

```text
Create a skill called Blog Update Review. Use it when I ask you to
review an existing article before we publish an update.

1. Compare the title, summary table and numbered sections.
2. Flag missing images, empty alt text and inconsistent headings.
3. Find product names and resources that need direct links.
4. Check prices, plan limits, feature names and setup instructions
   against official sources. Include a link for each correction.
5. If you can’t verify a claim, mark it for review.

Give me a table with the section, current text, issue, suggested
change and source. Keep my original tone. Ask before editing the file.
```

Select **Install** when ChatGPT offers the skill. Then try it on an older draft and compare the results with your own review. If it keeps flagging something you want to keep, add an example that explains when to leave it alone.

## ChatGPT skill combinations worth trying

You can use more than one skill in a conversation. I’d start with two and check the result of each step before I let ChatGPT share anything with the team.

| Task | What I’d use | What I’d ask for |
| --- | --- | --- |
| Competitor research | Composio Instant + Notion | Find recent announcements and save a table with dates and source links |
| Weekly reporting | Data + Spreadsheets | Explain a change in signups and create a workbook with the source numbers |
| Marketing campaign | Marketing Skills + Canva | Turn a campaign brief into a set of social posts |
| Blog update | Composio Instant + Humanizer | Check product claims against official pages, then edit the copy while keeping the links |
| Meeting prep | Composio + Notion | Compare customer emails with project notes and list open questions |
| Leadership review | Data + Brand Guidelines + Presentations | Turn a checked report into a short deck using your team’s template |

## Honorable mentions

- [Research Paper Review](https://github.com/BESSER-PEARL/research-agent-skills/blob/main/research-paper-review/SKILL.md) checks an academic paper’s claims, evidence and numerical consistency. I’d include the target journal or conference so the review addresses its requirements.
- [Theme Factory](https://github.com/anthropics/skills/blob/main/skills/theme-factory/SKILL.md) gives you themes to try when you don’t have a company template for a deck or document.

If you do most of your work in a code editor, I’d also look at these guides to [design skills for Claude Code and Codex](https://composio.dev/content/top-design-skills) and [OpenCode skills](https://composio.dev/content/10-best-opencode-skills-that-are-actually-useful-in-2026).

## What I would actually install

I’d start with Skill Creator and one task I know I’ll do again next week. For me, that would be the blog review. I already know what a good review looks like, so I can tell when the skill misses something.

Then I’d add the plugin for the app I use most. If your team keeps its project notes in Notion, start there. If you spend Friday afternoon explaining the numbers in a spreadsheet, try Data.

I’d add [Composio](https://chatgpt.com/plugins/plugin_asdk_app_6a58503580c08191b78cc5bdaf4eba6e) when the task involves several accounts, and I’d use [Instant](https://composio.dev/instant) when I need a paid research tool for an occasional job.

You can learn a lot from using one skill twice. The second time you run it, make a note of what you still have to explain. That’s the first thing I’d add to the instructions.

## Frequently asked questions

### Are ChatGPT skills free?

You can download many community skills for free. Your ChatGPT plan and workspace settings determine whether you can upload and use them. Connected services may charge separately.

### Can I use ChatGPT skills on Plus or Pro?

You can browse the plugin directory across ChatGPT plans. OpenAI’s [standalone skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) currently lists eligible Business, Enterprise, Healthcare and Edu users. If you’re on Plus or Pro, check the individual plugin and look for the Skills tab before you download a skill.

### What’s the difference between a ChatGPT skill and a plugin?

A skill gives ChatGPT instructions for a task. A plugin can include one or more skills, connected apps or both. When you install a plugin, you may still need to sign in to the apps it uses.

### Can I use Claude skills in ChatGPT?

Often, yes. Start with the instructions in `SKILL.md`. If the skill depends on Claude-specific tools or local scripts, adapt those steps and test the result with a sample task.

### Where can I download ChatGPT skills?

Start with the [ChatGPT plugin directory](https://chatgpt.com/plugins) or your workspace’s shared skills. For examples you can inspect and adapt, see [OpenAI’s skills repository](https://github.com/openai/skills) and [Anthropic’s skills repository](https://github.com/anthropics/skills). Check which product each skill supports.

### Are GitHub skills safe to install?

Anyone can publish a skill on GitHub. Check who maintains it, read its instructions and review any code that accesses files or sends information to another service. Use sample data for the first run.

### Can I create a ChatGPT skill without coding?

Yes, if your account supports skill creation. Ask ChatGPT to create a skill, explain the steps and give it an example of the output you want.

### What happened to custom GPTs?

[OpenAI retired custom GPTs](https://help.openai.com/en/articles/8554407-gpts-in-chatgpt) for most users on December 11, 2026. Existing conversations remain available. After that date, only customers with a deferral can use the migration option in the ChatGPT interface. Enterprise admins can use the ChatGPT Admin plugin to migrate eligible workflows through February 28, 2027.

### Can ChatGPT use multiple skills at once?

Yes. ChatGPT can select more than one relevant skill in a conversation. You can also name the skills you want it to use and specify the order of the steps.

### Can ChatGPT skills access my email or other apps?

A skill can tell ChatGPT to look for an email. ChatGPT still needs access to the email account through a connected app. Review the permissions when you connect it, especially if the workflow involves sending messages or changing records.
