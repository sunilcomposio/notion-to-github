---
title: "How to Build an AI Agent with Composio Instant (No Provider API Keys needed)"
source: https://www.notion.so/composio/How-to-Build-an-AI-Agent-with-Composio-Instant-No-Provider-API-Keys-needed-407f261a6dfe80a0b2b9ff68b8b82b57
notion_page_id: 407f261a-6dfe-80a0-b2b9-ff68b8b82b57
last_synced: 2026-12-09T11:20:42Z
---

Every time someone signs up for your product or books a demo, someone on your team usually repeats the same research.

Open LinkedIn, Google the company, check what it does, how big it is, and whether there is any recent funding or news, then decide if the lead is worth talking to.

Building an agent to automate this is easy. The annoying part is all the work around it.

You might need Hunter for email verification, Apollo for enrichment, Firecrawl for scraping, Serper for search, and Exa for deeper research. That means separate accounts, API keys, billing, and usage limits for every single provider. 😮‍💨

[**Composio Instant**](https://composio.dev/instant) simplifies this. You can call these tools through Composio and pay per call from one Composio wallet instead of setting up each provider separately. ✅

[![Composio Instant lead enrichment agent demo](https://img.youtube.com/vi/01GjavmeMhk/hqdefault.jpg)](https://www.youtube.com/watch?v=01GjavmeMhk)

So I built a **lead enrichment agent** using it.

A lead comes in through a webhook, and the agent:

- validates the email,
- enriches the person and company,
- reads the company homepage and recent news,
- scores the lead against our ICP (Ideal Customer Profile),
- writes the result to Google Sheets,
- and sends a Slack alert when the lead looks promising.

For hot leads, a second research agent goes deeper and posts a cited brief in the Slack thread.

Because these tools cost real money, you also want control over how much the agent can spend.

If you want to try the project or build on top of it, you can find the source code here:

> ℹ️ Source Code: [shricodev/composio-instant-lead-agent](https://github.com/shricodev/composio-instant-lead-agent)

Feel free to follow the guide, and if you ever get lost, you can always refer to the source code.

## What's Covered

Here's what we'll go through:

- What Composio Instant is and how it differs from a normal Composio tool call
- How to check which tools support Instant and what they cost before using them
- How one session can use paid Instant tools and your own connected accounts together
- How to check the budget before every paid call
- A fixed enrichment pipeline for every lead
- A research agent that only runs for hot leads
- What happens when the wallet is empty
- How to stop all Instant spending
- How to prevent duplicate webhooks from charging you twice
- How to compare your local cost numbers with what Composio actually charged

I'll also share a few things I found while building and testing the project.

> ⚠️ **NOTE:** Enrichment tools can return real people's data. When testing, use your own email or a public company contact address.
>
> Also, please don't commit the output. The repo ignores the SQLite database and the `out/` folder for this exact reason.

## What's Composio Instant?

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/01-image.png)

With normal Composio tools, you usually connect your own account using OAuth or an API key. Tool calls then run using that account.

Instant works differently for a set of paid data tools.

Composio already has an account with the provider, so you can call the tool without signing up for the provider yourself or managing another API key.

Each call is charged to your Composio wallet based on the tool's published price.

A few things make this useful for agents:

- **Session policy:** You choose which toolkits and individual tools a session is allowed to use through Instant.
- **Per-call cost:** With `returnInstantCharge: true`, the execution response tells you how much that call cost.
- **Mixed accounts:** One session can use Hunter through Instant and Google Sheets through your own OAuth connection.
- **Published pricing:** You can check a tool's price before calling it.

This works well for agents that need several paid data providers but don't need separate accounts for each one.

> ℹ️ Composio chooses an account in this order:
>
> 1. Your own connected account
> 2. A shared account
> 3. Instant
>
> So if the user already has an Exa connection, for example, the call can use that account instead of Instant. We'll handle this later in the project. 👇

## What We're Building

The service has two parts:

1. **Fixed Enrichment:** Runs on every lead.
2. **Deep Research:** Runs only for hot leads.

### 1. Fixed Enrichment

When someone signs up or books a demo, the service checks for duplicate events, validates their email, collects information about the person and company, and scores the lead against our ICP.

The results are saved to Google Sheets, and hot leads get a Slack alert.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/02-image.png)

This part follows a fixed sequence of calls. The model doesn't decide which tools to use, so we can calculate the maximum cost before a lead comes in.

I've set the Instant budget to \$0.30 per lead.

### 2. Deep Research

If a lead scores above our hot-lead threshold, a second agent takes over.

Claude uses Parallel, Exa, and Firecrawl to research the company further, then writes a brief with sources. The brief is added to the existing Google Sheets row and posted as a reply to the original Slack alert.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/03-image.png)

Here, the model decides what to search for, so the number of tool calls can change.

I've given this part a separate \$0.50 budget per lead and a limit on the number of model turns.

> 💁 Don't worry if this looks intimidating. We'll go through each step properly.

### Why split the agent into two parts? 🤔

Because an agent's tool usage can be hard to predict.

If you give a model a search tool and ask it to research something, it might make three calls or thirty.

Running that process on every lead would make the cost harder to control. Instead, every lead goes through the cheaper, fixed process first, and only the promising ones get deeper research.

## Tech Stack

The project uses:

- **Composio Instant** with `@composio/core` for Hunter, Apollo, Firecrawl, Serper, Parallel, and Exa
- **Composio with our own connected accounts** for Google Sheets and Slack
- **Claude** with `@anthropic-ai/sdk` and `@composio/anthropic`
- **Claude Haiku** for lead scoring
- **Claude Sonnet** for deeper research
- **Hono** for the webhook server
- **SQLite** with `better-sqlite3` for leads, duplicate checks, and cost tracking
- **TypeScript**, **zod**, and **vitest**

> 💁 `@anthropic-ai/sdk` is pinned to `0.133.x`.
>
> The latest version is 1.x, but `@composio/anthropic@0.11.6` only supports versions up to `^0.133.0`. Installing the latest SDK causes a peer dependency error.

## Prerequisites

Before getting started, make sure you have:

- **Node.js 22.22.3 or newer** and npm installed.
- **A Composio account** with a project and some Instant wallet credit (you get \$2 free credit).
- **An Anthropic API key** to use Claude for lead scoring and research.
- **A Google account** with access to Google Sheets to store enriched leads.
- **A Slack workspace** with a channel where the agent can send alerts.

You don't need separate accounts or API keys for Hunter, Apollo, Firecrawl, Serper, Parallel, or anything else we're accessing through Instant.

We'll configure the API keys, connect Google Sheets and Slack, and enable Instant in the next section.

## How to Set Up the Project

Clone the repo and install the dependencies:

```bash
git clone https://github.com/shricodev/composio-instant-lead-agent
cd composio-instant-lead-agent
npm install
cp .env.example .env
```

You'll need Node.js 22.22.3 or newer because the Composio SDK is ESM-only.

### Turn on Instant

Instant is **off by default** for every project.

In the [Composio dashboard](https://dashboard.composio.dev), go to:

**Project** -\> **Settings** -\> **Instant Toolkits**

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/04-image.png)

Turn it on, then check your wallet balance under Billing. You should have **\$2 worth of free credit** to test Composio Instant.

> 💁 Mine is a little less, because I’ve already used some of it.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/05-image.png)

