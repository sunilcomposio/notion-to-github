---
title: "Antigravity Skills Worth Installing in 2026"
source: https://www.notion.so/composio/Antigravity-Skills-Worth-Installing-in-2026-431f261a6dfe80c5a152d240f03f01c9
notion_page_id: 431f261a-6dfe-80c5-a152-d240f03f01c9
last_synced: 2026-12-11T07:38:21Z
---

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-antigravity-skills/01-cover.jpg)

I use many tools every day, such as GitHub, Linear, Slack, Notion and Sentry. And a lot of my work is the same small tasks again and again. So I tested the Antigravity skills that actually help a developer, and I kept only the ones I still use.

Antigravity changed a lot this year. Antigravity 2.0 was a headline at Google I/O 2026, and in June, Antigravity CLI replaced Gemini CLI for free, Google AI Pro, and Google AI Ultra accounts. Then Google launched the Plugin Marketplace on October 29, with partner plugins from day one, and it added the Google Cloud Developer plugin soon after. And many skill packs now install into Antigravity directly. So I tested again 🙂.

## Summary

| Antigravity skill | How it's used |
| --- | --- |
| **Composio** | Connects your agent to 2,000+ apps, and it handles the auth for each one. |
| **Google Cloud Developer** | Loads Google's own skills and current Google docs when your task needs them. |
| **Context7** | Gives your agent current documentation for thousands of supported libraries. |
| **frontend-design** | Makes your agent choose a design direction before it builds UI. |
| **Firecrawl** | Searches the web and turns any URL into clean Markdown. |
| **Vercel** | Reviews React and Next.js code, and helps you deploy to Vercel. |
| **Cloudflare** | Builds and deploys Workers, D1, R2, Queues, and more. |
| **Playwright** | Drives a real browser to test sites and use apps that have no API. |
| **Sentry** | Helps your agent investigate production errors and suggest code fixes. |
| **Gemini frontend-design** | Google's design skill, tuned for Gemini 4 models. |
| **Impeccable** | Design commands, plus an audit for accessibility and UI problems. |
| **Neon** | Creates isolated Postgres branches so your agent can test database changes. |
| **Cloudflare security-audit** | Runs a full, multi-phase audit and checks each finding. |
| **Trail of Bits** | Runs security audits, static analysis, and dependency checks. |

If you only install five, start with Composio, Google Cloud Developer, Context7, Vercel, and Firecrawl. Then add the others for your stack.

## Skills, plugins, and MCP servers

Antigravity uses three words, and they overlap:

- **A skill** is a folder with a `SKILL.md` file. It gives your agent steps for one type of task.
- **An MCP server** connects your agent to an outside tool or data source, such as GitHub or a database.
- **A plugin** packs these together. One plugin can hold skills, MCP servers, rules, hooks, and subagents.

When a session starts, Antigravity reads only the name and description of each skill. When your task matches a description, it loads the full `SKILL.md`. So an idle skill uses very little context. Antigravity also uses the same open skill format as Claude Code and Codex, so most skills from those tools work here too.

## How to install skills in Antigravity

You have three ways to install a skill.

**With the skills CLI.** This works for most skill packs on GitHub. Add `-a antigravity`, and the files go to the right folder:

```text
npx skills add <owner>/<repo> -a antigravity
```

**As a plugin.** Some packs ship as Antigravity plugins. Install them from your shell:

```text
agy plugin install https://github.com/<owner>/<repo>
agy plugin list
```

You can also open **Customizations \> Marketplace** in the Antigravity App and click **+** on a plugin card. Plugins that you install in the App also show up in the CLI.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-antigravity-skills/02-image.png)

**By hand.** Copy the skill folder into one of these places:

- `.agents/skills/` in your project. The App, the IDE, and the CLI all read this folder.
-  `~/.gemini/config/skills/` for all your projects in the App.
- `~/.gemini/antigravity/skills/` for all your projects in the IDE.
- `~/.gemini/antigravity-cli/skills/` for all your projects in the CLI.

