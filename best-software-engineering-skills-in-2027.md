---
title: "Best Software Engineering Skills for Claude, Codex, Antigravity, and Grok in 2027"
last_synced: 2026-12-24T09:12:39Z
---

I use Claude Code every day, and it writes code much faster than I can. But I still have to watch it, because it can skip the plan, forget the tests, or tell me that a task is complete when it is not. I do not want to type the same instructions in each session, so I use skills to give it those instructions one time.

A skill is a folder with a `SKILL.md` file in it, and the agent reads the file when your task needs it. Claude Code, Codex, Antigravity, and Grok Build all read this format, so you can install one skill and use it in all four tools. If skills are new to you, read [how Claude skills work](https://composio.dev/content/what-are-claude-skills-and-how-do-they-work) first.

The difficult part is to choose, because there are thousands of skills on GitHub and many of them do the same work. So we looked at 32 repositories, checked who maintains them, and read what developers say about them on Reddit and Hacker News, including the complaints. These are the 10 that I would choose from, and I also tell you when a skill is not for you.

**Key points**

- **Best for a full workflow:** [Superpowers](https://github.com/obra/superpowers) takes the agent from an idea to a plan, then to tests, code, and a review.
- **Best to use one skill at a time:** [Agent Skills by Addy Osmani](https://github.com/addyosmani/agent-skills) has 26 skills, and you can install only the ones that you need.
- **Best for clear requirements:** [Matt Pocock’s skills](https://github.com/mattpocock/skills) make the agent ask you questions before it writes code.
- **Best for security:** Use [Cloudflare’s security-audit skill](https://github.com/cloudflare/security-audit-skill) for a full audit, or use [Trail of Bits](https://github.com/trailofbits/skills) to review one change.
- **Start with two or three skills.** Each skill adds text to the agent’s context, and skills from different authors can give it instructions that disagree.

If you want your agent to use GitHub, Linear, or Slack too, or you want to share your own skills with your team, [set up Composio first](#before-you-start-connect-your-apps-and-share-your-skills-with-composio).

## The 10 best software engineering skills compared

| Skill pack | Use it for | Skills | GitHub stars | License | Context size (characters) |
| --- | --- | --- | --- | --- | --- |
| [Superpowers](https://github.com/obra/superpowers) | Full workflow, from idea to review | 15 | 343,000 | MIT | 2,600 |
| [Agent Skills](https://github.com/addyosmani/agent-skills) | Each stage of development | 26 | 126,500 | MIT | 11,000 |
| [Matt Pocock’s skills](https://github.com/mattpocock/skills) | Requirements, tests, and design | 39 | 356,500 | MIT | 3,400 |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Less code and simpler code | 7 | 219,000 | MIT | 1,700 |
| [Open Code Review](https://github.com/alibaba/open-code-review) | Code review | 2 | 60,600 | Apache 2.0 | 900 |
| [Playwright CLI](https://github.com/microsoft/playwright-cli) | Browser tests | 1 | 16,200 | Apache 2.0 | 100 |
| [Security Audit](https://github.com/cloudflare/security-audit-skill) | Security audit of a repository | 1 | 89,900 | MIT | 500 |
| [Trail of Bits](https://github.com/trailofbits/skills) | Security review and testing | 98 | 9,100 | CC BY-SA 4.0 | 36,700 |
| [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) | React and Next.js | 9 | 36,300 | See each skill | 3,200 |
| [Supabase Agent Skills](https://github.com/supabase/agent-skills) | Postgres and Supabase | 2 | 3,300 | MIT | 1,700 |

We took the stars and licenses from GitHub on December 24, 2026. The skill count is the number that the installer adds to your project, but for Playwright CLI we left out a second skill that is only for its maintainers.

The context size is the length of the names and descriptions that the agent can see before it opens a skill, and we measured it from the files. A smaller number is better if you use many skills together, and you can make it smaller if you install one skill from a pack.

## How we chose these skills

We searched GitHub for skill repositories, and we kept a repository only if it passed these checks:

- **Open license:** It has a clear open source license, or each of its main skills has one.
- **Known maintainer:** A known engineer, company, or security team maintains it.
- **Recent work:** Its main branch changed between October and December 2026.
- **Software work:** It helps you plan, write, test, review, or secure code.
- **Works in all four tools:** We installed every pack for Claude Code, Codex, Antigravity, and Grok, and all 10 installs put the files in the correct folders.

Our install test shows that the files arrive correctly, but it does not measure how much better each skill makes your code. We also did not use stars as proof of quality, because they show how many people noticed a project and they do not show how well it works.

Thoughtworks gives a similar warning. Its November 2026 Technology Radar puts Matt Pocock’s skills in the [Trial group](https://www.thoughtworks.com/en-es/radar/tools/mattpocock-skills), but it also [warns teams](https://www.thoughtworks.com/en-ca/radar/techniques/agent-skill-cognitive-surrender) about large skill libraries that they install and do not understand.

**How we chose the community threads:** We searched Reddit and Hacker News for each skill, and we read the threads before we added them. A thread is here only if it has at least 100 points or 20 comments, and if it talks about the skill or its exact problem. We kept the critical threads too, because they show where a skill does not help. The numbers are from December 24, 2026, and the comments are the opinions of the people who wrote them.

## How to install a skill in Claude Code, Codex, Antigravity, and Grok

The easiest method is the open source [skills installer](https://github.com/vercel-labs/skills) from Vercel, because one command can install a skill for all four tools. You need Node.js on your computer.

**Check the owner and the repository name before you install.** In December 2026, JFrog found about 10,000 fake skills on skills.sh, and they [installed a program that steals passwords on Windows](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/). Some of them [used the names of real skills](https://asumetech.com/2026/12/23/skills-sh-malicious-agent-skills-infostealer/), such as `vercel-react-best-practices` and `supabase`. Copy the commands in this post exactly, because each one names the owner and the repository, and do not choose a skill only because it is at the top of a list.

1. Open a terminal in your project folder.
2. Look at the skills in a repository before you install them:

```bash
npx skills add addyosmani/agent-skills --list
```

3. Install one skill for all four tools:

```bash
npx skills add addyosmani/agent-skills --skill code-review-and-quality -a claude-code -a codex -a antigravity -a grok
```

4. Start a new session, and then ask the agent which skills it has.

The installer puts one copy in `.agents/skills`, and it adds a link in `.claude/skills` for Claude Code. If you want the skill in all your projects, add `-g` to the command. The installer sends anonymous usage data, and you can set `DISABLE_TELEMETRY=1` if you want to stop it.

| Tool | Project folder | Personal folder | How to run a skill |
| --- | --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills` | `~/.claude/skills` | Type `/skill-name` |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills` | `~/.agents/skills` | Type `$`, then choose the skill |
| [Antigravity](https://antigravity.google/docs/skills) | `.agents/skills` | `~/.gemini/config/skills` | Type `/skill-name` |
| [Grok Build](https://docs.x.ai/build/features/skills-plugins-marketplaces) | `.grok/skills` or `.agents/skills` | `~/.grok/skills` or `~/.agents/skills` | Type `/skill-name` |

If you use only one of these tools, we also have a list for each: [Claude Code skills](https://composio.dev/content/top-claude-skills), [Codex skills](https://composio.dev/content/top-codex-skills), [Antigravity skills](https://composio.dev/content/top-antigravity-skills), and [Grok Build skills and plugins](https://composio.dev/content/top-grok-build-cli-skills-plugins).

The agent can also start a skill without a command when your request matches it. Two tools have a detail that you must know:

- **Codex:** From version 0.176.0, the Codex CLI shows the model only the names of your skills by default. If Codex does not start a skill, type its name, or set `omit_skill_descriptions = false` below `[features]` in your Codex settings.
- **Grok Build:** It also reads your Claude Code skills, so a skill that you already use in Claude Code can appear in Grok without a second install. It ignores project skills until you trust the folder.

## Before you start: connect your apps and share your skills with Composio

A skill tells your agent how to do a task, but it does not give the agent access to GitHub, Linear, or Slack. [Composio](https://composio.dev) does this part, and it can also keep your team’s own skills in one place. It is our product, so we put it here and did not rank it with the 10 skills.

### Add connectors to your agent

A connector lets your agent read and change things in an app. With Composio, you add one connector, and then your agent can use more than [2,000 apps](https://composio.dev/toolkits), such as [GitHub](https://composio.dev/toolkits/github), [Linear](https://composio.dev/toolkits/linear), and [Slack](https://composio.dev/toolkits/slack).

![Workflow diagram: your agent sends a task to Composio, which searches for the tool, connects the account, and runs the action in GitHub, Linear, or Slack](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/00a-composio-connectors.webp)

1. Add Composio to your tool:

| Tool | How to add Composio |
| --- | --- |
| Claude Code | Type `/plugin marketplace add ComposioHQ/composio-plugin-cc`, and then `/plugin install composio@composio` |
| Codex | Install the [Composio CLI](https://docs.composio.dev/docs/agent-plugins), and then run `composio login` and `composio setup --target codex` |
| Antigravity | Open **Settings > Customizations > Open MCP Config**, and add the server from the [setup guide](https://docs.composio.dev/docs/composio-connect) |
| Grok | Open [Grok Connectors](https://grok.com/connectors), select **New Connector > Custom**, and paste `https://connect.composio.dev/mcp`. You need a paid plan |

2. Ask for a task and name the app, for example, “List the open GitHub issues assigned to me.”
3. Open the link that the agent gives you, and approve the app in your browser. You do this one time for each account.
4. Start with tasks that only read data, and ask the agent to show you each message or change before it sends it.

Antigravity uses a personal Composio key in its settings file, so do not add that file to a shared repository.

### Create a shared skills repository for your organization

The 10 skills in this post are general, but your team also has its own steps for releases, bug reports, and database changes. If each person keeps these steps on one computer, the agents will do the same task in different ways.

With Composio, a saved skill is private to your organization. One person can write it, and the agents of other members can find it, but people outside your organization cannot see it.

![Workflow diagram: one person writes a release-notes skill, Composio keeps it with the shared skills, and each teammate's agent finds it and follows the same steps](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/00b-composio-shared-skills.webp)

1. An admin [invites your team](https://docs.composio.dev/docs/organization) to one Composio organization.
2. One person does the task with an agent, checks the result, and says, “Save these steps as a Composio skill with the name release-notes.”
3. A teammate says, “Use our release-notes skill for this week.” The agent finds the skill, reads it, and follows the same steps.
4. When the steps change, ask the agent to update that skill, so that you do not get a second copy.

Do not put passwords, keys, or customer data in a skill, because all members of your organization can read it.

You can also keep skills in a Git repository, and many teams will need both:

|  | Git repository | Composio shared skills |
| --- | --- | --- |
| Best for | Skills about one codebase | Tasks that use many apps |
| Who can use it | Each person who can open the repository | Only members of your organization |
| How the team gets it | Each person installs it with `npx skills add` | The agent finds it when it needs it |
| How you change it | A pull request with a review | You ask the agent to update it |
| Can include scripts | Yes | No, only the written steps |

### Use a skill and connectors in one task

![Workflow diagram: a connector reads the Linear ticket, a skill finds the cause, and connectors open the GitHub pull request and tell the team in Slack](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/00c-composio-bug-fix.webp)

This example uses a skill from this post and three connectors to fix one bug. You can copy this request and change the ticket number:

```text
Read the Linear ticket ENG-214. Use the systematic-debugging skill to find the cause, and write a failing test before you fix it. Then open a pull request on GitHub, and show me the Slack message for the team before you send it.
```

The skill controls how the agent finds the bug, and the connectors let it read the ticket, open the pull request, and send the update. You still review the code and the message.

## 1. Superpowers: best for a full development workflow

![Superpowers banner: five steps from ask to plan, test, code, and review](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/01-superpowers.webp)

[Superpowers](https://github.com/obra/superpowers) comes from Jesse Vincent and his team at Prime Radiant. It has 15 skills that work together, and they start automatically when you ask the agent to build something.

**What it does:** It first asks you what you want, and then it writes a design and a plan for you to approve. After that, it writes a test that fails, writes the code that makes the test pass, and reviews the result. It also has a good debugging skill, `systematic-debugging`, that makes the agent find the cause before it changes the code.

**Good points**

- You do not have to remember commands, because the skills start when the agent needs them.
- It has install instructions for all four tools in this post.
- It can work through a long plan and use a separate agent for each task.

**Limits**

- It is slow for small changes, because it wants a design and a test before the code.
- Its test skill can delete code that the agent wrote before the test, so commit your work first.
- An optional visual page loads a logo from the maker’s website, and this tells them which version you use.

**How to install**

Use the plugin for this one, because the plugin also adds the instructions that start the skills.

```bash
# Claude Code (type this in a session)
/plugin install superpowers@claude-plugins-official

# Antigravity CLI
agy plugin install https://github.com/obra/superpowers

# Grok Build
grok plugin install superpowers@xai-official --trust
```

In Codex, type `/plugins`, search for `superpowers`, and select **Install Plugin**.

**Alternatives:** [gstack](https://github.com/garrytan/gstack) from Garry Tan has commands for planning, review, and browser tests. [Spec Kit](https://github.com/github/spec-kit) from GitHub is a good choice if your team wants to write a specification first.

**It is not for you if** you mostly make small fixes, or you want to control each step yourself.

**What the community says**

- [Superpowers: How I’m using coding agents](https://news.ycombinator.com/item?id=45547344) (Hacker News, 435 points, 231 comments): This is the discussion of the first release, and many readers ask for tests that prove that it helps.
- [Are you guys still using the superpowers skill?](https://www.reddit.com/r/ClaudeCode/comments/1u2tqud/) (r/ClaudeCode, 188 points, 130 comments): Some users say that new models need it less, but others keep it for brainstorming and large changes.
- [PSA: Superpowers skill with opus ruined my codebase](https://www.reddit.com/r/ClaudeCode/comments/1xwmeln/) (r/ClaudeCode, 257 points, 128 comments): The author went from 1,400 to almost 4,000 tests in two weeks, and most of the new tests were not useful. Read this one before you use it on a large project.

## 2. Agent Skills by Addy Osmani: best to use one skill at a time

![Agent Skills banner: one skill selected from a grid of 26](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/02-agent-skills.webp)

[Agent Skills](https://github.com/addyosmani/agent-skills) has 26 skills for the full life of a feature, from the first idea to the release. You can use the full pack, or you can take one skill and ignore the others.

**What it does:** Each skill gives the agent steps, checks, and a list of common excuses that it must not accept. There are skills for specifications, API design, tests, debugging, code review, security, performance, accessibility, and releases.

**Good points**

- It covers more stages of development than the other general packs in this list.
- Each skill is useful alone, so you can start with `code-review-and-quality` or `debugging-and-error-recovery`.
- The project runs its own tests to check that the skills start at the correct time.

**Limits**

- The full pack adds about 11,000 characters of names and descriptions, which is the second largest number in our list.
- Its short commands, such as `/spec` and `/ship`, are made for Claude Code, so you call the skills by name in the other tools.

**How to install**

```bash
npx skills add addyosmani/agent-skills --skill code-review-and-quality -a claude-code -a codex -a antigravity -a grok
```

**Alternatives:** [Superpowers](https://github.com/obra/superpowers) is better if you want one connected process. [wshobson/agents](https://github.com/wshobson/agents) is a larger collection with plugins for many languages and jobs.

**It is not for you if** you want the agent to choose the full process for you.

**What the community says**

- [Agent Skills](https://news.ycombinator.com/item?id=48015397) (Hacker News, 376 points, 212 comments): One reader says that the API design and UI testing skills helped, and others prefer to copy a few skills and change them.
- [Superpowers vs Agent Skills vs Matt Pocock, which one should you install?](https://www.reddit.com/r/AgentSkills/comments/1w7zmqf/) (r/AgentSkills, 109 points, 38 comments): The author compares the three packs, and warns that two of them together can cause conflicts.

## 3. Matt Pocock’s skills: best for clear requirements

![Matt Pocock's skills banner: an agent asks questions about a coupon feature before it writes code](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/03-matt-pocock-skills.webp)

[Matt Pocock](https://github.com/mattpocock/skills) teaches TypeScript, and he shares the skills that he uses in his own work. They are short, so you can read and change them easily.

**What it does:** The best known skill is `grill-with-docs`, which makes the agent ask you detailed questions about a change. It also writes down the terms and decisions of your project, so the agent can use them in later sessions. Other skills help with tests, difficult bugs, tickets, and code design.

**Good points**

- The skills are small, with about 70 lines in each file on average.
- Most of them run only when you call them, so they use less context.
- It is the most popular pack in this list, and it is in the Trial group of the Thoughtworks Technology Radar.

**Limits**

- You must run `/setup-matt-pocock-skills` once in each repository before you use the engineering skills.
- Some skills call other skills, so one skill alone may not work fully.
- The questions take time, and you may not need them for a small change.

**How to install**

In Claude Code, use the plugin:

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

In Codex, Antigravity, and Grok, use the installer:

```bash
npx skills add mattpocock/skills -a codex -a antigravity -a grok
```

Choose one method for each tool, because two methods in the same tool give you each skill twice.

**Alternatives:** The `interview-me` skill in [Agent Skills](https://github.com/addyosmani/agent-skills) also asks you questions one at a time. [Planning with Files](https://github.com/OthmanAdi/planning-with-files) is a good choice if your agent forgets the plan in long sessions.

**It is not for you if** you want the agent to work alone and ask you very little.

**What the community says**

- [Really love the grill-me skill](https://www.reddit.com/r/ClaudeAI/comments/1vk0tps/) (r/ClaudeAI, 178 points, 45 comments): Users like how it stops the agent from guessing, and some of them recommend his `wayfinder` skill too.
- [Matt Pocock’s skills vs plain Claude Code on 3 small tasks](https://www.reddit.com/r/claudeskills/comments/1xminv9/) (r/claudeskills, 217 points, 12 comments): On a very small project, the skills cost more and did not make the code more correct, but `/grill-me` was useful.
- [My Claude Code bill doubled when I ran Matt Pocock’s skills as a software factory](https://www.reddit.com/r/ClaudeCode/comments/1ydjaim/) (r/ClaudeCode, 235 points, 103 comments): In this sponsored test, the cost was about two times higher and the hidden tests did not improve, but the code was cleaner and had more tests.

## 4. Ponytail: best for less code

![Ponytail banner: 335 lines of code become 10 lines](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/04-ponytail.webp)

[Ponytail](https://github.com/DietrichGebert/ponytail) is for people who get too much code from their agent. It tells the agent to use the code that you already have, and to write only what the task needs.

**What it does:** It makes the agent read the related code first, and then look for the smallest correct change. It also has commands that review your current change, check the full repository, or list the shortcuts that you must fix later.

**Good points**

- Its rules tell the agent to keep validation, error handling, security, and accessibility.
- The author [publishes the test method and the results](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-10-07-agentic.md). In 39 tasks with Claude Code, the agent wrote 53% fewer lines, and the cost was 26% lower.
- It uses little context, with about 1,700 characters for the full pack.

**Limits**

- The author ran these tests and used only Claude Code, so your results can be different.
- In the same tests, the code was about as correct as it was without the skill, so do not expect fewer bugs from it.
- The command below does not add the automatic start that the Claude Code and Codex plugins have, so you may need to type `/ponytail`.

**How to install**

```bash
npx skills add DietrichGebert/ponytail --skill ponytail --skill ponytail-review -a claude-code -a codex -a antigravity -a grok
```

**Alternatives:** [Agent Skills](https://github.com/addyosmani/agent-skills) has a `code-simplification` skill, and [Sentry’s skills](https://github.com/getsentry/skills) have a `code-simplifier` skill. Both of them help you clean code that already exists.

**It is not for you if** you like detailed code with many explanations, or you use your agent to learn.

**What the community says**

- [Update: I rebuilt Ponytail from scratch](https://www.reddit.com/r/ClaudeAI/comments/1x0hhg6/) (r/ClaudeAI, 479 points, 96 comments): The author explains version 5, and the top reply warns that it can leave comments about itself in your code.
- [Tested the Ponytail skill in Claude Code (40 runs)](https://www.reddit.com/r/claudeskills/comments/1ykdldn/) (r/claudeskills, 106 points, 11 comments): This user got 14% less code at the same cost on a small app, so do not expect the author’s 53% on every project.

## 5. Open Code Review: best for code review

![Open Code Review banner: a review comment on one line of a code change](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/05-open-code-review.webp)

[Open Code Review](https://github.com/alibaba/open-code-review) started as an internal tool at Alibaba, and the company says that tens of thousands of its developers have used it. It joins a normal program with an AI agent, so the program selects the files and the agent looks for the problems.

**What it does:** It reads your Git changes, puts related files together, and gives review comments for specific lines. You can also use it to scan files when you do not know a codebase.

**Good points**

- The program chooses which files to review, so the agent is less likely to miss some files in a large change.
- The `open-code-review-delegate` skill uses the model that your agent already has, so you do not need a second API key.
- It releases new versions often, and the latest one is from December 23, 2026.

**Limits**

- You must also install its `ocr` command, and you need Git 2.41 or later.
- The normal `open-code-review` skill needs its own model provider, and you may have to pay for that separately.
- Its quality scores come from the project itself, so test it on your own pull requests.

**How to install**

```bash
npm install -g @alibaba-group/open-code-review
npx skills add alibaba/open-code-review --skill open-code-review-delegate -a claude-code -a codex -a antigravity -a grok
```

**Alternatives:** Claude Code already has a `/code-review` skill, so try that first if you use only Claude Code. [Sentry’s skills](https://github.com/getsentry/skills) have `code-review` and `find-bugs`, and they are easier to install because they do not need another program. If you want a hosted product, compare the [best AI code review tools](https://composio.dev/content/best-ai-powered-code-review-tools-in-2026).

**It is not for you if** your changes are small and one person can review them quickly.

**What the community says**

- [Open Code Review: An AI-powered code review CLI tool](https://news.ycombinator.com/item?id=48406358) (Hacker News, 284 points, 73 comments): Some teams want to try it because review is their slowest step, and other readers ask if it is better than the review in Codex.

## 6. Playwright CLI: best for browser tests

![Playwright CLI banner: an agent tests a cart page in a browser](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/06-playwright-cli.webp)

[Playwright CLI](https://github.com/microsoft/playwright-cli) comes from Microsoft, and it lets your agent open a real browser and use your app. This is important because code can pass its unit tests and still show a broken page.

**What it does:** The agent can open a page, click, type, take a screenshot, and save the session. The skill teaches it the correct commands, and it can also help with Playwright test files.

**Good points**

- Microsoft recommends this version for coding agents because it uses fewer tokens than the Playwright MCP server.
- You can run `playwright-cli show` to see what the agent does in each browser.
- Its name and description use only about 100 characters of context.

**Limits**

- You must install the command line tool and Node.js 20 or later.
- The agent can use your app while you are signed in, so use a test account and test data.
- It is still before version 1.0, so commands can change.

**How to install**

```bash
npm install -g @playwright/cli@latest
npx skills add microsoft/playwright-cli --skill playwright-cli -a claude-code -a codex -a antigravity -a grok
```

The repository also has a `dev` skill for the people who maintain the tool, and you do not need it.

**Alternatives:** Anthropic has a `webapp-testing` skill in [anthropics/skills](https://github.com/anthropics/skills), and it uses Python scripts. The `/qa` command in [gstack](https://github.com/garrytan/gstack) also tests your app in a browser.

**It is not for you if** you build only APIs or command line tools.

**What the community says**

- [Claude Code + playwright CLI = superpowers](https://www.reddit.com/r/ClaudeCode/comments/1r03a0t/) (r/ClaudeCode, 174 points, 48 comments): The author says that the CLI is more reliable, and stopped using the MCP server.
- [Claude Code Playwright MCP burns through tokens so fast](https://www.reddit.com/r/Playwright/comments/1viwfgy/) (r/Playwright, 31 points, 45 comments): The top reply recommends the CLI and its skill, but the author found that long jobs are still expensive with the CLI.

## 7. Cloudflare Security Audit: best for a full security audit

![Cloudflare Security Audit banner: files in a repository are checked and a report lists the findings](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/07-cloudflare-security-audit.webp)

Cloudflare used this [security-audit skill](https://github.com/cloudflare/security-audit-skill) as the start of its own system for finding vulnerabilities. It is a good choice when you want to check a full repository before a release.

**What it does:** It divides the repository into small parts, and separate agents review each part. A second agent then checks each finding, and you get a report with the attack path, the impact, and a fix. You can also use it to review one change in your CI pipeline.

**Good points**

- It tells you the plan, the time, and the cost, and it asks you before it starts the agents.
- A second check of each finding helps to remove false reports.
- It lists the questions that it cannot answer from the repository, so you know what to ask your team.

**Limits**

- It can be expensive. Cloudflare says that a full audit of a medium repository takes about 1 to 2.5 hours and costs $17 to $51 at medium effort.
- The normal audit reads the code and does not run it, so you must confirm each finding.
- Cloudflare tested it with Claude Code and Codex, but it has not tested Antigravity, and its list of supported tools does not include Grok.

**How to install**

```bash
npx skills add cloudflare/security-audit-skill --copy -a claude-code -a codex -a antigravity
```

The `--copy` option is important because Cloudflare asks you to copy this skill instead of linking it. It also asks you to run the agent in a container, and to start it outside the repository that you want to check.

**Alternatives:** [Trail of Bits](https://github.com/trailofbits/skills) is better if you want to review one change. If you use Codex, look at the Codex Security plugin in [openai/plugins](https://github.com/openai/plugins).

**It is not for you if** you want a quick check on each commit, or you have a small budget.

**What the community says**

- [Cloudflare/Security-Audit-Skill](https://news.ycombinator.com/item?id=49736466) (Hacker News, 213 points, 38 comments): Most of the first replies are about cost, and one reader used 1 million tokens on a medium codebase and got nothing useful.
- [I tried running the Cloudflare security-audit skill on Fable](https://www.reddit.com/r/ClaudeAI/comments/1xkrwiv/) (r/ClaudeAI, 3 points, 22 comments): The author reached the 5-hour limit three times and completed only 11% of the audit, so choose the model and effort yourself before you start.

## 8. Trail of Bits: best for security review of a change

![Trail of Bits banner: one changed function and the code that depends on it](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/08-trail-of-bits.webp)

[Trail of Bits](https://github.com/trailofbits/skills) is a security company, and its repository has 98 skills for people who review and test code. You need only a few of them, so choose with care.

**What it does:** The `differential-review` skill is a good start for most teams. It looks at one change, reads its Git history, finds the code that calls it, and checks if there are tests. Other skills help with fuzzing, CodeQL, Semgrep, dependencies, GitHub Actions, and smart contracts.

**Good points**

- Security engineers write and maintain these skills, and they cover subjects that general packs do not include.
- `differential-review` tells the agent to give evidence for each finding, and to say what it did not check.
- You can install one skill at a time.

**Limits**

- The full pack adds about 36,700 characters of names and descriptions, so do not install all of it.
- Many skills need other tools, such as CodeQL or Semgrep, and some knowledge of security.
- The license is CC BY-SA 4.0, so read the terms before you change the skills and share them.

**How to install**

```bash
npx skills add trailofbits/skills --skill differential-review -a claude-code -a codex -a antigravity -a grok
```

**Alternatives:** [Sentry’s skills](https://github.com/getsentry/skills) have a `security-review` skill and a skill for GitHub Actions. The `security-and-hardening` skill in [Agent Skills](https://github.com/addyosmani/agent-skills) helps while you write the code.

**It is not for you if** you want one simple security check with no setup.

**What the community says**

We did not find a popular thread that is only about this pack, but this one is useful if you plan to install many of its skills:

- [What skills are you using?](https://www.reddit.com/r/ClaudeCode/comments/1rp02ln/) (r/ClaudeCode, 70 points, 64 comments): The author has 30 plugins, and many of them are from Trail of Bits. The top reply says to remove each plugin that you cannot explain.

## 9. Vercel Agent Skills: best for React and Next.js

![Vercel Agent Skills banner: data requests that run together finish sooner](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/09-vercel-agent-skills.webp)

[Vercel](https://github.com/vercel-labs/agent-skills) makes Next.js, and it shares its own rules for React code in this repository. The most useful skill for engineers is `vercel-react-best-practices`.

**What it does:** It gives the agent 70 rules in 8 groups, and it puts the most important ones first. The rules help with slow data requests, large bundles, server performance, and components that render too often. A second skill, `web-design-guidelines`, checks your interface for accessibility and usability problems.

**Good points**

- The rules come from the engineering team at Vercel.
- The order of the rules helps the agent fix the large problems first.
- You can use the React skill even if you do not host your app on Vercel.

**Limits**

- Some skills in the pack work only with Vercel, such as `deploy-to-vercel` and `vercel-optimize`.
- The repository does not have one license file. The React skill says MIT, but you must check the other skills yourself.

**How to install**

```bash
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices -a claude-code -a codex -a antigravity -a grok
```

**Alternatives:** The `frontend-ui-engineering` skill in [Agent Skills](https://github.com/addyosmani/agent-skills) is more general. [Expo’s skills](https://github.com/expo/skills) are a better choice for mobile apps with React Native.

**It is not for you if** you use Vue, Svelte, or another framework.

**What the community says**

- [AGENTS.md outperforms skills in our agent evals](https://news.ycombinator.com/item?id=46809708) (Hacker News, 524 points, 196 comments): Readers discuss a test by Vercel in which the agent often did not open the skill, so call the skill by name when you need it.
- [Agents/Claude.md vs SKILLS, research by Vercel](https://www.reddit.com/r/cursor/comments/1qvhpw5/) (r/cursor, 81 points, 22 comments): Several users agree that rules for all your work belong in `AGENTS.md`, and that skills are better for one specific task.

## 10. Supabase Agent Skills: best for Postgres

![Supabase Agent Skills banner: an index points to the correct row in a table](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-software-engineering-skills-in-2027/10-supabase-agent-skills.webp)

[Supabase](https://github.com/supabase/agent-skills) has two skills, and one of them helps with any Postgres database. This is useful because a bad query or a missing index can work well in a test and then fail with real data.

**What it does:** The `supabase-postgres-best-practices` skill helps the agent with tables, indexes, migrations, slow queries, connections, and row level security. It shows wrong and correct SQL for its rules. The second skill, `supabase`, is for people who use the Supabase product.

**Good points**

- It works for Postgres on any host, and you do not need a Supabase account.
- It covers security as well as speed, so it can help you find rows that the wrong user can see.
- It has only two skills, so it is easy to understand.

**Limits**

- It does not help much with MySQL, MongoDB, or other databases.
- It has fewer updates than most packs in this list, and the last change on its main branch was on October 2, 2026.
- It gives advice, so test each migration on a copy of your database first.

**How to install**

```bash
npx skills add supabase/agent-skills --skill supabase-postgres-best-practices -a claude-code -a codex -a antigravity -a grok
```

**Alternatives:** [wshobson/agents](https://github.com/wshobson/agents) has a `postgresql-table-design` skill and a general SQL skill. [Google’s skills](https://github.com/google/skills) are useful if your database is on Cloud SQL or AlloyDB.

**It is not for you if** another tool or team controls your database.

**What the community says**

We did not find a popular thread about this skill, but these two discuss agents and Postgres:

- [10 years of Postgres expertise and the agent knows it better now](https://www.reddit.com/r/ClaudeCode/comments/1xv6v7h/) (r/ClaudeCode, 2,721 points, 452 comments): Many replies say that you still need a person who can tell when the agent’s answer is wrong.
- [How is your team safely letting AI coding agents touch Postgres?](https://www.reddit.com/r/devops/comments/1yqvabc/) (r/devops, 37 points, 120 comments): The top reply says to give the agent only the schema and to keep it away from real user data.

## Other good skills for special work

- **Terraform and Packer:** [HashiCorp’s skills](https://github.com/hashicorp/agent-skills) help you write modules, tests, and providers.
- **.NET:** [dotnet/skills](https://github.com/dotnet/skills) comes from the .NET team, and it includes skills that move your tests to newer versions.
- **Firebase:** [firebase/agent-skills](https://github.com/firebase/agent-skills) is the official pack for Firebase projects.
- **MCP servers and new skills:** [anthropics/skills](https://github.com/anthropics/skills) has `mcp-builder` for MCP servers and `skill-creator` for your own skills.
- **Codex plugins:** [openai/plugins](https://github.com/openai/plugins) is the official list from OpenAI. The older `openai/skills` repository is now deprecated, so use the new one.

## Which skills should you start with?

Choose one general pack first, and then add one or two skills for your own work. Do not install two general packs together, because Superpowers and Agent Skills both try to control how the agent plans and tests.

| Your work | Start with | Then add |
| --- | --- | --- |
| Web app with React | Matt Pocock’s skills | Vercel React skill and Playwright CLI |
| Backend and APIs | Agent Skills, two or three skills | Supabase Postgres skill |
| Large features with little supervision | Superpowers | Open Code Review |
| Old codebase with many small fixes | Ponytail | `debugging-and-error-recovery` from Agent Skills |
| App with payments or private data | Agent Skills, two or three skills | Trail of Bits `differential-review` |

Use the skills for one week on real work, and remove a skill if you do not see a benefit.

For more opinions, read [Matt Pocock, Superpowers, OpenSpec: do you pick one or mix them?](https://www.reddit.com/r/claudeskills/comments/1wwqyom/) (r/claudeskills, 100 points, 52 comments). The top reply removed most skill packs after newer models came out, and kept only `grill-me`.

## How to check a skill before you install it

A skill can tell your agent to run commands, and some skills also include scripts. NVIDIA says that a study of 31,132 skills found vulnerabilities in 26.1% of them and signs of bad intent in 5.2%, so do these checks first:

1. **Check the owner.** Make sure that the owner and the repository name are exact, because the fake skills from December 2026 used real skill names on other websites and in unknown GitHub accounts.
2. **Read the `SKILL.md` file.** Look for commands that download files, read passwords, or send data to another website.
3. **Look at the scripts.** If you do not understand a script, ask a colleague before you use it.
4. **Scan the skill.** NVIDIA has a free scanner, [SkillSpector](https://github.com/NVIDIA/SkillSpector), that looks for known risks:

```bash
pip install skillspector
skillspector scan ./my-skill/ --no-llm
```

5. **Install it in one project first.** Do not use `-g` until you trust the skill.
6. **Check it again after an update.** The installer writes a `skills-lock.json` file, so commit this file and review its changes with your team.

A clean scan is a good sign, but it does not prove that a skill is safe.

**What the community says:** The Hacker News thread [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://news.ycombinator.com/item?id=50992330) (334 points, 101 comments) discusses the December 2026 attack. One reader warns that an agent can install a bad skill by itself if you ask it to find skills with a vague prompt.

## Frequently asked questions

### What is the best software engineering skill for Claude Code?

Superpowers is the best choice if you want a full workflow, and it is in the official Claude plugin marketplace. If you want more control, start with Matt Pocock’s skills. For plugins that do other types of work, see our list of the [best Claude plugins](https://composio.dev/content/top-claude-code-plugins).

### Do Claude skills work in Codex, Antigravity, and Grok?

Yes, most of them do, because all four tools read the same `SKILL.md` format. Some features work only in one tool, such as hooks or special commands, so read the install notes for each skill.

### Are these skills free?

Yes, all 10 packs are free to install. You still pay for the model that your agent uses, and a skill that starts many agents can use a lot of tokens.

### How many skills should I install?

Start with two or three. The agent sees the names or descriptions of all your installed skills, so a long list uses context and makes it harder for the agent to choose the correct one.

### What is the difference between a skill and an MCP server?

A skill tells the agent how to do a task, and an MCP server connects the agent to a tool or to data. You can use both together, and our list of the [best MCP servers for Claude Code and Codex](https://composio.dev/content/best-mcp-servers-claude-code-codex) can help you choose one.

### Can I write my own skill?

Yes. Make a folder, add a `SKILL.md` file with a name and a description, and write the steps in simple language. You can also use `skill-creator` from Anthropic to help you.