> ℹ️ If Instant is disabled, session creation still works and returns `warnings: []`.
>
> The problem only appears when you execute a tool. The call fails with a 400 `ToolRouterV2_NoActiveConnection`, which looks like a missing account connection rather than an "Instant is disabled" error.
>
> You can check this without spending anything by calling:
>
> ```typescript
> session.search({ query, toolkits });
> ```
>
> When Instant is available for a toolkit, its `toolkitConnectionStatuses[]` entry includes an `instantAccount` object.

### Get a Composio API Key

Create a project API key from the dashboard and put it in:

```bash
COMPOSIO_API_KEY=
```

The key needs:

```text
session_management: write
```

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/06-image.png)

A read-only key can still run the discovery calls, but `sessions.create` later fails with:

```text
403 APIKey_InsufficientPermissions
```

### Fill in the `.env`

```bash
# 👇 .env

COMPOSIO_API_KEY=
ANTHROPIC_API_KEY=

# The workspace running this service, NOT the lead.
COMPOSIO_USER_ID=instant_demo_workspace

# Spend controls (USD)
TIER1_BUDGET_USD=0.30
TIER2_BUDGET_USD=0.50
TIER2_MAX_ITERATIONS=6
DEV_SPEND_CAP_USD=1.50
HOT_THRESHOLD=75

GOOGLE_SHEET_ID=
SLACK_CHANNEL=        # channel ID, e.g. C0ABC12345

SIGNUP_WEBHOOK_SECRET=
ADMIN_TOKEN=
```

