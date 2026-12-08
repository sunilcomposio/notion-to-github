---
title: "Best Antigravity Plugins and Connectors in 2026: What to Install First"
source: https://www.notion.so/composio/Best-Antigravity-Plugins-and-Connectors-in-2026-What-to-Install-First-42cf261a6dfe80d4aee1dc141ef527d9
notion_page_id: 42cf261a-6dfe-80d4-aee1-dc141ef527d9
last_synced: 2026-12-07T13:20:29Z
---

Google Antigravity can write code on its own, but it only knows what you give it. Plugins and connectors give it your docs, your repos, your designs, and your tools. So the right few can save you hours each week, and the wrong ones fill your agent's context with tools it never uses.

Antigravity also changed a lot this fall. In September, it added a [Plugin Marketplace](https://antigravity.google/docs/marketplace/), and on October 29, partner plugins from Figma, Linear, Notion, Stripe, and others arrived. This guide covers what to install first, what to add for your stack, and how to keep your setup fast.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-antigravity-plugins-and-connectors-in-2026/01-image.png)

## The short answer

If you only install five things, install these:

1. **Composio:** one connection for the apps that aren't in the Marketplace
2. **Google Developer Knowledge:** current Google docs, so your agent stops guessing at APIs
3. **GitHub:** issues, pull requests, and code across your repos
4. **Chrome DevTools:** real browser debugging for frontend work
5. **Context7:** current docs for the libraries you use

Then add plugins for your stack, such as Figma for design, Linear or Jira for planning, and Supabase or Firebase for your backend.

## Plugins, MCP servers, and skills: what's the difference?

Antigravity uses three words, and they overlap:

- **An MCP server** connects your agent to an outside tool or data source, such as GitHub or a database.
- **A skill** gives your agent instructions for a type of task, such as "how to write a Stripe checkout."
- **A plugin** packs these together. One plugin can hold MCP servers, skills, rules, hooks, and subagents.

So a plugin usually gives you more than a bare MCP server. For example, the Notion plugin adds the Notion MCP server, plus skills for specs, meeting prep, and project updates.

## How to install them

**In the Antigravity App:** Click **Customizations** in the sidebar, and then click **Marketplace**. Find a plugin, and click **Add**. If the plugin needs an account, Antigravity asks you to sign in.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-antigravity-plugins-and-connectors-in-2026/02-image.png)

**In the Antigravity CLI:** Type `/plugin` to open the plugin manager, or install from your shell:

```text
agy plugin install firebase
agy plugin install stripe@antigravity-plugins-partners
```

Plugins that you install in the App also show up in the CLI.

**In the Antigravity IDE:** Click **…** at the top of the agent panel, and then select **MCP Servers**. This opens the MCP Store, where you can install supported servers.

**For a server that isn't listed:** Add it to `mcp_config.json`. Google's [MCP docs](https://antigravity.google/docs/mcp/) list every setting you can use. Use `~/.gemini/config/mcp_config.json` for all your projects, or `.agents/mcp_config.json` for one project. Commit the project file, and your team gets the same setup.

## Install these first

## Start here: connect your apps

## 1. Composio

The Marketplace covers dev tools well. But your work also lives in Gmail, Slack, HubSpot, Salesforce, Google Sheets, and [many other apps](https://composio.dev/toolkits). Most of these have no Antigravity plugin, and each one needs its own server and sign-in.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-antigravity-plugins-and-connectors-in-2026/03-image.png)

Composio gives your agent one MCP connection to nearly 2,000 apps. It handles OAuth for each app, so you sign in once, and Composio refreshes the tokens. It also loads only the tools your agent needs for each task, so it doesn't fill the context with tools you never use. And you can connect more than one account for the same app, such as a work Gmail and a personal Gmail.

Get your API key from the [Composio dashboard](https://dashboard.composio.dev/), and then add this to `mcp_config.json`:

```json
{
  "mcpServers": {
    "composio": {
      "serverUrl": "https://connect.composio.dev/mcp",
      "headers": {
        "x-consumer-api-key": "YOUR_COMPOSIO_API_KEY"
      }
    }
  }
}
```

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-antigravity-plugins-and-connectors-in-2026/04-image.png)

For full setup steps, read [how to connect Composio to Antigravity](https://landing.composio.dev/toolkits/composio/framework/antigravity).

Then ask your agent to connect an app, for example: "Connect my Slack to Composio." It gives you a sign-in link.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-antigravity-plugins-and-connectors-in-2026/05-image.png)

Composio also has [Instant](https://composio.dev/instant) tools, such as web search, voice, and company enrichment. Your agent can use them with no account at each provider, and it pays per call from your Composio balance. New accounts get \$2 to start.

Use it for tasks like these:

- "Summarize the bug reports in our #support Slack channel, and open a GitHub issue for each one."
- "Find the customer in HubSpot who reported this error, and draft a reply in Gmail."

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-antigravity-plugins-and-connectors-in-2026/06-image.png)

These help almost every developer, whatever you build.

## 2. [Google Developer Knowledge](https://developers.google.com/knowledge/mcp)

Your agent learned from old data, so it sometimes writes code for APIs that changed. This server lets it search and read Google's current docs for Android, Firebase, Google Cloud, Google Maps Platform, and Antigravity itself. It uses your Google sign-in, so you don't need an API key.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-antigravity-plugins-and-connectors-in-2026/07-image.png)

Install it from the Marketplace, or run:

```text
agy plugin install google-developer-knowledge
```

Then ask your agent to check the docs before it writes code, for example: "Look up the current Firebase Auth docs, then add Google sign-in."

## 3. [GitHub](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-antigravity.md)

The GitHub MCP server lets your agent read issues, review pull requests, and work across repos. [GitHub recommends its hosted server](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-antigravity.md) with a personal access token. Add this to `mcp_config.json`:

```json
{
  "mcpServers": {
    "github": {
      "serverUrl": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_GITHUB_TOKEN"
      }
    }
  }
}
```

It adds a lot of tools. So use `enabledTools` to keep only the ones you need, and give the token only the access it needs.

## 4. [Chrome DevTools](https://antigravity.google/docs/build-with-google/#chrome-devtools)

Antigravity's browser agent already drives Chrome. The Chrome DevTools plugin adds real debugging: it reads console errors and network requests, and it runs performance traces. So your agent can find out why a page is slow, and it doesn't have to guess.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-antigravity-plugins-and-connectors-in-2026/08-image.png)