I use the project folder. I commit it, and my team gets the same skills. After you install a skill, start a new session. In the CLI, type `/skills` to check that Antigravity sees it.

## Best Antigravity Skills in 2026

## 1. Composio: Connect your agent to 2,000+ apps

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-antigravity-skills/03-image.png)

If I had to pick one skill to install first, I'd pick this one. Most skills on this list help Antigravity write, review, test, or deploy code. Composio becomes useful when your development workflow extends beyond the codebase into [GitHub](https://composio.dev/toolkits/github/framework/antigravity), [Linear](https://composio.dev/toolkits/linear/framework/antigravity), [Slack](https://composio.dev/toolkits/slack/framework/antigravity), [Gmail](https://composio.dev/toolkits/gmail/framework/antigravity), and other apps your team uses.

Antigravity is good at planning and writing code. But it can't work with your GitHub issues, Linear tickets, Slack threads, Stripe customers, or Salesforce records on its own. Composio gives your agent one way to reach all of them. It holds the OAuth tokens and API keys, so you don't build a separate auth flow for each app.

#### Install

The Composio skill teaches your agent how to build integrations, manage authentication, and use Composio's tools in your application. Run this from your project folder:

```text
npx skills add ComposioHQ/composio --skill composio -a antigravity
```

The skill gives your agent the instructions to work with Composio. If you also want Antigravity to access your connected apps and perform actions, you can use the Composio MCP server or CLI.

### Option 1: Set up the MCP server

1. In Antigravity, open **Settings**, go to the **Customizations** tab, and click **Open MCP Config**. This opens `mcp_config.json`.
2. Copy your Consumer API key from the [Composio dashboard](https://dashboard.composio.dev/~/org/connect/clients/).
   ![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-antigravity-skills/04-image.png)
3. Add this to `mcp_config.json`:

```json
{
  "mcpServers": {
    "composio": {
      "serverUrl": "https://connect.composio.dev/mcp",
      "headers": {
        "x-consumer-api-key": "YOUR_CONSUMER_API_KEY"
      }
    }
  }
}
```

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-antigravity-skills/05-screenshot_2026-12-04_023157.png)

1. Save the file, and click **Refresh** under **Installed MCP Servers**. You should see Composio and its tools in the list.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-antigravity-skills/06-image.png)

For full setup steps, read [how to add MCP to Antigravity](https://composio.dev/content/howto-mcp-antigravity).

### Connect an app and run a task

1. Ask your agent: *"Connect my Slack to Composio."* It gives you a sign-in link.
2. Open the link, sign in to Slack, and approve access.
3. Go back to Antigravity, and give it a task: *"Summarize the last 20 messages in #support, and list any bugs people reported."*
4. Your agent finds the right Slack tools, runs them, and gives you the summary. You sign in once for each app, and after that your agent can use it in any task.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-antigravity-skills/07-image.png)

### Option 2: Use the CLI

The Composio CLI lets your agent act in your apps through terminal commands, with no MCP setup. On macOS or Linux, install it, open a new terminal, and sign in:

```text
curl -fsSL https://composio.dev/install | sh
composio login
```

Your agent can then run commands such as `composio search` to find tools, `composio link` to connect an account, and `composio execute` to run a tool. To make sure Antigravity uses it, tell your agent, for example: *"Use the **`composio`** CLI for tasks in GitHub, Slack, and Linear."*

On Windows, see the [CLI installation options](https://docs.composio.dev/docs/cli/installation).

**Example (with the MCP server connected)**

```text
Find all open PRs in our repo assigned to me, summarize them in a
Slack message to #eng, and create a Linear issue for any that have
been open more than 7 days.
```

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-antigravity-skills/08-image.png)

That task uses three apps, three auth flows, and three response formats. Composio handles all of it. Your agent picks the actions, runs them in order, and gives you the result.

### What makes it different