`COMPOSIO_USER_ID` is important.

Use a fresh user ID that does not already have connected accounts for the paid toolkits.

My normal CLI user already had a Serper connection and a private Exa connection. If I used that user, those calls could run through my own API keys instead of Instant. ❌

That would also mean they wouldn't be charged to the Instant wallet, so the cost tracking in this project would no longer show the full picture.

Using a clean user such as:

```text
instant_demo_workspace
```

avoids that problem.

`DEV_SPEND_CAP_USD` sets the maximum amount the whole service can spend through Instant.

I was testing with the free wallet credit (you get \$2), so keeping this limit in place was useful.

> 💡 For Slack, use the **channel ID** instead of the channel name.
>
> `SLACK_SEND_MESSAGE` accepts both, but channel names can fail with `team_not_found` on Enterprise Grid tokens.

You can find the channel id in the channel description. 👇

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/07-image.png)

### Connect Google Sheets and Slack

Google Sheets and Slack use your own connected accounts, not Instant.

Connect them once for the workspace user:

```bash
npm run connect                      # prints OAuth links for Sheets + Slack
npm run lead -- --header --yes       # writes the CRM header row
npm run lead -- --slack-test --yes   # posts one test message
```

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/08-image.png)

Also remember to `/invite` the Slack app into the channel.

### Check Everything Before You Spend

Before running a lead, run:

```bash
npm run discover
```

The script only uses metadata endpoints, so it doesn't cost anything.

It checks that every paid tool we plan to call supports Instant, shows the published price, compares it with the maximum amount we allow for that tool, and warns if an existing connected account might be used instead of Instant.

```text
slug                                         | instant | price                                         | discount | bound
---------------------------------------------|---------|-----------------------------------------------|----------|-------
HUNTER_EMAIL_VERIFIER                        | yes     | $0.012 per billed email verification          | 50       | $0.012
HUNTER_COMBINED_ENRICHMENT                   | yes     | $0.004 per billed combined enrichment         | 40       | $0.004
APOLLO_PEOPLE_ENRICHMENT                     | yes     | Estimated $0.02 to $0.18 per person ...       | 0        | $0.18
FIRECRAWL_SCRAPE                             | yes     | $0.003 per basic page scraped                 | 79       | $0.003
SERPER_SEARCH_NEWS                           | yes     | $0.001 per credit used for news searches      | 70       | $0.002
PARALLEL_SEARCH_WEB                          | yes     | $0.001 per Fast search with up to 10 results  | 100      | $0.001
EXA_SEARCH                                   | yes     | $0.007 per search                             | 0        | $0.007
EXA_GET_CONTENTS_ACTION                      | yes     | $0.001 per page per content type              | 0        | $0.005
FIRECRAWL_MAP_MULTIPLE_URLS_BASED_ON_OPTIONS | yes     | $0.003 per basic Map call                     | 79       | $0.003

✓ All planned Instant tools are eligible and have a reviewed price bound.
```

## Core Components in the Application

Now that everything is connected, let's look at the parts of the application that actually make the agent work.

There are quite a few files in the repo, but you don't need to understand every single one. I'll focus on the pieces that matter when working with Instant and keep everything else out of the way.

