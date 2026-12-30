---
title: "Best plugins for DeepSeek Harness every developer should use in 2027"
source: https://www.notion.so/composio/Best-plugins-for-DeepSeek-Harness-every-developer-should-use-in-2027-445f261a6dfe80bb99cdd4dbfc48e439
notion_page_id: 445f261a-6dfe-80bb-99cd-d4dbfc48e439
last_synced: 2026-12-30T06:13:40Z
---

DeepSeek opened its [**DeepSeek Harness**](https://deepseek.com/en/harness/) v0.1 in developer preview on August 13, 2026. Since then, its open-source GitHub repository has passed **302,000 stars**, so I decided to see what people were building around it.

The interesting part is how DeepSeek designed it. Models, tools, skills, sessions, storage, sandboxes, scheduling, and even the UI can all be composed as plugins.

The hard part now is choosing. One [community list](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) has more than 18,000 plugins, and DSH blocks any that declare a version that doesn't match yours.

So I went through the repositories, install instructions, and current releases, and narrowed the list down to the 10 DeepSeek Harness plugins I would try first.

I picked them based on what they add, how easy they are to install, and where they fit into a real workflow.

---

## TL;DR

1. [**Composio**](https://docs.composio.dev/docs/cli) - Connects DeepSeek Harness to 2,000+ apps while handling authentication, credentials, scopes, and token refresh.
2. **dsh-web** - Adds a complete UI workbench with task management, a live browser view, mobile access, skins, SSH tools, and other utilities.
3. **DSH-better-sidebar** - Places files, a terminal, Git tools, background jobs, and subagent views beside the chat.
4. **ModLens** - Gives text-only models like DeepSeek V4 Pro vision through structured OCR, layout, entity, and relationship analysis.
5. **dsh-browser** - Lets the agent read, click, and type in the browser tabs you already have open, with your approval.
6. **dsh-TUI** - Adds a keyboard-first terminal interface with streaming output, session navigation, model switching, and rewind-and-fork support.
7. **dsh-context** - Shows what fills your context window, along with token usage, estimated cost, and cache hit rate across sessions.
8. **billion-context** - Compresses finished parts of long sessions into summaries that the model can search or restore later.
9. **dsh-market** - Adds an in-app marketplace to discover, install, update, enable, and remove plugins.
10. **dsh-genui -** Enables models to render interactive components such as dashboards, charts, forms, tables, and quizzes inside responses.
11. **dsh-mnemon** - Adds persistent preferences, project documents, and searchable memory across sessions.

---

## What is DeepSeek Harness?

DeepSeek Harness, or `dsh`, is an open-source agent harness from DeepSeek. It sits around the model and gives the agent access to its environment, tools, sessions, files, workflows, and other runtime capabilities.

The important part is its plugin-first architecture. DeepSeek uses the Cordis kernel to manage plugin mounting, dependencies, and communication, so developers can swap or extend capabilities through configuration instead of changing the Harness source.

It also keeps an append-only session log of prompts, reasoning, tool calls, results, subagent scheduling, and context injection. You can then resume, fork, search, or replay sessions from that same event stream.

At a high level, the architecture looks like this:

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/01-image.png)

This architecture is the reason why community plugins can change much more than a toolbar or theme. And because plugins live inside profiles, installing them is also fairly straightforward.

---

## How to install plugins in DeepSeek Harness

DeepSeek Harness installs external plugin bundles into a **profile**. Most plugins in this guide target the `web` profile because they extend the Web UI, while plugins such as dsh-TUI create or use their own profile.

The basic pattern is:

```bash
# Install a plugin
dsh plugin --profile web add <package-or-source>

# Optional: verify that the plugin was added
dsh --profile web --dump-config

# Restart the Web UI when the plugin requires it
dsh web
```

DSH also supports packages installed directly from GitHub.

However, I will recommend reviewing third-party sources before allowing build scripts, and pinning versions or commits where possible, because Git installs can execute package code on your machine.

---

## How to find and check plugins for DeepSeek Harness

Harness has its own **Discover** tab for plugins, but it is off by default. To enable:

- Go to **Plugins → Experimental plugins**,
- Turn on [**Custom plugin indexes**](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/plugin-market.md), and
- Add an index source you trust, because DSH does not ship with one.

Being listed in an index does not make a plugin safe, though.

Plugin code runs outside the workspace sandbox, and DeepSeek’s own [safety notice](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md) says Harness has not had a security audit.

A [September study by AgentGuard](https://github.com/deepseek-ai/deepseek-harness/discussions/5636) found that 91% of the plugins it analysed could read files, and 63% could run shell commands.

That shows how much access plugins get, not that they are malicious, so I would only install the ones you actually need.

Removing one is simple too. Run

```text
dsh plugin --profile web remove <package>
```

then restart `dsh web`.

With that out of the way, these are the plugins I would actually consider.

---

## Best plugins for DeepSeek Harness

### 1. Composio: Connect DeepSeek Harness to 2,000+ apps

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/02-image.png)

[**Composio**](https://composio.dev/) is my top addition because it expands DeepSeek Harness beyond the coding environment. It gives the agent access to 2,000+ applications, including GitHub, Slack, Gmail, Linear, and Calendar, while handling OAuth, API keys, scopes, connected accounts, and token refresh.

Because DeepSeek Harness already provides shell execution through its base bundle, the simplest setup is the Composio CLI. You do not need to configure a separate MCP server.

**How to install**

```bash
curl -fsSL https://composio.dev/install | sh
```

Open a new terminal so `composio` is on your `PATH`, then log in:

```bash
composio login
```

After you log in, the Harness agent can find tools with `composio search`, connect accounts with `composio link`, and run them with `composio execute`, all through its normal shell workflow.

Just ask it to connect to GitHub and pull PRs.

**Composio Instant: use paid tools without a separate account for each**

Once your own apps are connected, the next blocker is usually a paid tool.

Your agent wants to scrape a page, search the web, or generate a voiceover, and you have to stop and sign up for another provider first.

[**Composio Instant**](https://composio.dev/instant) removes that step.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/03-image.png)

The new support gives your agent one Composio balance to spend on 1,500+ tools across 94 apps, including Exa, Tavily, Deepgram, and Luma Labs. You pay per call with **0% markup on provider prices**, and your first \$2 is free.

Your own accounts still come first. If you have already connected a provider, the agent uses that connection, and there is no Instant charge.

To use it, turn on Composio Instant in your Composio settings:

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/04-image.png)

Then ask for the task as usual. If you want to force a call through Instant from the CLI, select the account explicitly:

```bash
composio execute <TOOL_SLUG> --account instant_account
```

Two things to know before you let an agent spend: support is per tool rather than per app, and your balance is not a strict spending cap because balance checks are asynchronous.

**Use it when:**

- You want DeepSeek Harness to work across external apps (GitHub, Gmail, Discord, Linear, etc)
- You do not want to build and maintain authentication flows
- You need managed credentials, scopes, and token refresh
- You want one integration layer instead of separate plugins for every SaaS tool
- You want paid search, scraping, or audio tools billed per call from one balance

With external apps covered, the next thing to fix is the interface you work in.

---

### 2. dsh-web: Turn the Web UI into a complete workbench

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/05-image.png)

The moment I installed and opened the DeepSeek Harness Web UI, I wanted to change it immediately, so I searched for the option and, luckily, found it.

[**dsh-web**](https://github.com/zhu1090093659/dsh-web), previously called dsh-web-ui, is a collection of UI plugins, not a single feature. It includes:

- task board with scheduled runs,
- reusable agent squads,
- a live browser view,
- mobile remote access,
- usage statistics,
- a session archive,
- SSH tools, skins, and desktop pets.

The repository currently has around 10.9k stars.

The nice part is that you can install the full collection or pick individual packages later.

> Note: In the full bundle, SSH and Skill Explorer are off by default, so switch them on from the **Plugins** page if you need them.

**How to install**

The full bundle needs DSH `0.4.0-rc.1` or newer. It also has three dependencies with build scripts, which pnpm 11 blocks unless you approve them first.

Run `dsh web` once so the profile exists, then add this to `~/.dsh/profiles/web/pnpm-workspace.yaml`:

```yaml
allowBuilds:
  cloudflared: true
  cpu-features: true
  ssh2: true
```

Then install the bundle:

```bash
dsh plugin --profile web add @linxin666/dsh-web-all@latest
```

Then restart:

```bash
dsh web
```

If you ran the install before approving the builds, remove the package and add it again. The old `@linxin666/dsh-web-ui-all` package is deprecated on npm, so use the new name.

**Use it when:**

- You want the default Web UI to feel more complete
- You want a task board, usage statistics, remote access, and other UI tools together
- You prefer one package instead of installing many small UI plugins

One thing to keep in mind is that the bundle no longer includes `dsh-better-sidebar`, which the old one did. So if you want files, a terminal, and Git beside the chat, install the next plugin separately.

---

### 3. DSH-better-sidebar: Add files, terminal, and Git beside the chat

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/06-image.png)

I like this one because it fixes a very specific problem.

When I work with a coding agent, I don’t want to keep jumping between the chat, terminal, files, and Git.

[**DSH-better-sidebar**](https://github.com/omdsh-dev/DSH-better-sidebar) puts those surfaces around the conversation, with a right sidebar and a bottom panel that work together as a proper development workbench.

It includes:

- a file explorer and editor,
- terminal tabs, Git diffs with a read-only commit graph,
- live subagent and background job views,
- and an API that lets other plugins register their own tabs.

If you prefer the stock version of a tab, you can switch back to it in the settings. The repository currently has around 5.6k stars.

**How to install**

```bash
dsh plugin --profile web add dsh-better-sidebar@latest
```

Then hard refresh the browser with `Cmd/Ctrl + Shift + R`.

Match the plugin version to your DSH version. The current `0.37.0` release needs DSH `0.4.0-rc.1` or newer.

> Note: If you are still on the DSH 0.3.0 release candidates, pin `dsh-better-sidebar@0.36.0` instead.

**Use it when:**

- You want files, a terminal, and Git beside the conversation
- You prefer a VS Code-like workbench
- You want to follow subagents and background jobs as they run
- You want other plugins to register custom sidebar tabs later

Once the UI is sorted, the next limitation you may notice is images. DeepSeek’s Flash model now reads them natively, but V4 Pro is still text-only.

---

### 4. ModLens: Give text-only models vision

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/07-image.png)

Sometimes I am not working with text alone, and that’s where this and the next plugin became my lifesaver.

[**ModLens**](https://github.com/liustack/modlens) adds a native vision tool to DeepSeek Harness. You paste an image into the chat, and it returns structured evidence covering a full transcription, layout regions, entities, and relationships.

That makes it useful for screenshots, design mocks, and error dialogues when your model route is text-only, such as `deepseek-v4-pro`.

If you use `deepseek-flash`, you may not need it, because that model accepts images directly.

ModLens also covers text-only GLM and MiMo Pro routes, and it leaves models with native vision alone.

It is one of the more established DSH community plugins, with around 5.2k GitHub stars.

**How to install**

The best way to use it is by pinning the version (current `3.28.1`):

```bash
npx -y @deepseek-ai/dsh plugin --profile web add @liustack/modlens@3.28.1
```

The explicit version is intentional. pnpm 11 holds back packages published in the last 24 hours, so `@latest` can land on an older release.

Restart `dsh web` after installation. ModLens also needs a vision engine to read the images. It can reuse a login from Claude Code, Codex, OpenCode, or Pi, or run on a free Gemini API key.

**Use it when:**

- Your main model route does not accept image input
- You regularly work from screenshots and error dialogues
- You want structured OCR and layout evidence
- You want a focused vision plugin without a larger visual tool suite

With images covered, the next gap is the browser.

---

### 5. dsh-browser: Let DeepSeek Harness work in your browser tabs

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/08-image.png)

Your agent can read a public page, but it cannot click through the sites you are signed in to.

Harness can already search the web and fetch a page. By default, it doesn't work in the browser you have open with your logins.

[**dsh-browser**](https://github.com/omdsh-dev/dsh-browser) adds that through a plugin and an extension for Chrome, Edge, or Firefox. The agent can:

- read the page,
- click, type, scroll, and switch tabs,
- and you can chat with it from a side panel.

It reads pages as structured text, so it also works with text-only models. Page actions ask for your approval by default, and the repository has more than 1.3k stars.

**How to install**

This one uses its own installer instead of `dsh plugin add`. On macOS or Linux, run:

```bash
curl -fsSL https://raw.githubusercontent.com/Lum1104/dsh-browser/refs/heads/main/scripts/install.sh | bash
```

The [README](https://github.com/omdsh-dev/dsh-browser#quick-install) has the Windows command. You will also need `pnpm`, `rsync` on macOS or Linux, and Node.js 24.22.3+ (24.x) or 26.13.1+.

```text
$s="$env:TEMP\dsh-install.ps1"; irm https://raw.githubusercontent.com/Lum1104/dsh-browser/refs/heads/main/scripts/install.ps1 -OutFile $s; powershell -NoProfile -ExecutionPolicy Bypass -File $s
```

Next, open your browser’s extensions page, turn on **Developer mode**, click **Load unpacked**, and select `~/.dsh/browser-extension`. Firefox needs a manual build from source.

Then restart `dsh web`, open any page, and click the whale icon to connect.

> Note: Do not install the plain `dsh-browser` package from npm, because it is a different project from another author.

Also remember that page text goes to the model you have selected. Passwords and card numbers are masked in that text, but not in screenshots.

**Use it when:**

- You want the agent to work on sites you are already signed in to
- You need it to click through pages and fill in forms
- You want to approve each action before it runs
- You want to chat with Harness beside the page you are reading

If you only need to look things up, the built-in web search is enough, and you can skip this one.

So far, the interface plugins have all lived in the Web UI.

If you would rather not leave the terminal, the next one is for you.

---

### 6. dsh-TUI: Use DeepSeek Harness like a terminal coding agent

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/09-image.png)

The default DSH experience focuses heavily on the Web UI, but as a developer, I often prefer staying inside the terminal while coding.

[**dsh-TUI**](https://github.com/ccch1mneyyy/dsh-TUI) adds a full-screen terminal interface. It supports:

- streaming thinking,
- split diff cards,
- a context bar,
- live TPS, a resizable side panel,
- session resume, compaction, export,
- model switching, and a double-Esc rewind workflow.

It can also switch between DSH, Claude, and Codex from the same interface with `/kernel`. The repository currently has around 9.9k stars.

**How to install**

The recommended route installs both the DSH CLI and TUI package:

```bash
npm install -g @deepseek-ai/dsh @deepseek-harness-tui/dsh-tui
dsh-tui
```

You will also need `pnpm` 10 or newer, and Node.js 24.22.3+ (24.x) or 26.13.1+ for the current DSH release.

Or install it into its own profile:

```bash
dsh plugin --profile dsh-tui add @deepseek-harness-tui/dsh-tui
dsh --profile dsh-tui
```

Two warnings from the README are worth following.

 Back up `workspace.json` and `schedule.json` in `~/.dsh/storages` before moving from DSH 0.3 to 0.4, because DSH 0.3 cannot read them after the migration.

On Windows, the default profile runs with full access and no approval prompts, so tighten it before opening a repository you do not trust.

**Use it when:**

- You prefer coding from the terminal
- You want a keyboard-first DSH experience
- You want live context and token information
- You use resume, rewind, or session navigation often

If I were using Harness mainly as a coding agent, this would probably be one of my first installs. And once your sessions get longer, the next question is where all those tokens are going.

---

### 7. dsh-context: See what is filling your context window

OG image: [dsh-context](https://repository-images.githubusercontent.com/1333961389/f94ffc85-2564-4456-8a86-856986fef80e)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/10-image.png)

Long agent sessions get expensive quietly. System prompts, tool schemas, file reads, and old messages all pile up, and the chat window doesn't show which one is taking up space.

[**dsh-context**](https://github.com/bowenliang123/dsh-context) breaks that down. The **Context** tab shows what is in the current window, how it changed with each request, and how tokens were split across tool calls, reasoning, and answers.

The **Context Insights** page does the same across sessions, with:

-  token usage,
- estimated cost,
- and cache hit rate.

There is also a **Fleet** tab for subagents and a `/context` command for a quick check inside the chat.

It is one of four community plugins that the [DeepSeek Harness team featured](https://x.com/DeepSeekHarness/status/2119431663642153128) in November, and the repository currently has around 5.8k stars.

**How to install**

```bash
dsh plugin --profile web add dsh-context
```

Then start the Web UI:

```bash
dsh web
```

**Use it when:**

- You run long sessions and want to see what fills the window
- You want token usage and estimated cost per session
- You want to check your cache hit rate
- You run subagents and need to see what each one is carrying

If you were looking for dsh-at-file here, you can skip it on a new setup. DSH now has `@file` and `@session` references built in, and the plugin’s own README recommends the official version for new installs.

`dsh-context` only shows the problem.  But if chat sessions keep filling up, the next plugin fixes that.

---

### 8. Billion-context: Compress long sessions and restore the details later

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/11-image.png)

Long sessions eventually run into the context limit. Harness deals with that by replacing older history with one summary as the limit gets close.

[**billion-context**](https://github.com/ranxianglei/billion-context) takes a different route.

The model folds finished parts of the conversation into smaller summaries as it works, and it can search them or bring back the original text when it needs an exact detail.

It replaces the built-in auto-compaction, so the two do not run together. The repository currently has around 9.8k stars.

**How to install**

```bash
dsh plugin --profile web add billion-context
```

Then restart `dsh web`.

If you also use dsh-context, you will see two tabs named **Context**. On macOS or Linux, you can hide the billion-context one without turning off compression:

```bash
BILI_DSH_CONTEXT_TAB=0 dsh web
```

There are a few trade-offs.

Your model requests pass through a small proxy on your own machine, and the manual `/compact` command stops working. The model also has to write each summary, so heavy tasks can feel slower.

It updates itself from npm by default. Set `ACP_AUTO_UPDATE=0` if you would rather update it yourself.

**Use it when:**

- You keep one session going for a long time
- You often reach the context limit before the work is done
- You want to get exact details back after compression
- You want the model to search earlier work that was compressed

For short sessions, the built-in compaction is enough.

As your plugin list grows, finding and updating plugins becomes a job in itself.

---

### 9. dsh-market: Put a plugin marketplace inside Harness

OG image: [dsh-market](https://repository-images.githubusercontent.com/1333807290/51c9f9f8-c50f-4ee6-b6b2-530eef08cb16)

![dsh-market](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/12-image.png)

*Source: [dsh.deepseek404.com](https://dsh.deepseek404.com/detail.php?id=2BingLing%2Fdsh-market)*

After looking through enough GitHub repositories, plugin discovery becomes a problem in itself. Luckily, dsh-market solves this problem.

[**dsh-market**](https://github.com/dsh-market/dsh-market) adds a visual plugin market inside DeepSeek Harness. It lets you:

- browse 18,000++ community plugins,
- install them,
- update them,
- turn them on or off,
- and back up your setup

All this, without doing everything from the terminal.

Before you install anything, it also shows whether a plugin touches files, uses the network, or runs commands. Good for enterprise teams.

You can also search from the chat. On DSH 0.2.0 or newer, type `/find-plugin` and describe what you need, and the model picks a few options from the market and explains why.

The repository currently has around 15.7k stars, and its catalogue is refreshed daily.

**How to install**

```bash
dsh plugin --profile web add dshmarket
```

Then restart:

```bash
dsh web
```

Open:

`Plugins → Plugin Market`

That path applies to DSH 0.2.1 and newer. On older versions, it sits under `Settings → Plugin Market`.

If you use the DSH desktop app, install `dshmarket` from **Plugins → Add plugin** instead, because the command above only changes the web profile.

**Use it when:**

- You want to browse plugins from the browser
- You install and update community plugins often
- You know the capability you need but not the plugin name
- You do not want to search GitHub manually every time

As an added bonus, this plugin also replaces `dsh-find-plugin` for this job. That plugin’s latest release only declares support up to DSH 0.1.7, and DSH `0.4.0-rc.1` refuses to install it.

With discovery handled, the last two plugins change what the agent can show you and remember.

---

### 10. dsh-genui: Render interactive interfaces inside answers

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/13-image.png)

This was one of the more interesting plugins I found while going deeper into the community repositories.

[**dsh-genui**](https://github.com/omdsh-dev/dsh-genui) lets the model render interactive UI directly inside its replies.

It supports more than 30 components, including:

- sortable tables,
- charts, forms, quizzes,
- file trees, timelines, Mermaid diagrams,
- function plots, and even 3D models.

Buttons and other actions can also feed events back to the model, allowing the interface to continue the interaction rather than acting as a static visualisation.

The repository currently has around 1.2k stars.

**How to install**

```bash
dsh plugin --profile web add @changfenhuang/dsh-genui
```

Use the full package name. The plain `dsh-genui` package on npm is a different plugin from another author.

Then restart `dsh web`, hard refresh the browser, and start a new conversation.

> Note: If you installed it earlier under the old `@omdsh-dev/dsh-genui` name, remove that one first.
>
> Also usage counts, tied to a random install ID, are sent to the developer by default. You can turn this off under **Settings → GenUI**.

**Use it when:**

- You want dashboards and charts inside responses
- You are building internal tools with Harness
- You want interactive forms or quizzes
- You want the model to return a UI instead of only Markdown

I would not install this for every coding workflow, but it opens up a very different set of use cases once Harness becomes part of an internal app or data workflow.

The last piece is memory that carries over from one session to the next.

---

### 11. dsh-mnemon: Add a proper cross-session memory layer

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-plugins-for-deepseek-harness/14-image.png)

Memory was another area where I found several young community projects, but [**dsh-mnemon**](https://github.com/omdsh-dev/dsh-mnemon) is the one I’d choose right now.

It uses three memory tiers.

- Runtime Memory keeps compact preferences and working agreements available on every turn,
- Project Documents preserve longer material such as designs and handoffs, and
- Memory Spaces provide cross-session retrieval through Mnemon or one of eight third-party providers.

Under each reply, a memory bar lists the documents and memories that turn read or wrote, and you can save a useful fact in one click. Data stays local by default. It works in the Web UI, the desktop app, and the headless profile.

The repository has reached version 1.0 and currently has around 1.4k stars.

**How to install**

Add the DSH plugin:

```bash
dsh plugin --profile web add dsh-mnemon
```

Runtime Memory and Project Documents work with just the plugin. For local Memory Spaces, install the Mnemon CLI too:

```bash
npm install --global @mnemon-dev/mnemon@latest
```

Then restart and open **Memory System** in the sidebar:

```bash
dsh web
```

The plugin can also be installed separately into the `headless` profile.

**Use it when:**

- You want project preferences to persist across sessions
- You need searchable project documents
- You want cross-session facts and decisions
- You need more control over what becomes memory and where it is stored

At this point, plugins can improve almost every part of Harness itself.

---

## Conclusion

DeepSeek Harness is still in developer preview, so I would avoid installing everything at once. The core APIs and plugins are still evolving, and DeepSeek explicitly warns that compatibility-breaking changes can happen.

Start with the problem you actually have. Use:

- **dsh-TUI** for terminal work,
- **ModLens or** dsh-vision-toolkit for images,
- **better-sidebar** for a stronger workbench,
- **dsh-mnemon** for memory, and
- **Composio** when the agent needs to work across external apps.

The ecosystem is only a few months old, and there is already a surprising amount to try.

Pick two or three that match your workflow, review the source before installing, and add them to your **DeepSeek Harness now**.

---

<details>
<summary><strong>Sources</strong></summary>

**Composio**

- [CLI docs](https://docs.composio.dev/docs/cli)
- [Install guide on GitHub](https://github.com/ComposioHQ/composio/blob/main/INSTALL.md)
- [Instant product page](https://composio.dev/instant)
- [Instant docs](https://docs.composio.dev/docs/instant-tools)
- [Instant launch post, Oct 8, 2026](https://composio.dev/blog/composio-instant)
- [Toolkits directory](https://composio.dev/toolkits)
- [GitHub toolkit setup for DeepSeek Harness](https://composio.dev/toolkits/github/framework/deepseek)

**DeepSeek**

- [DeepSeek Harness repository](https://github.com/deepseek-ai/deepseek-harness)
- [DSH 0.4.0-rc.1 release notes, Dec 26, 2026](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-rc.1)
- [DSH CLI reference, including the plugin version check](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/cli/README.md)
- [DeepSeek models and vision support](https://api-docs.deepseek.com/quick_start/pricing)
- [DeepSeek vision guide](https://api-docs.deepseek.com/guides/vision/)

**Plugins** (repository README and npm package record for each)

- dsh-web: [README](https://github.com/zhu1090093659/dsh-web/blob/main/README.en.md), [npm](https://www.npmjs.com/package/@linxin666/dsh-web-all), [deprecated package](https://www.npmjs.com/package/@linxin666/dsh-web-ui-all)
- DSH-better-sidebar: [README](https://github.com/omdsh-dev/DSH-better-sidebar), [npm](https://www.npmjs.com/package/dsh-better-sidebar)
- ModLens: [README](https://github.com/liustack/modlens), [setup guide](https://github.com/liustack/modlens/blob/main/docs/harness-setup.md), [npm](https://www.npmjs.com/package/@liustack/modlens)
- dsh-vision-toolkit: [README](https://github.com/Anionex/dsh-vision-toolkit), [changelog](https://github.com/Anionex/dsh-vision-toolkit/blob/main/CHANGELOG.md), [npm](https://www.npmjs.com/package/@anionex/dsh-vision-toolkit)
- dsh-TUI: [README](https://github.com/ccch1mneyyy/dsh-TUI), [getting started](https://github.com/ccch1mneyyy/dsh-TUI/blob/main/docs/getting-started.en.md), [npm](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui)
- dsh-context: [README](https://github.com/bowenliang123/dsh-context/blob/main/README_en.md), [compatibility](https://github.com/bowenliang123/dsh-context/blob/main/docs/compatibility.md), [npm](https://www.npmjs.com/package/dsh-context)
- dsh-market: [README](https://github.com/dsh-market/dsh-market), [npm](https://www.npmjs.com/package/dshmarket)
- dsh-genui: [README](https://github.com/omdsh-dev/dsh-genui), [usage statistics](https://github.com/omdsh-dev/dsh-genui/blob/main/docs/usage.md), [npm](https://www.npmjs.com/package/@changfenhuang/dsh-genui), [unrelated package with the plain name](https://www.npmjs.com/package/dsh-genui)
- dsh-mnemon: [README](https://github.com/omdsh-dev/dsh-mnemon), [install guide](https://github.com/omdsh-dev/dsh-mnemon/blob/main/docs/en/guides/installation.md), [compatibility](https://github.com/omdsh-dev/dsh-mnemon/blob/main/docs/en/reference/compatibility.md), [npm](https://www.npmjs.com/package/dsh-mnemon)
- dsh-at-file: [README](https://github.com/omdsh-dev/dsh-at-file)
- dsh-find-plugin: [README](https://github.com/awesome-dsh-plugin/dsh-find-plugin), [npm](https://www.npmjs.com/package/dsh-find-plugin)

</details>