- **Auth is handled.** Composio stores OAuth tokens, API keys, and refresh tokens. Your agent never sees a credential.
- **It works with many frameworks.** You can use it with Antigravity, Claude Code, Codex, LangChain, and the Vercel AI SDK.
- **It supports triggers.** An event in one app, such as a failed Stripe payment, can start your agent. So your agent can run without a prompt from you.
- **It returns errors as data.** When a token expires or an API hits its rate limit, your agent gets a structured error, and it can try again.

Composio also has [Instant](https://composio.dev/instant) tools, such as web search, voice, and company enrichment. Your agent can use them with no account at each provider, and it pays per call from your Composio balance. New accounts get \$2 to start.

Use it for tasks like these:

- "Summarize the bug reports in our #support Slack channel, and open a GitHub issue for each one."
- "Find the customer in HubSpot who reported this error, and draft a reply in Gmail."

### A workflow I built

I wanted my agent to sort customer questions from Gmail and Intercom. It reads each question, checks our docs for an answer, and then drafts a reply or opens a Linear issue with full context. With Composio, it's one agent that calls four tools. Without it, I'd spend a week on integrations, and I'd have to maintain them.

### Who should install this

If you build AI agents that need external integrations, install the Composio skill. If you want Antigravity to work directly with apps such as GitHub, Linear, Slack, Gmail and [many other apps](https://composio.dev/toolkits) connect Composio through MCP or use its CLI.

**Resources:** [Toolkits](https://composio.dev/toolkits) · [Skill docs](https://docs.composio.dev/docs/using-composio-skill) · [How to add MCP to Antigravity](https://composio.dev/content/howto-mcp-antigravity)

## 2. Google Cloud Developer: Google's own skills and docs

Your agent learned from old data, so it sometimes writes code for Google APIs that changed. Google introduced the Google Cloud Developer plugin on September 10, 2026, and announced its availability in the Antigravity Marketplace on November 2. It bundles skills, routing rules, and the Developer Knowledge MCP server in one package. It bundles skills, routing rules, and the Developer Knowledge MCP server in one package.

#### Install

Open **Customizations \> Marketplace**, and find it in the Build with Google section. Antigravity handles the sign-in for you. Or run:

```text
agy plugin install google-cloud-developer
```

**Example**

```text
Look up the current Cloud Run docs, then deploy this service with
a minimum of one instance.
```

### What makes it different

- **It finds skills for you.** The `finding-google-skills` skill loads the right skill from Google's skills repo when your task needs it. So you don't install each Google skill by hand.
- **It answers from current docs.** The `retrieving-developer-knowledge` skill uses Google's docs for Google Cloud, Firebase, Android, Web, and Gemini.
- **It supports Google sign-in.** When you install it through Antigravity's integrated setup, it can use your Google credentials. Other configurations may need an API key or Google Cloud credentials.

**Pairs with Context7:** Google Cloud Developer covers Google's docs, and Context7 covers everything else.

### Who should install this

Anyone who builds on Google Cloud, Firebase, Android, or the Gemini API. The Build with Google section also has bundles for Firebase, Android, Dart and Flutter, Chrome DevTools, and Modern Web Guidance. Turn on only the ones that match your stack.

**Resources:** [Announcement](https://cloud.google.com/blog/topics/developers-practitioners/google-cloud-developer-plugin-now-available-in-antigravity-marketplace)

## 3. Context7: Current docs for thousands of libraries

The most common problem in agent-written code is an API that doesn't exist. The agent calls a method that was removed, or it uses an old parameter. The code looks right, but it doesn't run.

Context7 fixes this. It gives your agent current, version-specific docs for thousands of libraries. So when your agent uses `useMutation` from TanStack Query, it reads the docs for the version you actually use.

#### Install

```text
# Run directly with npx, no install needed
npx ctx7

# Or install it globally
npm install -g ctx7
```

#### Set up Context7 for Antigravity

```text
npx ctx7 setup --cli --antigravity
```

This signs you in and installs the Context7 skill. After setup, type `/skills` in the CLI to check that Antigravity sees it.

Do you want the MCP server instead? Install Context7 from the Marketplace:

```text
agy plugin install context7@antigravity-plugins-partners
```

I use Context7 before my agent writes code. It finds the right APIs, parameters, and examples for the libraries I use.

### What makes it different

- **It uses the right version.** Ask for Next.js 15, and you get Next.js 15 docs.
- **It searches by library name.** Your agent asks for the "Stripe Python SDK," and it gets the SDK docs. It doesn't need a URL.
- **It includes code examples.** Your agent gets the real snippets from the official docs, and it uses them as templates.

**Pairs with GitHub:** GitHub gives your agent your code, and Context7 gives it the docs for the libraries that code uses.

### Who should install this

Every developer who writes code with Antigravity. If your agent imports anything from npm, pip, or cargo, turn this on.

**A note on security:** In February 2026, researchers found a flaw called ContextCrush. It let attackers hide harmful instructions in Context7's library rules. Context7 fixed it on its servers on February 23, so you don't need to change anything. A related flaw affected Context7 MCP server versions up to 2.1.2, so use the latest version. And keep approvals on for tools that change files or reach the network.

**Resources:** [Docs](https://context7.com/docs/skills) · [GitHub](https://github.com/upstash/context7)

## 4. Anthropic's frontend-design: UI that doesn't look AI-made

Ask most agents for a landing page, and you get the same safe layout: a purple gradient, centered cards, and a stock font. frontend-design fixes that. Before your agent writes any code, it picks a clear design direction. Then it applies that direction to the typography, colors, spacing, and motion.

#### Install

```text
npx skills add https://github.com/anthropics/skills --skill frontend-design -a antigravity
```

Antigravity loads it when you ask for UI work. You can also call it directly with `/frontend-design`.

**Example**

```text
Build a pricing page for our developer tool. Three plans, a FAQ,
and a dark theme that fits a terminal-first product.
```

Your agent picks a direction first, such as a sharp, monospace-led look. Then it builds the page in that style, and it doesn't fall back to a generic template.

### What makes it different

- **It plans before it codes.** It makes the agent commit to one design direction, so the page looks designed.
- **It's small.** It's one short file with no scripts, so it adds very little context and is easy to read before you install it.
- **Anthropic maintains it.** It's the most installed design skill, and many other design skills started from it.

**Pairs with Vercel and Playwright:** frontend-design sets the look. Vercel's `web-design-guidelines` checks accessibility and UX. Playwright takes screenshots, so your agent can see the result and fix it.

### Who should install this

Anyone whose agent builds landing pages, dashboards, or app screens. If you want more design commands, such as critique and polish, try **Impeccable**, which grew out of this skill.

Install only two or three design skills. Each one tells your agent how to design, so too many give it rules that conflict.

**Resources:** [GitHub](https://github.com/anthropics/skills)

## 5. Firecrawl: Search the web and turn pages into clean Markdown

Antigravity has a browser, but raw web pages are full of menus, cookie banners, ads, and scripts. They use a lot of tokens, and they confuse your agent. Firecrawl removes all of that and gives your agent clean Markdown.

#### Install

Install it for every coding agent on your machine, and sign in through your browser:

```text
npx -y firecrawl-cli@latest init --all --browser
```

Or install it in one project only:

```text
npx -y skills@latest add firecrawl/cli --agent antigravity
```

**Example**

```text
Check the pricing pages of our three competitors, pull each plan
into a table, and tell me which one changed since last month.
```

### What makes it different

- **It supports JavaScript pages.** Firecrawl can render pages that use React, Vue, or Next.js before extracting their content. Some sites may still block access or return incomplete results.
- **It can crawl a full site.** Point it at a docs site, and it fetches every page up to the depth you set.
- **It can return structured data.** Give it a JSON schema, and it returns fields such as product name and price.
- **It reads PDFs.** Many pages link to PDFs, and Firecrawl reads those too.
- **It has one skill per job.** Separate skills handle search, scrape, crawl, map, structured extraction (`agent`), monitoring, browser actions (`interact`), and more. So your agent picks the right one more often.

**Pairs with Playwright:** Use Firecrawl to read pages. Use Playwright when your agent must click and type on a site.

### Who should install this

Anyone whose agent needs current information, such as research, competitor tracking, or docs that change often. You get 1,000 free credits each month. That suits research, but heavy crawling needs a paid plan.

**Resources:** [Skills](https://www.firecrawl.dev/skills) · [CLI docs](https://docs.firecrawl.dev/cli)

## 6. Vercel: Review and deploy what your agent builds

Code on your agent's disk doesn't help anyone. The Vercel skills review your React and Next.js code, and they check your deployed project for cost and performance fixes. To deploy from Antigravity, add the Vercel plugin from the Marketplace.

#### Install

```text
agy plugin install vercel-plugin@antigravity-plugins-partners
```

Do you only want the review skills? Install them with the skills CLI:

```powershell
npx skills add vercel-labs/agent-skills -a antigravity
```

Add `--list` first, and then use `--skill <name>` to install only the skills you need.

**Example**

```text
Review this Next.js page for performance issues, fix the top three,
and deploy a preview.
```

### What makes it different

- **It has strong review rules.** `react-best-practices` has 40+ ranked rules for React and Next.js performance, and `web-design-guidelines` checks 100+ rules for accessibility and UX.
- **It finds cost problems.** `vercel-optimize` reads your deployed project's metrics, and it ranks your caching, function, and performance fixes.

### Who should install this

Anyone whose agent builds web apps, marketing pages, or internal tools on Vercel.

**Resources:** [GitHub](https://github.com/vercel-labs/agent-skills)

## 7. Cloudflare: Build and deploy at the edge

Cloudflare has many services, and their names don't tell you much. KV, D1, Durable Objects, and R2 all store data, but each one suits a different job. The official Cloudflare skills teach your agent which service to use, and they keep its knowledge current.

#### Install

```text
npx skills add https://github.com/cloudflare/skills -a antigravity
```

**Example**

```text
Build an API that takes a webhook from Stripe, validates the
signature, writes the event to D1, and queues a follow-up email.
Deploy it to Workers.
```

Your agent picks Workers for the endpoint, writes the signature check with the current Stripe SDK, creates a D1 database, sets up a Queue, and runs `wrangler deploy`. Then it gives you the webhook URL.

### What makes it different

- **It picks the right service.** Your agent doesn't put session data in the wrong store.
- **It knows Wrangler.** It can set up a project, write `wrangler.toml`, add bindings, manage secrets, and deploy.
- **It uses bindings.** Your Worker talks to D1 or R2 through bindings, so you don't manage tokens.
- **It covers security too.** Your agent can set WAF rules, rate limits, and Zero Trust policies.

**Pairs with Neon:** Use Neon when D1's SQLite doesn't give you enough, and you need full Postgres.

### Who should install this

Anyone who builds APIs, webhooks, edge functions, or anything that must respond fast.

**Resources:** [GitHub](https://github.com/cloudflare/skills)

## 8. Playwright: A real browser your agent can drive

Most agents read about the web. Playwright lets your agent use it. Your agent can open a real browser, click buttons, fill forms, scroll, and take screenshots.

#### Install

```text
npm install -g @playwright/cli@latest
playwright-cli install --skills=agents
```

Run this from your project folder. It installs the skill files into your project, so your agent knows the commands and workflows. Don't add `-g`, because that puts the skills in `~/.agents/skills`, and the Antigravity CLI doesn't read that folder.

**Example**

```text
Open our staging site, sign up with a test account, go through
checkout, and write a Playwright test for the flow.
```

### What makes it different

- **It works on any site with a UI.** Old admin panels, vendor portals, and internal tools all work, even when they have no API.
- **It supports reliable selectors.** Playwright can find elements by role, label, and name, such as `getByRole('button', { name: 'Save' })`. These selectors make tests easier to maintain, although you may need to update them when the UI changes.
- **It records what happened.** You get screenshots, traces, and videos when a step fails.
- **It covers testing.** The skills include running and debugging tests, mocking requests, saving cookies, and writing new tests.

### Who should install this

Anyone who does QA or browser testing, or uses a tool that has no API.

**Resources:** [Docs](https://playwright.dev/agent-cli/skills)

## 9. Sentry: Errors your agent can fix

Most error tracking ends with an alert in Slack. Then a person reads the stack trace, finds the file, and writes a fix. With the Sentry skills, your agent does those steps. It reads the error, finds the code through GitHub, and writes a fix or reports back with full context.

#### Install

```text
agy plugin install sentry@antigravity-plugins-partners
```

Give your agent GitHub access too, if you want it to read code or open pull requests.

**Example**

```text
Look at the new errors in checkout since last night's deploy, find
the cause, and open a PR with the fix.
```

Your agent finds that all errors come from one function. It pulls the file from GitHub and sees that a recent commit removed a null check. Then it adds the check, opens a PR, and links it to the Sentry issue.

### What makes it different

- **It works on grouped errors.** Sentry already groups thousands of events into one issue, so your agent works on issues instead of log lines.
- **It sees real file paths.** Source maps give your agent the real file names and line numbers.
- **It links errors to releases.** Your agent can see which deploy started the problem.
- **It sees user context.** It knows the browser, the page, and the input, so it can reproduce the bug.

**Pairs with GitHub and Context7:** Sentry finds the error, GitHub gives the code, and Context7 gives the library docs.

### Who should install this

Any team that runs production software and already uses Sentry.

**Resources:** [Docs](https://docs.sentry.io/ai/agent-skills/)

## 10. Gemini frontend-design: Google's own design skill

The Gemini team built this skill to get the best designs from Gemini 4 models. It sets a clear visual direction first, and then it keeps that style on the whole page. It also checks the rendered page before it finishes. It's in Google's DemoLab repo, which makes it a natural fit for Antigravity.

#### Install

```text
npx skills add google-gemini/demolab --skill gemini-frontend-design -a antigravity
```

Or install the full DemoLab plugin:

```text
agy plugin install https://github.com/google-gemini/demolab
```

**Example**

```text
Build a landing page for our open-source CLI tool. Developer
audience, one clear call to action, and no generic hero section.
```

### What makes it different

- **It's tuned for Gemini.** Each model has its own design habits, and this skill was written for Gemini 4.
- **It fits the layout to the page.** Dashboards and docs open straight into content, and brand pages can use a bold hero.
- **Google tested it.** In Google's own tests, users preferred its designs over designs with no skill 67% of the time, and over popular third-party design skills 75% of the time.

### Who should install this

Anyone who builds UI with Gemini models in Antigravity. Note that it's experimental, and Google doesn't officially support it.

**Resources:** [GitHub](https://github.com/google-gemini/demolab)

## 11. Impeccable: design commands and a UI audit

Impeccable started from Anthropic's frontend-design and grew into a full set of design commands, such as critique, polish, bolder, and distill. It also has an audit command that checks your UI for accessibility, performance, theming, and responsive problems.

#### Install

```text
npx skills add https://github.com/pbakaus/impeccable -a antigravity
```

**Example**

```text
/impeccable audit the checkout flow
```

Your agent checks the code and gives you a report sorted by severity, from P0 to P3. It doesn't change the code, so you decide what to fix.

### What makes it different

- **It gives you separate commands.** You can ask for a critique, a polish pass, or a bolder version, and it does only that.
- **It audits what you can measure.** It scores accessibility, performance, theming, responsive design, and design anti-patterns.
- **It has a CLI for CI.** Run `npx impeccable detect src/` to scan your files for UI problems, such as low contrast and tiny text. It returns an error code when it finds problems, so you can use it in CI.

**Pairs with frontend-design:** Use frontend-design or Gemini frontend-design to build the UI, and use Impeccable to check and polish it.

### Who should install this

Anyone who wants to check and improve UI their agent already built.

**Resources:** [GitHub](https://github.com/pbakaus/impeccable)

## 12. Neon: Serverless Postgres your agent can test on safely

Neon's skills teach your agent how to work with Postgres, choose the right driver, create database branches, and run migrations. Neon uses copy-on-write branching, so you can create a separate database branch without copying all its storage. Your agent can test changes on that branch without changing the original database. Since branches can contain production data, you should still control who can access them.

#### Install

The easiest way is one command. It signs you in, creates an API key, sets up the MCP server, and adds the skills to your project:

```text
npx neonctl@latest init
```

Or install the skills only:

```text
npx skills add neondatabase/agent-skills
```

The main `neon-postgres` skill covers database connections, drivers, schema design, queries, migrations, and branching. It also includes guidance for reducing data transfer costs. Neon provides other skills for authentication and platform features, so you can install the ones your project needs.

**Example**

```text
Create a Neon branch from prod, run this migration, test it against
our query workload, and tell me if anything got slower.
```

Your agent creates the branch, runs the migration, runs the test queries, and compares the speed with the parent branch. If the results look bad, it deletes the branch. If they look good, you run the same migration on your main branch through your normal deploy process. Neon doesn't merge branches back into the parent.

### What makes it different

- **It picks the right driver.** It uses the serverless HTTP driver for edge functions, WebSockets for long tasks, and a `pg` pool for normal servers.
- **It knows when to branch.** It uses branches for migrations, performance tests, and preview environments for each PR.
- **It helps reduce data transfer costs.** The `neon-postgres` skill includes guidance for finding inefficient queries, reducing unnecessary data transfer, and improving database performance.

### Who should install this

Anyone whose agent changes a database schema or runs migrations, especially if you don't trust it with production yet.

**Resources:** [Docs](https://neon.com/docs/ai/agent-skills) · [GitHub](https://github.com/neondatabase/agent-skills)

## 13. Cloudflare security-audit: my top pick for security audits

Cloudflare published this skill on June 18, 2026, and it says the skill helped start its own internal tool for finding vulnerabilities ([read Cloudflare's post](https://blog.cloudflare.com/build-your-own-vulnerability-harness/)). It audits a whole codebase in several phases, and it checks each finding before it reports it.

#### Install

```text
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit -a antigravity
```

**Example**

```text
Do a security audit of this repository. Save the results in
./security-audit/.
```

Your agent maps the codebase and its trust boundaries, and it uses subagents to review each area. It then checks each possible issue, and it writes the confirmed findings to a report and a `findings.json` file.

### What makes it different

- **Each finding must have proof.** It reports a vulnerability only when it can name who attacks, which boundary they cross, and what happens. A missing best practice goes in a separate list of hardening notes.
- **It improves with each run.** One run finds about half the issues that several runs find together. So when you run it again, it reads the earlier findings and looks for new ones.
- **It doesn't guess.** If it can't safely test a lead, it marks the lead "needs validation" instead of calling it a vulnerability.

### Who should install this

Teams that need a full audit before a big release, a security review, or a customer questionnaire. Use it only on code you own or have permission to test.

**Resources:** [GitHub](https://github.com/cloudflare/security-audit-skill) · [Cloudflare's announcement](https://blog.cloudflare.com/build-your-own-vulnerability-harness/)

## 14. Trail of Bits: Security audits your agent can run

Trail of Bits is a security firm, and it published its own audit skills. The pack has 40 plugins for code review, static analysis, verification, and other security work.

#### Install

See what the pack holds, and then install only what you need:

```text
npx skills add trailofbits/skills -a antigravity --list
npx skills add trailofbits/skills -a antigravity --skill static-analysis
```

Some plugins need additional tools, so check their requirements before you run them.

**Example**

```text
Review the diff on this branch for security issues, and write a
Semgrep rule for any pattern you find.
```

### What makes it different

- **It covers code audits.** Skills review C and Rust code, risky defaults, diffs, and supply-chain risk.
- **It runs real tools.** It uses CodeQL, Semgrep, and SARIF, and it can write new rules.
- **It checks crypto and tests.** It finds timing leaks, and it runs mutation tests and property-based tests.

### Who should install this

Anyone who must review code for security before a release or an audit. Each plugin has its own requirements, so read it before you run it. And test only code and systems that you have permission to test.

**Resources:** [GitHub](https://github.com/trailofbits/skills)

---

## Other skills worth knowing about

- **Google Stitch (experimental):** moves work between Stitch designs and frontend code. It needs the Stitch MCP server. `npx skills add google-labs-code/stitch-skills -a antigravity`
- [Sentry security-review](https://github.com/getsentry/skills): reports only high-confidence vulnerabilities that an attacker can reach. `npx skills add getsentry/skills --skill security-review -a antigravity`
- [Claude Code security review](https://github.com/anthropics/claude-code-security-review): Anthropic's security review for pull requests, as a GitHub Action and a `/security-review` command. Treat its results as a first pass, and have a person review them ([see Checkmarx's test](https://www.theregister.com/2025/09/09/ai_security_review_risks/)).
- **Firebase:** skills for Firestore, Auth, App Hosting, and Security Rules. `agy plugin install firebase`
- **Anthropic's document skills:** create and edit PDF, Word, PowerPoint, and Excel files. They are source-available, so read the license first. `npx skills add anthropics/skills -a antigravity --skill pdf docx pptx xlsx`

## Keep your setup fast and safe

More skills don't always make a better agent. I follow these rules:

- **Install only what you use.** Each skill adds its description to every session. And when two descriptions overlap, your agent can pick the wrong skill.
- **Install individual skills from large packs.** Use `--list` to see the available skills, and use `--skill` to install the ones you need.
- **Use project scope.** Put skills in `.agents/skills/`, and commit the folder. Every Antigravity surface reads it.
- **Read before you install.** A skill runs with your agent's permissions, and some include scripts. So read the `SKILL.md` and its scripts first.
- **Call a skill by name when it matters.** Antigravity loads skills based on your request, but you can also type `/<skill-name>` in chat to use a specific skill.
- **Pick two or three design skills.** Design skills give your agent rules about how a UI should look. If you install too many, the rules conflict.

## Frequently asked questions

### Does Google Antigravity support Agent Skills?

Yes. Antigravity added Agent Skills on January 13, 2026. It uses the open `SKILL.md` format, so skills from Claude Code, Codex, and Gemini CLI usually work here too.

### Where do Antigravity skills live?

Project skills go in `.agents/skills/`. Global skills go in `~/.gemini/config/skills/` for the App, in `~/.gemini/antigravity/skills/` for the IDE, and in `~/.gemini/antigravity-cli/skills/` for the CLI.

### What's the difference between a skill and a plugin?

A skill is one folder with a `SKILL.md` file. A plugin can bundle many skills with MCP servers, rules, hooks, and subagents.

### Do Claude Code skills work in Antigravity?

Most do. But Antigravity doesn't support some Claude Code features, such as skill-level hooks. So test a skill before you rely on it.

### How many skills can I install?

Antigravity has no fixed limit. But similar descriptions make it harder for your agent to pick the right skill. So start small, and add skills as you need them.

### Can I write my own skill?

Yes. Make a folder in `.agents/skills/`, and add a `SKILL.md` file with a `name` and a `description` at the top. Then write the steps below it. Google's skills codelab has four example skills to start from.

## Conclusion

Once you add skills like these, your agent can finish a task from start to end. It can read the docs, write the code, test it, deploy it, and fix it when it breaks.

You don't need all of them at once. Pick the ones that match your work, and add more over time. Even two or three of these will change how you build with Antigravity.

And if you want your agent to work with the apps you already use, Composio has [2,000+ apps](https://composio.dev/toolkits) with MCP and CLI options.