> 💁 The snippets below are trimmed to the important parts. You can find the full code in the [repo](https://github.com/shricodev/composio-instant-lead-agent).

The main idea behind this entire setup is pretty simple: **every paid tool runs through Instant, and before the agent makes that call, we do a quick budget check.**

Everything else in this section builds around that. 🙌

### One File for Every Tool the Agent Can Use

The first thing I wanted was one place where I could see exactly which tools the application is allowed to call.

So every tool lives in `src/tools.ts`, along with whether it runs through Instant or through one of our own connected accounts:

```typescript
// 👇 src/tools.ts

export const TIER1_TOOLS: ToolSpec[] = [
  { slug: "HUNTER_EMAIL_VERIFIER", toolkit: "hunter", purpose: "Email validation", credential: "instant" },
  { slug: "HUNTER_COMBINED_ENRICHMENT", toolkit: "hunter", purpose: "Person + company enrichment", credential: "instant" },
  // ...APOLLO_PEOPLE_ENRICHMENT, FIRECRAWL_SCRAPE, SERPER_SEARCH_NEWS
];

export const OUTPUT_TOOLS: ToolSpec[] = [
  { slug: "GOOGLESHEETS_SPREADSHEETS_VALUES_APPEND", toolkit: "googlesheets", purpose: "Append CRM row", credential: "own" },
  { slug: "SLACK_SEND_MESSAGE", toolkit: "slack", purpose: "Hot-lead alert", credential: "own" },
];
```

If a tool isn't declared here, the agent can't see it and can't pay for it.

**Why hardcode tool names instead of discovering them at runtime?** 🤔

Because every step in this pipeline depends on a tool's exact inputs, outputs, and price.

By listing them explicitly and running `npm run discover`, I can catch a renamed tool or a pricing change before deploying instead of finding out when a real lead hits the pipeline.

### A Price Limit for Every Paid Tool

The next problem was pricing.

Composio can return published prices as text, for example:

`"Estimated $0.02–$0.18 per person enriched (1–9 credits; waterfall may cost more)"`

I don't want the application trying to interpret that string at runtime and deciding how much money is safe to spend. 🥴

So I keep a small JSON file with the maximum USD amount I'm willing to assume for every paid tool:

```json
// 👇 data/tool_price_bounds.json

"APOLLO_PEOPLE_ENRICHMENT": { "maxUsd": "0.18" }
```

The rule is: **no price limit, no call.**

If Composio changes a published price, `npm run discover` fails until I've looked at the change and updated the bound myself.

> ℹ️ The actual charges were often lower than the published prices. Hunter's verifier is published at \$0.012 and charged **\$0.00598** in my test. Firecrawl's scrape is published at \$0.003 and charged **\$0.000798**. I still use the published price as the safe maximum.

### Sessions: What the Agent Can See vs. What It Can Pay For

This was probably the most important part for me to understand when working with Instant.

A Composio session has two separate controls:

- **`toolkits`**** / ****`tools`** decide what the session can see.
- **`instant`** decides what it can pay for, down to individual tools.

Here's roughly what the Tier 1 session looks like:

```typescript
// 👇 src/composio.ts (simplified)

const session = await composio.sessions.create("instant_demo_workspace", {
  // What the session can see
  toolkits: ["hunter", "apollo", "firecrawl", "serper", "googlesheets", "slack"],

  // What it can pay for through Instant
  instant: {
    toolkits: { enable: ["hunter", "apollo", "firecrawl", "serper"] },
    tools: {
      hunter: { enable: ["HUNTER_EMAIL_VERIFIER", "HUNTER_COMBINED_ENRICHMENT"] },
      apollo: { enable: ["APOLLO_PEOPLE_ENRICHMENT"] },
      firecrawl: { enable: ["FIRECRAWL_SCRAPE"] },
      serper: { enable: ["SERPER_SEARCH_NEWS"] },
    },
    returnInstantCharge: true,
  },
});
```

In the repo, `sessionConfig()` builds this object from the lists in `src/tools.ts`, so there's only one place I need to change when I add or remove a tool.

Notice that Sheets and Slack are visible to the session, but they aren't inside the `instant` block.

That's what lets the same session use Hunter, Apollo, Firecrawl, and Serper through Instant while still using our own Google Sheets and Slack accounts.

Every lead also gets its own session.

I store those session IDs with the lead, which becomes useful later when we want to check exactly what that lead cost by filtering Composio's logs by `session_id`.

> ℹ️ The docs show forcing Instant per call with `session.execute(slug, args, { account: "instant_account" })`. In my project, that returned a 400 error with every tool I tried, while the same call without `account` worked and was routed to Instant.
>
> I'm not sure whether this was an issue on my end or Composio's, but I wanted to mention it so anyone following this guide knows it could happen.

Before every Tier 1 run, `assertInstantRouting()` calls `session.toolkits()` and stops the run if the workspace user already has its own connection for one of the paid toolkits.

### Checking the Budget Before Every Paid Call

Getting `instantCharge` back from Composio is useful, but there's one catch.

**Composio doesn't have a per-agent spend limit of its own.**

`returnInstantCharge` tells us how much a call cost after the money has already been spent.

So if I want to guarantee that one lead can't spend more than 30 cents, I need to enforce that inside the application.

Every paid call goes through a `BudgetedExecutor`.

Before the tool actually runs, it does three things:

1. Reserves the tool's maximum possible price. If that amount doesn't fit inside the remaining budget, the call never happens.
2. Runs the tool.
3. Replaces the reserved amount with what Composio actually charged.

```typescript
// 👇 src/budget.ts (trimmed)

async execute(slug: string, args: Record<string, unknown>) {
  // 1. Reserve the max price. No room in the budget, no call.
  const res = store.reserve({
    toolSlug: slug,
    amount: usdToPico(this.opts.bounds[slug].maxUsd),
    runBudget: this.runBudget, // $0.30 for Tier 1, $0.50 for Tier 2
    globalCap: this.globalCap, // DEV_SPEND_CAP_USD
  });
  if (!res.ok) throw new BudgetExceededError(slug, res.reason);

  // 2. Run the tool.
  const result = await this.opts.executor.execute(slug, args, {});

  // 3. Replace the reserved amount with the real charge.
  await this.reconcile(res.id, slug, result);
  return result;
}
```

The reservation happens inside a SQLite transaction.

That matters when multiple leads arrive at the same time because two requests can't both look at the same remaining budget and spend it independently.

With `returnInstantCharge: true`, each execute response tells us what the call actually cost:

```json
{ "amount": "0.00598", "currency": "USD", "charged_by": "composio" }
```

If that value is missing, the code falls back to the execution log using `composio.logs.get(logId)`.

The log also tells us which account actually handled the call through `metadata.credential_source`, which will be either `instant_account` or `connected_account`.

> ℹ️ In the SDK types, `instantCharge` is `unknown`, and at runtime the keys are snake_case, like `charged_by`. The `amount` is a string, so I store all money as a `bigint` of pico-dollars (1 USD = 10¹² pUSD) to avoid losing tiny decimal values.

There are a couple of edge cases worth handling too:

- **Empty wallet:** Composio returns a 402 `Metering_WalletBalanceExhausted`. The check is simply `err.status === 402`, and the reservation is released.
- **Timeout or network error:** The provider might already have completed the paid work, so I keep that amount counted until the execution logs tell me what actually happened.

> ℹ️ In my tests, failed provider calls weren't charged. A Hunter enrichment with no match and a 400 `invalid_email` both cost \$0.

### Tier 1: The Fixed Part

Now we can plug that budget layer into the actual enrichment pipeline.

Tier 1 runs for every lead, and the sequence is deliberately fixed:

```typescript
// 👇 src/pipeline/tier1.ts

// 1. Validate the email first.
const v = await ex.execute("HUNTER_EMAIL_VERIFIER", { email: lead.email });

if (r.email.disposable || r.email.status === "invalid")
  return (r.status = "rejected_email");

// 2. Person + company. Hunter first, Apollo only if Hunter has nothing.
const h = await ex.execute("HUNTER_COMBINED_ENRICHMENT", { email: lead.email });

if (!r.person && !r.company && domain) {
  await ex.execute("APOLLO_PEOPLE_ENRICHMENT", {
    email: lead.email,
    domain,
    reveal_phone_number: false,
  });
}

// 3. Homepage.
await ex.execute("FIRECRAWL_SCRAPE", {
  url: `https://${domain}`,
  formats: ["markdown"],
  onlyMainContent: true,
});

