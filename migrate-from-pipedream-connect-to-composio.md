---
title: "Migrate from Pipedream Connect to Composio"
last_synced: 2026-12-11T19:06:22Z
---

On December 4, 2026, Pipedream took its service offline after a security incident. An attacker gained access to a limited number of customer workspaces and stole API keys belonging to some of those customers' end users. Incidents like this are rough on everyone, and we're hoping they are fully back up soon.

If you build on Pipedream Connect, two things changed that you'll want to know about:

- **Your client secret was revoked.** If you use one, rotate it.
- **You can't export stored credentials.** Pipedream no longer lets you export your customers' API keys or OAuth tokens, so if you move, your customers will need to reconnect their accounts.

Many teams are using this week to review where their customer-facing integrations live. Plenty will stay on Pipedream, and that's a perfectly good call. But if you're weighing your options or already planning a move, this guide is for you.

Composio is built for integrations that live inside your product, where each customer connects their own accounts. You get 2,000+ apps with ready-made actions and triggers, and we handle account connections (OAuth and API keys), token refreshes, and event delivery for each one.

This guide covers:

- how Pipedream Connect concepts map to Composio
- every step of the move, from taking inventory to switching over
- a multi-tenant example we built and ran on both platforms

## Is Composio the right replacement for Pipedream Connect?

Composio fits products that act in customers’ apps, from backend code or AI agents.

Pipedream Connect and Composio solve the same problem. Your customers connect their own accounts, and your product acts in those accounts without you building OAuth, token storage or an integration for every app. If that is what you use Connect for, Composio covers it.