```text
agy plugin install chrome-devtools-plugin
```

## 5. Context7

Developer Knowledge covers Google's docs. Context7 covers everything else: it gives your agent current docs for thousands of open-source libraries, such as React, Next.js, and Prisma. Add it to `mcp_config.json`:

```json
{
  "mcpServers": {
    "context7": {
      "serverUrl": "https://mcp.context7.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_CONTEXT7_KEY"
      }
    }
  }
}
```

The key is free, and it raises your rate limits.

## Add plugins for your stack

Install these based on the tools your team uses. Each one below is in the Antigravity Marketplace.

## Design

**Figma** turns Figma designs into code, maps your components with [Code Connect](https://github.com/figma/mcp-server-guide), and lets your agent create or edit Figma files.

```text
agy plugin install figma@antigravity-plugins-partners
```

**Canva** lets your agent create, resize, and brand-check designs. It suits marketing pages and social graphics more than app UI.

## Planning and docs

[**Linear**](https://linear.app/docs/mcp) lets your agent create, update, and search issues, projects, and documents. For example, it can open an issue for each `TODO` in your code.

```text
agy plugin install linear@antigravity-plugins-partners
```

**Atlassian** connects Jira, Confluence, and Bitbucket. Pick it if your team plans in Jira and writes specs in Confluence.

[**Notion**](https://developers.notion.com/docs/notion-mcp) connects your Notion workspace, and its skills help your agent write specs, prep for meetings, and update project trackers.

```text
agy plugin install notion@antigravity-plugins-partners
```

**ClickUp** joined the Marketplace in November, for teams that manage tasks there.

## Backend and data

[**Firebase**](https://antigravity.google/docs/build-with-google/#firebase-bundle) gives your agent access to Firestore, Auth, security rules, and Cloud Functions. So it can read your real rules and data, and it doesn't have to guess.

```text
agy plugin install firebase
```

**Supabase** lets your agent read your Postgres schema, run queries, and manage your project. Review its write actions before you approve them.

**BigQuery and Google Cloud** have [managed MCP servers](https://cloud.google.com/bigquery/docs/use-bigquery-mcp) for BigQuery, Cloud SQL, Spanner, AlloyDB, Bigtable, and GKE, and you can install them from the MCP Store. They use your Google Cloud credentials, and you still pay for the queries they run. So start with a read-only role.

[**Dart and Flutter**](https://antigravity.google/docs/build-with-google/#dart-and-flutter) adds Flutter skills, rules, custom agents, and the Dart MCP server, if you build mobile or cross-platform apps.

## Deploy and monitor

[**Vercel**](https://github.com/vercel/vercel-plugin#readme) adds skills for Next.js and the AI SDK, plus the Vercel MCP server, so your agent can deploy and check your projects.

```text
agy plugin install vercel-plugin@antigravity-plugins-partners
```

[**Datadog**](https://github.com/datadog-labs/antigravity-plugin) lets your agent query logs, metrics, traces, and dashboards in plain language. That helps when you debug a production issue.

```text
agy plugin install datadog@antigravity-plugins-partners
```

**Cloudflare**, **Grafana Cloud**, and **SonarQube** also joined the Marketplace in November. Search for them in **Customizations \> Marketplace**.

## Payments and auth

[**Stripe**](https://docs.stripe.com/mcp) lets your agent manage products, prices, payment links, subscriptions, and invoices, and it can search Stripe's docs. Use a test-mode key while you build.

```text
agy plugin install stripe@antigravity-plugins-partners
```

**Clerk** and **Auth0** help your agent add sign-in, multi-factor authentication, single sign-on, and user roles to your app.

## Web search and browsing

Antigravity has a built-in browser, but it doesn't search the web on its own. For live web results, add a search tool. [**Parallel**](https://parallel.ai/articles/best-mcp-servers-for-antigravity) has an MCP server that you can use without a key at lower rate limits. You can also use Exa or Tavily through [Composio Instant](https://composio.dev/instant), with no account at each provider.

## Keep your setup fast and safe

More connectors don't always make a better agent. Use these settings to keep your agent fast and safe:

- [**Let Antigravity load tools lazily**](https://antigravity.google/docs/mcp/#tool-loading-lazy-vs-eager)**.** By default, Antigravity loads a tool's full details only when the agent needs it. This keeps your context small. Mark a tool as `"eager": true` only if your agent uses it in almost every task.
- **Trim big servers.** Use `enabledTools` to keep only the tools you need, or `disabledTools` to hide the ones you don't. This matters most for GitHub.
- **Keep approvals on.** By default, every MCP tool asks for your approval before it runs. Allow a tool only after you trust it, with a rule such as `mcp(github/*)`.
- **Raise the timeout for slow tools.** Each tool call stops after 3 minutes by default. Set `timeoutSeconds` for a server whose tools need longer, such as a big database query.
- **Install only from sources you trust.** Google reviews Marketplace plugins. You can also install a plugin from any GitHub repo, so read it before you install it.
- **Check your account type.** On business and enterprise accounts, quick sign-in after you add a plugin isn't available yet, and the agent can't suggest plugins in chat yet.

## Frequently asked questions

## What's the difference between the Marketplace and the MCP Store?

The Marketplace is in the Antigravity App and CLI. It has plugins, which can bundle MCP servers, skills, rules, and subagents. The MCP Store is in the Antigravity IDE, and it has MCP servers only.

## Can I add an MCP server that isn't in the Marketplace?

Yes. Add it to `mcp_config.json`. Antigravity supports local servers with `command`, and remote servers with `serverUrl`. Remote servers must use the Streamable HTTP transport.

## Do plugins from the App work in the CLI?

Yes. Plugins that you install in the Antigravity App also show up in the CLI's Installed tab.

## How do I connect Gmail, Slack, or HubSpot to Antigravity?

Most of these apps have no Antigravity plugin. You can connect each one through its own MCP server, if it has one. Or you can add Composio, which connects nearly 2,000 apps through one MCP server.

## Do I need an API key for every connector?

No. Google's servers use your Google sign-in. Many partner plugins, such as Linear and Notion, use OAuth, so you sign in through your browser. Others, such as GitHub and Context7, need a key or token in `mcp_config.json`.

## Can I build my own Antigravity plugin?

Yes. Write a `plugin.json` file, add your skills, MCP servers, and rules, and then check it with `agy plugin validate`. To list it in the Marketplace, fill out Google's interest form.

## Related Guides:

- [Best MCP gateways for developers](https://composio.dev/content/best-mcp-gateway-for-developers): connect agents to many tools through one endpoint.
- [Best Claude connectors](https://composio.dev/content/best-claude-connectors): the connectors that help with everyday work in Claude.
- [Best n8n alternatives](https://composio.dev/content/top-n8n-alternatives): workflow tools for AI automation.

## Sources

- [Antigravity Marketplace docs](https://antigravity.google/docs/marketplace/)
- [Antigravity MCP docs](https://antigravity.google/docs/mcp/)
- [Antigravity changelog](https://antigravity.google/docs/changelog?tab=hub)
- [Google Developer Knowledge MCP](https://developers.google.com/knowledge/mcp)
- [Best MCP servers for Antigravity (Parallel)](https://parallel.ai/articles/best-mcp-servers-for-antigravity)
- [Connect Antigravity to Google's Data Cloud](https://cloud.google.com/blog/products/data-analytics/connect-google-antigravity-ide-to-googles-data-cloud-services)
- [How to integrate Composio with Antigravity](https://landing.composio.dev/toolkits/composio/framework/antigravity)
