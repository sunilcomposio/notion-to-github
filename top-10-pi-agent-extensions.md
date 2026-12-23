---
title: "10 Best Pi Agent Extensions Worth Installing in 2027"
source: https://www.notion.so/composio/10-Best-Pi-Agent-Extensions-Worth-Installing-in-2027-43ff261a6dfe80359b87c198c1d1e9b3
notion_page_id: 43ff261a-6dfe-8035-9b87-c198c1d1e9b3
last_synced: 2026-12-23T11:16:46Z
---

A customer reports a bug in Slack. Someone opens a Linear ticket, adds a link to a GitHub pull request and asks you to investigate. What would you like Pi to do first?

I’d start by asking it to read the customer’s message and compare it with the change in the pull request. Once I know how to reproduce the bug, I’d ask Pi to write a failing test and check which other parts of the app use the same code.

Those two tasks call for different extensions. Composio gives Pi access to the original conversation and the pull request. With pi-subagents, I can ask one agent to trace the code while another checks the tests.

For this update, I picked ten extensions that help with common development tasks. I also checked where Pi’s built-in features cover the same work. If you just want to connect an MCP server, for example, Pi can already do that.

## TL;DR

| # | Pi extension | When I’d use it |
| --- | --- | --- |
| 1 | [Composio](https://pi.dev/packages/composio-x-pi) | Read tickets, messages and pull requests across connected apps |
| 2 | [pi-subagents](https://github.com/nicobailon/pi-subagents) | Split a task between agents or ask for an independent review |
| 3 | [pi-web-access](https://github.com/nicobailon/pi-web-access) | Check current docs, read PDFs and research GitHub repositories |
| 4 | [cc-safety-net](https://pi.dev/packages/cc-safety-net) | Block risky commands and restrict access to credentials |
| 5 | [pi-sleep-agent](https://pi.dev/packages/pi-sleep-agent) | Review what Pi remembers between sessions |
| 6 | [context-mode](https://github.com/mksglu/context-mode) | Search large logs and test results without filling the conversation |
| 7 | [pi-mcp-adapter](https://github.com/nicobailon/pi-mcp-adapter) | Import MCP settings from another coding agent |
| 8 | [pi-lens](https://github.com/apmantza/pi-lens) | Catch type errors and lint issues as Pi edits files |
| 9 | [rpiv-ask-user-question](https://pi.dev/packages/@juicesharp/rpiv-ask-user-question) | Choose between implementation options before Pi writes code |
| 10 | [Plannotator](https://pi.dev/packages/@plannotator/pi-extension) | Review a plan in your browser and comment on individual steps |

## How to install a Pi extension

A Pi extension can add tools, commands or menus. It can also check a command before Pi runs it. A [Pi skill](https://composio.dev/content/top-pi-agent-skills) gives the agent instructions for a particular task.

If you’re unsure whether you’ll use an extension regularly, try it for one session. For example, run this command in your terminal to try pi-web-access.

```text
pi -e npm:pi-web-access
```

If you want to keep it, install the package and check that Pi lists it.

```text
pi install npm:pi-web-access
pi list
```

Restart Pi after installation. You can also run `pi config` in your terminal to turn individual extensions on or off.

I’d add one extension at a time and try it on a task you already know how to do. Review the source first, especially if you work with private repositories or customer data. [Pi packages](https://docs.pi.dev/latest/packages) can run code on your machine, even when you load them for a single session.

## Pi's built-in features vs. extensions

| Task | When Pi's existing features are enough | When to add an extension |
| --- | --- | --- |
| MCP connectivity | Connect an individual MCP server | Import existing configurations with pi-mcp-adapter |
| Code investigation | Investigate a small change | Run independent reviews with pi-subagents |
| File editing | Make straightforward edits | Receive immediate diagnostics with pi-lens |
| Planning | Discuss a short implementation plan | Annotate individual steps with Plannotator |
| Context management | Work with short outputs | Index and search large outputs with context-mode |
| External apps | Run an existing CLI | Use Composio for managed app integrations |

## 1. [Composio](https://composio.dev/)

> ℹ️ Connects Pi to 2000+ apps like [Slack](https://composio.dev/toolkits/slack/framework/pi-agent), [GitHub](https://composio.dev/toolkits/github/framework/pi-agent), [Notion](https://composio.dev/toolkits/notion/framework/pi-agent), and [Gmail](https://composio.dev/toolkits/gmail/framework/pi-agent) with managed auth.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/01-image.png)

A Linear ticket might say “CSV export fails for large accounts.” The customer’s Slack message might tell you that it fails only when they include archived records. That detail changes the first test you write.

[Composio](https://composio.dev/) gives agents access to [2,000+ apps](https://composio.dev/toolkits) and manages authentication. With the [Composio Pi extension](https://pi.dev/packages/composio-x-pi), you can ask Pi to find the relevant messages, check the linked GitHub changes and draft a reply in the same session.

### How to install Composio in Pi

```text
pi install npm:composio-x-pi
```

If you already have a Composio API key, run `/composio-init` in Pi and enter it when prompted. Otherwise, the extension can create a Composio account on first use. You’ll still need to authorise access to your apps.

**Try this prompt**

> Read Linear issue ENG-142 and follow the Slack and GitHub links in it. List the steps to reproduce the bug, identify what changed and link to the evidence. Leave the ticket unchanged.

### When to use Composio Instant

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/02-image.png)

Sometimes the information Pi needs sits outside the apps you’ve already connected.

Suppose you're investigating a sudden increase in failed API requests. You have the incident reports in Linear and customer complaints in Slack, but you also need to check whether an upstream provider has changed its API or reported an outage.

[Composio Instant](https://composio.dev/instant) gives you access to paid services such as Exa and Firecrawl without requiring a separate API key or subscription for each provider. You can combine those services with your connected accounts in the same workflow.

**Try this prompt**

Find the API failures reported in Linear over the past seven days. Use Exa to search for related provider incidents and Firecrawl to extract relevant changes from their documentation. Compare the findings with our Slack discussions and draft an incident summary in Notion.

Instant usage is billed separately based on the tools you call.

## 2. [pi-subagents](https://github.com/nicobailon/pi-subagents)

> ℹ️ Lets Pi hand tasks to sub-agents like a scout, reviewer or worker, and run them in parallel or in a chain.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/03-image.png)

**Best for splitting work between agents.**

When I review a change that touches several packages, I usually have two questions. Which callers could break, and do the tests cover them?

[pi-subagents](https://github.com/nicobailon/pi-subagents) lets you assign those questions to separate agents and run them in parallel. You can also run agents in sequence when one needs the other’s findings. For example, a scout can locate the relevant files before a worker edits them.

### How to install pi-subagents

```text
pi install npm:pi-subagents
```

**Try this prompt**

> Run two reviewers in parallel. Ask one to find callers that depend on the old response format and the other to check test coverage. Combine their findings by file and flag anything they disagree on. Keep the review read-only.

I’d use parallel agents for independent checks. If two agents need to edit the same file, let one make the change and ask the other to review it. Each agent also makes its own model calls, so a small fix can cost more than it would in one session.

## 3. [pi-web-access](https://github.com/nicobailon/pi-web-access)

> ℹ️ Gives Pi web search, page and PDF reading, GitHub repo access and video understanding.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/04-image.png)

A code example can look correct and still fail because it uses a different version of your library. [pi-web-access](https://github.com/nicobailon/pi-web-access) lets Pi search the web, read pages and PDFs, inspect GitHub content and work with video.

I’d start with the version in the project’s lockfile. That gives Pi a specific release to check when it reads the docs.

### How to install pi-web-access

```text
pi install npm:pi-web-access
```

You can start searching through Exa MCP without supplying an API key. The [provider guide](https://pi.dev/packages/pi-web-access) covers other options, including Brave, Parallel, Tavily and Firecrawl. Some providers and features require separate credentials.

**Try this prompt**

> Check which version of Next.js this project uses. Read the official migration guide for the next major version and list the breaking changes that affect files in this repository. Link each finding to the relevant section of the guide.

For public documentation alone, I’d start here. I’d use Composio when the task also involves private messages, issues or documents.

## 4. [cc-safety-net](https://pi.dev/packages/cc-safety-net)

> ℹ️ Blocks destructive commands like `git reset --hard` and stops Pi from reading secrets like SSH keys and `.env` files.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/05-image.png)

**Best for blocking risky commands before Pi runs them.**

If you have uncommitted work, a hard Git reset can discard changes you intended to keep. [cc-safety-net](https://pi.dev/packages/cc-safety-net) checks commands before they run and can block actions such as hard resets, force pushes and deletion of important directories.

It can also restrict access to files that contain secrets, including SSH keys, AWS credentials and `.env` files.

### How to install cc-safety-net

The project requires Node.js 22 or later. To install the Pi package, run the following command.

```text
pi install npm:cc-safety-net
```

Restart Pi and run the project’s diagnostic check from your terminal.

```text
npx -y cc-safety-net@latest doctor
```

Check that the report recognises your Pi setup. I’d also review the blocked commands with your team. A rule that blocks force pushes may also interrupt a branch update you normally run by hand.

The extension checks actions against its rules. Keep using separate credentials and limit the permissions you give Pi.

## 5. [pi-sleep-agent](https://pi.dev/packages/pi-sleep-agent)

> ℹ️ Records what Pi learns in each session and saves it as permanent memory only after you approve it.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/06-image.png)

Suppose you explain that the integration tests use a local mail server and that the staging environment sends real emails. You’ll want Pi to remember that distinction when you return to the project next week.

[pi-sleep-agent](https://pi.dev/packages/pi-sleep-agent) records observations during a session and uses them to suggest what to keep. You review each suggestion before it becomes permanent.

### How to install pi-sleep-agent

```text
pi install npm:pi-sleep-agent
```

Check the prerequisites first. The package uses Python 3.10 or later, and its model-based memory review and replay features require the Claude Code CLI.

**What I’d keep**

I’d approve a stable project rule such as “Use the local mail server for integration tests.” I’d reject temporary details such as “Skip the email test until Friday.”

Review what the extension records before you use it with sensitive projects. It can store observations before you approve them as permanent memories.

## 6. [context-mode](https://github.com/mksglu/context-mode)

> ℹ️ Keeps large logs and tool output out of Pi's context, and lets Pi search them again when it needs more detail.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/07-image.png)

A failed build can produce thousands of lines of output even when a single missing dependency caused every failure. If Pi reads the full log into the conversation, it spends part of its available context on the same error over and over.

[context-mode](https://github.com/mksglu/context-mode) lets Pi process the output separately and return a smaller result. It can also index the output so you can search it again when you need more detail.

### How to install context-mode

```text
pi install npm:context-mode
```

Restart Pi. After you use the extension, run `/skill:ctx-stats` to see how much output it kept out of the conversation.

**Try this prompt**

> Use context-mode to inspect build.log. Group failures by error message, count how often each one occurs and show the first example from each group. Include line numbers so I can check the original log.

If you suspect two failures share a cause, ask Pi to retrieve the lines before each one. That’s where the searchable output comes in handy.

## 7. [pi-mcp-adapter](https://github.com/nicobailon/pi-mcp-adapter)

> ℹ️ Imports your MCP servers from Cursor, Claude Code, Codex and VS Code, and starts each server only when Pi needs it.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/08-image.png)

### Do you still need pi-mcp-adapter?

[Pi supports MCP directly](https://docs.pi.dev/latest/mcp). It can connect to servers, handle OAuth sign-in and load tool details when needed. If you’re adding one server to a fresh installation, I’d start with Pi’s built-in support.

I’d install [pi-mcp-adapter](https://github.com/nicobailon/pi-mcp-adapter) if I already had several servers set up in Cursor, Claude Code, Codex or VS Code. The adapter can import those settings and show you what it found. You can also save a sequence of tool calls and run it again as one tool.

### How to install pi-mcp-adapter

```text
pi install npm:pi-mcp-adapter
```

Restart Pi and run `/mcp-adapter setup`. Review the servers it finds and select the ones you want to use. Check Pi’s existing server list first so you don’t configure the same server twice.

I’d import one server and try a read-only request, such as listing the projects I can access. Once that works, I’d bring over the rest.

## 8. [pi-lens](https://github.com/apmantza/pi-lens)

> ℹ️ Checks each file as Pi edits it with LSP diagnostics and linters, so Pi can fix errors in the same task.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/09-image.png)

Say you rename a field in a shared TypeScript type. Pi updates the API client, but a React component still reads the old field. You might only spot the error when you run the build.

[pi-lens](https://github.com/apmantza/pi-lens) checks files as Pi writes them and can also check files that depend on them. It sends the findings back to Pi so it can fix the affected component during the same task.

### How to install pi-lens

```text
pi install npm:pi-lens
```

Language servers start by default. The [package guide](https://pi.dev/packages/pi-lens) explains which checks need local tools or project settings and which ones you need to enable.

**Try this prompt**

> Rename the customer field displayName to fullName in the internal type. Check every caller that pi-lens flags and keep the public API response unchanged. Run the affected tests and show me the final diff.

A type checker can tell you that a field exists. You still need a test to confirm the API returns the value your customers expect.

## 9. [rpiv-ask-user-question](https://github.com/juicesharp/rpiv-mono)

> ℹ️ Lets Pi ask you structured, multiple-choice questions in your terminal before it writes code.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/10-image.png)

“Add CSV export” sounds straightforward until you have to decide which rows to include. Should the export contain the current page, every matching record or only the rows the user selected?

[rpiv-ask-user-question](https://pi.dev/packages/@juicesharp/rpiv-ask-user-question) gives Pi a tool for asking those questions in your terminal. You can select an option, choose several answers when the question allows it or type your own response.

### How to install rpiv-ask-user-question

```text
pi install npm:@juicesharp/rpiv-ask-user-question
```

Restart Pi and try it in an interactive session.

**Try this prompt**

> Add CSV export to the customers table. First, check how the table handles filters and permissions. Use ask_user_question to ask me about any remaining decisions that affect the export. Wait for my answers before editing files.

I’d use this when a decision changes what users see or what data they can access. Pi can usually work out smaller details, such as where to put a new component, by reading the repository.

## 10. [Plannotator](https://github.com/backnotprop/plannotator)

> ℹ️ Opens Pi's plan in your browser, so you can comment on each step before Pi changes your code.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-10-pi-agent-extensions/11-image.png)

When a plan has twelve steps and I disagree with two of them, I’d rather leave a comment on each step than explain both changes in a long message.

[Plannotator](https://github.com/backnotprop/plannotator) opens Pi’s plan in your browser. You can highlight a passage, add a comment and send your comments to Pi. Run `/plannotator-review` to comment on specific lines in a code change.

### How to install Plannotator

The [Pi extension](https://pi.dev/packages/@plannotator/pi-extension) requires Pi 0.79.1 or later.

```text
pi install npm:@plannotator/pi-extension
pi --plan
```

If you already have a session open with the extension loaded, use `/plannotator-plan-mode` to switch modes. In plan mode, Pi can explore your repository, but it can write only to the plan file.

**Try this prompt**

> Plan a migration from the old billing API to the new one. Identify affected services, explain how we’ll test each change and include a rollback step. Open the plan for review before you start implementation.

I’d check the rollback step first. If it assumes the old API will stay available, you can flag that assumption directly in the plan and ask Pi to revise it.

## Two more Pi extensions worth considering

- [rpiv-todo](https://pi.dev/packages/@juicesharp/rpiv-todo) keeps a visible task list in your terminal. It survives a reload and stays available when Pi summarises a long conversation. I’d use it to track progress after approving a plan.
- [Piolium](https://github.com/vigolium/piolium) helps teams organise a security review of their own code. It serves a different purpose from cc-safety-net, which checks individual actions as Pi works.

## Which Pi extensions should you install first?

| If you spend most of your time… | Start with | Add another when… |
| --- | --- | --- |
| Fixing customer issues | Composio | You need pi-subagents to check several parts of the code at once |
| Updating dependencies | pi-web-access | You want pi-lens to catch affected callers as you edit |
| Debugging failed builds | context-mode | You need pi-subagents to investigate independent failures |
| Planning features | rpiv-ask-user-question | You want to comment on a longer plan in Plannotator |
| Moving between coding agents | pi-mcp-adapter | You want pi-sleep-agent to retain decisions across Pi sessions |

I’d also check cc-safety-net early if you let Pi run shell commands regularly.

## Frequently asked questions

### What are Pi Agent extensions?

[Pi Agent extensions](https://docs.pi.dev/latest/extensions) are TypeScript modules that add new capabilities to Pi. They can introduce custom tools, slash commands, keyboard shortcuts, interactive menus and automated checks. For example, pi-web-access lets Pi search the web, while pi-lens checks your code for errors as Pi edits it. [docs.earendil.com](https://docs.earendil.com/pi/latest/extensions)

### How do I install and remove Pi Agent extensions?

You can install extensions directly from npm, GitHub or a local directory using the `pi install` command. For example, to install pi-web-access, run the following command in your terminal.

```text
pi install npm:pi-web-access
```

To see all your installed packages, run:

```text
pi list
```

To remove an extension, use:

```text
pi remove npm:pi-web-access
```

If you want to try an extension for a single session before installing it permanently, use:

```text
pi -e npm:pi-web-access
```

You can find more installation options in the [official Pi packages documentation](https://docs.pi.dev/latest/packages). [docs.earendil.com](https://docs.earendil.com/pi/latest/packages)

### What is the difference between Pi Agent extensions and skills?

Extensions give Pi additional capabilities, while skills teach Pi how to approach a particular task.

For example, you can use Composio to give Pi access to GitHub and Linear, then use a skill like Superpowers to investigate a reported bug, write a regression test and verify the fix.

You can use both in the same session. I've covered some of my favourite ones in this guide to the [best Pi Agent skills](https://composio.dev/content/top-pi-agent-skills). [docs.earendil.com](https://docs.earendil.com/pi/latest/extensions)

### Does Pi Agent support MCP natively?

Yes. Pi now supports [MCP servers natively](https://docs.pi.dev/latest/mcp), including local and remote servers, OAuth authentication and on-demand tool discovery.

If you're connecting a new MCP server, I'd start with Pi's built-in support. An extension like [pi-mcp-adapter](https://pi.dev/packages/pi-mcp-adapter) is still useful if you want to import existing MCP configurations from Cursor, Claude Code, Codex or VS Code. [docs.earendil.com](https://docs.earendil.com/pi/latest/mcp)

### Are Pi Agent extensions safe to install?

Pi extensions run with your system permissions and can execute code on your machine. Depending on what an extension does, it may have access to your files, environment variables and external services.

I'd recommend reviewing the source code, checking who maintains the package and understanding what data it sends to external services before installing it. This also applies to extensions you load temporarily with `pi -e`.

If you regularly let Pi execute shell commands, [cc-safety-net](https://pi.dev/packages/cc-safety-net) can provide an additional layer of protection against destructive operations. [docs.earendil.com](https://docs.earendil.com/pi/latest/extensions)

### Can I use Pi Agent extensions with different AI models?

Yes. Most extensions work across the different models and providers that Pi supports. You can switch between available models using the `/model` command without reinstalling your extensions.

However, some extensions depend on specific models, external CLIs or provider credentials. For example, pi-sleep-agent requires the Claude Code CLI for its model-based memory consolidation and replay features. Check the extension's prerequisites if you regularly switch between providers or use local models.

## Wrapping up

For the CSV export bug we started with, I’d use Composio to find the customer’s exact steps and pi-lens to check the files Pi changes. If the fix turns into a larger refactor, I’d bring in Plannotator to review the plan.

That’s how I’d decide what to keep. Pick a task you do every week, try one extension on it and see which steps you can skip the next time.

If you already have the tools you need and want Pi to follow a consistent process, take a look at our guide to the [best Pi Agent skills](https://composio.dev/content/top-pi-agent-skills).