// 4. Recent news.
await ex.execute("SERPER_SEARCH_NEWS", {
  query: `"${companyName}"`,
});
```

The order matters because the calls don't all cost the same amount.

Email validation is cheap, so I do that first.

If the address is invalid or disposable, the pipeline stops there. There's no reason to start paying for enrichment on something like `test@mailinator.com`.

Hunter's combined enrichment costs \$0.004.

Apollo can cost up to \$0.18, so I only use it as a fallback when Hunter finds nothing and we have a company domain to work with.

Once enrichment is done, Claude Haiku scores the lead against the ICP rules in `data/icp.md`.

That scoring step is a single model call with **no tools**, which means it can never quietly trigger another paid Instant call.

And if something breaks halfway through, I still don't want the lead to disappear.

If the wallet runs out mid-lead, the service still writes a Google Sheets row marked `unenriched`, and a demo booking still gets a Slack message. ✅

### Tier 2: The Research Agent

Tier 1 is predictable because I decide every call in advance.

Tier 2 is different.

Here, Claude decides what it needs to research, so this is the part where I care most about the budget wrapper.

The model only gets access to the five research tools, fetched with `composio.tools.get(userId, { tools: [...] })`.

Every call it decides to make still goes through the exact same `BudgetedExecutor`:

```typescript
// 👇 src/pipeline/tier2.ts