| Your requirement | What Composio offers | What to check first |
| --- | --- | --- |
| Keep customer connections separate | [Connections belong to stable user IDs](https://docs.composio.dev/docs/authentication), and calls use that user’s accounts. | Map tenant and user IDs, and verify account ownership in your backend. |
| Replace existing integration calls | [Prebuilt tools](https://docs.composio.dev/docs/toolkits) cover common operations; an authenticated proxy reaches other endpoints. | Check the operations, scopes, arguments and fields you rely on; a listed app doesn’t mean parity. |
| Build agents that work across apps | [Sessions](https://docs.composio.dev/docs/sessions) let agents find tools mid-task, reuse connections and stay within allowed tools. | Test tool choice, permissions and completion with your own prompts. |
| Offer a branded connection experience | [Hosted connection pages support branding](https://docs.composio.dev/docs/authentication/white-labeling-authentication), and custom OAuth apps set the name on consent screens. | Check provider verification and the redirect flow; branded pages still use Composio’s domain. |
| Run event-driven integrations | [Triggers send signed events](https://docs.composio.dev/docs/setting-up-triggers/subscribing-to-events) to your webhook. | Check trigger coverage and delivery. Composio stops after four failed attempts, so plan to recover missed events. |
| Control where credentials are stored | [Bring-your-own-cloud deployment](https://docs.composio.dev/docs/deployment/byoc) lets you keep credentials in your own cloud. | Confirm scope, terms and what runs in your cloud account. |

Before committing, pilot one real customer workflow end to end. Use it to estimate build effort, reconnection work and running cost, including the overlap period and any extra queue, storage, or reconciliation infrastructure.

## What's different on Composio

Beyond replacing what Connect does, the move improves a few things.

- **One session per customer.** A session keeps a customer’s accounts and tools together. You don't need to pass account IDs on every call. Each session is tied to one customer, so it can only use that customer’s accounts.
- **One webhook address for everything.** Every trigger sends its events to the same URL, signed with the same secret, and the SDK checks the signature for you. On Connect, each trigger had its own URL and key, and you checked the signature yourself.
- **Less setup.** You create a trigger with a single call. The first time a customer connects an app, Composio uses its own OAuth app by default, so you don't have to register one first.
- **Consistent event payloads.** Events arrive in one Composio format, so you’re not parsing each provider’s raw webhook body.
- **It works for AI agents too.** A session can give an agent only the tools it’s allowed to use, or offer them through one MCP endpoint that covers several apps.
- **Your branding.** You can style the connect page, use your own OAuth apps so customers see your name, and give each API key only the permissions it needs.

### Deployment and security

After our own security incident in May 2026, we rebuilt how Composio stores and protects credentials. [Here's what changed](https://composio.dev/content/how-composio-rebuilt-credential-security-after-may-2026). If your security team needs more than the hosted service:

- **Bring your own cloud (BYOC).** Composio runs in a cloud account you own on AWS, Google Cloud, or Azure. Tool calls, credentials and logs stay in your account, and your team approves every release. We still deploy and operate it, so you don't have to run the platform yourself.
- **IP allowlisting.** You can restrict each API key to the IP addresses your app calls from, so a leaked key won't work from anywhere else.
- **Fixed outbound IPs.** If an app only accepts traffic from trusted IPs (a Salesforce connected app with IP restrictions, for example), add Composio's outbound addresses to its allowlist.
- **Access controls and audit logs.** You get role-based access control, SSO and audit logs.
- **Certifications.** Composio is SOC 2 Type II attested and ISO 27001:2022 certified. You can find the reports and our sub-processor list in the [Trust Center](https://trust.composio.dev).

If you need to run the platform entirely yourself, or need something these options don't cover, [talk to us](https://composio.dev/contact).

## How Pipedream Connect concepts map to Composio

The migration covers how you authenticate customers, call APIs and receive events. Your business logic and user IDs stay; account IDs, tool names, request formats and event payloads need new mappings.

| Pipedream Connect concept | Composio equivalent | What to change |
| --- | --- | --- |
| **Project credentials:** client ID, client secret, and `projectEnvironment` | Composio project and `COMPOSIO_API_KEY` | Replace your client credentials with an API key, and give the key only the [permissions](https://docs.composio.dev/reference/authenticating-to-composio/project-api-key-permissions) it needs. |
| **User identity:** `externalUserId` | [User identity](https://docs.composio.dev/docs/authentication), passed as `userId` in the SDK | Reuse your existing user IDs, derived from your authenticated backend session. |
| **App slug:** for example, `google_sheets` | [Toolkit slug](https://docs.composio.dev/docs/toolkits), such as `googlesheets` | Slugs often differ. Check that each toolkit has the operations you need. |
| **Pipedream-managed or custom OAuth client** | [Managed or custom auth config](https://docs.composio.dev/docs/authentication/programmatic-auth-configs) | If you used Pipedream's OAuth client, use Composio-managed auth. If you used your own, reuse its client ID and secret in a custom auth config and add Composio's callback URL. |
| **Connection flow:** `tokens.create()`, Connect Link, or `connectAccount()` | [Hosted connection link](https://docs.composio.dev/docs/authentication) created with `session.authorize()` | Send the user to the link, then confirm on your server that the account is active and belongs to them. |
| **Connected account:** `apn_...` | [Connected account](https://docs.composio.dev/reference/sdk-reference/typescript/connected-accounts): `ca_...` | Pipedream doesn't export credentials, so users need to reconnect, unless your application already holds their credentials and can [import them](https://docs.composio.dev/docs/authentication/importing-existing-connections). |
| **Action execution:** `actions.run()` with `configuredProps` | [Tool execution in a user session](https://docs.composio.dev/docs/sessions) with `session.execute()` | Find the matching tool for each action and rename its arguments and result fields. Handle both failed results and thrown errors. |
| **Authenticated proxy:** `proxy.get()`, `proxy.post()`, and related methods | [Proxy execution](https://docs.composio.dev/docs/extending-sessions/proxy-execute) through the session with `session.proxyExecute()` | Update the request format and response parsing. Name the toolkit; the session supplies the account. Check the endpoint's rate limits and required scopes. |
| **Deployed trigger:** `triggers.deploy()` | [Trigger instance](https://docs.composio.dev/docs/setting-up-triggers/creating-triggers) created with `triggers.create()` | Recreate each trigger on the new account; map its config and payload, and check whether it polls or uses webhooks. |
| **Webhook delivery:** per-trigger destination and `x-pd-signature` | [Project webhook subscription and signature verification](https://docs.composio.dev/docs/setting-up-triggers/subscribing-to-events) | Register the endpoint and replace your signature checks. Route events by trigger and user metadata, and update deduplication and missed-event recovery. |
| **Remote MCP connection** | [A user session’s MCP endpoint](https://docs.composio.dev/docs/sessions-via-mcp) | Point your MCP client at the session’s URL and headers, and keep that client on your server. Update prompts and evals that name Pipedream tools. |

## How to migrate Pipedream Connect to Composio

Migrating is a parallel rebuild. Nothing transfers automatically, including credentials. You set up the same integrations on Composio while Pipedream keeps serving your users, then move users over one at a time.

You can do most of the work before any user notices a change.

1. **Inventory your Connect usage.** List every app, connected account, action, proxy call and trigger your code uses. Pipedream's API returns your users and their accounts, but not their credentials.
2. **Set up Composio.** Create a project and an API key with the right permissions, keep your existing user IDs, and choose Composio-managed auth or your own OAuth app for each toolkit.
3. **Move user connections.** Each user reconnects each app through Composio's hosted link. Users who haven't reconnected yet stay on Pipedream.
4. **Replace action calls.** Swap each `actions.run()` for the matching tool, call it through the user's session, and rename its arguments and result fields.
5. **Replace proxy calls.** Skip this if you don't call app APIs directly through Pipedream's proxy, for example, to reach an endpoint no prebuilt action covers.
6. **Replace triggers and webhooks.** Recreate each trigger on the user's new account, receive every event on one signed project endpoint, and add a reconciliation job for events missed during the switch.
7. **Replace the MCP server.** Skip this if your agents don't connect to Pipedream's MCP server.
8. **Cut over.** Run both platforms side by side. Switch each user once their Composio connections and triggers work, then remove Pipedream.

## Hands-on: migrating a multi-tenant GitHub-to-Linear app

The example is a small multi-tenant app. Each customer connects their own GitHub and Linear accounts, and every new issue in their GitHub repository becomes a Linear issue in the team they picked.

We started with this app running on Pipedream Connect, as you would today, and then migrated it to Composio by following the steps in this guide.

We ran it against real GitHub and Linear accounts before and after the move. The “before” and “after” snippets in the steps come from those two states of the same app.

![Five GitHub issues on the left and the five Linear issues the app created from them on the right](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/migrate-from-pipedream-connect-to-composio/01-github-to-linear-issues.png)

Here is the app job by job: what Pipedream Connect does for you today, and what Composio does after the move.

| Job | What Pipedream Connect does today | What Composio will do |
| --- | --- | --- |
| Connect each customer’s accounts | Connect Link, once per app | Hosted link from `session.authorize`, once per app. Each customer reconnects. |
| Watch for new issues | One deployed `github-new-or-updated-issue` trigger per customer | One `GITHUB_ISSUE_ADDED_EVENT` trigger per customer |
| Deliver events to your backend | Sends each trigger’s events to its own webhook URL, signed with that trigger’s key | Sends every trigger’s events to one project URL, signed with one project secret |
| Create the Linear issue | `linear-create-issue` action with the customer’s account | `LINEAR_CREATE_LINEAR_ISSUE` through `session.execute` |
| Fill the team picker | Proxy call to Linear’s GraphQL API | The same query through `session.proxyExecute` |
| Recover missed events | Redelivers after an outage | Retries for about 15 seconds, so the example adds a reconciliation job |

The backend keeps three jobs on both platforms: routing each event to the right customer, deciding which platform serves each customer during the migration, and recording which issues are already done.

![Architecture of the example: GitHub issues reach Linear through Pipedream Connect before the migration and through Composio after it](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/migrate-from-pipedream-connect-to-composio/02-architecture.png)

Both versions were run against live GitHub and Linear accounts on December 11, 2026.

The code is in [`migrate-pipedream-connect-to-composio`](https://github.com/composio-community/blog-demos/tree/main/migrate-pipedream-connect-to-composio) Composio's blog-demos repository, under `before-pipedream/` and `after-composio/`.

## Step 1: Inventory your Connect usage

List every account, action, proxy call and trigger. The inventory decides which users must reconnect which apps, and which calls need a new mapping.

Export your connected accounts from Pipedream. Run this once per environment:

```ts
import { PipedreamClient } from "@pipedream/sdk";

const pd = new PipedreamClient({
  projectEnvironment: "production",
  clientId: process.env.PIPEDREAM_CLIENT_ID,
  clientSecret: process.env.PIPEDREAM_CLIENT_SECRET, // the rotated secret
  projectId: process.env.PIPEDREAM_PROJECT_ID,
});

for await (const account of await pd.accounts.list({ limit: 100 })) {
  console.log(account); // record the account ID (apn_...), app and external user
}
```

Then search your codebase for each Connect call and record what it uses.

For each app, find the matching toolkit in Composio, and check that it has the tools and triggers you need. Your coding agent can do this check for you.

If a tool is missing, you can call the app's API directly with proxy execute. If a trigger is missing, you can build your own polling or webhook, or ask our support team to add it. We'll do it.

## Step 2: Set up Composio

Create a Composio project, install the SDK, and create one auth config for each app in your inventory.

```bash
npm install @composio/core
```

The Composio TypeScript SDK is ESM-only and needs Node.js 22.13 or newer.

```ts
import { Composio } from "@composio/core";

const composio = new Composio({ apiKey: process.env.COMPOSIO_API_KEY });
```

Create the Composio API key with the correct permissions. A key's permissions are fixed when it is created, so read the [docs](https://docs.composio.dev/reference/authenticating-to-composio/project-api-key-permissions) for project API key permissions.

![Composio's Create API key dialog, with a read and write permission for each resource](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/migrate-from-pipedream-connect-to-composio/03-create-api-key.png)

### Keep your user IDs

Pass the value you used as externalUserId in Pipedream as Composio's userId, so each customer keeps the same ID on both platforms. If you are choosing IDs fresh, we recommend a database UUID or primary key. Avoid email addresses, because they change. Derive the ID from your server-side session, never from browser input.

### Create auth configs

An auth config defines how one toolkit authenticates for all your users. Choose the type that matches what you had in Pipedream:

| In Pipedream you used | Create in Composio | Consent screen shows |
| --- | --- | --- |
| Pipedream's OAuth client | Composio-managed auth config | Composio's app |
| Your own OAuth client (`oauthAppId`) | Custom auth config with your client ID and secret | Your app |

```typescript
// Composio-managed OAuth
const managed = await composio.authConfigs.create("github", {
  type: "use_composio_managed_auth",
  name: "GitHub",
});

// Your own OAuth app
const custom = await composio.authConfigs.create("linear", {
  type: "use_custom_auth",
  authScheme: "OAUTH2",
  name: "Linear",
  credentials: {
    client_id: process.env.LINEAR_CLIENT_ID,
    client_secret: process.env.LINEAR_CLIENT_SECRET,
  },
});

console.log(managed.id, custom.id); // ac_...
```

For your own OAuth app, add Composio's redirect URI in the provider's settings: `https://backend.composio.dev/api/v3/toolkits/auth/callback`. Keep Pipedream's redirect URI registered until cutover is complete, so both platforms work side by side.

Store each auth config ID in your configuration. You can also create auth configs in the Composio dashboard.

### Brand the connect page

Set your logo, app title, colours, and fonts under **Project Settings → White Labelling** (logo and app title on the **Branding** tab, colours and fonts on the **Styling** tab). This styles Composio's hosted connect page. The provider's own consent screen shows your name only when you use your own OAuth app. See the [white-labeling docs](https://docs.composio.dev/docs/authentication/white-labeling-authentication) for the full list of options.

## Step 3: Move user connections

Every user reconnects each app through Composio's hosted connect page, because an OAuth token only works with the client that issued it.

### Replace the connect flow

In Pipedream, your server created a short-lived token and sent the user to a Connect Link:

```ts
// before-pipedream/connect.mjs
// A Connect token is short-lived and single-use, so create one per connection attempt.
const { connectLinkUrl, expiresAt } = await pd.tokens.create({ externalUserId: "demo-user-1" });

console.log(`${connectLinkUrl}&app=github`); // open this in a browser
```

In Composio, your server opens a session for the user and asks it for a connect link:

```ts
// after-composio/connect.mjs
// The session uses Composio's OAuth app for the toolkit. Pass authConfigs to use your own.
const session = await composio.sessions.create("demo-user-1", { toolkits: ["github"] });
const request = await session.authorize("github");
console.log(request.redirectUrl); // https://connect.composio.dev/link/lk_...

// Send the user to request.redirectUrl, then:
const account = await request.waitForConnection(10 * 60 * 1000); // milliseconds
console.log(account.id, account.status); // ca_..., ACTIVE
```

In your product, this sits behind a button such as “Connect GitHub”. When the user clicks it, your backend calls `authorize()` and your app sends them to the returned link. Run it once for `github` and once for `linear`, and pass `{ callbackUrl }` to `authorize()` to send the user back to your app.

One thing works differently from Pipedream: there’s no browser SDK to call. Pipedream’s `connectAccount()` opened the dialogue for you. With Composio, your page opens the returned link itself, in a new tab or popup.

![Pipedream's connect page on the left, and GitHub's Authorize Composio screen on the right](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/migrate-from-pipedream-connect-to-composio/04-connect-pages.png)

This is the connect screen for the managed GitHub app.

### Store the new account IDs

Your own database already stores each user's Pipedream account ID (`apn_...`) for every app they connected. In that same table, add a column for the Composio connected account ID (`ca_...`). Keep both until cutover is done.

A Composio account is ready to use when its status is `ACTIVE`. If it later shows `EXPIRED`, Composio can no longer refresh the credentials, and the user needs to reconnect.

### Plan the rollout

How you ask users to reconnect, and when you switch Pipedream off, is your decision. It depends on your product, your customers and how many connections you have. The only technical requirement is that a user stays on Pipedream until their Composio account is `ACTIVE` (see Step 8).

### API keys and custom tokens

If you store a user's API key or bearer token in your own database, you can import it without user action. Create an auth config with the matching scheme, then:

```ts
import { AuthScheme } from "@composio/core";

await composio.connectedAccounts.initiate(user.id, BEARER_AUTH_CONFIG_ID, {
  config: AuthScheme.BearerToken({ token: existingToken }),
});
```

The connection is active at once. Composio [does not refresh imported tokens](https://docs.composio.dev/docs/authentication/importing-existing-connections#bearer-tokens).

## Step 4: Replace action calls

Every Pipedream `actions.run` call becomes a `session.execute` call with a new tool slug and new argument names.

A Pipedream action call names a component and passes the account inside `configuredProps`:

```ts
// before-pipedream/server.mjs
const result = await pd.actions.run({
  externalUserId: route.externalUserId,
  id: "linear-create-issue",
  configuredProps: {
    linearApp: { authProvisionId: route.linearAccountId }, // apn_...
    teamId: route.linearTeamId,
    title: `[GitHub #${event.issue.number}] ${event.issue.title}`,
    description: `${event.issue.body ?? ""}\n\nFrom ${event.issue.html_url}`,
  },
});
// result.ret: { success: true, issue: { id, identifier: "MYS-12", title, url, state } }
```

In Composio, open a session with the user's accounts and call the tool with its arguments:

```ts
// after-composio/client.mjs: a session acts as one user, with the accounts picked at setup
export const sessionFor = (route) => composio.sessions.create(route.userId, {
  toolkits: ["github", "linear"],
  connectedAccounts: { github: route.githubAccountId, linear: route.linearAccountId },
});

// after-composio/linear.mjs
const session = await sessionFor(route);
const result = await session.execute("LINEAR_CREATE_LINEAR_ISSUE", {
  team_id: route.linearTeamId,
  title: `[GitHub #${number}] ${title}`,
  description: `${body ?? ""}\n\nFrom ${url}`,
});
if (result.resultType !== "completed") throw new Error(result.error);
// result.data: { id, issue_title, issue_description, ticket_url }
```

### Map each action

For each action, note what it is called on Composio and which names changed. For the example’s one action:

|  | Pipedream | Composio |
| --- | --- | --- |
| Action name | `linear-create-issue` | `LINEAR_CREATE_LINEAR_ISSUE` |
| Team argument | `teamId` | `team_id` |
| Issue URL in the result | `ret.issue.url` | `data.ticket_url` |

To see a tool’s exact argument names, read its schema with `composio.tools.getRawComposioToolBySlug(slug)` and look at `inputParameters`.

### Differences to handle

- **Failures come back two ways.** A bad argument returns `resultType: "failed"`, with the reason in `error`. A session that cannot be created throws. Handle both.
- **There is no `configureProps`.** To fill a dropdown, such as a user’s Linear teams, call a list tool or the proxy.

## Step 5: Replace API proxy calls

You need this step only if your code calls an app’s API directly through Pipedream’s proxy. Teams do that when no prebuilt action covers the job: an endpoint the action library lacks, a custom query, or a list to fill a dropdown. The example uses it once, to list a customer’s Linear teams for the team picker. If you only run prebuilt actions, skip to Step 6.

Each `proxy` call becomes a `session.proxyExecute` call that names the toolkit and an endpoint.

Pipedream takes the full upstream URL:

```ts
// before-pipedream/setup.mjs: list the user's Linear teams for the team picker
const teams = await pd.proxy.post({
  url: "https://api.linear.app/graphql",
  externalUserId,
  accountId: accounts.linear, // apn_...
  body: { query: "{ teams { nodes { id key name } } }" },
});
const nodes = teams.data.teams.nodes; // the SDK returns the parsed upstream body
```

Composio sends the same query through the session:

```ts
// after-composio/setup.mjs: the same query
const session = await sessionFor(route);
const teams = await session.proxyExecute({
  toolkit: "linear",
  endpoint: "/graphql",
  method: "POST",
  body: { query: "{ teams { nodes { id key name } } }" },
});
const nodes = teams.data.data.teams.nodes; // the upstream body sits under `data`, beside `status`
```

The same call works for a REST API like GitHub's:

```ts
await session.proxyExecute({
  toolkit: "github",
  endpoint: "/repos/limpcomedian/pipedream-composio-test/issues",
  method: "POST",
  body: { title: "Test issue", body: "Created through proxy execute." },
});
```

The request itself stays the same. Two things change: you name the toolkit and the session picks the account, and the app’s response comes back under `data`.

Do not set an `Authorization` header yourself. It replaces the credential Composio injects. The API key you use needs the session tool execution or proxy execute permission.

Check whether your Pipedream plan includes the proxy in production before you inventory proxy calls. On the test account, proxy calls worked in development and returned `403: The proxy API is not available on your current plan` in production.

## Step 6: Replace triggers and webhooks

Recreate each deployed trigger on the user's new connected account, and replace your per-trigger webhook handlers with one signed endpoint for the whole project.

### Create the triggers

Pipedream deploys a trigger with its own webhook URL:

```ts
// before-pipedream/setup.mjs
const id = "github-new-or-updated-issue";
const configuredProps = {
  github: { authProvisionId: accounts.github }, // apn_...
  repoFullname: "limpcomedian/pipedream-composio-test",
};

// This source builds its remaining props from the repository. Reload the props first
// and pass the dynamic props ID, or deploy fails with a 422.
const { dynamicProps } = await pd.triggers.reloadProps({ externalUserId, id, configuredProps });

const { data: trigger } = await pd.triggers.deploy({
  externalUserId, id, configuredProps,
  dynamicPropsId: dynamicProps.id,
  webhookUrl: "https://<your-host>/webhooks/pipedream",
  emitOnDeploy: false,
});
// trigger.id is dc_..., trigger.webhookSigningKey signs this trigger's deliveries
```

Composio creates a trigger on a connected account, with no URL:

```ts
// after-composio/setup.mjs
const trigger = await composio.triggers.create(userId, "GITHUB_ISSUE_ADDED_EVENT", {
  connectedAccountId: accounts.github, // ca_...
  triggerConfig: { owner: "limpcomedian", repo: "pipedream-composio-test" },
});
// trigger.triggerId is ti_...
```

Some Composio triggers are webhook-based and some poll, so check the trigger type before you choose one. Keep each trigger ID with the customer it belongs to.

### Register one webhook URL

```ts
// after-composio/webhook.mjs
const subscription = await composio.triggers.setWebhookSubscription({
  webhookUrl: "https://app.example.com/webhooks/composio",
  version: "V3",
  enabledEvents: ["composio.trigger.message", "composio.connected_account.expired"],
});
// Save subscription.secret as COMPOSIO_WEBHOOK_SECRET
```

A project has one subscription, so setting it replaces any existing URL.

### Verify and route events

Composio signs each delivery with the project secret. The SDK checks the signature for you. Events from all customers arrive at this one endpoint. Use the trigger ID in the event to find the correct customer.

```ts
// after-composio/server.mjs
let event;
try {
  const verified = await composio.triggers.parse(
    { body: new Uint8Array(rawBody), headers: req.headers },
    { verifySecret: process.env.COMPOSIO_WEBHOOK_SECRET },
  );
  event = verified.rawPayload;
} catch {
  return send(401, { error: "invalid_signature" });
}
if (event.type !== "composio.trigger.message") return send(200, { status: "noted" });

const route = loadState()[event.metadata.trigger_id];
if (!route || route.userId !== event.metadata.user_id) return send(200, { status: "unknown_trigger" });
if (activeProvider(route.userId) !== "composio") return send(200, { status: "ignored", reason: "user_still_on_pipedream" });
if (event.data.action !== "opened") return send(200, { status: "ignored", action: event.data.action });
if (seen.has(req.headers["webhook-id"])) return send(200, { status: "duplicate" });
seen.add(req.headers["webhook-id"]);

send(200, { status: "accepted" });
await handle(route, event.data);
```

### Update your handler

- **Field names change.** Pipedream forwards GitHub’s own payload; Composio sends its own shape. For example, `issue.body` becomes `data.description`.
- **Keep your event filter.** `GITHUB_ISSUE_ADDED_EVENT` also fires when an issue is reopened, so check that `data.action` is `"opened"`.
- **Ignore repeats.** Composio can deliver an event more than once. Use the `webhook-id` header to skip the ones you have already handled.

### Reconcile missed events

Composio tries a failed delivery four times in approximately 15 seconds. If your receiver is down longer, Composio does not resend the event. If your app relied on Pipedream to deliver events again after downtime, add a reconciliation job so you don't miss events.

Reconciliation needs two parts: a ledger of what's been processed and a job that compares the source system with it.

The example does this in `after-composio/reconcile.mjs`, with `ledger.mjs` as the ledger. Run the job on a schedule and after any outage.

![The reconciliation job creating one missed issue, then creating nothing on a second run](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/migrate-from-pipedream-connect-to-composio/05-reconcile-terminal.png)

The reconciliation job's output after the outage that lost issue #14.

## Step 7: Replace the MCP server

If your agent connects to Pipedream's remote MCP server, point it at a Composio session's MCP endpoint instead. Skip this step if you do not use MCP.

Pipedream identifies the project, user and app with headers on a shared URL:

```
https://remote.mcp.pipedream.net/v3
x-pd-project-id: proj_...
x-pd-environment: production
x-pd-external-user-id: <user id>
x-pd-app-slug: slack
Authorization: Bearer <access token>
```

Composio returns a URL and headers for each user's session:

```ts
const session = await composio.sessions.create(user.id, {
  mcp: true,
  toolkits: ["github", "linear"],
});

// Pass both to your MCP client
console.log(session.mcp.url, session.mcp.headers);
```

- **One session covers several toolkits.** Pipedream's server is scoped to one app per connection.
- **Sessions are reusable.** Store `session.sessionId` and restore it with `composio.use(sessionId)` instead of creating one per turn.
- **Connecting is built in.** When a user has no account for a toolkit, the session's tools return a connect link. Call `session.authorize("gmail")` to start the flow yourself.
- **Tool names change.** Update any prompts, allowlists or evaluations that name Pipedream tools.

## Step 8: Cut over, verify and roll back

Switch one user and one app at a time, behind a flag that selects Pipedream or Composio for each call. A big-bang switch fails because users reconnect at different times.

### Route by provider

Add a `provider` field to each user-app connection, set to `pipedream` or `composio`. Put both SDKs behind one internal interface, so the rest of your code does not change:

```ts
async function runAction(connection, action, input) {
  return connection.provider === "composio"
    ? runComposioTool(connection, action, input)
    : runPipedreamAction(connection, action, input);
}
```

### Switch one connection

1. Wait until the user's Composio account is `ACTIVE`.
2. Create the user's Composio triggers and confirm a test event arrives.
3. Fetch recent events from Pipedream, and record their event keys so Composio's copies are skipped.
4. Set `provider` to `composio` for that connection.
5. Make your Pipedream webhook handler ignore events for this connection. Keep the Pipedream trigger and account until you finish verifying.

For each customer, let only one platform act at a time. If both do, every event is handled twice, and the customer sees duplicates: two Linear issues, two Slack messages, two rows.

The example implements this flag in `provider.mjs`, and both receivers check it before acting. The screenshot below shows both receivers running while one user is switched from Pipedream to Composio.

![Both receivers running during the overlap: each issue is created by one platform and ignored by the other](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/migrate-from-pipedream-connect-to-composio/06-overlap-terminal.png)

Both platforms delivered every event. Issue #11 arrived while the user was on Pipedream: the Pipedream receiver created the Linear issue, and the Composio receiver ignored its copy. After the switch, issue #12 went the other way.

Both receivers also share the ledger described in Step 6. It is a second guard: if the flag changes between the two deliveries of one event, the issue is still created once.

The flag, the Linear team and the ledger are all kept per user. In a test with two customers watching the same repository, each got their own Linear issue, and an event that mixed one customer's trigger ID with the other's user ID was dropped as `unknown_trigger`.

### Verify

- Run each mapped action once per app against a test account, and compare the result with Pipedream's.
- For each trigger, compare events received with the source system for the switch window.
- Watch for quarantined events, failed tool calls and `EXPIRED` accounts on your dashboard.
- Redeliver one event and confirm it creates no second side effect.

### Roll back

Set `provider` back to `pipedream` and disable the Composio trigger. This works only while the Pipedream account and trigger still exist, so delete them last.

### Decommission

When every active user has switched, delete the remaining Pipedream triggers and accounts, remove Pipedream's redirect URIs from your OAuth apps, and remove `@pipedream/sdk` and its secrets. Users who never reconnected see the connect prompt on their next visit.
