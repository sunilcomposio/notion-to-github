---
title: "How to migrate Pipedream workflows to Composio"
source: https://www.notion.so/composio/Pipedream-to-Composio-432f261a6dfe805a89d6d6ccf85b2b3e
notion_page_id: 432f261a-6dfe-805a-89d6-d6ccf85b2b3e
last_synced: 2026-12-10T13:56:44Z
---

On September 30, Pipedream [announced](https://pipedream.com/docs/workflows) they will be shutting down Workflows and String on March 31, 2027, and a month after that it deletes everything in them, including your connected accounts and their OAuth tokens.

If you're an existing Pipedream customer, this is the right time to migrate your workflows to an ideal provider that replaces most of what you'll need.

We believe Composio is the strongest option whether you run integrations inside your own product, where each customer connects their own accounts, or automations your own team runs on its accounts. It covers 2,000+ apps, with ready-made actions and triggers for each, and handles account connections (OAuth and API keys), token refresh and event delivery for every account.

This is a migration guide for teams looking at Composio as their Pipedream alternative. It covers both kinds of migration: a multi-tenant SaaS app, where each customer connects their own accounts , and an internal automation your team runs on its own accounts. For each one, we've documented every step, from exporting the old workflow to switching over.

> **A note on the outage:** Pipedream has been offline since a [security incident](https://status.pipedream.com/) on December 4. Security incidents are brutal to deal with, and we hope their team is back up and running soon. While Pipedream is down, you can't export your workflows or copy their data, but you can still start: reconnect accounts in Composio, rebuild any workflows whose code you have outside Pipedream, and set up triggers against a test channel. Run the export as soon as Pipedream is back.

**In this guide**

- What's happening to Pipedream Workflows: shutdown timeline and what the export includes
- What Composio replaces in a Pipedream workflow: side-by-side ownership map
- How a migration runs: the 7-step playbook
- Hands-on: rebuilding Acme Desk's issue alerts on Composio: multi-tenant SaaS app example
- Internal Workflow migration: moving a support inbox to Linear and Slack: internal automation example
- FAQs: cost, security, customer reconnects and Pipedream Connect

## What's happening to Pipedream Workflows

Almost a year after Workday's acquisition, Pipedream is shutting down Workflows. Workflows is now in maintenance mode: existing workflows keep running normally through March 31, 2027, but there are no new signups or features.

Here's the timeline of events

| Date | What happens |
| --- | --- |
| Sep 30, 2026 | Workflows and String go into maintenance mode, but existing workflows keep running. |
| Now until Mar 31, 2027 | Workflows run as usual, and you can export each project with the Export Workflows tool. |
| Mar 31, 2027 | Workflows and String shut down and paid Workflows subscriptions end. |
| Apr 30, 2027 | Pipedream deletes all Workflows data for good, including credentials and OAuth tokens. |

Pipedream Connect, which is their API, MCP servers and API proxy for developers, isn't part of the shutdown. But if you run Workflows for your own users through Connect, those are still workflows, so they stop too.

You can [export the workflows](https://pipedream.com/docs/workflows/export-workflows) in a project to a ZIP archive. The archive has one JSON file for each workflow, which describes its triggers, steps, code, configured props, and control flow.

- **The export contains:**
  - The triggers, steps, code and control flow of the last deployed version of each workflow.
  - The name of each prop.
  - A `manifest.json` file. This file shows all the workflows and the values that you must enter again.
- **The export does not contain:**
  - The values of configured props. The export changes each value to `<redacted>`.
  - The credentials and OAuth tokens of connected accounts.
  - Secrets and environment variables.
  - Data stores, File Store files and event history.

If an item is only in Workflows, you must connect the accounts again and enter the secrets again on the new platform.

## What Composio replaces in a Pipedream workflow

Composio takes over the integration layer of a workflow, which is every part that connects to another app, signs in to it or listens for its events. The schedule, the canvas and the glue logic move into the team's own code, and later on an AI agent can take those over too.

| Part of the Pipedream workflow | Who handles it after the move | How |
| --- | --- | --- |
| Connected accounts and OAuth | Composio | Connect Links, token refresh, and the customer's own brand on the consent screen |
| Action steps | Composio | Each step becomes a tool, like `SLACK_SEND_MESSAGE` |
| App-event triggers | Composio | Signed webhooks that get retried if a delivery fails |
| Custom API calls | Composio | Proxy Execute adds the user's token to the request |
| Schedules | The team's own code | A cron job on Vercel, AWS or Cloudflare |
| HTTP triggers | The team's own code | Their own API endpoint |
| If/else and switch steps | The team's own code | Plain code, or an AI agent with written rules |
| Env vars and data stores | The team's own code | Their secrets manager and database |
| Connect's external_user_id | Composio | The same ID becomes the user ID you pass to Composio |
| Visual canvas and run history | The team's own monitoring | Each Composio tool call is logged with an ID |

Composio is a good fit for teams that are fine owning a bit of code, whether that's SaaS teams running workflows for their own customers or internal automations a team runs on its own accounts. If a team wants no code at all, a drag-and-drop visual workflow builder will suit them better.

## How a migration runs

A typical migration takes seven steps, and it's easiest to do one workflow at a time. Start well before the March 31, 2027 shutdown, so you have time to test and fix problems.

1. Export everything from Pipedream. Each export covers one project and holds up to 500 workflows or 256 MB. If Pipedream is still down, start from your own code and export once it's back. For each project:
  1. Open the project in Pipedream and select **Settings**.
  2. Click **Export Workflows** at the bottom of the panel. Pipedream builds the archive in the background.
  3. Download `project_export-<project_id>.zip` from the project's **File Store**. The export is saved there, so your plan must include File Stores.
  4. Open `manifest.json`. It lists every workflow in the project, including any that weren't exported, and its warnings show what you'll need to re-enter.
2. Sort the workflows. Delete the unused ones and keep rule-based ones (billing, compliance, syncs) as plain code. Workflows with long waits or human approvals also need a job queue or workflow engine.
3. Reconnect the accounts. Each user reconnects through a Composio Connect Link with your branding. API keys for apps like SendGrid and PostHog can be [imported directly](https://docs.composio.dev/docs/authentication/importing-existing-connections) instead, but rotate any key that was stored in Pipedream first.
4. Carry over secrets and data. Re-enter or copy what the export leaves out (see above) before April 30, 2027, including any record of what a workflow already processed.
5. Rebuild the steps as tool calls. Each action becomes one Composio tool call (see the [toolkits catalog](https://docs.composio.dev/toolkits)), and custom API code goes through Proxy Execute.
6. Move the triggers. App events become Composio webhooks to your endpoint, and schedules become cron jobs. Reply within 3 seconds and use the `webhook-id` to skip [retried deliveries](https://docs.composio.dev/docs/setting-up-triggers/subscribing-to-events#delivery-and-retries), as in Step 5 of the example.
7. Test, then switch. Compare a week of output in a test channel, including repeated events and failed writes. Then pause (don't delete) the Pipedream workflow, turn on the new one and catch up the gap. Step 7 of the example shows this per customer.

## Hands-on: rebuilding Acme Desk's issue alerts on Composio

This is a migration demo for a support tool called Acme Desk. Support teams use it to answer customer tickets and keep track of the engineering issues behind them.

When an issue in a customer's GitHub repo is opened, closed or reopened, Acme Desk updates its support record for that issue and posts the change to that customer's Slack channel.

The full working code for this example, including the original Pipedream steps and a local dashboard, is in the [blog-demos repo](https://github.com/composio-community/blog-demos/tree/main/migrate-pipedream-workflows-to-composio).

After the migration, Composio watches each customer's repo and posts through each customer's own Slack account, and Acme Desk keeps three small pieces of its own: a receiver for Composio's webhooks, a database with the support records, and a worker that sends the Slack messages.

### The Pipedream workflow you're moving

Each customer had their own copy of this workflow, set up with their customer ID (their `external_user_id` in Pipedream Connect). It has four steps, and the repo's [`pipedream/`](https://github.com/composio-community/blog-demos/tree/main/migrate-pipedream-workflows-to-composio/pipedream) folder has the code for each one:

1. The GitHub "New or Updated Issue" trigger on the customer's repo, filtered to `opened`, `closed` and `reopened`.
2. `update_support_record`, a Node.js step that saves the issue's newest state in a Pipedream Data Store.
3. `post_to_slack`, which posts the change through a "Bot for Slack" connection.
4. `record_receipt`, which saves Slack's receipt for every message it sent.

### Where each part goes

| On Pipedream | In the Composio version |
| --- | --- |
| GitHub "New or Updated Issue" trigger | Two triggers per customer: one for new issues, and one for closed and reopened ones |
| GitHub's signature check | `composio.triggers.parse()`, which checks Composio's signature |
| `update_support_record` and the Data Store | The receiver and the app's own database, saved in one transaction |
| Bot for Slack connection | The customer's own Slack connection, made through a Connect Link |
| `post_to_slack` | A worker that calls `SLACK_SEND_MESSAGE` |
| `record_receipt` | A row in the app's message table, with Slack's message timestamp |
| `external_user_id` | The same ID, used as the Composio user ID |

### What Composio does and what you set up

Here's the path an issue takes from the customer's GitHub repo to their Slack channel once the move is done, and who handles each part of it:

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/pipedream-to-composio/01-composio-github-slack-diagram.png)

Composio handles everything that touches GitHub and Slack: each customer's sign-in, keeping their tokens fresh, watching their repo with two triggers, delivering events with retries, and posting through their own Slack account. Every one of those calls is logged too, so you can see what was sent and for which customer.

Your portion is smaller, and most of it happens once:

- Set up once: a Composio project and API key, an auth config for GitHub and one for Slack, and the URL Composio sends events to (Step 2).
- Per customer: a Connect Link for GitHub and Slack (Step 3), and their two triggers once they pick a repo (Step 4).
- Your code: the receiver, the database and the worker (Step 5). In the repo that's `src/receiver.ts`, `src/store.ts` and `src/worker.ts`.

### Step 1: List the customers and export the workflow

Pull every customer who has GitHub issue alerts turned on, with their customer ID, repo and Slack channel. Each of them will reconnect GitHub and Slack once, and this list is what you'll work through at the end.

Then export the workflow's project, as in step 1 of How a migration runs.

Also keep the receipts the workflow's `record_receipt` step saved in its Data Store, since Step 7 imports them so Composio doesn't post anything Pipedream already sent.

### Step 2: Set up Composio once

This step is done one time for your whole app, not per customer. To follow along you need Node.js 24 or newer, a test GitHub repo, a Slack workspace with a test channel, and a way to reach your laptop over HTTPS.

1. Create a project in the [Composio dashboard](https://dashboard.composio.dev) and copy its API key.
2. Add an auth config for GitHub and one for Slack. Composio's managed apps are fine for testing, and with your own OAuth app customers see Acme Desk on the consent screen. With the managed Slack app, messages are posted as the person who connected Slack, so use Composio's [Slackbot toolkit](https://docs.composio.dev/toolkits/slackbot) or your own Slack app if you want them to come from a bot.
3. Copy `.env.example` to `.env` and fill in `COMPOSIO_API_KEY`, `GITHUB_AUTH_CONFIG_ID` and `SLACK_AUTH_CONFIG_ID`.
4. Start a tunnel to port 3000 so Composio can reach your laptop, then tell Composio where to send events:

```bash
git clone https://github.com/composio-community/blog-demos.git
cd blog-demos/migrate-pipedream-workflows-to-composio
npm ci
cp .env.example .env   # then fill in the three values above

# in a second terminal
cloudflared tunnel --url http://localhost:3000

npm run register-webhook -- https://<your-tunnel>
```

It prints a `COMPOSIO_WEBHOOK_SECRET=` line to copy into `.env`, which the receiver uses to check that every event really came from Composio. A Composio project has one webhook URL, so this replaces any URL set before. Free tunnel names stop working when the tunnel stops, and Composio then refuses the old URL, so start a new tunnel and run this again.

### Step 3: Connect a test customer to GitHub and Slack

```bash
npm run connect -- customer_123
```

Open both links it prints and sign in to GitHub and Slack. Use the same customer ID you passed to Pipedream as `external_user_id`.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/pipedream-to-composio/02-image.png)

In a product, these links sit behind the "Connect GitHub" and "Connect Slack" buttons on your settings page, and this is the screen the customer lands on before GitHub's own sign-in.

In the code, a session is Composio's way of saying "act as this customer". You create one with the customer's ID, and everything you do through it uses that customer's own accounts.

```typescript
// src/composio.ts
import { Composio } from "@composio/core";

export const composio = new Composio({ apiKey: process.env.COMPOSIO_API_KEY });

// customerId = the same ID you passed to Pipedream Connect as external_user_id
export const sessionFor = (customerId: string) =>
  composio.create(customerId, {
    toolkits: ["github", "slack"],
    authConfigs: { github: process.env.GITHUB_AUTH_CONFIG_ID!, slack: process.env.SLACK_AUTH_CONFIG_ID! },
  });

// The "Connect GitHub" and "Connect Slack" buttons on your settings page
export async function connectLink(customerId: string, app: "github" | "slack") {
  const session = await sessionFor(customerId);
  const request = await session.authorize(app);
  return request.redirectUrl; // send the customer to this URL
}
```

### Step 4: Pick the repo and channel

Copy the example routes file, set `repo` to `owner/name` and `slackChannelId` to the channel's ID (Slack shows it under channel details \> About), then load it:

```bash
cp fixtures/routes.example.json routes.local.json
npm run routes -- routes.local.json
```

This turns on two GitHub triggers for each customer and saves their trigger IDs, which is how the receiver matches an incoming event to a customer and repo. Running it again reuses the same triggers and turns them back on if they were off. In a product, the routes come from your settings page instead of a file.

```typescript
// src/composio.ts
export async function turnOnAlerts(customerId: string, repo: string) {
  const [owner, name] = repo.split("/");
  // New issues arrive as a webhook within seconds
  const opened = await composio.triggers.create(customerId, "GITHUB_ISSUE_ADDED_EVENT", {
    triggerConfig: { owner, repo: name },
  });
  // Closed and reopened issues come from GitHub's issue events, which Composio checks every minute
  const changes = await composio.triggers.create(customerId, "GITHUB_ISSUE_EVENT_OCCURRED_TRIGGER", {
    triggerConfig: { owner, repo: name, event_types: "closed,reopened" },
    pollingInterval: 1,
  });
  return [opened.triggerId, changes.triggerId];
}
```

The feature needs two triggers because the changes reach Composio in two different ways. `GITHUB_ISSUE_ADDED_EVENT` sends new issues as a webhook within seconds, and `GITHUB_ISSUE_EVENT_OCCURRED_TRIGGER` reads GitHub's issue events every minute and sends the closed and reopened ones, with GitHub's event ID and the time of the change, which the app uses to skip repeats and keep events in order. The new-issue trigger also fires on a reopen, so the receiver ignores that copy and takes the reopen from the second trigger.

### Step 5: Start the app

Run the three parts in three terminals:

```bash
npm start            # receiver at http://localhost:3000/webhooks/composio
npm run worker       # posts queued Slack messages
npm run dashboard    # http://localhost:3001
```

The receiver never calls Slack. Composio counts a webhook as delivered only when your endpoint answers with a 2xx within 3 seconds, and resends it otherwise, so the receiver checks the signature, records the event, updates the issue and queues its Slack message in one database transaction, and then replies. In the repo's live test those replies took between 34 and 500 ms. The worker posts each queued message afterwards and records what happened.

```typescript
// src/receiver.ts
export async function receive({ composio, store, secret }: Deps, request: Request, now = Date.now()): Promise<Reply> {
  // Check the webhook really came from Composio, then read it
  let event;
  try {
    ({ payload: event } = await composio.triggers.parse(request, { verifySecret: secret }));
  } catch {
    return { status: 401, body: { status: "invalid_signature" } };
  }

  // A 200 tells Composio not to resend, so events we can't use are set aside for a person to look at
  const webhookId = request.headers["webhook-id"]?.toString();
  const setAside = (reason: string): Reply => ({ status: 200, body: store.quarantine(request.body, reason, webhookId, now) });

  const read = readIssueEvent(event.triggerSlug, event.payload);
  if (read === "ignore") return { status: 200, body: { status: "ignored" } };

  // event.id is the trigger ID, which tells us the customer and repo
  const route = store.routeForTrigger(event.id);
  if (!route || route.customerId !== event.userId) return setAside("unknown_trigger");
  if (!read) return setAside("invalid_issue");
  if (!fromRepo(read.url, route)) return setAside("unexpected_repository");

  return { status: 200, body: store.accept(route, read.event, request.body, webhookId, now) };
}
```

`session.execute()` doesn't throw when a tool fails, so the worker reads every result itself. Here's what the app does in each case:

| Situation | What the app does |
| --- | --- |
| Composio resends a webhook, or the same GitHub event arrives twice | Marks it `duplicate` and sends nothing new |
| Wrong signature, or a timestamp older than 5 minutes | Replies `401` and saves nothing |
| Unknown trigger, or the customer or repo doesn't match | Sets it aside with a `200`, so Composio stops resending |
| The database write fails | Replies `503`, so Composio sends it again, up to 3 more times |
| Slack confirms the post | Marks it `sent`, with Slack's message timestamp |
| Composio or Slack rate limit | Sends it again after the wait, up to 5 attempts in all |
| Slack refuses it, for example the app was removed or the bot isn't in the channel | Marks it `rejected` and keeps it for someone to fix |
| Timeout, unknown error, or a reply that doesn't match | Marks it `uncertain` and never resends it on its own |

For an `uncertain` message, check the channel before sending it again, since it may already be there. Composio's logs show the tool call too.

### Step 6: Open, close and reopen an issue

Open an issue in the test repo, then close it and reopen it. A new issue shows up in Slack within a few seconds, and the close and reopen within a minute or two, since that trigger checks GitHub every minute. In the repo's live run the new issue arrived within 5 seconds, and the close and reopen 45 and 62 seconds after they happened. The dashboard shows each issue's state and every message, and `npm run inspect` prints the whole database.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/pipedream-to-composio/03-image.png)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/pipedream-to-composio/04-image.png)

When you're done, `npm run alerts-off -- customer_123` turns off that customer's triggers.

### Step 7: Import what Pipedream sent, then switch each customer

Pipedream and Composio both watch the customer's repo, but they label the same change differently. Pipedream's receipts use GitHub's webhook delivery ID. Composio's closed-and-reopened trigger uses GitHub's issue event ID. Neither system can tell that the other already posted a change, so only one of them can post for a customer at any time.

To switch a customer, pause their Pipedream workflow and stop the app's worker. Import the receipts Pipedream saved with `npm run import-checkpoint -- checkpoint.local.json`. For new issues, this is enough: if Composio delivers one Pipedream already posted, it's marked as a duplicate. Closed and reopened events can't be matched this way, so check GitHub for any that happened while the workflow was paused, and update their records without posting them again.

Then turn on the customer's Composio triggers with `npm run routes` and start the worker. To undo the switch, run `npm run alerts-off -- <customerId>` and turn the Pipedream workflow back on.

The importer refuses a receipt if a field is invalid, its channel doesn't match the customer's route, the event is already recorded, the issue state is older, or the queue isn't empty.

**If Pipedream is down when you switch.** Turning on the Composio triggers is safe, since Pipedream's trigger isn't firing either. Nothing from the outage was posted, though, so check GitHub from when the outage began, not just from the pause.

Start with your own workspace and a few friendly customers. Then email everyone else a link to the settings page and a deadline well before March 31, 2027, since anyone who hasn't moved by then stops getting alerts. Once the list is empty, delete the Pipedream workflow.

## Internal Workflow migration: moving a support inbox to Linear and Slack

The first example was a feature Acme Desk runs for its customers. This one is the kind of internal workflow a support team builds for itself, and its [code is in the same repo](https://github.com/composio-community/blog-demos/tree/main/migrate-pipedream-gmail-linear-slack). When a customer emails the support inbox, the app opens a Linear issue and posts it to the team's Slack channel, and when the customer replies in the same thread, the reply goes onto that issue as a comment.

### The Pipedream workflow you're moving

1. The Gmail "New Email Matching Search" trigger, searching the support inbox, for example `to:support@yourco.com`.
2. `write_to_linear`, a Node.js step that opens an issue for a new thread or adds a comment for a reply, and saves which issue each thread belongs to in a Data Store.
3. `post_to_slack`, which posts each new issue through a "Bot for Slack" connection.
4. `record_receipt`, which saves a receipt for every email it handled.

### Where each part goes

| On Pipedream | In the Composio version |
| --- | --- |
| Gmail "New Email Matching Search" trigger | `GMAIL_NEW_GMAIL_MESSAGE`, with the same search |
| `write_to_linear` and the Data Store | The app's own database for threads and emails, and the worker's Linear step |
| Linear API key | The team's Linear connection, made through a Connect Link |
| `post_to_slack` | The worker's Slack step, calling `SLACK_SEND_MESSAGE` |
| `record_receipt` | A row in the app's job table, with Slack's message timestamp |

The receiver, the database and the worker work the same way as in the first example, so the receiver only records each email and replies within Composio's 3 seconds, and the worker calls Linear and Slack afterwards.

### What's different this time

Each Gmail thread is one support request and one Linear issue. The first email in a thread becomes the issue and a Slack message, and later emails become comments on that issue, with the quoted earlier email taken out.

The app also picks each Linear issue's ID before it calls Linear, and Linear refuses a second issue with the same ID. So when a call times out or its answer gets lost, the worker can just try again, and if the issue already exists it looks it up instead of making another one. To pass that ID, the app uses Composio's `LINEAR_RUN_QUERY_OR_MUTATION` tool, which sends a GraphQL mutation straight to Linear:

```typescript
// src/composio.ts
export async function createLinearIssue(workspaceId: string, issue: { id: string; linearTeamId: string; title: string; description: string }) {
  const session = await sessionFor(workspaceId);
  return session.execute("LINEAR_RUN_QUERY_OR_MUTATION", {
    query_or_mutation: `mutation ($input: IssueCreateInput!) {
      issueCreate(input: $input) { success issue { id identifier team { organization { urlKey } } } }
    }`,
    variables: { input: { id: issue.id, teamId: issue.linearTeamId, title: issue.title, description: issue.description } },
  });
}
```

Slack has no ID like that, so an unclear Slack result is still left for a person to check, the same as before.

### Running it

The steps follow the first example, with three apps instead of two and one team in place of many customers:

1. Set up Composio once: add auth configs for Gmail, Linear and Slack, fill in `.env`, start your tunnel and run `npm run register-webhook -- https://<your-tunnel>`.
2. Connect the team's accounts with `npm run connect -- acme-support-team`, and sign in to the support inbox's Gmail, the team's Linear and Slack.
3. Run `npm run linear-teams -- acme-support-team` to list the Linear team IDs. In `routes.local.json`, set `gmailQuery` to the inbox's Gmail search, `linearTeamId` to one of those IDs and `slackChannelId` to the channel's ID, then run `npm run routes -- routes.local.json` to turn on the Gmail trigger.
4. Start the receiver, the worker and the dashboard with `npm start`, `npm run worker` and `npm run dashboard`, each in its own terminal.
5. Email the support inbox, then reply in the same thread.

Within about half a minute the email shows up as a Linear issue with a Slack message linking to it, and the reply shows up as a comment on that issue. In the repo's live run the email reached the receiver 7 seconds after it was sent, and re-sending a captured webhook came back as `duplicate` in 45 ms, leaving one Linear issue and one Slack message.

How fast emails arrive depends on how Composio watches the inbox. It uses Gmail push when it can, and otherwise checks every 2 minutes by default (up to about 15 minutes on Composio's managed app). Either way, emails that arrived before the trigger was turned on are not picked up.

### Switching the team over

Pause the team's Pipedream workflow, let any running execution finish and stop the app's worker. Then copy the receipts `record_receipt` saved into `checkpoint.local.json` and import them with `npm run import-checkpoint -- checkpoint.local.json`. Pipedream and Composio both see the same Gmail message ID, so an email Pipedream already handled comes back as a duplicate, and after the import a customer's reply in an older thread becomes a comment on the issue Pipedream made.

To switch, run `npm run routes` and start the worker. Then search the inbox for emails that arrived while the workflow was paused, and handle any that have no receipt yet. Leave the Pipedream workflow paused rather than deleted. To roll back, run `npm run inbox-off -- acme-support-team`, stop the worker and turn the Pipedream workflow back on.

## Where it can go next

Once the accounts are connected through Composio, these workflows don't have to stay fixed rules. You can give the same connections to an AI agent with written instructions. In the first example, the agent could label each new GitHub issue, look for duplicates and post a short summary to the customer's Slack. In the second, it could set each Linear issue's priority and draft a reply to the customer. Approvals can hold any action, such as sending that reply, until someone on the team signs off.

## FAQs

### Can't we just move to another visual workflow tool?

That's fine if you want no code at all. But if your workflows live inside your product or will call an LLM, you'll end up migrating again later. Composio tools run from plain code today and from an agent later on, using the same connections, for internal automations and customer-facing features alike.

### Do we have to run our own scheduler?

A schedule is one line of config on the platform you already deploy to. The parts that actually took work, like OAuth, token refresh, webhook subscriptions, signature checks and delivery retries, are the parts Composio runs for you.

### Will our customers have to reconnect?

Yes. Each customer signs in once through your Connect Link. With your own OAuth app, it's one click under your name, and you won't have to switch OAuth apps again.

### Will our security team sign off after the Pipedream incident?

Bring the security team in early, since the Pipedream breach will be the first thing they ask about. BYOC keeps credentials in your own cloud account, customer-managed keys keep decryption in your own KMS, and the [Trust Center](https://trust.composio.dev) has the reports a review usually asks for.

### What will it cost?

Composio bills per tool call and has a free tier you can run the migration on, so check the current plans on the [pricing page](https://composio.dev/pricing) and estimate from your Pipedream run counts.

### Connect isn't shutting down, so can we wait?

Yes. Connect isn't part of the shutdown, so there's no deadline. If you'd rather move anyway, it's the same work as the first example: customers reconnect once through your own branded link, you keep their IDs, and your backend calls Composio instead of the Connect API.