const gated: ToolCallSession = {
  execute: async (slug, args) =>
    await ex.execute(slug, clampArgs(slug, args ?? {})),
};
```

> ℹ️ My first idea was to use the `@composio/anthropic` provider's `handleToolCalls()`. The problem is that it drops `instantCharge` from the result, so I couldn't track cost with it. Instead, I run a small Messages API loop myself and pass the wrapper above to the provider's `executeToolCall()`.

The loop itself is a normal tool-use loop, but I've added two safety rails:

- If a call is refused because the research budget is used up, the error goes back to Claude so it can finish using whatever it has already found.
- After `TIER2_MAX_ITERATIONS` turns, I make one final call with tools turned off and ask Claude to produce the final brief.

There's also `clampArgs`, which keeps the tool arguments inside the assumptions used by our price bounds:

```typescript
// 👇 src/pipeline/tier2.ts

case "EXA_SEARCH":
  a.numResults = Math.min(Number(a.numResults) || 5, 10);
  break;

case "PARALLEL_SEARCH_WEB":
  a.mode = "fast";
  break;
```

This is important because some tool prices depend on the arguments.

Exa contents costs `$0.001 per page per content type`, so asking for 20 URLs with several content types could cost a lot more than a small text-only request.

Parallel's published price also only applies to **Fast** search.

The budget check only works properly if the actual tool arguments stay inside those assumptions.

### Writing Results with Your Own Accounts

Once the research is done, the output side is much simpler.

Google Sheets and Slack run through the same Composio session:

```typescript
session.execute("SLACK_SEND_MESSAGE", ...)
```

But because they aren't inside the `instant` policy, they use the workspace's own OAuth connections instead of the Instant wallet.

The Tier 2 research brief gets posted as a thread reply under the original Slack alert and also written back into the Google Sheets row.

In one hot-lead test, the execution logs showed **10 ****`instant_account`**** calls and 6 ****`connected_account`**** calls**.

Both types of accounts were used inside the same pipeline without any extra switching code.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/09-image.png)

### Webhooks Without Paying Twice

There's another way an agent like this can accidentally cost you money: duplicate webhooks.

Webhook providers can send the same event more than once.

If I process both copies, I might end up paying twice to enrich the exact same lead.

So before any paid work starts, every incoming event is checked in SQLite:

- If the same `event_id` comes in again, it's a duplicate.
- If the same email arrives again within 24 hours (configurable), it's also treated as a duplicate.

Duplicates get a `200` response and no work is done.

### The Kill Switch

I also wanted one way to immediately stop all Instant spending if something looked wrong.

For that, the service has a single admin endpoint protected by `ADMIN_TOKEN`:

```text
POST /admin/instant {"enabled": false}
```

It does two things.

First, it saves the setting locally so every future paid call knows Instant has been disabled. Then it calls `session.update({ instant: false })` on any sessions that are already running.

With Instant turned off, a demo booking still gets a Google Sheets row and a Slack alert.

The service just skips the paid enrichment, so Instant cost stays at \$0.

> ℹ️ There is one important detail when turning Instant back on. Calling `session.update({ instant: { returnInstantCharge: true } })` does turn Instant back on, but it doesn't restore the old toolkit and tool limits, so the session could pay for every eligible Instant tool.
>
> That's why the project sends the full policy again using `sessionConfig()` when re-enabling.

### How Much Did It Actually Cost?

Once everything is running, there's one last thing I want to know.

Did my local cost tracking actually match what Composio charged?

Because every lead gets its own sessions, `npm run report` can search Composio's execution logs by `session_id` and add up `metadata.instant_charge`.

It then compares that number with what the application stored locally and with the project-wide total from `composio.experimental.usage.summary()`.

All of those are free endpoints.

## Agent in Action

Start the server:

```bash
npm start
```

Then send it a lead:

```bash
curl -X POST localhost:3000/webhooks/signup \
  -H 'content-type: application/json' \
  -H "x-webhook-secret: $SIGNUP_WEBHOOK_SECRET" \
  -d '{"event_id":"evt_123","email":"jane@acme.io","name":"Jane Doe","source":"demo_booking"}'

