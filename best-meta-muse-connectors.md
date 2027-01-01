---
title: "18 Best Meta Muse Connectors to Use in 2027"
source: https://www.notion.so/composio/18-Best-Meta-Muse-Connectors-to-Use-in-2027-446f261a6dfe808a99e9f0a3a9950621
notion_page_id: 446f261a-6dfe-808a-99e9-f0a3a9950621
last_synced: 2027-01-01T04:58:55Z
---

One thing I like about [Meta Muse](https://muse.ai/) is how much you can get done in a WhatsApp conversation.

You can ask it to go through your unread emails, help you prepare for your next meeting or plan a trip around the places you’ve saved on Instagram. If you shop at Walmart, you can even ask it to put together your grocery order on your way home.

Which of these tasks Muse can do for you depends on the apps you connect and the permissions you give it.

While researching my [Muse vs Grok Bot comparison](https://composio.dev/content/muse-vs-grok-bot), I came across a [Reddit post](https://www.reddit.com/r/MuseAgent/comments/1wv28e9/) from someone who connected Muse to Sentry and GitHub. When Sentry reported a new error in their mobile app, Muse would check the code and draft a fix. Sometimes it had a fix ready before the developer knew about the error.

That got me curious about what else people were doing with Muse connectors. So I went through Meta’s documentation, checked what the app providers say their connectors can do and spent some time on r/MuseAgent to see where people ran into problems.

Here are the 18 I’d recommend, grouped by what you want to get done.

## TL;DR

I’d start with **Gmail and Google Calendar**. Your calendar tells you who you’re meeting, but the last email they sent you might change what you need to prepare.

If you work across several apps, I’d add **Composio**. If you’re here for something you can try in the next five minutes, ask Muse to turn a recipe you saved on **Instagram** into a shopping list.

## What are Muse connectors?

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-meta-muse-connectors/01-image.png)

Muse connectors let Meta’s personal AI agent read information from your apps and take actions in them with your permission.

Say you ask Muse to find time for a call. With access to Google Calendar, it can check when you’re free. Give it access to Gmail as well, and it can check which times the other person suggested. To send an invite, it also needs permission to change your calendar.

For most apps, you can ask Muse to connect the app by name or go to **Settings → Connectors**, select **Connect** and review the permissions. [Meta explains how access and approvals work](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/). The options you see depend on your account and where you live.

Muse's activity log shows what it's working on and which tasks it has completed.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-meta-muse-connectors/02-image.png)

## How I picked the best Muse connectors

I looked for tasks you’d want to repeat, a clear reason to give Muse access to the app and enough information to explain what you can do with it. I’ve linked to user reports where they add something the documentation leaves out.

The prompts below are examples to try. I haven’t run every one in a live Muse account. I’ve grouped Drive, Docs and Sheets into one entry because I’d use all three for the same task. You may need to connect them separately.

When I asked Muse to check its connector inventory, it identified 368 system connectors. Some were available without signing in, while others required an account or had regional restrictions.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-meta-muse-connectors/03-image.png)

## The best Muse connectors at a glance

| What you want to do | Connectors I’d use |
| --- | --- |
| Work across several apps | Composio (custom MCP connector) |
| Manage email, meetings and files | Gmail, Google Calendar, Google Drive + Docs + Sheets |
| Keep up with projects and code | Slack, Notion, Granola, GitHub |
| Design and market a product | Canva, Figma, HubSpot, Instagram |
| Run a business and manage accounts | Shopify, Stripe, QuickBooks |
| Listen to music, shop and track spending | Spotify, Walmart, Plaid |

## Best Muse connector for multi-app workflows

### 1. Composio

A customer asks when you’ll fix a bug. You can find their original email in Gmail, but the engineer who picked it up posted an update in Linear. Someone else linked a pull request in GitHub. Before you reply, you need to know whether the fix has actually reached the customer.

