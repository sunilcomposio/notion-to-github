---
title: "10 Best OpenCode Skills That Are Actually Useful in 2026"
source: https://www.notion.so/composio/10-Best-OpenCode-Skills-That-Are-Actually-Useful-in-2026-437f261a6dfe80ae82d1f6db1248a626
notion_page_id: 437f261a-6dfe-80ae-82d1-f6db1248a626
last_synced: 2026-12-15T09:00:42Z
---

I use two coding agents. At work, I use Claude Code, and for my own projects, I use [OpenCode](https://opencode.ai/docs/).

Over time, I installed a lot of skills in OpenCode. I use them to map large codebases, find security problems and keep my agent's code small. Many new skills come out each month, and OpenCode V2 changed how skills work. It added remote catalogs, single-file skills and `@skill` mentions.

Most skills don't deserve a place in your context window. These are the 10 that I actually install, and each one has commands that work on OpenCode V2.

## TL;DR

| # | OpenCode skill | What it does | Best for |
| --- | --- | --- | --- |
| 1 | [Composio Skills + CLI](https://composio.dev/cli) | Connects OpenCode to 2,000+ apps such as GitHub, Slack, Linear and Gmail | Work in other apps |
| 2 | [Context7 Skills + CLI](https://github.com/upstash/context7) | Gets current library docs when the agent needs them | Current APIs |
| 3 | [Graphify](https://github.com/Graphify-Labs/graphify) | Makes a knowledge graph of your codebase that the agent can query | Large codebases |
| 4 | [Ponytail](https://github.com/DietrichGebert/ponytail) | Makes the agent check for existing code before it writes new code | Smaller changes |
| 5 | [Addy Osmani's Agent Skills](https://github.com/addyosmani/agent-skills) | Gives the agent a spec, plan, build, test, review and ship workflow | Feature work |
| 6 | [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) | Runs a security audit, and a second agent checks each finding | Real security problems |
| 7 | [agent-browser](https://github.com/vercel-labs/agent-browser) | Controls a browser with short page snapshots | Testing your app |
| 8 | [Anthropic Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Makes the agent choose a design direction before it writes UI | Better UI |
| 9 | [Impeccable](https://github.com/pbakaus/impeccable) | Gives you commands to review and improve UI | UI cleanup |
| 10 | [Vercel React Best Practices](https://skills.sh/vercel-labs/agent-skills/vercel-react-best-practices) | Gives React and Next.js performance rules in order of impact | React reviews |

## What is an OpenCode skill?

An Agent Skill is a folder with a `SKILL.md` file in it. The file starts with YAML frontmatter, and it has a `name` and a `description`. The description is the most important part. After the frontmatter, Markdown instructions tell the agent how to do a task. You can put scripts, templates and reference docs in the same folder.

OpenCode looks for skills in these folders:

| Scope | Paths |
| --- | --- |
| Global | `~/.config/opencode/skills` |
| Global (compatible) | `~/.claude/skills`, `~/.agents/skills` |
| Project | `.opencode/skills` |
| Project (compatible) | `.claude/skills`, `.agents/skills` |

OpenCode reads `.claude/skills` and `.agents/skills`, so most [Claude skills](https://composio.dev/content/top-claude-skills) work in OpenCode with no changes.

At each step, the model sees only the ID, name and description of each skill. When a task matches a skill, the model loads the full instructions with the `skill` tool. This keeps your context small, and you can install many skills.

Skills and plugins do different jobs. A skill is a Markdown file with instructions. A [plugin](https://composio.dev/content/best-opencode-plugins) is code, and it adds new functions to OpenCode.

### What OpenCode V2 adds

The [OpenCode V2 skills docs](https://opencode.ai/docs/skills/) cover each of these features:

- **Two file formats.** A skill can be a folder with a `SKILL.md` file, or it can be one `.md` file in the root of a skills folder. Use the folder format when your skill has scripts or reference files.
- **Remote skill catalogs.** You can add local folders or HTTP catalogs in the `skills` array in `opencode.json`. Your team can then share one skill library.
- **`@skill-id`**** mentions.** You can load a skill yourself. Put its ID in your prompt, for example `@graphify`.
- **Hidden skills.** Set `opencode/autoinvoke: false` in a skill's metadata. The model can't see the skill in its list, but you can still load it by ID.
- **MCP skills.** [MCP servers](https://opencode.ai/docs/mcp-servers) can give you skills through the `io.modelcontextprotocol/skills` extension. Each one shows as `<server>:<skill>`.
- **Permissions.** You can set each skill to `allow`, `ask` or `deny`. You can do this for all agents or for one agent. See the [permissions docs](https://opencode.ai/docs/permissions/).

If you still use V1, read the [V1 skills docs](https://opencode.ai/v1/docs/skills/) and the [migration guide](https://opencode.ai/docs/migrate-v1/).

### How to install skills in OpenCode

You can install most of these skills with Vercel's [skills CLI](https://github.com/vercel-labs/skills). It finds OpenCode and puts the files in the correct folder:

```bash
npxskills add<owner/repo> --skill<skill-name>   # install one skillnpxskills add<owner/repo>                        # choose from a packnpxskills update# update all skills
```

Some skills have their own installer, and I show those below. After you install a skill, restart OpenCode. Then the agent can load it when it needs it, or you can call it with `@skill-name`.

## The 10 best OpenCode skills

## 1. [Composio Skills + CLI](https://composio.dev/cli): Connect OpenCode to 2,000+ apps

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/01-image.png)

OpenCode can read files, write files and run commands. But it can't create a Linear ticket, send a Slack message or get a Stripe invoice. Composio lets it do these tasks.

The [Composio CLI](https://composio.dev/cli) gives OpenCode a small set of commands. `search` finds the correct tool for a task, and `execute` runs it. `link` connects an account when the agent needs it. `proxy` calls any API through your connected account, and `run` runs short TypeScript scripts that use many tools.

[Composio Skills](https://docs.composio.dev/docs/skills) tell the agent how to do specific tasks. They list the tools to use, the order to use them in and the mistakes to avoid. The agent gets them automatically when it searches for tools, so you don't need to install them.

- It works with GitHub, Slack, Gmail, Linear, Notion, Jira, Salesforce, Figma and 2,000+ more apps.
- It manages OAuth and account connections, so you don't keep API keys in your repo.
- It checks inputs, and `--dry-run` shows you a tool call before it runs.
- `composio run` lets the agent do many steps in sequence or in parallel.

### Instant: Use paid tools without API keys, free \$2 iin credit

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/02-image.png)

Some tasks need paid services, for example web search, voiceovers, transcription or company data. Usually, you must sign up for each service, pay for a plan and copy an API key. [Composio Instant](https://composio.dev/instant) removes these steps.

With Instant, your agent uses more than 3000 paid tools from one Composio balance. You pay for each call, and Composio adds no markup to the provider's price. So your agent can search the web with Exa or Tavily, scrape a page with Firecrawl, make a voiceover with ElevenLabs or turn audio into text with Deepgram. You don't need an account with any of these services.

- You pay only for the calls that your agent makes, so you don't pay for monthly plans that you rarely use.
- Your own connected accounts still work, and Composio doesn't charge Instant fees for them.
- The execution logs show each tool call and its cost.
- You can turn Instant off for your team with one click.
- New users get \$2 of free credit to try it.

Composio checks your balance in the background, so the balance isn't a strict limit on each call. Keep an eye on the logs when you start.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/03-image.png)

### Tool governance: Control what the agent can do

When an agent works in your real apps, you need control over its actions. A system prompt can't give you this control. A prompt injection can change what the agent tries, and a prompt keeps no record of what it stopped. Composio checks access rules before each tool call runs.

- **Permissions:** Admins choose which apps and actions each user, team or role can use. For example, finance can read Stripe data but can't create refunds.
- **Checks before each call:** Composio checks each call against your rules before it reaches the app. If the rules don't allow the action, the call stops, and the agent can't argue its way past the rule.
- **Audit logs:** Composio records each call with the user, team, tool, action and result. It also records the calls that it blocked.
- **Safe credentials:** Composio keeps your credentials in its vault and adds them only when a call runs. The agent never sees them.
- **Identity:** It works with your identity provider through SAML, OIDC and SCIM 2.0. When a person leaves your company, their agent loses access at the same time.

Composio is SOC 2 Type II certified. Its [governance page](https://composio.dev/solutions/ai-agent-governance) and [trust center](https://trust.composio.dev/) have the details.

### Firewall: Block hidden instructions

Attackers can hide instructions in emails, web pages and files. When your agent reads them, it can follow those instructions by mistake. [Composio Firewall](https://composio.dev/firewall) reads each tool result before your agent does. A specialized model checks the full result for hidden instructions, and Firewall blocks the result if it finds one.

#### Use it in OpenCode

```text
prompt: Find every open GitHub issue labeled "bug" in this repo and create matching Linear tickets.
```

```text
prompt: Research the top three competitors for our product, then save a short brief to our Notion workspace.
```

The first time OpenCode needs an app, Composio opens a login screen. You approve it, and then the agent continues. In the second prompt, the agent can use Instant tools for the research and your own Notion account to save the brief.

**Resources:** [CLI](https://composio.dev/cli) · [CLI workflows docs](https://docs.composio.dev/docs/cli/workflows) · [Skills docs](https://docs.composio.dev/docs/skills) · [Instant](https://composio.dev/instant) · [Instant docs](https://docs.composio.dev/docs/instant-tools) · [Governance](https://composio.dev/solutions/ai-agent-governance) · [Firewall](https://composio.dev/firewall) · [MCP with OpenCode](https://composio.dev/content/mcp-with-opencode)

## 2. [Context7 Skills + CLI](https://github.com/upstash/context7): Get current library docs

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/04-image.png)

Your agent learned from old data. So it often writes code for an API that changed months ago. Context7 fixes this problem. It gets the current docs for the exact library and version that you use.

In CLI + Skills mode, Context7 installs a SKILL.md file. This file tells your agent to get docs with `ctx7` commands, so you don't need an MCP server. The agent first finds the library ID, and then it gets the docs.

- `ctx7 library` finds the library, and `ctx7 docs` gets the correct part of the docs.
- It works without MCP, so your tool list stays short.
- It has a skills registry. You can use `ctx7 skills search`, `install` and `suggest`.
- `ctx7 skills suggest` reads your project dependencies and recommends skills.
- `ctx7 skills generate` makes a new skill from current docs.

**Install**

```bash
npminstall -g ctx7ctx7setup --cli --universal
```

The `--universal` option puts the skill in `~/.agents/skills`. OpenCode reads this folder automatically.

**Use it**

```text
prompt: Use current docs and move our auth setup to the latest Better Auth API.
```

**Resources:** [repository](https://github.com/upstash/context7) · [CLI skill](https://github.com/upstash/context7/tree/master/skills/context7-cli) · [skills commands reference](https://github.com/upstash/context7/blob/master/skills/context7-cli/references/skills.md)

## 3. [Graphify](https://github.com/Graphify-Labs/graphify): Make a knowledge graph of your codebase

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/05-image.png)

In a large codebase, your agent uses most of its tokens to search and read files again and again. Graphify maps your full project into a knowledge graph, and the agent queries the graph.

Graphify reads your code on your computer with tree-sitter. It doesn't use an LLM for code, and it doesn't send your code anywhere. For docs, PDFs, images and video, it can use your agent's model. It has about 159k GitHub stars.

- It reads about 40 languages, and it finds calls, imports and inheritance across files.
- It marks each link in the graph. A mark tells you if Graphify read the link from the code or inferred it.
- You can ask questions with `query`, `path` and `explain`. For example, you can ask what connects auth to the database.
- It gives you an interactive `graph.html`, a `GRAPH_REPORT.md` and a `graph.json` that you can use again.
- `graphify hook install` updates the graph after each commit.

**Install**

```bash
uvtool install graphifyy# or: pipx install graphifyygraphifyinstall --platform opencode
```

Check the package name. The official [PyPI package](https://pypi.org/project/graphifyy/) is `graphifyy` with two y's. Other `graphify` packages on PyPI come from other people.

**Use it**

```text
prompt: /graphify .
prompt: Use the graph to find all code that calls PaymentService before I change its interface.
```

**Resources:** [repository](https://github.com/Graphify-Labs/graphify) · [docs](https://docs.graphify.com/) · [PyPI package](https://pypi.org/project/graphifyy/)

## 4. [Ponytail](https://github.com/DietrichGebert/ponytail): Make your agent write less code

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/06-image.png)

When you ask an agent for a date picker, it often installs a new library and writes extra files. Ponytail stops this. It tells the agent to check the standard library, the platform and your current dependencies first, and then it writes only the code it needs.

Ponytail reads your code before it makes a change. It finds the code that the change touches and follows how that code runs. Then it picks the simplest correct solution.

- You can set three levels: `lite`, `full` and `ultra`. Use `/ponytail` to change them.
- `/ponytail-review` checks a diff for code you don't need, and `/ponytail-audit` checks the full repo.
- `/ponytail-debt` collects the shortcuts it made into one list, so you can fix them later.
- It keeps validation, error handling, security and accessibility.

The Ponytail team reports 54% less code, 22% fewer tokens, 20% lower cost and 27% less time. [JetBrains tested it on 80 tasks](https://blog.jetbrains.com/ai/2026/07/ponytail-skill-claude-tested/) and got smaller results: 15% less code and 10.3% lower cost. Your savings depend on how much extra code your agent writes now.

**Install**

```bash
npxskills add DietrichGebert/ponytail -g
```

**Use it**

```text
prompt: /ponytail Add CSV export to the reports page.
```

**Resources:** [repository](https://github.com/DietrichGebert/ponytail) · [JetBrains test](https://blog.jetbrains.com/ai/2026/07/ponytail-skill-claude-tested/)

## 5. [Addy Osmani's Agent Skills](https://github.com/addyosmani/agent-skills): Give your agent a senior engineer's workflow

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/07-image.png)

Agents often skip specs, tests and reviews, and they try to finish fast. Addy Osmani's pack gives them the workflow that senior engineers use, from spec to release. It has more than 100k GitHub stars.

Each skill has steps and exit criteria, so the agent knows when each phase is complete.

- **Define:** `spec-driven-development` writes a spec before the agent writes code.
- **Plan:** `planning-and-task-breakdown` divides the work into small tasks that you can check.
- **Build:** `incremental-implementation` and `test-driven-development` build the feature in small steps.
- **Verify:** `debugging-and-error-recovery` and browser tests find problems.
- **Review and ship:** It checks code quality, security, performance, CI/CD and launch steps.
- It also has specialist personas, for example a code reviewer and a test engineer.

In OpenCode, the pack works through AGENTS.md and the `skill` tool. OpenCode doesn't use its slash commands. The agent reads your request and picks the correct phase, so you only describe the work.

**Install**

```bash
npxskills add addyosmani/agent-skills
```

**Use it**

```text
prompt: I want to add team invitations to this app. Start with a spec.
```

Use only one process pack. If you already use [Matt Pocock's skills](https://github.com/mattpocock/skills) or [Superpowers](https://github.com/obra/superpowers), you don't need this pack.

**Resources:** [repository](https://github.com/addyosmani/agent-skills) · [AGENTS.md with OpenCode setup](https://github.com/addyosmani/agent-skills/blob/main/AGENTS.md)

## 6. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill): Find real security problems

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/08-image.png)

When one AI agent checks your code, it often reports problems that don't exist. Then you spend hours on false alarms. Cloudflare's skill solves this. One agent finds a problem, and a different agent checks it.

The skill divides your code into units, and a read-only agent reviews each unit. Then a second agent tries to prove that each finding is wrong. At the end, it writes one ranked report. The report shows the attack path, the impact and a fix. Cloudflare built its internal security system from this skill.

- It has three modes. It can answer a security question, review one change or audit the full codebase.
- It checks for almost 500 types of attack. Cloudflare took them from real incidents and public CVEs.
- It has rules for prompt injection and for apps that use LLMs.
- It writes a `findings.json` file and a report that people can read.
- It saves its output outside your repo, in `~/security-audit-skill/<repo-name>/`.

Know these limits before you start. Your agent must support parallel subagents, and you need Node.js. The skill also needs a sandbox before it runs your code. A full audit takes 1 to 2.5 hours and costs about \$17 to \$51 in model usage. So start with a review of one change.

**Install**

```bash
npxskills add https://github.com/cloudflare/security-audit-skill --skill security-audit
```

**Use it**

```text
prompt: security audit this codebase
```

**Resources:** [repository](https://github.com/cloudflare/security-audit-skill)

## 7. [agent-browser](https://github.com/vercel-labs/agent-browser): Test your app in a browser

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/09-image.png)

agent-browser is the second most installed skill on [skills.sh](https://skills.sh/), with about 2 million installs. I use it for all browser tasks.

It's a CLI that controls Chrome or Chromium. It gives the agent a short snapshot of the page, and each element gets a short reference such as `@e12`. The agent reads this snapshot and doesn't need the full HTML. Then it clicks and types with the references. The session stays open between commands, so you can test a sign-up, onboarding and checkout flow in one session.

- It can open pages, fill forms, click, get data, manage cookies and take screenshots.
- It works with headless Chromium, your own Chrome or cloud browsers.
- It has extra skills for Electron apps, Slack and exploratory QA.
- The installed skill tells the agent to run `agent-browser skills get core`. So its instructions always match your CLI version.

**Install**

```bash
npmi -g agent-browseragent-browserinstallnpxskills add vercel-labs/agent-browser
```

**Use it**

```text
prompt: @agent-browser Sign up a test user at http://localhost:5173, complete onboarding, and take a screenshot of each step.
```

Be careful with the accounts that you let it use. A browser agent can do everything that your session can do.

**Resources:** [repository](https://github.com/vercel-labs/agent-browser) · [skills docs](https://agent-browser.dev/skills)

## 8. [Anthropic Frontend Design](https://github.com/anthropics/skills): Make UI that looks original

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/10-image.png)

Frontend Design is Anthropic's most installed skill, with about 1.2 million installs. It tells the agent to work like a design lead. First, the agent learns about the product, and then it chooses a style.

Without this skill, agents use the same layouts, fonts and color gradients again and again. This skill stops that. For more options, see our list of [top design skills](https://composio.dev/content/top-design-skills).

- It finds the subject, the audience and the main job of the design before it writes code.
- It chooses one named style, for example brutalist, editorial or retro-futuristic.
- It sets the typography, colors, motion and layout on purpose.
- It avoids common fonts, common color schemes and generic hero sections.
- It writes working HTML/CSS/JS, React or Vue.

**Install**

```bash
npxskills add https://github.com/anthropics/skills --skill frontend-design
```

**Use it**

```text
prompt: @frontend-design Redesign this onboarding page for a budgeting app for freelancers.
```

**Resources:** [repository](https://github.com/anthropics/skills) · [SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)

## 9. [Impeccable](https://github.com/pbakaus/impeccable): Review and improve your UI

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/11-image.png)

Frontend Design gives you a good first version. Impeccable helps you improve it. It started from Anthropic's frontend-design skill, and it adds commands that change, review and clean up your UI.

- You can change a design with `bolder`, `quieter`, `distill`, `colorize` and `animate`.
- You can review a design with `critique` and `audit`. They find common AI UI problems.
- `polish` does a final cleanup, and `adapt` makes the UI work on other screen sizes.
- `npx impeccable detect src/` scans your code for UI problems, and you can run it in CI.

**Install**

```bash
npximpeccable install
```

The installer needs Node 24 or later. In OpenCode, you must also copy `.opencode/commands/impeccable.md` into your project's `.opencode/commands/` folder. This step gives you the `/impeccable` command. To stop telemetry, run `npx impeccable telemetry off`.

**Use it**

```text
prompt: /impeccable audit the header
prompt: /impeccable polish
```

**Resources:** [repository](https://github.com/pbakaus/impeccable) · [wiki](https://github.com/pbakaus/impeccable/wiki)

## 10. [Vercel React Best Practices](https://www.skills.sh/vercel-labs/agent-skills/vercel-react-best-practices): Use Vercel's performance rules

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-skills/12-image.png)

This skill has about 905K installs, and many React and Next.js developers use it. Check the name: it's `vercel-react-best-practices`. Some old guides use `react-best-practices`, and that name gets you a different skill.

It gives OpenCode performance rules for React and Next.js. The rules go in order of impact. So the agent first fixes a slow data request that costs you two seconds, and then it fixes small render problems.

- It finds slow data requests and `await` calls that run one after the other.
- It helps you make your bundle smaller and split your code.
- It checks Server Components and SSR data.
- It has rules for memoization and re-renders.
- Each rule links to a file with examples.

**Install**

```bash
npxskills add vercel-labs/agent-skills --skill vercel-react-best-practices
```

**Use it**

```text
prompt: @vercel-react-best-practices Review app/dashboard/page.tsx for performance problems.
```

**Resources:** [repository](https://github.com/vercel-labs/agent-skills) · [skills.sh page](https://skills.sh/vercel-labs/agent-skills/vercel-react-best-practices) · [Vercel's skills docs](https://vercel.com/docs/agent-resources/skills)

## Honorable mentions

- [**Matt Pocock's Skills**](https://github.com/mattpocock/skills)**:** This is the most installed engineering pack, and it has `grill-me`, `tdd` and `handoff`. You can use it in place of Addy Osmani's pack. Run `setup-matt-pocock-skills` once in each repo first.
- [**Obra Superpowers**](https://github.com/obra/superpowers)**:** It gives the agent a full brainstorm, plan, TDD, subagent and review process for long tasks.
- [**find-skills**](https://github.com/vercel-labs/skills)**:** This is the most installed skill of all. It lets OpenCode find and install other skills.
- [**Firecrawl**](https://www.firecrawl.dev/skills)**:** It searches and reads live web pages, and it saves the results to files.
- [**Anthropic Skill Creator**](https://github.com/anthropics/skills/tree/main/skills/skill-creator)**:** It helps you write, test and improve your own SKILL.md files.
- [**Caveman**](https://github.com/JuliusBrussee/caveman)**:** It makes the agent write short answers, so you pay for fewer tokens.

## Tips to use skills safely

Your agent follows the instructions in each skill, and some skills run scripts. So treat skills like dependencies.

1. **Install only the skills that you use.** Each skill adds a line to the model's context. A small set of focused skills works better than a large set of general skills.
2. **Read the SKILL.md file first.** Do this especially for skills that run scripts or use the network.
3. **Check the audits.** [skills.sh](https://www.skills.sh/audits) shows security scan results for each skill. New versions of the skills CLI also warn you about a flagged skill, and they set the install prompt to "No."
4. **Use permissions.** In OpenCode V2, you can set skills to `allow`, `ask` or `deny`:

```json
{
  "permissions": [
    { "action":"skill", "resource":"*", "effect":"allow"},
    { "action":"skill", "resource":"experimental-*", "effect":"ask"},
    { "action":"skill", "resource":"internal-*", "effect":"deny"}
  ]
}
```

1. **Update your skills.** Run `npx skills update`.
2. **Protect your tools.** Attackers can hide instructions in tool results from external apps. [Composio Firewall](https://composio.dev/firewall) blocks these instructions before your agent reads them.

## FAQ

### Do Claude Code skills work in OpenCode?

Yes. OpenCode reads `.claude/skills` and `~/.claude/skills`, so most [Claude skills](https://composio.dev/content/top-claude-skills) work with no changes. Some skills use Claude-specific hooks, and they need extra setup in OpenCode. Impeccable is one example.

### How do I call a skill directly in OpenCode?

Put `@skill-id` in your prompt. OpenCode uses the folder name as the ID. It doesn't use the `name` field in the frontmatter for this.

### Why can't I see my skill?

Check these items:

1. The file name is `SKILL.md`, or the file is one `.md` file in the root of a skills folder.
2. The skill has a `description`.
3. `opencode/autoinvoke` isn't set to `false`.
4. No permission rule denies the skill.
5. No other folder has a skill with the same ID.

The [OpenCode skills docs](https://opencode.ai/docs/skills/) have a full troubleshooting list.

### What is the difference between skills, plugins and MCP servers?

Skills are Markdown instructions. [Plugins](https://composio.dev/content/best-opencode-plugins) are code, and they change how OpenCode works. [MCP servers](https://composio.dev/content/mcp-with-opencode) give the agent tools that connect to external systems. Most good setups use all three.

### Final thoughts

Start with the skills that match your stack. Then add one process pack. You can choose Addy Osmani's pack, Matt Pocock's pack or Superpowers, but you don't need more than one. When your codebase gets large, add Graphify and Ponytail. Graphify helps the agent find code, and Ponytail stops it from writing extra code.

When OpenCode needs to work in GitHub, Slack, Linear, Jira, Notion or Salesforce, use Composio to connect it.

**Try Composio →** [dashboard.composio.dev](https://dashboard.composio.dev/)

**Related reading:** [Top Claude Skills](https://composio.dev/content/top-claude-skills) · [Best OpenCode Plugins](https://composio.dev/content/best-opencode-plugins) · [MCP with OpenCode](https://composio.dev/content/mcp-with-opencode) · [Top Design Skills](https://composio.dev/content/top-design-skills) · [Best Claude Cowork Plugins](https://composio.dev/content/best-cowork-plugins)