# 202 {"status":"accepted","leadId":"lead_…"}
```

Send the same request again and you get:

```text
200 {"status":"duplicate","reason":"event_id"}
```

with \$0 spent on the second request.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/10-image.png)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/how-to-build-an-ai-agent-with-composio-instant-no-provider-api-keys-needed/11-image.png)

If you'd rather skip the server, you can run:

```bash
npm run lead -- --email x@y.io --name "shrijal acharya"
```

It prints the expected cost first and doesn't spend anything until you add `--yes`.

Here are the actual charges from my test runs:

| Tool | Tier | Published | Actually charged | Account |
| --- | --- | --- | --- | --- |
| HUNTER_EMAIL_VERIFIER | 1 | \$0.012 | **\$0.00598** | instant_account |
| HUNTER_COMBINED_ENRICHMENT | 1 | \$0.004 | \$0 (no match, not charged) | instant_account |
| APOLLO_PEOPLE_ENRICHMENT (fallback) | 1 | \$0.02–\$0.18 | **\$0.02** | instant_account |
| FIRECRAWL_SCRAPE | 1 | \$0.003 | **\$0.000798** | instant_account |
| SERPER_SEARCH_NEWS | 1 | \$0.001/credit | **\$0.0003** | instant_account |
| EXA_SEARCH | 2 | \$0.007 | **\$0.007** | instant_account |
| EXA_GET_CONTENTS_ACTION | 2 | \$0.001/page | **\$0.001** per URL | instant_account |
| GOOGLESHEETS / SLACK | out | - | \$0 through Instant | connected_account |

In my tests:

- **Tier 1:** about **\$0.007 per lead**, or **\$0.027** when the Apollo fallback runs.
- **Tier 2:** about **\$0.01 to \$0.02** per hot lead for 2 to 3 model turns.
- **Whole development run:** **\$0.060234**.

## Conclusion

We built an inbound lead enrichment agent that uses six paid data providers without creating separate provider accounts or managing an API key for each one. 🎉

The same workflow also uses our own Google Sheets and Slack connections.

Calling the Instant tools is actually the simple part.

Most of the extra work is making sure the agent stays inside the limits we set while still giving us enough visibility into what it's doing.

The project:

- checks tool support and prices before spending,
- checks the maximum price before every paid call,
- limits tool arguments so the expected price still applies,
- checks which account each call used,
- compares the real cost after each call,
- stops duplicate webhooks before paid work starts,
- and has a kill switch for stopping Instant spending.

The actual Instant setup itself is fairly small:

```typescript
const session = await composio.sessions.create(userId, {
  toolkits: ["hunter", "googlesheets"],
  instant: {
    toolkits: { enable: ["hunter"] },
    tools: {
      hunter: {
        enable: ["HUNTER_EMAIL_VERIFIER"],
      },
    },
    returnInstantCharge: true,
  },
});

const res = await session.execute("HUNTER_EMAIL_VERIFIER", { email });

console.log(res.instantCharge);

// {
//   amount: "0.00598",
//   currency: "USD",
//   charged_by: "composio"
// }
```

Most of the rest of the project is there to make sure those paid calls stay inside the budget and are easy to track.

If you find a bug or want to improve something, feel free to open an issue or PR.

You can find the full project here: [shricodev/composio-instant-lead-agent](https://github.com/shricodev/composio-instant-lead-agent)

That's all for this one. I'll see you in the next one. ✌️
