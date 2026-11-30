# OpenAI decision API with Claude Code

Imagine you ask [Claude Code](https://composio.dev/claude) to build you a full-stack application with multiple components. Claude goes in, thinks a little and comes back; you are not satisfied, so you revise the plan and do it 3 times in a row.

Then you look at your credits consumption: 12-15% gone on the decisions alone.

In fact, decision-making has been the bottleneck for years, until [TypeSafe recently introduced JEV](https://typesafe.ai/blog/introducing-system-one-models-and-jev), a decision-1 model focused on making decisions at lightning speed and at a fraction of the cost.

[OpenAI also launched its Decisions API](https://openai.com/index/decisions-api/) for decision-making, but it's aimed at developers, not the common user like business people (hr, manager, CEO, CTO, CXO) and us.

Worry not; this blog will show you how to use [Composio](https://composio.dev/) or [Composio Instant](https://composio.dev/instant) to solve this problem step by step. Let’s begin

---

## Pre-requires

Before starting, we need a few things set up:

- [Claude Code:](https://composio.dev/claude) The agent we will be using for this demo
- Composio Account: One can sign up /log in at [Composio](https://composio.dev/)

To use the [OpenAI Decisions API](https://composio.dev/toolkits/openai/api), you will need an API key. We will look into how to get that next.

---

### How To Get OpenAI API Keys

To get the key, follow the steps:

- Step 1: Visit [https://developers.openai.com/](https://developers.openai.com/) and click the API Dashboard.
   ![OpenAI Developers homepage with the API Dashboard button highlighted](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/01-openai-developers-api-dashboard.webp)

- **Step 2**: On the next page, Log in / Sign up and navigate to the API Dashboard.
   ![OpenAI API Platform sign-in page](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/02-openai-platform-login.webp)

- **Step 3**: On the API Dashboard page, navigate to API keys in the sidebar and open it.
   ![OpenAI API dashboard with API keys highlighted in the sidebar](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/03-openai-dashboard-api-keys.webp)

- **Step 4:**  Then click on “Create a new secret key” and fill in the details:
   ![OpenAI Create new secret key dialog](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/04-create-new-secret-key.webp)

   - Name: any name; project name preferred
   - Project: I keep it as the default; suggested too
   - Expiration: Most important; set this to 30 days.
   - Permission: All is preferred, but if you want read-only support, choose that; restricted is the best of both worlds (all & read-only)

Click “Create secret key”, and you'll get a long string. Copy it; we will use it in the next step.

> Note: You can even start by directly logging in at : [https://platform.openai.com](https://platform.openai.com/login) and follow from step 3

Now that we have our key, it's time to use the decisions api in Claude Code

---

## Using OpenAI Decision API with Composio Instant

You can use Composio with Claude without a separate OpenAI API key with Composio Instant

First, connect Claude Code to Composio; the steps are straightforward.

- Go to the Claude app. Switch  to Claude Code
   ![Claude app switched to Claude Code with Plugins highlighted](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/05-claude-code-plugins.webp)

- Open the Plugins Section → click Add → select Custom Connector
   ![Claude Code Plugins page with Add custom connector in the Add menu](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/06-add-custom-connector-menu.webp)

- Fill in the fields:
   ![Add custom connector dialog with the Composio MCP URL](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/07-add-custom-connector-composio.webp)

- **Name**: Composio
- **URL**: [connect.composio.dev](https://connect.composio.dev/mcp)

Hit Complete → complete the OAuth & you are done. (I already have one, so it's stating that, not an error.)

However, to use Composio Instant, you need to enable it in the settings. Follow the instructions to do so:

> Note: Composio Instant uses zero markup fees, which means you only pay for what you use, composio don’t add up their own. You can learn more at [Composio Instant Pricing](https://composio.dev/pricing/platform) page.

- Open the [Composio Dashboard](https://dashboard.composio.dev/).
   ![Composio dashboard home page](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/08-composio-dashboard.webp)

- Head to Settings → General
   ![Composio Settings, General page](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/09-composio-settings-general.webp)

- Under Configuration, enable Composio Instant
   ![Composio Settings with the Instant toggle highlighted](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/10-enable-composio-instant.webp)

Now you have Instant enabled. Ensure you fund your wallet once by clicking on the wallet shown in the dashboard (1st image)

Once that is done, head back to the Claude code and prompt

```text
Using the Decisions API (Composio Instant), tell me which came first: the hen or the egg. 
```

You will see a response like this.

![Claude Code loading the OPENAI_CREATE_DECISION tool through the Composio Instant account](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/11-claude-code-decision-tool-call.webp)

As you can see, you got egg as a response.

In case you are curious, the question was run through `OPENAI_CREATE_DECISIONS` tools, present in Composio’s OpenAI toolkit. As for schema handling for decision-one models, Composio handled everything.

I enjoyed using it this way too and tried a few of the steps; take it as inspiration or build your own once we look at another approach as well

---

## Using OpenAI Decisions API in Claude Code with Composio

You can connect composio to Claude Code by following the [Composio Integration with Claude Code](https://composio.dev/claude) guide.

Once it's connected, prompt Claude Code:

```text
connect my composio accout to openai.
```

You will get a link; click it, and you will be prompted to enter the OpenAI API key.

![Composio form asking for an OpenAI API key](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/12-composio-openai-api-key-form.webp)

Paste the copied key and click Connect Account, and you're done.

Now you can ask questions about decisions you are confused about and get them resolved.

---

## Two Examples I Tried

Here are two examples I tried, along with the prompt and result.

### Forgotten Promise Tracker

I pulled everything I wrote in the last 5 days: sent Gmail, GitHub comments and PR reviews, Google Docs and comments, then used the decision api to classify it and create a sheet in Google Sheets.

The prompt I used

```text
Use Composio to run a "forgotten promises" tracker on my last 5 days of activity.

IMPORTANT: For every OpenAI Decisions API call, use Composio's OPENAI_CREATE_DECISION tool through the Composio instant account. Do not connect or ask for my own OpenAI account or API key. If the instant account isn't available, stop and tell me instead of using another method.

1. Collect (Composio): Fetch everything I wrote in the last 5 days:
   - My sent Gmail emails
   - My GitHub issue comments and PR reviews

2. Detect (Composio instant account → OPENAI_CREATE_DECISION, model gpt-6-luna): For each item, ask in one call:
   - predicate: "The author commits to doing something specific."
   - choice "recipient": manager / client / teammate / community
   - choice "deadline": explicit date / vague (e.g. "soon") / none
   - score "stakes": Trivial / Minor / Important / Relationship-damaging
   Keep only items where the commitment probability is above 0.8.

3. Verify (Composio, plus Composio instant account → OPENAI_CREATE_DECISION): For each commitment, fetch what happened afterwards (later replies in the same Gmail thread, linked or merged GitHub PRs, edits to the Google Doc since). Then ask:
   - predicate: "This later activity fulfils the commitment."
   Mark it open if the probability is below 0.5.

4. Deliver (Composio): Create a Google Sheet called "Open Promises" with these columns: Promise (short quote), Source app, Link, Recipient type, Deadline, Stakes, Days since made, Fulfilment probability. Sort by Stakes, then by Days since made.

Before running, estimate the number of items and the instant-account Decisions API cost, and tell me if it's over $0.50 along with any tools if not conneccted.

When done, give me a 3-line summary: total promises found, how many are open, and the oldest high-stakes one and link to the google doc you made.
```

I let this run for 1 minute and got the results:

![Claude Code summary of the forgotten promises tracker](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/13-promise-tracker-summary.webp)

And it also generated the Google Sheet for me:

![Open Promises Google Sheet created by Claude Code](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/14-open-promises-sheet.webp)

> Note: If you are not connected to the tools, you will be prompted to do so, ensure you connect.

Now let’s head to the 2nd one I tried

### Candidate Recruiter

HR has to go through 1000+ submissions for every hire; you can now automate this. That’s what I did.

I fetched candidate submissions from **GitHub**, checked and verified them against the coding standards in **Google Docs**, mapped them to the decisions one needs to take using the **Decisions API**, stored those decisions in Google Sheets based on the assigned points, and drafted an email in **Gmail**.

Prompt I used:

```text
Use Composio to read the candidate submission from the GitHub repo DevloperHS/assignment-submission and my "Recruiter Standards" Google Doc. 

Turn each standard into a Decisions API question (coding must-haves as predicates, system design and architecture as Poor/Fair/Good/Strong scores) and evaluate the code with OPENAI_CREATE_DECISION on the Composio instant account (gpt-6-luna, never my own OpenAI key). Pass if all must-haves are above 0.8 and all scores are Good or better; fail if any must-have is below 0.3; otherwise, mark "Human review". 

Log the result for each standard in a "Candidate Reviews" Google Sheet, and draft (don't send) a next-round invite or rejection email in Gmail.

At the end, output a very brief summary of what happened (2 lines), the link to the updated doc, and the associated cost.
```

![Claude Code summary of the candidate review with a link to the Candidate Reviews sheet](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/15-candidate-review-summary.webp)

 As you can see, it provided all the links and a brief summary of the decision. Files it generated.

![Candidate Reviews sheet, Recruiter Standards doc and draft decision email](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/16-candidate-review-files.webp)

What I liked most was that it left the final decision to me. I could either accept the review or hold.

![Claude Code asking whether to keep the rejection draft or switch to a human-review hold](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/openai-decision-api-with-claude-code/17-candidate-review-decision.webp)

You can try even more ideas that relate to your daily life, but these are the things I would keep in mind before doing so

---

## Conclusion

Systems like Decision API make the decision-making process faster than ever.  But they lack the flexibility when it comes to using multiple apps.

Composio solves this by offering an instant route, handling the required schema and making the process significantly faster while channelling the response across multiple contexts with context intact, as evident from the examples.

However, the agent can’t always be trusted, and the final decision should always rest with a human; that should be the core design philosophy for decision-one models like those from [Typesafe](https://typesafe.ai/blog/introducing-system-one-models-and-jev), [OpenAI](https://openai.com/index/decisions-api/), [Microsoft](https://ai.azure.com/catalog/models/Microsoft-Decision-1.1), [Google](https://x.com/googledevs/status/2120583940247552381) and others.

Regardless of all this, decision-making is becoming increasingly important for agents and humans; decision APIs are here to help, so what are you waiting for? Connect your Composio account and start making decisions.
