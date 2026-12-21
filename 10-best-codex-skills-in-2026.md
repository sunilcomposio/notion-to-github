---
title: "10 best Codex skills in 2026, tested with real use cases (security, coding and design)"
source: https://www.notion.so/composio/10-best-Codex-skills-in-2026-tested-with-real-use-cases-security-coding-and-design-43bf261a6dfe80909c0ef5fac367d6a9
notion_page_id: 43bf261a-6dfe-8090-9c0e-f5fac367d6a9
last_synced: 2026-12-21T12:48:36Z
---

## I've spent 30+ hours trying Codex Skills

Search "Codex Skills" and you'll usually get a list of hundreds, which leaves you guessing which ones are actually useful. Thankfully, I've gone through those lists and run several experiments on each skill, so you get the best review of the top Codex skills available today.

You'd be surprised how much you can do with skills! You can use them to edit videos, create motion graphics, and generate good-looking, non-AI-slop websites directly in Codex. OpenAI even released "Record & Replay", which lets you create your own skills, a bit like recording macros in Excel.

Today's skills apply to any type of work, whether it's admin, creative, or coding. The goal is to show you that skills can completely change your Codex workflow, no matter what you're doing.

This version also has a proper security section. Codex writes a lot of code now, and someone (or something) should review it before it ships.

Let's get into it.

## TLDR; Best Codex Skills

| Skill | Category | What it does |
| --- | --- | --- |
| **Composio (CLI + Instant)** | Integrations | Connects Codex to GitHub, Linear, Jira, Slack, Gmail, Notion, Figma and 2,000+ other apps. Composio Instant also lets it pay per call for search, scraping, voice and video tools, with no API keys. |
| **Codex Security** | Security | OpenAI's open-source security harness. It threat-models your repo, finds and validates vulnerabilities, and writes a report with suggested fixes. |
| **Trail of Bits Skills** | Security | Audit-grade skills from a security research firm: differential review, static analysis, supply-chain audits, Semgrep rules and more. |
| **Superpowers** | Coding | A full development methodology for Codex: brainstorm, plan, build test-first with subagents, then review. |
| **grill-me (+ handoff)** | Coding | Interviews you about an idea or plan before Codex starts working. Its sibling, handoff, carries the context into a new chat. |
| **agent-browser** | Coding | Lets Codex drive a real browser to test your app, capture screenshots and file bug reports, without burning through tokens. |
| **Frontend Design** | Design | Designs and implements distinctive, production-quality websites, dashboards, pages, and React components. |
| **Impeccable** | Design | Audits and polishes frontend interfaces, improving hierarchy, typography, spacing, accessibility, responsiveness, and overall design quality. |
| **Taste Skill** | Design | Art-directs new websites from real references, then checks the result in a browser at desktop and mobile sizes. |
| **Remotion** | Design | Creates programmatic videos, motion graphics, intros, captions, and animations directly inside Codex. |

## What is a Codex skill, and how does Codex use it?

A Codex skill is a reusable set of instructions and resources that teaches Codex how to complete a particular workflow. A skill always includes a `SKILL.md` file, which describes what the skill does, when Codex should use it, and the steps it should follow. It can also include scripts, templates, reference documents, examples, and other supporting assets.

Skills do not give Codex a memory of every previous conversation. Instead, they preserve the useful parts of a workflow outside the chat.

Codex doesn't load every installed skill in full when you open a chat. At first it only sees metadata, such as each skill's name and description. When your request matches a skill, or when you invoke one directly with a command such as `$grill-me`, Codex loads its full instructions and any supporting files it needs. It looks for repository skills in `.agents/skills` and your personal skills in `~/.agents/skills`.

Because the instructions are stored in readable files, you can inspect a skill before trusting it, edit it to match your workflow, commit it to a repository, and share it with teammates. Skills follow the open `SKILL.md` format, so many skills created for other compatible coding agents can also work in Codex.

Many skills now ship inside **Codex plugins**, which bundle one or more skills with MCP servers, app connections and hooks. OpenAI itself moved this way: it deprecated its standalone `openai/skills` catalogue in June 2026 and now ships skills inside plugins (`openai/plugins`). You can browse plugins with `/plugins` in the CLI or from **Plugins** in the app.

### Turn repeatable work into a skill

Almost any workflow you perform repeatedly can become a skill. For example:

- Reviewing pull requests using your team's engineering standards.
- Creating React components that follow an existing design system.
- Investigating bugs in a consistent order.
- Preparing releases and generating changelogs.

You can create one with Codex's built-in Skill Creator:

```text
$skill-creator Create a skill for preparing a release. It should run our tests, check the changelog, collect merged pull requests, draft release notes, and stop before publishing anything.
```

Skill Creator can turn that description into a complete skill, add templates or scripts where useful, and help test whether it activates for the right requests.

### Skills can capture visual workflows too

A workflow doesn't have to start as written instructions. You can give Codex screenshots, a flowchart, reference images, or a visual walkthrough and ask it to translate the process into repeatable steps. For example, you could show Codex how your team reviews a dashboard, checks a design against a reference, or completes a browser-based QA flow.

