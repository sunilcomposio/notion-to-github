---
title: "Best OpenCode Plugins to Improve Your Coding Flow in 2026"
source: https://www.notion.so/composio/Best-OpenCode-Plugins-to-Improve-Your-Coding-Flow-in-2026-438f261a6dfe805fb282ff3a5f271a91
notion_page_id: 438f261a-6dfe-805f-b282-ff3a5f271a91
last_synced: 2026-12-21T07:28:02Z
---

If you upgraded to OpenCode V2 and a few of your plugins stopped working, check their repositories before you spend an afternoon editing `opencode.json`. OpenCode changed its plugin API, and the [V2 migration guide](https://opencode.ai/docs/migrate-v1/) makes one thing clear. V2 can’t run a V1 plugin unless its author has adapted it.

While you’re checking for updates, it’s worth asking whether you still need each plugin. Take dev servers, for example. OpenCode can now start one in the background while it runs your tests. I’d install a terminal plugin only if I also needed the agent to interact with the running process.

That’s how I’d choose the rest of my setup, too. Here are ten OpenCode plugins and integrations I’d consider for V2, what each one adds and when I’d skip it.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/01-image.png)

## Quick picks

| # | Plugin or integration | Best for | How it works with V2 |
| --- | --- | --- | --- |
| 1 | [Composio](https://composio.dev/toolkits/composio/framework/opencode) | Working across GitHub, Slack, Linear and other apps | CLI or remote MCP server |
| 2 | [Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent) | Splitting a large task among specialist agents | Interactive installer |
| 3 | [Context7](https://github.com/upstash/context7/blob/master/packages/opencode/README.md) | Looking up documentation for a library version | Official plugin with MCP and a skill |
| 4 | [Dynamic Context Pruning](https://github.com/Tarquinen/opencode-dynamic-context-pruning) | Removing redundant tool output from long sessions | npm plugin |
| 5 | [TokenScope](https://github.com/ramtinJ95/opencode-tokenscope) | Checking token use, caching and estimated costs | npm plugin with a terminal panel |
| 6 | [Hindsight](https://hindsight.ai/oss/sdks/integrations/coding-agents) | Recalling project decisions across sessions | Coding Agents installer for V2 |
| 7 | [Plannotator](https://plannotator.ai/inbox/agents/opencode/) | Commenting on plans and code changes | Local CLI and plugin |
| 8 | [OpenCode PTY](https://github.com/shekohex/opencode-pty) | Sending input to a running terminal process | Separate `opencode-pty/v2` entry |
| 9 | [Morph Fast Apply](https://github.com/JRedeker/opencode-morph-fast-apply) | Editing several parts of a large file | Community plugin and Morph API |
| 10 | [OpenCode Browser](https://github.com/michaljach/opencode-browser) | Reproducing UI bugs and checking fixes in Chrome or Edge | V2 plugin, local MCP server and browser extension |

If you’re setting up OpenCode for the first time, I’d start with **Context7**. If you already use OpenCode every day and want to spend less on long sessions, I’d start with **TokenScope** and check what’s using the tokens.

## What changed in OpenCode V2?

In V1, you listed packages under `plugin`. In V2, you use `plugins`. Changing that key fixes the configuration, but the package also needs to support the new API.

Some maintainers now ship one package for both versions. Others provide a separate V2 entry. OpenCode PTY does this, so copying its V1 instructions into a V2 project can leave you with the right package and the wrong entry point.

| What you want to do | Where I’d start in V2 |
| --- | --- |
| Run a dev server while the agent works | Use the [shell tool’s background option](https://opencode.ai/docs/tools/) |
| Work on two branches in separate directories | Check [OpenCode’s worktree support](https://opencode.ai/docs/tools/#worktrees) |
| Give the agent a repeatable review process | Add a [skill](https://opencode.ai/docs/skills/) |
| Connect an external service | Check whether it offers an [MCP server](https://opencode.ai/docs/mcp-servers/) |
| Change how OpenCode handles tool calls or context | Look for a [V2 plugin](https://opencode.ai/docs/plugins/) |

### How I picked these tools

I looked for a specific reason to install each one, a documented setup for V2 and a simple way to check whether it helps. I also checked which tools need another account, send data to an external service or duplicate something OpenCode can already do.

I based the compatibility notes on OpenCode’s documentation, the maintainers’ setup guides and their release notes. I haven’t run all ten on the same machine. The prompts below give you a way to try each one on your own project.

## How to install OpenCode plugins

First, check which version you’re running.

```text
opencode --version
```

On V2, you can install a plugin globally from the command line. Here’s how to add Context7 and check the installed plugins.

```text
opencode plugin add @upstash/context7-opencode
opencode plugin list
```

If you want the plugin in one project, add it to that project’s `opencode.json` instead. For a global setup, you can also edit `~/.config/opencode/opencode.json`.

```text
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["@upstash/context7-opencode"]
}
```

If your config already has a `plugins` array, add the package to that array. Keep the other entries. OpenCode watches its config directories and reloads changes automatically. If a local dependency changes outside those directories, you may need to restart the service.

### How to check, update and remove plugins

Use these commands to manage global packages. The second command updates Context7, and the third removes it.

```text
opencode plugin check
opencode plugin update @upstash/context7-opencode
opencode plugin remove @upstash/context7-opencode
```

One detail I’d pay attention to is the version you put in your config.

| Package format | What OpenCode does |
| --- | --- |
| `package-name` | Keeps the installed version until you update it |
| `package-name@latest` | Follows the latest release automatically |
| `package-name@^1.2.0` | Updates within the specified version range |
| `package-name@1.2.3` | Keeps that exact version |
| Git URL with a full commit hash | Keeps that revision |

OpenCode checks packages that follow a release tag such as `latest` or a version range at startup and every 24 hours. For a team setup, I’d pin versions after testing them so everyone can reproduce the same behavior. The [plugin management guide](https://opencode.ai/docs/plugins/) covers the update rules in detail.

## 1. [Composio](https://composio.dev/cli): Connect OpenCode to 2,000+ apps

> ℹ️ Connects OpenCode to external apps, tools and services.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/02-image.png)

A ticket in Linear might describe the bug, but the customer’s example is in Slack and the earlier fix is in a GitHub pull request. Before you start debugging, you need to find all three and work out what changed.

[Composio](https://composio.dev/) gives OpenCode access to [2,000+ apps](https://composio.dev/toolkits) through its CLI or a remote MCP server. I’ve included it as an integration because you can use it directly from OpenCode without adding a native plugin to your `plugins` array.

### How to install Composio in OpenCode

You can connect OpenCode to Composio through a remote MCP server or install the Composio CLI. I’d use MCP if you want to call tools directly from an OpenCode session. If you also want to run commands and scripts from your terminal, try the CLI. You only need one of the two setups.

### Option 1. Connect the Composio MCP server

### Step 1. Add the server to your project

Open a terminal in your project directory and run this command.

```text
opencode mcp add composio --url https://connect.composio.dev/mcp
```

If you want to use Composio across all your projects, add `--global` after `composio`.

The command supplies the server name and URL for you. If your version of OpenCode shows an interactive setup screen, choose **Remote**, enter `composio` as the name and use `https://connect.composio.dev/mcp` as the URL. Select **Yes** for OAuth and **No** if it asks whether you already have a client ID.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/03-image.png)

If you prefer to edit `opencode.json`, use the [OpenCode V2 configuration format](https://opencode.ai/docs/mcp-servers/) below instead of running the command. If you already have other servers, add `composio` alongside them under `mcp.servers`.

```text
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "composio": {
        "type": "remote",
        "url": "https://connect.composio.dev/mcp"
      }
    }
  }
}
```

### Step 2. Sign in to Composio

```text
opencode mcp auth composio
```

OpenCode opens a browser window. Sign in to the Composio account you want to use, review the permissions and approve the request.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/04-image.png)

### Step 3. Check the connection

Return to your terminal and run the following command.

```text
opencode mcp list
```

Look for `composio` in the list and check its connection status. If OpenCode still asks you to sign in, run `opencode mcp auth composio` again and finish the browser step.

### Step 4. Connect your first app

Start OpenCode and ask it to check which accounts you’ve already connected.

```text
Use Composio to list my connected apps. If GitHub isn’t connected,
show me how to authorize it. Then list the five most recent open
issues in this repository with their titles and links.
```

Signing in to Composio and giving it access to GitHub are separate steps. If Composio asks you to connect GitHub, open the link, choose the right account and review the requested permissions. You can connect Linear and Slack the same way when you need them.

### Option 2. Install the Composio CLI

### Step 1. Install the CLI and sign in

Run these commands in a terminal with Bash.

```text
curl -fsSL https://composio.dev/install | bash
composio login
```

Your browser opens the Composio sign-in page. Select your account and authorize the CLI.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/05-image.png)

### Step 2. Check your account and start OpenCode

```text
composio whoami
opencode
```

Check that the CLI shows the account you intended to use. In OpenCode, try the same GitHub request above and ask it to use the Composio CLI.

You can find both setup methods and the original screenshots in [Composio’s OpenCode guide](https://composio.dev/toolkits/composio/framework/opencode).

### Try it on a bug report

Replace the issue number and channel with ones from your project.

```text
Read Linear issue ENG-142 and look for the related discussion in
#engineering on Slack. Find the GitHub pull request that last
changed this part of the code.

Compare the customer’s example with the current implementation.
Show me the steps to reproduce the bug and suggest a regression
test. Link to the ticket, the discussion and the pull request.

Wait for me to approve the plan before you edit any files.
```

This is where I’d use Composio over a single [GitHub](https://composio.dev/toolkits/github) connection. The useful part is that the agent can check the original report in [Linear](https://composio.dev/toolkits/linear) against what the team discussed in [Slack](https://composio.dev/toolkits/slack).

### Use Composio Instant to research a dependency upgrade

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/06-image.png)

Say you’re upgrading an SDK. The API reference tells you how a method works today, but you also need to know when the provider changed it and whether the old version still works.

With [Composio Instant](https://composio.dev/instant), you can use [Exa](https://composio.dev/toolkits/exa) to find release notes and [Firecrawl](https://composio.dev/toolkits/firecrawl) to read the relevant pages without setting up separate provider accounts.

```text
Read package.json and the lockfile to identify the installed
version of the payment SDK. Ask me which version I want to use.

Use Exa through Composio Instant to find the official release notes
and migration guide. Use Firecrawl to read the relevant pages.

For each breaking change, find the affected files in this repo.
Give me a table with the old API, the replacement, the file path
and a link to the source. Flag anything you couldn’t verify.
```

Instant offers 1,500+ tools through one balance. Composio gives new users \$2 in credit and adds no markup to provider prices. You can check the cost of each call in the execution logs. Your connected accounts continue to work separately.

### How to control what OpenCode can do across your team

If you’re rolling out OpenCode across your engineering team, you’ll probably want developers to read GitHub pull requests, search Slack conversations and create Linear tickets. You may also want to prevent OpenCode from merging pull requests, deleting issues or posting messages in Slack.

With [Composio’s MCP Gateway](https://composio.dev/mcp-gateway), you can manage these permissions centrally and give your team a single MCP endpoint to connect to OpenCode.

Here’s what you can control with [Composio’s governance policies](https://composio.dev/solutions/ai-agent-governance?utm_source=chatgpt.com).

- **App and action permissions.** Decide which apps and individual actions each developer, team or role can access. Composio checks these permissions before executing a tool call.
- **Audit logs.** Review which tools OpenCode called, whose account it used, whether the action succeeded or was blocked, and which policy applied.
- **Access revocation.** Connect your identity provider so that when someone leaves your organization, their agent loses access to the connected apps as well.
- **Prompt injection protection.** Enable [Composio Firewall](https://docs.composio.dev/docs/firewall?utm_source=chatgpt.com) to detect and block malicious instructions hidden in GitHub issues, Slack messages, web pages and other tool results before OpenCode reads them.

Prompt injection detection is currently experimental and runs after a tool executes, so it cannot reverse an action that has already taken place.

## 2. [Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent): Run a team of agents

> ℹ️ Adds specialist agents, lifecycle hooks and tools for large tasks.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/07-image.png)

[Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent), formerly Oh My OpenCode, adds specialist agents, background tasks and code navigation tools to OpenCode.

I’d use it for a change like moving authentication into a shared package. One agent can find every place that checks a session, another can look for missing tests and a third can review the proposed changes. The main agent can use those findings to decide what to change first.

### How to install it

```text
bunx oh-my-openagent install
```

The [installer](https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/installation.md) asks which providers you use and helps you configure the agents. Check the model assignments before you start a large task. Several agents working at once can increase your usage.

### Try it

```text
Plan a move from our current session checks to a shared auth package.
Have one agent map the call sites and another review the test suite
for missing cases. Combine their findings into a migration plan.
List the files each step affects and how we can roll it back.
```

### Oh My OpenAgent or Oh My OpenCode Slim?

[Oh My OpenCode Slim](https://github.com/alvinunreal/oh-my-opencode-slim) is a separate project that focuses on a smaller set of agents and tools. It also supports background tasks and code navigation.

| If you want to… | I’d choose |
| --- | --- |
| Customize a larger set of agents and workflow hooks | Oh My OpenAgent |
| Start with fewer agents and a smaller configuration | Oh My OpenCode Slim |
| Fix a small bug in a single file | OpenCode’s default agent |

I’d try one of the two packages at a time. If both change how OpenCode delegates a task, it’s harder to tell which configuration caused a problem.

## 3. [Context7](https://context7.com/docs/clients/opencode): Check the docs for your library version

> ℹ️ **Best for checking the API your project actually uses.**

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/08-image.png)

Ask a coding agent to configure a library and it may give you a perfectly reasonable example for the wrong major version. That’s especially frustrating when the package changed one option name or moved a method to another module.

Upstash’s [Context7 plugin for OpenCode](https://github.com/upstash/context7/blob/master/packages/opencode/README.md) adds an MCP connection and a skill that helps the agent look up library documentation.

### How to install it

```text
opencode plugin add @upstash/context7-opencode
```

Follow the authentication instructions in the repository. If you already have a Context7 API key, the plugin can read it from `CONTEXT7_API_KEY`.

### Try it

```text
Check which major version of Next.js this project uses. Use Context7
to find the matching documentation for reading cookies in a Server
Component. Compare the example with our implementation.

Show me the relevant documentation and the smallest change we need.
If the docs cover a different version, tell me before you edit.
```

**When I’d skip it**

If you’re changing an internal function and the tests already describe its behavior, you probably have enough information in the repository.

## 4. [Dynamic Context Pruning](https://github.com/Opencode-DCP/opencode-dynamic-context-pruning): Use fewer tokens

> ℹ️ Removes old context from long sessions, so you send fewer tokens to the model.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/09-image.png)

**Best for long debugging sessions that accumulate repeated logs and file contents.**

Think about the last time you fixed a failing test. You probably ran it several times, opened the same file more than once and checked the output after each change. By the end, the agent may still have several outdated copies of the same information in its context.

[Dynamic Context Pruning](https://github.com/Tarquinen/opencode-dynamic-context-pruning), or DCP, can remove redundant tool results from the context the model receives. It keeps your saved session history intact.

### How to install it

```text
opencode plugin add @tarquinen/opencode-dcp@latest
```

Run `/dcp` in OpenCode to open the panel. You can inspect context use, check the statistics and adjust manual controls. For project-specific settings, use `.opencode/dcp.jsonc`. For global settings, use `~/.config/opencode/dcp.jsonc`.

DCP added native V2 support in version 3.2.0. Version 3.2.1 fixed the `ask` permission for compression on OpenCode 2.0.29 and later. See the [release notes](https://github.com/Tarquinen/opencode-dynamic-context-pruning/releases) if you’re on an older version.

### How to tell if it helps

Use a task you repeat often, such as running a test suite and fixing a failure. Compare the input tokens, cached tokens and estimated cost with and without DCP. Keep the model and starting files the same.

A smaller request doesn’t always mean a lower bill. If pruning changes content your provider had cached, you may pay to process some of it again.

**When I’d skip it**

If most sessions end after a few requests, I’d check TokenScope before adding another plugin. The DCP maintainers also say they now release new features in Sleev first, so check their [project notes](https://github.com/Tarquinen/opencode-dynamic-context-pruning#readme) if you use several coding agents.

## 5. [OpenCode TokenScope](https://github.com/ramtinJ95/opencode-tokenscope): See where your tokens go

> ℹ️ Shows token use, cache use, context size and cost for each session.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/10-image.png)

**Best for finding out why one session costs more than another.**

A short request can generate a lot of input for the model. The agent might read a large file, load several skills and pull in thousands of lines of test output before it gives you a three-line answer.

[TokenScope](https://github.com/ramtinJ95/opencode-tokenscope) breaks down session usage by category. You can check how much context your messages, system instructions and tool results use. It also shows cache activity and estimates cost using model pricing from [models.dev](https://models.dev/).

### How to install it

```text
opencode plugin add @ramtinj95/opencode-tokenscope
```

Open a session and run `/tokenscope` for the usage panel. Use `/tokenscope-report` for the full text report.

### What to look for

| What you see | What I’d try next |
| --- | --- |
| Tool output takes up most of the context | Ask for the first failing test and its stack trace |
| The agent reads the same files repeatedly | Check whether DCP can remove duplicate results |
| The session starts with a large amount of context | Review the instructions and tools you load by default |
| Estimated cost differs from your bill | Check provider pricing, cache rates and subscription terms |

**When I’d skip it**

If your provider’s dashboard already gives you the detail you need, you may have little reason to install another usage report.

## 6. [Hindsight](https://github.com/vectorize-io/hindsight/tree/main/hindsight-integrations/opencode): Give OpenCode a long-term memory

> ℹ️ Keeps project knowledge between sessions.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/11-image.png)

**Best for remembering why your team made a decision several sessions ago.**

If you keep telling OpenCode to use pnpm, put that in [AGENTS.md](https://opencode.ai/docs/instructions/). You know the rule, and you want the agent to follow it every time.

Now suppose you spent an afternoon investigating why a migration failed on a staging database. Three weeks later, a similar error appears in another service. You want the agent to recall what you tried, which explanation you ruled out and how you fixed it.

That’s where I’d use [Hindsight](https://github.com/vectorize-io/hindsight). Its Coding Agents integration can retain project history and conversations in a memory bank for each repository. If you use more than one supported coding agent on the same repo, they can share that context.

### How to install it

For OpenCode V2, use the `opencode2` target in the [Coding Agents installer](https://hindsight.ai/oss/sdks/integrations/coding-agents).

```text
npx @vectorize-io/hindsight-coding-agents install opencode2
```

Choose Hindsight Cloud, a server you manage or a local service on your machine. Since the integration can save conversations and Git history automatically, check where your team allows you to store that data before you enable it on a work repository.

### Try it

After you finish a debugging session, start a new one in the same repository and ask:

```text
What caused the staging migration to fail last time? List the fixes
we tried, why we rejected them and which change worked. Check the
current code before recommending that we use the same fix again.
```

**When I’d skip it**

For a short project or a few permanent coding conventions, a clear `AGENTS.md` file is easier to maintain.

## 7. [Plannotator](https://github.com/backnotprop/plannotator/tree/main/apps/opencode-plugin): Review plans and code with notes

> ℹ️ Opens the agent's plans and changes in your browser, so you can add notes on them.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/12-image.png)

**Best for reviewing a plan before the agent changes your code.**

When an agent proposes a ten-step migration, I usually agree with most of it. The part I want to discuss might be a single line in step seven. In a terminal, I have to quote that line and explain which part I want to change.

[Plannotator](https://plannotator.ai/) opens the plan in a browser so you can attach a comment directly to that line. The agent receives your feedback and can revise the plan. You can also comment on a code diff.

### How to install it

Install the local command first.

```text
curl -fsSL https://plannotator.ai/install.sh | bash
```

Add the plugin to `opencode.json`.

```text
{
  "plugins": [
    { "package": "@plannotator/opencode@latest" }
  ]
}
```

Check `opencode plugin list` for Plannotator. The [OpenCode setup guide](https://plannotator.ai/inbox/agents/opencode/) also explains how to use Inbox if you want to review a request later.

### Try it

Ask the agent to plan a database migration. If the plan says “Remove the old column after the backfill,” select that line and leave a comment.

> Keep the old column until we’ve compared the row counts and confirmed that the previous app version can still read the table. Add a rollback step before you remove it.

Once the agent has made the changes, use `/plannotator-review` to inspect the diff. You can use `/plannotator-annotate` to comment on an existing document.

**When I’d skip it**

If you usually review small diffs in your editor, you may prefer to keep that workflow.

## 8. [OpenCode PTY](https://github.com/shekohex/opencode-pty): Run background processes

> ℹ️ Lets the agent run dev servers, REPLs and other long processes in the background.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/13-image.png)

**Best for programs that keep running and need input later.**

OpenCode V2’s [built-in shell tool](https://opencode.ai/docs/tools/) can already start a dev server in the background. Ask the agent to do that first if all you need is a running server for your API tests.

I’d install [OpenCode PTY](https://github.com/shekohex/opencode-pty) when the agent needs to type into a process after it starts. A Python REPL is a good example. You might want to import a module, create an object, inspect it and try a second operation on that same object.

### How to install it

Use the V2 entry in `opencode.json`.

```text
{
  "plugins": [
    { "package": "opencode-pty/v2" }
  ]
}
```

The plugin lets the agent start a terminal session, send input and read or filter its output. Run `/pty-open-background-spy` to watch active processes in your browser.

### Try it

```text
Start a Python REPL in a PTY and import our date parser. Parse the
same timestamp with two different timezone settings in that session.
Show me both results and explain the difference. Close the REPL
when you finish.
```

**When I’d skip it**

If the process runs without further input, try the native background option first.

## 9. [Morph Fast Apply](https://github.com/JRedeker/opencode-morph-fast-apply): Make file edits faster

> ℹ️ Merges the agent's code changes into your files at high speed.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/14-image.png)

**Best for changes that affect several parts of one large file.**

Suppose you add a field to a form and need to change the initial state, validation rules, submit handler and error messages. The agent can make those edits individually, but repeated blocks of similar code can make it hard to match the right lines.

The [Morph Fast Apply community plugin](https://github.com/JRedeker/opencode-morph-fast-apply) adds a `morph_edit` tool. The agent describes the changes and uses markers such as `// ... existing code ...` for unchanged sections. Morph combines those edits with the original file.

### How to install it

You’ll need a [Morph API key](https://morphllm.com/dashboard). Check [Morph’s pricing](https://www.morphllm.com/pricing) and your team’s code-sharing rules first. The service needs the original file content and the proposed changes to apply an edit.

Set `MORPH_API_KEY` in the environment that starts OpenCode. Keep the actual key out of your project config.

```text
export MORPH_API_KEY="replace-with-your-key"
```

Follow the [repository instructions](https://github.com/JRedeker/opencode-morph-fast-apply#readme) to put `morph-tools.md` in your instructions directory. Then add the package and instructions to your config.

```text
{
  "plugins": ["github:JRedeker/opencode-morph-fast-apply#v1.12.0"],
  "instructions": ["~/.config/opencode/instructions/morph-tools.md"]
}
```

The maintainer reports testing this integration on OpenCode 2.4.1. If you use another V2 release, try it on a small branch first.

### Try it

```text
Use morph_edit to add an optional company name to the signup form.
Update the initial state, validation and submit handler. Keep the
existing email validation unchanged. Show me the diff and run the
form tests.
```

**When I’d skip it**

For a single replacement, I’d use OpenCode’s built-in `edit` tool. I’d also skip Morph for files that must stay on my machine.

## 10. [OpenCode Browser](https://github.com/michaljach/opencode-browser): Let the agent test your app in Chrome

> ℹ️ **Best for reproducing a bug in the browser and checking that your fix works.**

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/opencode-plugins/15-image.png)

Say a customer tells you that the filters on your pricing page disappear when they click the back button. You can read the code that updates the URL, but I’d first want to see what happens when I follow the same steps as the customer.

[OpenCode Browser](https://github.com/michaljach/opencode-browser) lets you ask OpenCode to do that in Chrome or Edge. The [Browser MCP](https://browsermcp.io/) extension connects a browser tab to a local MCP server. The server gives the agent tools to click, type and capture screenshots. The OpenCode plugin helps the agent choose those tools and retry a task if the browser disconnects.

### How to install it

Install the [Browser MCP extension](https://browsermcp.io/install) in Chrome or Edge. I’d use a separate browser profile with a test account so the agent only has access to the sessions you need for testing.

With Node.js and npm available, add the following entries to your project’s `opencode.json`. If you already use Composio, keep its entry under `mcp.servers` and add `browsermcp` alongside it.

```text
{
  "plugins": ["opencode-browser"],
  "mcp": {
    "servers": {
      "browsermcp": {
        "type": "local",
        "command": ["npx", "-y", "@browsermcp/mcp@0.1.3"]
      }
    }
  }
}
```

Start your dev server, open the app in your browser and connect that tab through the extension. Run `opencode mcp list` to check that OpenCode can reach the server.

### Try it

```text
Open the local pricing page and select the annual billing option.
Record the URL and the price shown for the Pro plan. Open the Pro
plan details, then use the browser’s back button.

Check whether the billing option, URL and price still match.
If anything changed, take a screenshot and give me the steps
to reproduce the bug. Wait for me to review them before editing code.
```

After the fix, ask OpenCode to repeat those steps. If the bug affected more than one page, I’d also add a regression test to the project’s browser test suite so the team catches it on the next pull request.

**When I’d skip it**

If you already have a Playwright test that reproduces the bug, I’d run that test directly. I’d use OpenCode Browser when I still need to work out which clicks trigger the problem.

## Which OpenCode plugins work well together?

I’d add one plugin at a time and run the same task after each change. That way, if the agent starts making extra requests or stops using a tool, you’ll know where to look first.

| What you’re working on | What I’d try | How I’d use them |
| --- | --- | --- |
| Upgrading a library | Context7 + Composio Instant | Check the API reference, then find the release notes that explain the change |
| Investigating an expensive session | TokenScope + DCP | Identify repeated tool output, then compare token use after pruning |
| Planning a large refactor | Oh My OpenAgent + Plannotator | Ask agents to map the affected code, then review the plan before they edit |
| Fixing a recurring customer issue | Composio + Hindsight | Compare the latest ticket with earlier debugging sessions |
| Reviewing changes to a large file | Morph Fast Apply + Plannotator | Apply the edits, then inspect the diff line by line |
| Reproducing a customer’s UI bug | Composio + OpenCode Browser | Read the steps in Linear, repeat them in a local browser tab and compare the result with the customer’s screenshot |
| Debugging an interactive program | OpenCode PTY + Context7 | Reproduce the behavior in one session and check it against the library docs |

These are combinations I’d try on a small project first. Your model, permissions and package versions can affect how they work together.

## Which plugins can you skip on V2?

A few recommendations from older OpenCode lists deserve a second look.

- **Worktree plugins.** Check the built-in worktree tools before installing an extension. If your goal is to work on two branches at once, you may already have what you need.
- **Notification plugins.** Check your terminal’s notification settings first. A plugin makes more sense if you want to send an alert to another service.
- **Background process plugins.** Use the built-in shell for a dev server or a long build. Add PTY when you need to interact with the process.
- **A second agent manager.** Pick Oh My OpenAgent or Slim and use it for a few tasks before you change your setup.

Context7 is one tool I’d keep on the list. Upstash now provides a V2 plugin that installs the documentation connection and the skill together.

## OpenCode plugins vs. skills vs. MCP servers

Say you want OpenCode to review a pull request. It needs access to the PR, instructions for the review and a way for you to comment on the proposed changes.

| What you need | What to use | Example |
| --- | --- | --- |
| Access to an external service | MCP server | Read the GitHub PR and its linked Linear ticket through Composio |
| Instructions for a task you repeat | Skill | Check the tests, look for breaking changes and summarize the risk |
| A change to how OpenCode works | Plugin | Open a visual review in Plannotator and return your comments to the agent |

Some packages combine these features. Context7, for instance, uses a plugin to set up an MCP connection and a skill.

If you already have the tools and just want the agent to follow the same steps each time, start with [OpenCode skills](https://composio.dev/content/10-best-opencode-skills-that-are-actually-useful-in-2026).

## How to move Claude Code plugins to OpenCode

You can often reuse parts of a Claude Code plugin. I’d check its skills and MCP servers first because those usually take the least work.

### 1. Check the MCP servers

Find the server URL or local start command in the Claude Code plugin. Add it using [OpenCode’s MCP configuration](https://opencode.ai/docs/mcp-servers/) and check the connection with `opencode mcp list`. Review the environment variables and sign-in requirements for each server.

### 2. Reuse the skills

OpenCode can discover skills in `.claude/skills/` and `~/.claude/skills/`. Check whether it already finds the skill before you make a copy.

If the skill lives inside a plugin directory, copy the whole folder so you keep its examples, scripts and reference files. Replace the source path below with the path to your plugin.

```text
mkdir -p .opencode/skills
cp -R my-claude-plugin/skills/code-review .opencode/skills/
```

Read `SKILL.md` and check for variables such as `${CLAUDE_PLUGIN_ROOT}` and `${CLAUDE_PROJECT_DIR}`. Update any paths or tool names that depend on Claude Code. The [OpenCode skills guide](https://opencode.ai/docs/skills/) explains how it discovers and loads the files.

### 3. Adapt agents and commands

You can reuse much of the Markdown in a Claude Code agent or slash command. Compare the settings at the top of each file with OpenCode’s [agent](https://opencode.ai/docs/agents/) and [command](https://opencode.ai/docs/commands/) formats. Pay particular attention to model names, tool access and permissions.

### 4. Review each hook

Write down what triggers the hook and what it does. If it only restricts a command, check whether an OpenCode permission can do the job. If it needs to react to an event or change a tool result, use the [V2 plugin API](https://opencode.ai/docs/plugins/) to implement that behavior.

## What I’d actually install

I’d start with Context7 and TokenScope. One helps me check library APIs while I write code, and the other tells me what OpenCode sends to the model during a session.

If the task starts with a customer report in Slack or a ticket in Linear, I’d connect [Composio](https://composio.dev/toolkits/composio/framework/opencode). If TokenScope shows that repeated logs account for most of my input, I’d try DCP and compare the next few sessions.

I’d leave the rest until I had a reason to install them. The next time you have to explain an old project decision, comment on a long plan or type into a running terminal, you’ll know which one to try.

## Frequently asked questions

### What are OpenCode plugins?

Plugins are packages or local code that extend OpenCode. They can add tools, respond to events, change what the model receives or add features to the terminal interface.

### Are OpenCode plugins free?

Many community plugins are free to install. You may still pay for model usage, hosted memory, code editing or other APIs. Check the provider’s pricing before connecting a paid service.

### How do I install a plugin in OpenCode V2?

Use `opencode plugin add package-name` for a global install or add the package to the `plugins` array in your project’s `opencode.json`. Check the maintainer’s guide for required options.

### Where does OpenCode look for local plugins?

For a project, use `.opencode/plugins/`. For a global setup, use `~/.config/opencode/plugins/`. OpenCode manages downloaded package files separately, so you usually only need to edit the config.

### Do V1 plugins work on OpenCode V2?

V2 requires the new plugin API. Some packages support both versions and choose the right implementation when they load. Others require a separate entry or a newer release.

### What’s the difference between an OpenCode plugin and a skill?

A skill describes how to do a task. A plugin can change how OpenCode behaves or add a tool the agent can call.

### Can I use Claude Code plugins in OpenCode?

You can often reuse their skills and MCP servers. Review agents, commands and hooks separately because the two products use different configuration formats and APIs.

### Is Oh My OpenAgent the same as Oh My OpenCode?

Oh My OpenAgent is the current name of the project previously called Oh My OpenCode. Oh My OpenCode Slim is a separate project.

### Which OpenCode plugin helps reduce token usage?

DCP can remove redundant context. Start with TokenScope if you want to see which parts of the session use the most tokens before deciding what to prune.

### Are OpenCode plugins safe to install?

Plugins can run code on your computer. Review the source, dependencies, permissions and external services before installing one. For shared projects, pin a version or commit that your team has reviewed.

### Can I use multiple OpenCode plugins together?

Yes. Add each package to the same `plugins` array. If two plugins manage the same events or agents, test them separately before you use them together.

### How do I update or remove an OpenCode plugin?

For a global package, use `opencode plugin update package-name` or `opencode plugin remove package-name`. For a project-specific plugin, edit its entry in the project config. If you pinned an exact version, change the pin to move to a new release.

## Related reading

- [10 OpenCode skills worth using](https://composio.dev/content/10-best-opencode-skills-that-are-actually-useful-in-2026)
- [How to connect Composio MCP to OpenCode](https://composio.dev/toolkits/composio/framework/opencode)
- [Design skills for Claude Code and Codex](https://composio.dev/content/top-design-skills)
