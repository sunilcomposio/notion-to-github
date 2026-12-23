---
title: "10 Best Pi Agent Skills Worth Installing in 2027"
source: https://www.notion.so/composio/10-Best-Pi-Agent-Skills-Worth-Installing-in-2027-43ff261a6dfe80829185d5ab3ae45024
notion_page_id: 43ff261a-6dfe-8082-9185-d5ab3ae45024
last_synced: 2026-12-23T09:43:27Z
---

Ask Pi to add a date picker to a report and you might get a working calendar, a new dependency and a few hundred lines of code. But what if your app already has a date picker on the billing page?

I’d want Pi to find that component before it starts writing code. I’d also want it to find out whether the report uses my time zone or the customer’s, and to test what happens when I select the last day of the month.

Three skills on this list help with that one feature. Ponytail asks Pi to look for code it can reuse, Grill Me helps you settle the requirements, and agent-browser lets Pi check the result in a browser.

In my [guide to Pi Agent extensions](https://composio.dev/content/top-pi-extensions), I covered tools that give Pi access to external apps, web search, code diagnostics and more. Skills take care of a different part of the workflow. They influence how Pi approaches a task with the tools it already has.

For this update, I revisited my original list of 11 skills and narrowed it down to ten. I’ve also added a few newer recommendations, including agent-browser, pi-gauntlet and last30days, and moved some of the broader skill collections to the end.

For each skill, I’ve included what it does, how to install it in Pi, a prompt you can try and where I think it makes sense to use it.

## TL;DR

| # | Pi skill | When I’d use it |
| --- | --- | --- |
| 1 | [Superpowers](https://github.com/obra/superpowers) | Reproduce a bug, plan a fix and write a regression test |
| 2 | [Ponytail](https://pi.dev/packages/@dietrichgebert/ponytail) | Reuse existing code and keep a change small |
| 3 | [agent-browser](https://github.com/vercel-labs/agent-browser) | Test a user flow in a real browser |
| 4 | [pi-gauntlet](https://pi.dev/packages/pi-gauntlet) | Require reviews and checks before a task moves to the next stage |
| 5 | [Impeccable](https://github.com/pbakaus/impeccable) | Review a page’s layout, accessibility and interaction design |
| 6 | [Matt Pocock’s Grill Me](https://github.com/mattpocock/skills) | Resolve open questions before writing code |
| 7 | [Graphify](https://github.com/Graphify-Labs/graphify) | Trace dependencies in an unfamiliar repository |
| 8 | [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) | Organise a security review and document the evidence |
| 9 | [last30days](https://github.com/mvanhorn/last30days-skill) | Check what developers have reported about a recent release |
| 10 | [Caveman](https://github.com/JuliusBrussee/caveman) | Get shorter replies during routine coding tasks |

My recommendation for most developers would be to start with Superpowers and Ponytail. Add agent-browser if you regularly work on web applications. If your team requires formal reviews between development stages, consider replacing Superpowers with pi-gauntlet.

## How Pi Agent skills work

A [Pi Agent skill](https://docs.pi.dev/latest/skills) is a reusable set of instructions that teaches Pi how to perform a specific task. Each skill contains a `SKILL.md` file and can include supporting scripts, examples and reference material.

[Pi shows the model a short description](https://docs.pi.dev/latest/skills) of each available skill and loads the detailed instructions when it needs them. If you want Pi to use a particular skill, you can call it directly. For example, after you install Superpowers, type this in Pi.

```text
/skill:systematic-debugging Find out why the date filter fails on the last day of the month.
```

## What’s the difference between Pi Agent skills and extensions?

|  | Pi skills | Pi extensions |
| --- | --- | --- |
| Purpose | Guide how Pi performs a task | Add capabilities to Pi |
| Format | Markdown instructions and supporting files | TypeScript modules |
| Examples | Code reviews, debugging and design guidelines | External integrations, custom tools and UI components |
| Activation | Automatically or through `/skill:name` | Through registered commands, tools and events |

> For example, an extension can give Pi access to GitHub, while a skill can tell it how to review a pull request, which issues to prioritise and how to present its findings.
>
> Some packages, including Superpowers and Ponytail, combine both.

## How to install a skill in Pi

For packages that support Pi directly, use `pi install`. For individual skills in a larger collection, you can use the [Skills CLI](https://github.com/vercel-labs/skills). In the examples below, `-a pi` selects Pi and `-g` makes the skill available across your projects. Omit `-g` to keep it in the current project.

If you install a skill manually, put its folder in one of these locations.

| Where you want to use it | Directory |
| --- | --- |
| All your Pi projects | `~/.pi/agent/skills/` |
| The current Pi project | `.pi/skills/` |
| Across compatible agents | `~/.agents/skills/` or `.agents/skills/` |

Run installation commands in your terminal and slash commands inside Pi. After you add a skill, run `/reload` or restart Pi. Type `/skill:` to check which skills Pi can find.

Read the instructions and any scripts before you install them. A skill can ask Pi to run commands, and a [Pi package](https://docs.pi.dev/latest/packages) can include code that runs when Pi loads it.

## 1. [Superpowers](https://github.com/obra/superpowers)

> ℹ️ Gives Pi dedicated skills for planning, debugging, test-driven development, implementation and code reviews.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/01-image.png)

When a test fails only on the last day of the month, there are several places you could start. The browser might send the wrong date, the API might convert it to UTC, or the database query might exclude records after midnight.

[Superpowers](https://github.com/obra/superpowers) gives Pi separate skills for investigating the cause, planning a change, writing tests and reviewing the result. I’d start with `systematic-debugging` and ask Pi to follow one example through the app before it suggests a fix.

> What I like about [Superpowers](https://github.com/obra/superpowers) is that you can use individual parts of the development process depending on the task.
>
> Here are a few skills worth getting familiar with.

| Skill | When to use it |
| --- | --- |
| `brainstorming` | Explore different approaches before implementation |
| `writing-plans` | Break a feature into smaller tasks |
| `systematic-debugging` | Investigate the root cause of a bug |
| `test-driven-development` | Write tests before implementing a change |
| `verification-before-completion` | Check whether the implementation actually works |

### How to install Superpowers in Pi

```text
pi install git:github.com/obra/superpowers
```

The package includes a small extension that reminds Pi how to use the skills, even after Pi summarises a long conversation.

Ponytail is particularly useful when you’re working with an established codebase that already has its own utilities, components and conventions.

For example, if you ask Pi to validate an email address, it might introduce a new dependency or write a custom validation function. With Ponytail, Pi is encouraged to check whether the project already has a suitable validator before introducing another one.

**Try this prompt**

> /skill:systematic-debugging The March report leaves out orders from March 31 after 6 pm. Trace one missing order from the date picker to the database query. Show me where the date changes and write a failing test before editing the implementation.

A useful result here is a test that fails for the missing order and passes for an order just inside the date range. You can run it again after the fix.

## 2. [Ponytail](https://github.com/DietrichGebert/ponytail)

> ℹ️ Makes Pi reuse existing code and write only what a task needs, without dropping validation, error handling, or security.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/02-image.png)

Before Pi adds a date picker, I’d like it to check how the billing page handles date ranges. If that component already supports keyboard controls, date formatting and validation, I’d prefer to reuse it.

[Ponytail](https://pi.dev/packages/@dietrichgebert/ponytail) asks Pi to check what the project already supports and choose the simplest change that meets the requirements. It also tells Pi to preserve checks such as input validation, error handling and accessibility.

### How to install Ponytail in Pi

```text
pi install npm:@dietrichgebert/ponytail
```

The package adds a `/ponytail` command. Start with `/ponytail lite`, try `full` or `ultra` for stronger guidance, and use `/ponytail off` to turn it off.

**Try this prompt**

> Add a date range filter to the reports page. Check the billing page and shared components first. Reuse the existing date picker if it supports the report’s time zone. Explain any new dependency before adding it.

My suggestion is to start with `lite` and see how it affects your usual workflow. More aggressive simplification can make a change harder to understand, especially when the underlying business logic is already complex.

## 3. [agent-browser](https://github.com/vercel-labs/agent-browser)

> ℹ️ Lets Pi open pages, click, fill forms, and take screenshots in a real browser to test user flows.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/03-image.png)

Your unit tests can pass even when a calendar opens behind a dialog or the Apply button disappears on a small screen. [agent-browser](https://github.com/vercel-labs/agent-browser) lets Pi open the page, interact with controls, read the result and take screenshots.

### How to install agent-browser in Pi

You need the command-line tool, a browser and the skill. Run these commands in order.

```text
npm install -g agent-browser
agent-browser install
npx skills add vercel-labs/agent-browser --skill agent-browser -a pi -g
```

The second command downloads Chrome for Testing. The skill tells Pi how to read the instructions that ship with your installed CLI.

> You can also use [agent-browser](https://github.com/vercel-labs/agent-browser) directly from your terminal. For example, these commands open a page, inspect its interactive elements and capture a screenshot.

```text
agent-browser open http://localhost:3000
agent-browser snapshot -i
agent-browser screenshot homepage.png
agent-browser close
```

> This is particularly useful when you want to reproduce something Pi discovered during a browser session.

**Try this prompt**

> /skill:agent-browser Open the local reports page at [http://localhost:3000/reports](http://localhost:3000/reports). Select March 1 to March 31, apply the filter and reload the page. Check whether both dates stay selected. Repeat at a mobile screen width and save a screenshot if anything changes.

Use a local or staging account with sample data. If the test catches a bug you want to check on every release, ask Pi to add that case to your automated test suite.

## 4. [pi-gauntlet](https://github.com/jjuraszek/pi-gauntlet)

> ℹ️ A gated Pi workflow that moves each task through brainstorm, plan, implement, verify, and ship, with reviews between stages.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/04-image.png)

**Choose pi-gauntlet instead of Superpowers if you want Pi to enforce the checks between stages.** Both cover planning, implementation and verification, so I’d install only one.

[pi-gauntlet](https://pi.dev/packages/pi-gauntlet) tracks the current stage of a task and checks whether Pi has completed the required work before it continues. It uses [pi-cohort](https://pi.dev/packages/pi-cohort) to delegate work to other agents, including reviewers.

### Superpowers vs. pi-gauntlet

|  | Superpowers | pi-gauntlet |
| --- | --- | --- |
| Approach | Individual development skills and workflows | Enforced stages with review gates |
| Flexibility | Higher | More structured |
| Additional dependencies | Superpowers package | pi-cohort and pi-gauntlet |
| Best suited for | Individual developers and general development | Changes requiring formal verification and reviews |

### How to install pi-gauntlet in Pi

```text
pi install npm:pi-cohort
pi install npm:pi-gauntlet
```

Start a workflow with `/skill:gauntlet`. You choose when to use it, so you can still ask Pi a quick question without starting a full review.

**Try this prompt**

> /skill:gauntlet We’re migrating our application from password-based authentication to passwordless email login. Identify the affected modules, document the migration requirements, review the implementation plan with me and include tests for expired links, existing accounts and failed login attempts.

I’d use this for a change that affects several teams. For a typo or a small style fix, I’d skip the extra reviews and model calls.

## 5. [Impeccable](https://github.com/pbakaus/impeccable)

> ℹ️ Design commands that help Pi critique, audit, and polish layouts, typography, accessibility, and interaction states.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/05-image.png)

One of the most common problems with AI-generated interfaces is that they start looking remarkably similar. You get the same rounded cards, oversized headings, gradients and predictable layouts across completely different applications.

[Impeccable](https://github.com/pbakaus/impeccable) gives Pi a more specific design vocabulary to work with. You can ask it to critique an existing interface, improve its typography, simplify a layout or review its accessibility.

[Impeccable](https://github.com/pbakaus/impeccable) gives Pi design guidance and commands for reviewing layouts, typography, accessibility and interaction states.

### How to install Impeccable in Pi

```text
npx impeccable install
```

Select Pi when prompted. Alternatively, you can install it directly for your current Pi project.

```text
npx impeccable install --providers=pi --project
```

Open your project and run `/skill:impeccable init`. It checks the project, asks about the people who use it and writes the product context to `PRODUCT.md`.

**Try this prompt**

> /skill:impeccable critique Review our onboarding page from the perspective of a first-time user. Identify unnecessary steps, competing calls to action and accessibility issues. Explain which changes would have the biggest impact and wait for my approval before editing.

I’d use Impeccable to decide what to change and agent-browser to check that the new controls work on desktop and mobile.

## 6. [Matt Pocock’s Grill Me](https://github.com/mattpocock/skills)

> ℹ️ Asks follow-up questions about your idea, uncovers missing requirements and helps you make implementation decisions before writing code.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/06-image.png)

If a user selects “Last month” and shares the link with a colleague, should the colleague see the same dates? What if they open the link a month later?

Those answers determine whether you store a fixed date range or a relative filter in the URL. [Matt Pocock’s Grill Me](https://github.com/mattpocock/skills) asks you questions about a proposal and follows up when one decision affects another.

### How to install Grill Me in Pi

The current [Grill Me skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) passes the interview to a companion skill called [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md). Install both so you can call the interview directly in Pi.

```text
npx skills add mattpocock/skills --skill grill-me grilling -a pi -g
```

**Try this prompt**

> /skill:grilling I want users to share filtered reports by copying the URL. Ask me one question at a time about dates, permissions and saved filters. After we agree on the behaviour, write acceptance criteria with examples.

For example, if you’re building a bookmarking feature, the conversation might look something like this.

**Pi:** Should bookmarks be private or shared across a workspace?

**You:** Private by default, with an option to share.

**Pi:** If someone shares a bookmark and later loses access to the original resource, should the bookmark remain accessible to the recipient?

These are the kinds of decisions that are easy to overlook when you go straight from an idea to implementation.

I’d use Grill Me while the feature is still a proposal. Once you know what to build, give the answers to Superpowers or pi-gauntlet so you don’t have to repeat the discussion.

## 7. [Graphify](https://github.com/Graphify-Labs/graphify)

> ℹ️ Turns your code, docs, and other project files into a knowledge graph that Pi can query to trace dependencies.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/07-image.png)

> Imagine joining a team that maintains a five-year-old monorepo. Your first task is to change how refunds work, but the payment logic is spread across API handlers, background jobs, database models and webhook consumers.
>
> You could spend the next few hours following imports and searching for function names, or you could use [Graphify](https://github.com/Graphify-Labs/graphify) to build a knowledge graph of the repository and explore how those components relate to each other.

[Graphify](https://github.com/Graphify-Labs/graphify) maps relationships between files, functions and other project material. You can explore the result in a browser or ask Pi to query it. Graphify uses code parsers to extract relationships from source files and can use a model to interpret other material, including documentation.

### How to install Graphify in Pi

The [Python package](https://pypi.org/project/graphifyy/) uses the name `graphifyy`, with two y’s. The command uses one. You’ll need `uv` and a supported Python version.

```text
uv tool install graphifyy
graphify install --platform pi
```

Open Pi in the repository and start with a directory you know. That makes it easier to check whether the graph captures the relationships you expect.

**Try this prompt**

> /skill:graphify Map the payment module and trace what happens when a customer requests a refund. Identify the API endpoints, background jobs, database updates and webhook handlers involved. Link each step to its source file and flag any relationships you cannot confirm.

For a small project, I’d start with a code search. Graphify becomes more useful when you keep asking questions about the same set of dependencies. Refresh the graph after major changes and check important findings against the current source.

## 8. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill)

> ℹ️ Breaks a security review into stages that set the scope, delegate to reviewers, verify findings, and record the evidence.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/08-image.png)

A useful security report should tell you which part of the application needs attention, what evidence supports each finding and what the reviewer couldn’t confirm.

[Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) breaks a review into stages. It records the scope, assigns work to reviewers and asks them to verify findings before preparing the report.

### How to install Cloudflare Security Audit in Pi

Cloudflare recommends copying the skill directory so that a later update to the source repository won’t change the instructions during a review. For a fresh installation on standard Pi, run these commands from a directory where you keep tools. If you already have a security-audit folder, check its contents before copying files into it.

**Before you install it:** This is one of the more involved skills on this list. Cloudflare has documented a successful run with Oh My Pi and OpenCode reviewers. If you use standard Pi, you’ll need to configure and verify agent delegation before attempting a complete review.

```text
git clone https://github.com/cloudflare/security-audit-skill.git
mkdir -p ~/.pi/agent/skills
cp -RL security-audit-skill/skills/security-audit ~/.pi/agent/skills/
```

Run `/reload` and check that Pi lists `/skill:security-audit`.

**What you need for a full review**

Cloudflare requires Git, Node.js 18 or later and an agent setup that can delegate work. Its [published compatibility results](https://github.com/cloudflare/security-audit-skill#install) describe a run with Oh My Pi and OpenCode reviewers. Standard Pi can load the skill, but you still need to configure and verify how it starts reviewers.

For a team review, I’d start by agreeing on what the report should cover.

> Summarise the scope of our upcoming review from the project’s security policy. List the owners, the evidence we need to collect and the checks that require human sign-off. Flag missing information and stop before running the review.

I’d recommend this skill for teams that already have a defined security review process and want help organising the work and documenting the findings. Every reported issue still needs human verification.

## 9. [last30days](https://github.com/mvanhorn/last30days-skill)

> ℹ️ Researches the last 30 days of Reddit, Hacker News, YouTube, X, and the web, and writes a grounded summary with links.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/09-image.png)

Whenever a new framework, coding agent or AI model comes out, I’m usually more interested in what people have experienced after a couple of weeks of using it. Release announcements rarely tell you about the obscure compatibility issues, unexpected costs or workarounds people discover once they start using a product.

That’s where [last30days](https://github.com/mvanhorn/last30days-skill) comes in.

[last30days](https://github.com/mvanhorn/last30days-skill) collects recent discussions and search results. Depending on your setup, it can draw from Reddit, Hacker News, YouTube, X and the web. I’d use it to find reports worth checking against the project’s issue tracker.

### How to install last30days in Pi

```text
npx skills add mvanhorn/last30days-skill --skill last30days -a pi -g
```

The current [research engine](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/SKILL.md) requires Python 3.12 or later. Run `/skill:last30days doctor` to see which sources your setup can reach. Some sources require a login or provider credentials.

**Try this prompt**

> /skill:last30days What problems have developers reported with the latest stable Next.js release on Vercel? Group reports by version, link to the original discussions and separate confirmed issues from individual reports. Include any fixes the maintainers have released.

Check the dates on the replies. If a patch has already fixed the bug, you may only need to change the version you plan to install.

## 10. [Caveman](https://github.com/JuliusBrussee/caveman)

> ℹ️ Cuts Pi's replies down to the essentials and keeps exact code, errors, and technical details.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-11-pi-agent-skills/10-image.png)

After a small change, I usually want three details. Which files changed, which tests passed and what still needs attention?

[Caveman](https://github.com/JuliusBrussee/caveman) asks Pi to shorten its replies and keep the technical details. The project also offers a local proxy, but you can install the writing skill on its own.

### What does Caveman actually change?

Here's an illustrative example of how the same response could look with and without Caveman.

**Without Caveman**

> I've successfully updated the authentication middleware to handle expired tokens. I also added three unit tests covering the new behaviour. All 24 tests are passing, and there are no outstanding issues with the implementation.

**With Caveman**

> Fixed expired token handling in `auth.ts`. Added 3 tests. All 24 pass.
>
> You can see why this becomes useful during long coding sessions, especially when you’re asking Pi to make several small changes in succession.

### How to install Caveman in Pi

```text
npx skills add JuliusBrussee/caveman --skill caveman -a pi -g
```

**Try this prompt**

> /skill:caveman Summarise the current diff in three bullets. Include the files that changed, the tests you ran and any remaining risks. Keep exact error messages.

Say `normal mode` or `stop caveman` when you want a fuller explanation.

Shorter replies can reduce output tokens. The savings depend on how much text the model would normally produce. If most of your context comes from long logs or large API responses, I’d look at [context-mode](https://github.com/mksglu/context-mode) first.

## How to connect Pi Agent to external apps with Composio

The skills we've covered so far help Pi plan, write, review and test code. But a lot of the context you need to complete a development task lives outside your repository.

Take the date picker example from the beginning of this article.

The original bug report might be in Linear, the customer's screenshots in Slack and an earlier attempt to fix the issue in a GitHub pull request. Before Pi can investigate the problem, it needs access to all three.

[Composio](https://composio.dev/) connects coding agents to [2,000+ apps](https://composio.dev/toolkits), including GitHub, Slack, Linear, Notion and Gmail.

Once you've connected the relevant accounts through the [Composio extension for Pi](https://composio.dev/content/top-pi-extensions), you can combine those integrations with the skills we've discussed.

| Task | Composio integration | Pi skill |
| --- | --- | --- |
| Investigate a customer-reported bug | Linear, Slack | Superpowers |
| Understand a feature request | Notion, Linear | Grill Me |
| Review an existing implementation | GitHub | Ponytail |
| Verify a frontend fix | GitHub | agent-browser |
| Document the implementation | Notion | Superpowers |

**Try this prompt**

> Find the latest Linear issue about missing orders in monthly reports. Look for related Slack discussions and previous GitHub pull requests. Use systematic debugging to investigate the issue, reproduce it locally and prepare a regression test. Show me your findings before making any changes.

You can find the complete installation instructions in my guide to the [best Pi Agent extensions](https://composio.dev/content/top-pi-extensions).

## Other Pi Agent skills worth exploring

A few recommendations from my original list are still worth exploring, especially if you work with a particular framework or want to build your own skills.

| Skill collection | What it’s useful for |
| --- | --- |
| [gstack](https://github.com/garrytan/gstack) | Product planning, engineering reviews and QA |
| [Addy Osmani’s Agent Skills](https://github.com/addyosmani/agent-skills) | Software engineering practices, testing and development workflows |
| [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) | React and Next.js performance optimisation |
| [Anthropic Skills](https://github.com/anthropics/skills) | Creating custom skills and working with documents |
| [Remotion Skills](https://github.com/remotion-dev/skills) | Programmatic video creation with React |
| [Trail of Bits Skills](https://github.com/trailofbits/skills) | Specialised security review workflows |

## Which Pi Agent skills should you install first?

| What you do most often | Start with | Add when you need it |
| --- | --- | --- |
| Fix bugs in an existing app | Superpowers | agent-browser to reproduce UI bugs |
| Build features from a short brief | Grill Me | Ponytail to reuse existing code |
| Work on a team with required reviews | pi-gauntlet | Graphify to trace changes across modules |
| Build websites and dashboards | Impeccable | agent-browser to check the result |
| Maintain a large repository | Graphify | last30days to research dependency upgrades |
| Review routine changes | Ponytail | Caveman for shorter summaries |

## Frequently asked questions

**Does Pi Agent support Claude Code skills?**

Yes. Pi supports the Agent Skills format, so you can use many skills originally created for Claude Code. Skills that depend on Claude-specific tools, hooks or delegation features may require additional configuration.

**Where are Pi Agent skills stored?**

Pi stores user-level skills in `~/.pi/agent/skills/` and project-level skills in `.pi/skills/`. It also supports shared skill directories such as `~/.agents/skills/` and `.agents/skills/`.

**How do I activate a skill in Pi Agent?**

Pi can load a skill automatically when its description matches your request. You can also invoke it manually with `/skill:skill-name`. Run `/reload` after installing a new skill.

**Do Pi Agent skills increase token usage?**

Each available skill adds some context through its name and description. Pi loads the full instructions when the skill is needed. More elaborate workflows can increase token consumption by introducing additional planning, reviews and agent calls.

**Can I create my own Pi Agent skills?**

Yes. Create a folder containing a `SKILL.md` file with a name, description and instructions. You can also include scripts, examples and reference documents. See the [official Pi skills documentation](https://docs.pi.dev/latest/skills) for the complete format.

**Are Pi Agent skills free?**

Many community skills are open source and free to install. You may still incur model usage charges, external API costs or subscription fees for tools that a skill depends on.

## Wrapping up

If I were setting up Pi Agent from scratch today, I’d start with Superpowers, Ponytail and agent-browser. Between them, they cover most of what I want from a coding agent when I’m working on a web application.

For the date picker we started with, I’d use Grill Me to settle the time zone question, Ponytail to find an existing component and agent-browser to verify that the filter works correctly on the last day of the month.

You probably don't need all ten skills. Pick a task you completed recently and run it again on a separate branch with one of these skills enabled. Compare the changes, the tests and the number of times you had to correct Pi.

That should give you a pretty good idea of which ones are worth keeping.

And if you want to give Pi access to your external apps, development tools and services, check out my guide to the [best Pi Agent extensions](https://composio.dev/content/top-pi-extensions).