Codex can identify the important actions, decisions, inputs, and checkpoints, then store them as a reusable skill. When browser or computer-use tools are available, the skill can also explain how to perform and verify those visual interactions. The result is still transparent: you can inspect the generated instructions and decide exactly what Codex is allowed to repeat.

Related: [Best Codex Plugins](https://composio.dev/content/best-codex-plugins) · [10 best design skills for Claude Code and Codex](https://composio.dev/content/top-design-skills)

## What are the best Codex skills in 2026? (with real use cases)

### 1. [Composio CLI + Instant](https://dashboard.composio.dev/): Connect 2,000+ apps and paid tools to Codex without API keys

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-codex-skills-in-2026/01-image.png)

Composio lets Codex work with tools outside your codebase, including GitHub, Linear, Jira, Slack, Gmail, Notion, Figma, and 2,000+ more. The Composio CLI helps Codex find the right action, connect the required account, and run it.

You do not need to configure a separate API key, OAuth, or MCP server for every app. The first time Codex needs an app, Composio gives you a secure connection link. Sign in, approve access, and Codex can continue the task.

Find all the dev tools: [Developer tools](https://composio.dev/category/developer-tools-devops)

#### New: Composio Instant gives Codex a wallet

[![Watch on YouTube](https://img.youtube.com/vi/01GjavmeMhk/hqdefault.jpg)](https://www.youtube.com/watch?v=01GjavmeMhk)

That covers the apps you already have accounts for. But many of the best Codex workflows need tools you *don't* have accounts for: a search API to read the latest docs, a scraper to pull a changelog, a voice model for a demo video. Normally that means signing up, copying an API key, and paying for another monthly plan you'll forget to cancel.

[Composio Instant](https://composio.dev/instant) removes that step. Codex gets a wallet and pays per call for tools like **Exa, Parallel and Tavily** (search), **Firecrawl and Bright Data** (scraping), **Browser Use** (browsing), **Deepgram and ElevenLabs** (audio), **Luma Labs** (video) and **Black Forest Labs** (images). That's thousands of tools across 90+ providers, all paid from your Composio balance, with no provider accounts, API keys or subscriptions.

A few things worth knowing:

- **You pay what the call costs.** Composio adds 0% markup to provider prices, and failed calls are free.
- **Your first \$2 is on us.** New accounts start with \$2 in the wallet, and the Pro plan includes \$29 of credit every month.
- **Your own accounts come first.** If you've already connected a provider, Codex uses your account and Instant doesn't charge.
- **You stay in control.** Execution logs show every call and what it cost, and you can switch Instant off for your team in one click.

> 💡 **NB:** I used Composio Instant to research this update. Firecrawl scraped the old version of this post and around 25 docs and GitHub pages, Serper ran the Google searches, and a keyword tool pulled search volumes for the headings. The whole thing cost under five cents, and I didn't create a single provider account.

#### How to install Composio on Codex CLI

1. Install the Composio CLI:

```text
curl -fsSL https://composio.dev/install | sh
```

2. Open a new terminal and sign in:

```text
composio login
```

3. Configure Composio for Codex:

```text
composio setup --target codex
```

If you are running setup from an agent or another non-interactive terminal, add the `--yes` flag:

```text
composio setup --target codex --yes
```

This installs the native Composio plugin for Codex, which includes the Composio CLI skill. If it does not appear immediately, start a new Codex session.

You can also add the plugin from Codex directly:

```text
codex plugin marketplace add <https://github.com/ComposioHQ/composio-plugin-openai.git>
codex plugin add composio@composio
```

#### How to install Composio in the Codex app

If you use the Codex/ChatGPT app, you can install the official plugin or use the CLI instead.

1. Search for Composio in the OpenAI marketplace or click this link: [Composio \<\> ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a58503580c08191b78cc5bdaf4eba6e?open_in_app)
2. Click Install in the top right.

   ![](https://framerusercontent.com/images/jUgUTQYuLFRBBWmjhpbUGqNhqmg.png)
3. You'll be redirected to the Composio sign-in screen.

   ![](https://framerusercontent.com/images/LM0g5VaoRv2MKvwViFFMBbR7EwU.png)
4. Authorise ChatGPT to access Composio.

   ![](https://framerusercontent.com/images/hRftiaGx7eLds0tYQt0aAhf7VFY.png)
5. And you're done. Go back to the Codex app, type `/composio` and your prompt:

```text
Connect to Linear and fetch the active tickets.
```

6. On the first runs, you'll need to authorise your apps, and then you're good to go.

The Composio skill tells Codex how to use the underlying MCP and CLI tools to complete workflows securely and reliably.

![](https://framerusercontent.com/images/eocI3JTJuf8JXFuIl8NrUQ.png)

That's it: Composio tools are now available in ChatGPT Work. Ask it to work with your Composio account, and it will run the actions you authorise.

#### How to turn on Composio Instant

1. Open your [Composio dashboard](https://dashboard.composio.dev/~/~/connect) and switch on **Instant**.
2. Check your wallet balance. New accounts start with \$2.
3. Go back to Codex and ask for something that needs a tool you haven't connected:

```text
Use Composio to search the web with Exa for breaking changes in the latest Next.js release, then check whether this repo uses any of them.
```

Codex picks a matching Instant tool and runs it, and the cost appears in the response and in your logs.

**Tip:** If you're scripting with the CLI and want a call to run on Instant even when you've connected that provider yourself, add `--account instant_account`:

```text
composio execute <TOOL_SLUG> --account instant_account
```

#### What you can do after connecting Composio

- **Triage bugs from start to finish:** Pull an issue from Linear or Jira, inspect the relevant code, implement a fix, and update the ticket with the result.
- **Speed up pull-request reviews:** Find GitHub PRs awaiting review, examine the diff, suggest changes, and post a concise review summary.
- **Research before you build (Instant):** Search the web with Exa or Parallel for the latest library changes, then let Codex check your code against them.
- **Pull fresh docs into context (Instant):** Scrape a changelog or API reference with Firecrawl so Codex isn't coding against last year's docs.
- **Add a voiceover to your demo video (Instant):** Generate narration with ElevenLabs or Deepgram for a video you built with Remotion or HyperFrames (see #10).
- **Ship security findings where your team works:** Turn Codex Security findings (see #2) into Linear or Jira tickets and post a summary to Slack.
- **Turn team discussions into engineering work:** Extract bugs and feature requests from Slack, then create structured GitHub, Linear, or Jira issues.
- **Coordinate releases:** Gather merged PRs, draft release notes, update project documentation, and post the deployment summary to Slack.
- **Investigate incidents:** Combine alerts from monitoring tools with recent deployments, GitHub changes, and team discussions to help identify the likely cause.

> 💡 **NB:** Composio's [Firewall](https://composio.dev/firewall) blocks instructions hidden in tool results before Codex reads them. That matters once your agent is reading Slack threads, emails and scraped web pages all day.

**Best use:** engineering workflows where Codex moves between your local codebase, the apps your team already uses (GitHub, Linear, Jira, Slack, Sentry), and the paid tools you'd rather not sign up for one by one.

Start automating now: [dashboard.composio.dev](https://dashboard.composio.dev/) · Try Instant: [composio.dev/instant](https://composio.dev/instant)

### 2. [Codex Security](https://github.com/openai/codex-security): Find, validate and fix vulnerabilities before you ship

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-codex-skills-in-2026/02-image.jpg)

**What it does:** Codex Security is OpenAI's application security harness for Codex. It maps your repository, builds a threat model, looks for vulnerabilities, tries to validate them, and saves a report with source evidence and suggested fixes. The scan is read-only, so nothing in your code changes until you ask Codex to patch it.

It launched as a research preview in March 2026 and is now open source. It comes as a Codex plugin, a standalone `cs` CLI, a TypeScript SDK and a GitHub Action, so you can use it while you code and in CI.

**How to install (Codex app):**

1. Open Codex in the ChatGPT desktop app.
2. Open **Plugins** and search for **Codex Security**.
3. Click Install, check that the plugin is enabled, then open **Security** in the sidebar.

**How to install (Codex CLI):**

1. In your terminal, go to the repository you want to scan and start Codex:

```text
codex
```

2. Type `/plugins`, search for **Codex Security**, and select **Install plugin**.
2. Type `/new` to start a fresh chat so the plugin's skills load.

Prefer a standalone terminal tool? Install the CLI on its own:

```text
npm install --global @openai/codex-security
cs login
cs scan .
```

You'll need Node.js 22.13 or later (or 24 or 26) and Python 3.10 or later. Don't worry if you don't have them; ask Codex to check and install them for you.

**How to use:**

1. In the app, open **Security → Scans** and click **+ Scan**.
2. Pick the repository (or a single folder) and check the branch.
3. Choose the model and reasoning effort. OpenAI recommends `gpt-5.6-sol` with `xhigh` reasoning for the best scan quality.
4. Optionally, open **Additional context** to describe attack vectors or sensitive areas you want it to focus on.
5. Click **Start scan**, then review the findings, coverage and report when it finishes.

In the CLI, just ask:

```text
Run a Codex Security scan on this repository. Focus on authentication and file uploads, and include the source evidence for every finding.
```

Codex runs the scan in the terminal and saves a `report.md` with the full results.

**Codex Security examples & prompts:**

- **Review a pull request before merging:** Run `cs scan . --diff origin/main` to scan only what changed since `main`.
- **Focus on the risky parts:** Use `--path src/auth` to scope a scan, or `--mode deep` before a big release.
- **Fix what it found:** Ask Codex to patch a specific finding, then verify the fix with a follow-up scan.
- **Write a security policy:** Scans read your `SECURITY.md` files. Ask Codex to draft one so future scans know what matters most in your project.
- **Scan every week:** Add the GitHub Action. OpenAI's example workflow sets an estimated \$5 limit per scan.
- **Scan in the cloud:** To scan a connected GitHub repo in Codex cloud, OpenAI has a separate **Daybreak Defense Factory (Preview)** plugin.

> 💡 **NB:** Reports can include source code, credentials and vulnerability details, so never paste them into a public issue. If you want findings in Linear or Jira, have Codex create the tickets in a private project through Composio.

### 3. [Trail of Bits Skills](https://github.com/trailofbits/skills): Security audit skills from the pros

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-codex-skills-in-2026/03-image.jpg)

**What it does:** Trail of Bits is one of the best-known security research firms, and it publishes the skills and Codex setup its own team uses for audits. Where Codex Security runs a full scan, these skills let you do specific, audit-style jobs on demand.

Some highlights from the marketplace:

- **differential-review:** a security-focused review of code changes, using git history.
- **static-analysis:** CodeQL, Semgrep and SARIF parsing in one toolkit.
- **supply-chain-risk-auditor:** checks npm, PyPI and Go dependencies for known advisories, abandoned projects and risky install scripts.
- **insecure-defaults:** hunts for settings that fail open.
- **agentic-actions-auditor:** audits GitHub Actions workflows that run AI agents, which matters more now that so many CI pipelines include one.
- **fp-check** and **variant-analysis:** confirm whether a finding is real, then look for similar bugs across the codebase.
- **semgrep-rule-creator:** writes custom Semgrep rules for a bug you never want to see again.

**How to install:**

1. Open your terminal and add the Trail of Bits marketplace:

```text
codex plugin marketplace add trailofbits/skills
```

2. See what's available:

```text
codex plugin list
```

3. Install only the plugins you need, for example:

```text
codex plugin add differential-review@trailofbits
```

4. Restart Codex or start a new session.

**Bonus:** Trail of Bits also publishes [codex-config](https://github.com/trailofbits/codex-config), its opinionated Codex setup covering sandboxing, permissions, exec policy rules and hooks. Clone it, run `codex` inside the folder, then type `$install-codex-config` and it walks you through each part.

**How to use:**

Ask for the skill by name and say what you want checked:

```text
Use the differential-review skill to review this branch against main. Focus on auth, input validation and anything touching payments.
```

**Trail of Bits examples & prompts:**

- **Review a PR like an auditor:** Run differential-review on a branch before it merges.
- **Audit dependencies before a release:** Have supply-chain-risk-auditor flag risky packages in `package.json` or `requirements.txt`.
- **Lock down CI:** Point agentic-actions-auditor at `.github/workflows` if any job runs an AI agent.
- **Double-check scanner results:** Run fp-check on Codex Security findings to weed out false positives.
- **Stop a bug class for good:** After fixing a bug, use variant-analysis to find similar ones and semgrep-rule-creator to block new ones.

> 💡 **NB:** Codex Security finds, Trail of Bits verifies. They work best together. Also, Trail of Bits' Codex checklist recommends setting up Exa for web and code search. If you don't want another API key, Exa is available through Composio Instant.

### 4. [Superpowers](https://github.com/obra/superpowers): A complete development methodology for Codex

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-codex-skills-in-2026/04-image.jpg)

**What it does:** Superpowers, built by Jesse Vincent, stops Codex from jumping straight into code. It works through a fixed sequence instead: ask what you're really trying to build, write a short design you can sign off on, break it into small tasks with exact file paths and checks, then build each task test-first, with subagents and a code review at the end. The skills trigger automatically, so you don't need special commands.

It's one of the most popular skill packs around. Two of its skills, **brainstorming** and **systematic-debugging**, are among the most-installed skills on [skills.sh](http://skills.sh/).

**How to install (Codex app):**

1. Click **Plugins** in the sidebar.
2. Find **Superpowers** in the Coding section.
3. Click **+** next to it and follow the prompts.

**How to install (Codex CLI):**

1. Type `/plugins`.
2. Search for `superpowers`.
3. Select **Install Plugin**, then start a new session.

**How to use:**

Just describe what you want to build. Superpowers takes over from there:

```text
I want to add team invitations to this app. Admins should be able to invite people by email and set their role.
```

It asks questions first, shows you the design in short chunks, writes the plan, and waits for you to say "go" before building.

**Superpowers examples & prompts:**

- **Building a multi-step feature:** Let it plan and implement over a few hours with subagents, checking each task as it goes.
- **Debugging a nasty bug:** systematic-debugging works through a four-phase root-cause process instead of guessing.
- **Working in parallel:** It sets up git worktrees so separate tasks don't trip over each other.
- **Reviewing before you merge:** It reviews the branch against the plan and blocks on critical issues.
- **Finding out what went wrong:** If a session goes sideways, ask Codex to figure out what went wrong with Superpowers, and it reads the transcript and explains.

> 💡 **NB:** Superpowers is heavy, and that's by design. In Bright Data's side-by-side tests, one line in `AGENTS.md` got the same result for simple test-first bug fixes with fewer tokens. Use it for features that take hours, not typo fixes. And if you also use grill-me, pick one for planning, or you'll be interviewed twice.

### 5. [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md): Get interviewed before Codex writes a line

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-codex-skills-in-2026/05-image.jpg)

**What it does:** makes Codex interview you about your plan before it writes anything, asking one question at a time and suggesting an answer for each so the session keeps moving. Built by educator [Matt Pocock](https://www.mattpocock.com/), it is one of the most installed Codex skills of all time. It first went viral for fixing the most common failure in AI coding: the agent running off in the wrong direction.

For code, Matt now recommends its sibling, **grill-with-docs**. It's the same grilling, but it also builds a shared vocabulary for your project and records hard decisions as ADRs (short architecture decision records).

**How to install:**

1. Open your terminal.
2. Add Matt's skills to Codex as a plugin. Paste this in:

```text
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

The plugin updates itself every time Codex starts, so you'll never be stuck on an old version.

1. Restart Codex (close it, then reopen it).
2. Run the `setup-matt-pocock-skills` skill once per repo. It asks which issue tracker you use, which labels you apply when triaging, and where to save any docs.
3. If you want to confirm it's installed, paste this in a chat:

```text
Please check if the grill-me skill is installed.
```

Prefer editable files you can tweak? Run `npx skills@latest add mattpocock/skills` and pick grill-me (and setup-matt-pocock-skills) instead.

**How to use:**

1. In a new chat, write what you want to plan and paste it in. Even a rough idea works. Tip: it doesn't have to be code-related. It could be writing an article or even making a decision.

   ![](https://framerusercontent.com/images/OdSukkTvef5uHfYBTPqgc1ddo3A.png)
2. Answer its questions one at a time. Codex will start asking you questions in chat, sometimes giving you a recommended answer for each.

   ![](https://framerusercontent.com/images/mrUDiDwI0MxW1Scs1lKE8G7p8bE.png)
3. After answering enough questions, tell Codex you're done. Codex will either perform your task in chat or create a .md file of a detailed plan. **Most importantly: you decide when to stop, since it keeps asking otherwise.**

   ![](https://framerusercontent.com/images/HdOvkJEkyn4vtaKyY9TTpvjdYEg.png)

**grill-me examples & prompts:**

- **Building a new app/web feature**. grill-me will ask questions you didn't think of, like what to do if customers don't pay or whether to require a credit card in the free trial.
- **Writing articles**. If you have a topic you want to write about, but aren't sure where to start or what structure to follow, grill-me will ask you questions. It also helps you add personal anecdotes.

  ![](https://framerusercontent.com/images/OdSukkTvef5uHfYBTPqgc1ddo3A.png)

  ![](https://framerusercontent.com/images/ujZLhKEnUnaKUyG2ZJlQe3tc.png)

  ![](https://framerusercontent.com/images/BRkbHWa4fC8G9BtoxNg1HRAlEo.png)

  ![](https://framerusercontent.com/images/1dBR4z1C4rQIbuiyXv46Soatm0.png)

#### Bonus: [handoff](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md) comes in the same plugin

![](https://framerusercontent.com/images/kbdkrYuHHnkTzo8qLFwykzaQo.png)

Once you've installed Matt's plugin, you also get **handoff**. It turns your current Codex chat into a document, so you can open a new session without losing your place. It captures the decisions you made and the tasks still left to do, so you can hand the work to a fresh chat or a different model without hitting limits.

1. In your current chat, type /handoff or ask Codex to create a handoff document of everything you've just discussed.

   ![](https://framerusercontent.com/images/6zcCeRhVwkzMwzoBaiV1rinD0A.png)
2. The handoff skill takes only the most important and relevant parts of the discussion and turns them into a .md file on your computer.

   ![](https://framerusercontent.com/images/wKLsylw0L0jjLihZx0NtAIcnvi0.png)
3. Once you're in a new session, attach that file and ask Codex to continue where you left off.

It's especially handy for **multi-tasking** (hand a blocked part of the project to a new chat so both keep moving) and **switching models** (when one model gets stuck or you run low on usage, hand the work to another to break the loop).

### 6. [agent-browser](https://agent-browser.dev/skills): Let Codex test your app in a real browser

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-codex-skills-in-2026/06-image.jpg)

**What it does:** agent-browser is Vercel Labs' browser automation CLI, built for agents. Codex can open your app, click, type, fill in forms, take screenshots, record video, measure Core Web Vitals and mock API responses. It reads compact snapshots of the page instead of the full page, which keeps token use low. That's the main reason developers switched to it from Playwright and Chrome DevTools MCP.

In the last version of this list, this spot went to Anthropic's Web App Testing skill. It still works, but agent-browser has become the default browser skill for coding agents, with around 2 million installs.

**How to install:**

1. Open your project in the terminal.
2. Install the skill:

```text
npx skills add vercel-labs/agent-browser
```

This adds a small discovery skill. The detailed instructions come from the CLI itself (`agent-browser skills get core`), so they always match your installed version and never go stale.

1. If the agent-browser CLI isn't on your machine yet, ask Codex to install it, or follow the setup guide at [agent-browser.dev](https://agent-browser.dev/introduction).
2. Restart Codex or start a new session.

**How to use:**

Start your app, then tell Codex what to test:

```text
Use agent-browser to open localhost:3000, sign up with a test account, and confirm the user lands on the dashboard. Screenshot any step that fails and report console errors.
```

The pack includes several focused skills: **core** for everyday browsing, **dogfood** for exploratory testing, **derive-client** for reverse-engineering a site's internal API, **electron** for desktop apps like VS Code or Slack, **vercel** for protected preview deployments, and **modern-web-guidance** for checking layout shift, reduced motion and focus handling.

**agent-browser examples & prompts:**

- **Dogfooding a new feature:** Ask the dogfood skill to use the feature like a real user and give you a bug report with screenshots and repro videos.
- **Testing authentication:** Check signup, login, logout, password errors, and protected pages.
- **Before/after proof for a PR:** Screenshot production and the preview deployment, then paste both into the pull request.
- **Finding what's slow:** Measure Core Web Vitals, profile a reload, fix it, and measure again.
- **Testing responsive layouts:** Open the app at desktop, tablet, and mobile widths and capture screenshots of each.
- **Testing protected previews:** Reach Vercel previews that sit behind deployment protection.

A focused prompt usually works better than "test the entire app". Browser testing doesn't replace unit and integration tests. It's the final verification layer: Codex changes the code, runs the normal test suite, and then checks the important user journey in a rendered browser.

> 💡 **NB:** Prefer Microsoft's tooling? Playwright CLI ships its own agent skills (`npm install -g @playwright/cli@latest`, then `playwright-cli install --skills agents`). And if you need a cloud browser instead of local Chrome, Browser Use is available through Composio Instant.

### 7. [Frontend Design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md): Build distinctive UI from scratch

![](https://framerusercontent.com/images/Kp5rkqsTg6jHfkLQjbhaUSXa78.png)

**What it does:** helps Codex create distinctive, production-quality websites and user interfaces instead of defaulting to generic AI layouts. It encourages Codex to choose a clear visual direction before coding, then carry it through typography, colours, spacing, composition, motion, and smaller interface details.

Since we first published this list, it has grown to roughly 1.2M installs, and it's now the default choice on Codex. OpenAI's own frontend skill disappeared when the `openai/skills` repo was deprecated.

Unlike Impeccable, which is best for auditing and refining an existing interface, Frontend Design shines when you want Codex to create a new page or component from scratch.

**How to install:**

1. Open your project in the terminal.
2. Install the Frontend Design skill for Codex:

```text
npx skills add anthropics/skills --skill frontend-design --agent codex
```

3. Restart Codex or start a new session.
2. Confirm that the skill appears by opening `/skills` or typing `$frontend-design` in the chat.

**How to use:**

Invoke the skill and describe the interface you want:

```text
$frontend-design Build a landing page for a developer tool that monitors API errors. Use an editorial visual style, strong typography, and a dark neutral palette.
```

Include the product, intended audience, required framework, and any visual references. You can also attach a screenshot and ask Codex to use it as inspiration without copying it directly.

**Frontend Design examples and prompts:**

- **Landing pages:** Create a visually memorable marketing page with a strong hero section and clear calls to action.
- **Product dashboards:** Build a usable dashboard with purposeful hierarchy, responsive layouts, and polished data displays.
- **React components:** Design and implement pricing tables, navigation bars, onboarding flows, settings panels, and empty states.
- **Portfolio websites:** Create a personal site with a distinctive visual identity, not a standard template.
- **Redesigning an existing page:** Preserve its content and functionality while giving it a more intentional visual direction.
- **Building from a screenshot:** Recreate the structure and visual language of a reference while adapting it to your product and codebase.

A good prompt gives the skill room to make design decisions while setting clear constraints:

```text
$frontend-design Redesign this checkout page for a premium furniture brand. Keep the existing React components and checkout behaviour, but improve the hierarchy, typography, mobile layout, and trust signals. Avoid gradients and excessive cards.
```

Frontend Design is a good starting point when you want Codex to both design and implement an interface. Pair it with Impeccable afterwards when you want a more detailed audit and another polishing pass.

The skill is available from the [Anthropic skills collection](https://github.com/anthropics/skills) and can be installed through the cross-agent Skills CLI. For more design picks beyond these three, see our [design skills roundup](https://composio.dev/content/top-design-skills).

### 8. [Impeccable](https://github.com/pbakaus/impeccable): The design language for AI agents

![](https://framerusercontent.com/images/o011a20ngAg6xQs4lwvnn9CTEs.png)

It helps Codex design and improve frontend interfaces without falling back on the usual AI-generated look. It gives Codex a stronger design vocabulary for typography, spacing, hierarchy, colour, motion, accessibility, responsive layouts, and UX copy.

Impeccable can build a new interface, but it is especially useful for improving an existing one. It can audit a page, identify weak design decisions, simplify cluttered layouts, and polish the implementation directly in your frontend code. It also includes automatic checks that catch common problems such as excessive cards, poor contrast, inconsistent spacing, and generic visual patterns.

It has grown a lot since September: roughly 125k stars, about 24 commands (`critique`, `audit`, `polish`, `typeset`, `bolder`, `quieter`, `animate` and more), separate brand and product modes, and around 60 anti-pattern rules. December's releases also made the skill lighter, and Codex's design hook now checks files written through the shell too.

**How to install:**

1. Open your project in the terminal.
2. Run the Impeccable installer:

```text
npx impeccable install
```

3. Select Codex and choose whether to install it for the current project or for every project.
2. Reload Codex and initialise the project's design context:

```text
$impeccable init
```

Impeccable will inspect the project and ask about its users, purpose, constraints, and intended design direction. It saves this context so future design changes remain consistent.

You can also enable automatic design checks:

```text
$impeccable hooks on
```

In Codex, open `/hooks` and approve Impeccable's hooks before they can run.

**How to use:**

Invoke `$impeccable` and describe what you want to improve:

```text
$impeccable Audit this dashboard and improve its visual hierarchy without changing its functionality.
```

Be as specific or as open-ended as you like. It works with landing pages, dashboards, forms, settings screens, onboarding flows, design systems, and individual components.

**Impeccable examples and prompts:**

- **Polishing an AI-generated frontend:** Ask it to remove unnecessary cards, repetitive copy, excessive rounded corners, and generic gradients.
- **Improving a dashboard:** Have it clarify the information hierarchy, reduce visual noise, and make the most important actions easier to find.
- **Auditing accessibility:** Ask it to check contrast, typography, focus states, keyboard navigation, and responsive behaviour.
- **Creating a consistent design system:** Let it extract reusable colours, spacing, typography, and component patterns from an existing interface.
- **Refining a landing page:** Ask it to strengthen the hero section, improve pacing, and make the calls to action more obvious.
- **Adding thoughtful motion:** Have it introduce transitions and micro-interactions that provide useful feedback rather than distracting animation.

Impeccable is a good choice when Codex can make the interface functional, but the result still doesn't feel professionally designed. See the [official Impeccable installation guide](https://impeccable.style/tutorials/getting-started/) for the latest setup instructions.

> 💡 **NB:** Impeccable Pro launched on December 10 with a new feature called Loop (\$20/month). The core skill is still free and open source, and everything above works without Pro.

### 9. [Taste Skill](https://github.com/Leonxlnx/taste-skill): Give Codex an art director

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-codex-skills-in-2026/07-image.jpg)

**What it does:** Taste Skill gives Codex an actual art direction instead of a set of rules. You give it a brief and your assets. It picks a layout direction, writes the copy, builds with real, credited images instead of placeholder gradients, then opens the page in a real browser at desktop and mobile sizes and fixes what it finds.

It's one of the fastest-growing design skills of 2026, at roughly 130k stars, and it hit #1 on GitHub's weekly JavaScript trending chart in November. That is some insane growth.

Here's how the three design picks differ. Frontend Design sets the baseline rules. Impeccable critiques and polishes what you already have. Taste Skill is the one to reach for when you're building a brand-new marketing site, portfolio or landing page and want a strong point of view. The current version (2.6) handles dashboards too.

**How to install:**

1. Open your project in the terminal.
2. Install the skill:

```text
npx skills add Leonxlnx/taste-skill --skill design-taste-frontend
```

3. Make sure you have Node.js 22 or later and Chrome installed. It needs Chrome for the browser check. If you're unsure, just ask Codex to check.
2. Restart Codex or start a new session, then confirm it appears in `/skills`.

**How to use:**

Give it a real brief, the way you would brief a designer:

```text
Use Taste Skill to build a landing page for our Saturday running club in Leeds. Show beginners where we meet and what to bring, make it easy to sign up from a phone, and use the logo I attached.
```

**Taste Skill examples & prompts:**

- **Launch pages:** Give it the product, the audience and one screenshot, and let it pick the art direction.
- **Portfolios:** Attach your work and let it design around it instead of around a template.
- **Local business and event sites:** Turn a poster or a menu into a site that's easy to use on a phone.
- **Redesigns with a point of view:** Ask it to rebuild an existing page in a completely different direction.
- **Writing the words too:** Its Taste Copywriting skill handles the copy, so the page doesn't read like AI wrote it.

> 💡 **NB:** It's slow like a real art director. A typical build takes 30–45 minutes and a few hundred thousand tokens. And remember, taste still comes from you. Need a hero image to build around? Generate one with FLUX (Black Forest Labs) through Composio Instant, then hand it to Taste Skill as an asset.

### 10. [Remotion](https://www.remotion.dev/docs/agents/skills): Create videos and motion graphics in Codex

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/10-best-codex-skills-in-2026/08-image.jpg)

**What it does:** automatically edits and generates video graphics directly in Codex. It's open-source, so it's completely free (no Adobe Premiere or Motion required).

**How to install:**

1. Open Codex.
2. In the chat, tell Codex to install the Remotion skill. Paste this in:

```text
npx skills add remotion-dev/skills
```

Already inside a Remotion project? Use `npx remotion skills add` instead. Remotion also ships a Codex plugin, so you can find it from **Plugins** or `/plugins` too.

1. You may be asked to install Node.js or other software. Don't worry, this is totally normal. If you're ever unsure whether something was installed correctly, just ask Codex to check it or reinstall it.
2. Restart Codex (close it, then reopen it).
3. If you want to confirm it's installed, paste this in the same chat:

```text
Please check if the Remotion skill is installed.
```

**How to use:**

1. In your new chat, type /remotion and tell it what you'd like to animate. You can attach any files you need (like logos or brand assets) using the @ symbol.

   ![](https://framerusercontent.com/images/2Lwdr2jwWrbRBP02tOhRZz4nQS4.png)
2. Your animation will either open in the browser or appear as a blue link. Click it to open your animation in the side panel.

   ![](https://framerusercontent.com/images/PLOu0q0iCFnwu7y8YEJzYpYOLU.png)
3. Use the chat to make changes (e.g. "add a fade-in glow behind the icons"). You can keep editing in the chat, or click "Expand Panel" to overlay the chat right on top of the video editor.

   ![](https://framerusercontent.com/images/IFmhbi1PUH0B1J35GKMIspXJY.png)

The skill pack now includes more specific skills, like `/remotion-create`, `/remotion-captions`, `/remotion-maps` for animated maps and routes, and `/remotion-render`, which can also export an editable timeline.

**Remotion examples & prompts:**

- **Motion graphics for YouTube videos and intros**. Describe the animation you want and Remotion builds it in code, so you get a polished intro or lower-third without opening a video editor like After Effects.
- **Adding auto-captions to videos**. It times the captions to the audio for you, which is far easier than adding them manually and often simpler than paid tools like Descript.
- **Adding a voiceover**. Generate narration with ElevenLabs or Deepgram through Composio Instant, then have Remotion sync it to your scenes. No extra voice subscription needed.

  ![](https://framerusercontent.com/images/QuaF4xpPTUsWDQOm2fvGFXVQEe8.gif)

**Remotion vs HyperFrames:** HeyGen's [HyperFrames](https://hyperframes.heygen.com/guides/with-codex) is the other big video skill right now. It writes plain HTML, CSS and JavaScript instead of React, then renders the result to MP4. It also covers slideshows and pitch decks. To try it in Codex, run `npx hyperframes skills update`, then ask: `Use $hyperframes to make a 10-second product intro for <https://example.com.`\> (You'll need Node.js 22.19+ and FFmpeg.) Pick Remotion if you live in React, and HyperFrames if you want plain HTML and a desktop Studio app.

## Frequently asked questions

### What are Codex skills?

A Codex skill is a plain text file of instructions that Codex loads when it is relevant. It saves you from pasting the same prompt into every new chat, and because it's just text, you can read exactly what it will do before you install it. Skills cover everything from video editing and design to security reviews, browser testing and diagram generation.

### Does Codex work with skills?

Yes. Codex has supported skills since December 2025, and it also runs community skills from GitHub and [skills.sh](http://skills.sh/). Many skills written for other coding agents work in Codex without changes, because they use the same `SKILL.md` format. OpenAI deprecated its standalone `openai/skills` catalogue in June 2026 and now ships its own skills inside plugins, which you can browse with `/plugins`.

### How do you install and use a skill in Codex?

There are three common ways: install a plugin from **Plugins** in the app (or `/plugins` in the CLI), add a skill with the cross-agent Skills CLI (`npx skills add owner/repo`), or add a plugin marketplace with `codex plugin marketplace add owner/repo`. Restart Codex afterwards. To use a skill, type a forward slash followed by its name in the app, for example /remotion or /handoff, or type `$` and its name in the CLI, for example `$grill-me`. If a skill doesn't appear after installing, restart Codex again. That fixes it almost every time.

### What's the difference between a Codex skill and a Codex plugin?

A skill is a folder with a `SKILL.md` file that teaches Codex one workflow. A plugin is a package that can bundle several skills with MCP servers, app connections and hooks, and install them all at once. Codex Security, Superpowers and Composio ship as plugins. Taste Skill and agent-browser install as plain skills.

### What is the best Codex skill for security?

Start with Codex Security, OpenAI's own scanner, for full-repo scans and pull-request diffs. Add Trail of Bits' skills for audit-style jobs like differential reviews, supply-chain checks and false-positive verification. Run both before anything important ships.

### Do Codex skills need API keys?

Most don't, because a skill is just instructions. But skills that call outside services, like search, scraping, voice or video, usually expect an API key for each provider. With [Composio Instant](https://composio.dev/instant), Codex can use those tools without provider accounts or keys and pay per call from your Composio balance, with 0% markup.

### Is Codex better than ChatGPT?

They do different jobs. ChatGPT is a chat interface. Codex is a coding agent that runs on your machine, reads and writes files, and executes commands. Skills are part of that difference: they let Codex carry the same instructions into every session, which a chat window cannot do.

## Conclusion

Don't try to install them all at once. You probably won't need all of them anyway. Start with the ones that already fit your work and expand from there.

These are just some of my personal favourites. Most of them live in Codex's plugin directory, on [skills.sh](http://skills.sh/), or in our [awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) repo. Go take a look; you might find a few better ones that fit your workflow even more.

> 💡 **NB from Shrijal:** If I had to pick a starter pack, it would be Composio for everything outside your repo, grill-me before anything starts, Codex Security before anything ships, and Impeccable for anything with a UI. Add the rest as you need them. And if a skill asks for yet another API key, check Composio Instant first. ✌️