This is where I’d use [Composio](https://composio.dev/). You add it to Muse once as a custom connector, then connect the accounts you need. Muse can use tools from several apps in the same conversation through the Model Context Protocol (MCP).

> Find Acme’s latest email about the CSV export bug. Check the related Linear issue and GitHub pull request. Tell me what changed and whether anyone confirmed the release. Draft a reply with links to your sources. Leave it in drafts.

I’d ask for release confirmation because a merged pull request tells you the team accepted a change. It can still take days for customers to get it.

You can also use [Composio Instant](https://composio.dev/toolkits/serper/api) for supported paid APIs. For example, if Serper is available in your setup, you can ask Muse to research competing products before it drafts a comparison in Google Docs. Composio charges your balance for those calls, so you can use Serper without a separate Serper API key.

#### How to connect Composio to Muse

1. Open the [Composio setup guide for Muse](https://composio.dev/toolkits/composio/framework/muse) and follow the link to the Muse page in your dashboard.
2. Copy your Composio key and open a new Muse chat.
3. Send the following prompt.

   > Create a custom connector called Composio. Connect to [https://connect.composio.dev/mcp](https://connect.composio.dev/mcp) using Streamable HTTP. Send the API key in the x-consumer-api-key header. Open the secure credentials store so I can enter the key there.

4. Select **Add custom connector**, enter the key in the secure field and select **Add**. Keep the key out of the chat.
5. Ask Muse to list the available Composio tools. Then ask it to connect the apps you need and sign in to each one.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-meta-muse-connectors/04-image.png)

## Best Muse connectors for email, scheduling and files

### 2. Gmail

I’d start with [Gmail](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/) if you often read an email on your phone, decide to reply when you get back to your laptop and forget about it.

Ask Muse to look for questions you haven’t answered. Give it a time range and tell it what counts as a reply. Otherwise, an automated receipt can get as much attention as a customer waiting for a quote.

> Check the last three days of email. Find questions people asked me that I haven’t answered in the same thread. Skip newsletters and automated notifications. Show me the question, the sender and a link to each email.

When you connect Gmail, decide whether Muse can read new messages as they arrive. You can start with read access and review the results before you let it send anything.

[One user](https://www.reddit.com/r/MuseAgent/comments/1yji1m2/) who handled 300 to 500 emails a day was cut off after sending about 30 through Gmail, then hit a similar limit in Outlook. They suspect a Muse limit, though I found no confirmation from Meta.

Muse shows you what information it can access before you connect your Gmail account.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-meta-muse-connectors/05-image.png)

### 3. Google Calendar

The most useful part of [Google Calendar](https://about.fb.com/news/2026/12/muse-is-now-available-in-india-the-worlds-first-personal-ai-agent-built-for-everyone/) for me is the time between meetings. A free hour looks less useful when you need 30 minutes to get to the next appointment.

> Look at tomorrow’s calendar. I need 90 minutes to finish a draft and 30 minutes to get to my 4 pm appointment. Where can I fit the writing in? Show me the options before you move anything.

Connect the account you use for meetings. If you also keep a personal calendar, check which calendars Muse can see before you rely on its suggestions. It needs write access to send invitations or change events.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-meta-muse-connectors/06-image.png)

### 4. Google Drive, Docs and Sheets

I’d use these three together for a monthly content report. Drive helps you find the previous report, Sheets gives you the numbers and Docs gives you a place to write up what changed.

> Find November’s content report in Drive. Compare the November and December tabs in our traffic sheet. Draft a new report in Docs using November’s headings. Include the five pages with the largest drop in clicks and link to the source sheet.

Look for [Drive, Docs and Sheets](https://musedirectory.ai/category/productivity) separately in Muse settings. If you only want to review the numbers, ask for the report in chat and leave the original files alone.

One detail I’d always include in this prompt is the metric. The page with the largest percentage drop can be a page that went from two clicks to one.

## Best Muse connectors for productivity and development

### 5. Slack

After a few days away from work, I usually want to know which decisions changed while I was out. A summary of every conversation still leaves me with a lot to read.

With the [Slack connector](https://slack.com/marketplace/A0C21BG1SDB-muse), you can narrow the search to a channel, a project and a few people.

> Read the threads about the December release in #product and #engineering since Monday. What did we agree to ship? List anything we postponed and link to the message where we made each decision.

Connect the right workspace and start with a channel you can check yourself. If the team only discussed an idea, ask Muse to mark it as an open question. That distinction matters when you use the summary to write release notes.

### 6. Notion

Slack tells you what the team discussed. [Notion](https://musedirectory.ai/category/productivity) is where I’d check whether anyone updated the project plan.

Suppose the team moved a launch by a week. The launch brief might show the new date while the onboarding guide and email schedule still show the old one.

> Find the pages that mention the January launch. Use the launch brief as the source for the release date. List any pages that disagree with it and suggest edits for each one.

When you connect Notion, give Muse access to the relevant pages. Ask it to show you the proposed edits before it updates a shared document, especially if several teams use it.

### 7. Granola

The most useful thing I’d ask [Granola](https://musedirectory.ai/category/productivity) to help me find is a promise I made on a call.

If you talk to several customers a week, you might remember that you promised someone an early look at a feature but forget who asked for it. Muse can look through the meeting notes you share with it.

> Check my customer calls from the last two weeks. What did I promise to send or do? Include the customer, the meeting date and the words I used. Leave the deadline blank if I didn’t give one.

Connect the Granola account you use for calls and check the results against one meeting you remember well. If you also connect Gmail, ask Muse to look for the follow-up email before it adds the task to your list.

### 8. GitHub

The [developer I mentioned earlier](https://www.reddit.com/r/MuseAgent/comments/1wv28e9/) used Sentry to spot errors and GitHub to investigate them. That’s an important detail if you want to try the same setup. You need a way to tell Muse when something breaks.

For a simpler first task, give Muse an issue number and ask it to trace what happened.

> Check issue #482 in our GitHub repository. Find the pull request that addresses it, summarize the fix and list any review comments the author still needs to answer. Link to the relevant code.

Look for [GitHub in Muse settings](https://musedirectory.ai/connector/github) or [connect it through Composio](https://composio.dev/toolkits/github/framework/muse). Start with one repository. If you want Muse to draft a patch, review the changes and run your tests before you merge it.

## Best Muse connectors for design and marketing

### 9. Canva

If you already have a set of templates in Canva, you know how much time it takes to adapt the same announcement for a newsletter, a LinkedIn post and an event flyer.

[Canva’s Muse integration](https://about.fb.com/news/2026/12/muse-for-small-business-launches-in-australia/) can use your existing logos, photos and designs to create a design you can edit in Canva.

> Use our last webinar flyer as a template for a LinkedIn post. Change the title to “How we built our first AI agent” and the date to January 14. Keep the speaker photo and logo. Leave room for a registration link.

Connect the Canva account that holds your brand assets. I’d open the result in Canva to check the layout, date and speaker details before I publish it.

### 10. Figma

I’d use [Figma](https://musedirectory.ai/category/developer-tools) when I need to explain how a product works. If you write documentation, a small change to a button label can make a whole set of instructions hard to follow.

> Review the onboarding frames in this Figma file. List each screen in order, copy the exact button labels and flag any step where the next action is unclear.

Connect Figma and share a link to the specific frame or page. If the file contains several versions, tell Muse which one to use. Before you publish the instructions, compare them with the version customers can access.

### 11. HubSpot

One question I’d ask before planning next month’s content is which campaigns led to actual sales conversations.

[HubSpot’s connector for Muse](https://ecosystem.hubspot.com/marketplace/listing/hubspot-connector-for-muse-from-meta) can show you which posts, emails and campaigns brought in contacts, deals and revenue. It can also draft marketing emails using your customer data.

> Compare our last three webinar campaigns. Show me registrations, new contacts and deals for each. Then draft a follow-up email for people who attended but haven’t booked a demo. Flag any numbers you can’t find.

If you use HubSpot at work, you may need a Super Admin to approve the connector first. Muse respects your existing HubSpot permissions, so it can only access the data you’re allowed to see.

You can draft marketing emails and review them in HubSpot before sending them. Muse can also schedule and publish social posts after you approve them.

### 12. Instagram

How many reels have you saved because you wanted to try a recipe or visit a place, only to forget about them a week later?

[Meta’s own example](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) is a recipe reel. Muse can use it to make a shopping list. I’d also use saved posts to plan content.

> Look at the product demos I saved on Instagram last week. How does each one show the problem in the first few seconds? Suggest three ways we could open a demo of our new search feature.

If Instagram and Muse share the same Accounts Center, [Meta connects them automatically](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/). Check your settings before you start. For business use, [Meta Business Manager](https://about.fb.com/news/2026/12/muse-for-small-business-launches-in-australia/) lets you connect a professional Instagram account, Facebook Pages and ad accounts together.

## Best Muse connectors for business and accounting

### 13. Shopify

For a store owner, a useful Monday morning question is which customers are still waiting for orders that should have shipped last week.

[Meta lists Shopify](https://about.fb.com/news/2026/09/introducing-muse-small-business/) among its business connectors. Choose the connection for your store and check whether Muse can read orders and fulfillment details. Shop Pay serves shoppers at checkout.

> Find paid orders from last week that we haven’t shipped. Group them by product and show the oldest order first. Set aside preorders and orders with a later shipping date.

If several orders contain the same item, I’d check its stock level next. That gives you a specific problem to investigate before you email customers.

### 14. Stripe

If someone tells you they paid twice, a quick search by name can turn up several payment attempts for the same order. What you need to know is how many succeeded.

Connect your [Stripe business account](https://musedirectory.ai/connector/stripe) and start with a payment reference. [Link by Stripe](https://www.meta.com/help/superintelligence/1436362127544482/) covers purchases you make through Muse, which is a separate use case.

> Look up the payment attempts for this order. Show the amount, currency, time and status of each attempt. Flag any possible duplicate charges. Don’t issue a refund.

Check the payment IDs in Stripe before you act. I’d keep approvals on for refunds and any changes to a subscription.

### 15. QuickBooks

Stripe can tell you whether a payment went through. [QuickBooks](https://musedirectory.ai/connector/quickbooks) is where I’d look when I want to know which customers still owe us money.

> List overdue invoices by customer. Separate invoices that are up to 30 days late from those that are more than 30 days late. Show the remaining balance after partial payments and draft a reminder for the oldest invoice.

Select the correct company in QuickBooks and check the date of the last payment update. If a customer paid by bank transfer yesterday and you haven’t recorded it yet, you could end up chasing a payment you already received.

## Best Muse connectors for shopping, entertainment and personal finance

### 16. Spotify

I’d use Spotify for the kind of request that usually takes a few searches and a lot of skipping.

> Make a 45-minute playlist for my evening run. Start with two slower tracks, pick up the pace for the next 30 minutes and slow down for the last five. Use songs I’ve saved and add a few I might like.

[Spotify says](https://newsroom.spotify.com/2026-09-23/spotify-meta-muse-agent/) Muse can play music, save songs to your library, build playlists and help you find podcasts and audiobooks. Ask Muse to connect Spotify, sign in and tell it which device to use for playback.

Creating a playlist and adding tracks to an existing one can give you different results. [One user](https://www.reddit.com/r/MuseAgent/comments/1yccoug/) reported that Muse couldn’t add songs to their playlist even after they allowed access.

### 17. Walmart

This is the connector I’d pair with Instagram. Once Muse has a recipe, tell it how many people you’re cooking for and what you already have in the kitchen.

> Use the pasta recipe I saved on Instagram. I’m cooking for four and I already have olive oil, garlic and salt. Add the remaining ingredients to my Walmart cart. Keep the total under \$30 and show me the pack sizes before checkout. Don’t place the order.

[Walmart lets you browse and build a cart](https://www.walmart.com/help/article/shopping-with-walmart-and-muse/1249fa80a6904f4bbae8b782d9de976a) before you sign in. At your first checkout, you choose a payment method, a shipping address and a spending limit per order.

Walmart asks for approval when the total exceeds that limit. If you only want a shopping list or a cart, say so in your request.

Two users reported that Walmart cancelled their Muse orders within minutes, citing its terms ([first report](https://www.reddit.com/r/MuseAgent/comments/1yem90l/), [second report](https://www.reddit.com/r/MuseAgent/comments/1y4ubdb/)). Check your confirmation before you count on a delivery.

### 18. Plaid

If you pay for subscriptions across two cards and a bank account, you can spend a fair amount of time figuring out which ones still charge you.

Through [Plaid](https://plaid.com/blog/meta-muse/), Muse can access balances, transactions and investment holdings from the financial accounts you choose to share. Start in **Finances** in Muse, select your institution and review which accounts and data you want to connect.

> Look for recurring charges in the last 90 days. Group them by merchant, show the last three payment dates and flag any price changes. Put anything you’re unsure about in a separate list.

I’d check the list against my statements. Two purchases at the same store can look like a subscription. Also, [one Muse user](https://www.reddit.com/r/MuseAgent/comments/1yfmsz7/) reported that Plaid disappeared from their account. Check whether you have access before you plan a recurring report around it.

## When should you use a custom Muse connector?

Muse already connects to many of the apps you use every day. So when does it make sense to add a custom connector? I’d consider one when an app is missing from Muse, when I need to work across multiple accounts or when I want access to paid APIs without managing separate subscriptions and API keys.

| What you want to do | What I'd use |
| --- | --- |
| Work in one app, such as Gmail or Google Calendar | Built-in connector |
| Combine several apps Muse already supports | Built-in connectors, or Composio if you already have those apps connected there |
| Use one app Muse doesn't offer | The provider's MCP server, or Composio |
| Use several apps Muse doesn't offer | Composio |
| Use more than one account for the same app | Composio |
| Use paid search or enrichment APIs without separate keys | Composio Instant |

## How to add a custom connector to Muse

If you can’t find an app under **Settings → Connectors**, check whether the provider offers a remote MCP server and supports the sign-in method you need. You can also look for the app in the [Composio toolkit directory](https://composio.dev/toolkits).

For a direct connection, get the server address and sign-in instructions from the provider. Then ask Muse to create a custom connector.

> Create a custom connector for \[app name\] using \[server URL\]. Show me the permissions it needs. If you need an API key, open the secure credentials store.

Follow the sign-in steps and try a request you can verify, such as finding a document by its exact title. If you already connected Composio, ask Muse to find the app through Composio first. You may only need to sign in to that app.

## Are Muse connectors safe to use?

The first thing I’d check is what Muse can do after you connect an account. Reading your calendar, inviting someone to a meeting and moving an existing appointment have different consequences.

[Meta lets you manage permissions and approvals](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/). Here’s how I’d set them up.

- **Start with read access** where the connector offers it. Check the results before you allow changes.
- **Review actions that affect someone else.** I’d keep approvals on for sending emails, publishing posts and issuing refunds.
- **Check the provider before you add a custom connector.** Meta says it doesn’t review custom connectors or how they use your information.
- **Review what Muse remembers.** You can disconnect an app under Settings → Connectors, or check Accounts Center for Instagram, Facebook and Threads. That stops future exchanges, but information Muse already used can remain in its memory and chat history.

## Frequently asked questions

### How do I see all the connectors available to me?

Open **Settings → Connectors** in Muse. [Meta says](https://muse.ai/business) available apps and actions vary by market and account permissions. That’s why you might see a connector in someone else’s screenshot and still have trouble finding it in your account.

### Can I use Muse connectors through WhatsApp?

Yes. [You can talk to Muse through WhatsApp](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) where it’s available. Once you connect your apps, you can ask Muse to use them in that conversation. You may still need to open a sign-in or approval screen to complete a task.

### How many connectors does Muse have?

Meta doesn't publish a number. Muse listed 368 when I checked in \[month and year\]. What you see depends on your country and account.

### Does Muse have an Amazon connector?

No. Amazon has blocked Muse since September 2026. Walmart is the closest alternative on this list, though its connector searches the US catalog.

### Can Muse monitor my apps in the background?

It depends on the connector. [Meta says](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/) calendar connectors can tell Muse when your schedule changes, and you can allow it to read incoming email. Check what each app supports before you rely on it for alerts.

### Can I disconnect a Muse connector?

Yes. Open **Settings → Connectors**, choose the app and disconnect it. For Instagram, Facebook and Threads, check the accounts you’ve linked in Accounts Center as well.

## Which Muse connectors should you start with?

I’d start with one task you already do every day. For me, that would be getting ready for the first call of the morning.

> Check my first meeting tomorrow. Find the last email I exchanged with the person I’m meeting and the notes from our previous call. What did I promise them, what have I already sent and what do I still owe them? Link to each source.

Gmail and Google Calendar cover most of that request. Add Granola if you keep your call notes there. If the answer also depends on a ticket in Linear or a change in GitHub, that’s when I’d [connect Composio to Muse](https://composio.dev/toolkits/composio/framework/muse).

It’s much easier to decide which app to connect next once you see what’s missing from that first answer.
