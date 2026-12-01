# 11 Best n8n Alternatives for AI Automation I Actually Tested in 2026

n8n is one of the most popular tools for [AI workflow automation](https://composio.dev/content/top-ai-workflow-automation-tools-you-must-not-miss-in-2026) that you can run yourself. It gives you a visual node editor, and you can add JavaScript and Python to it. It has AI Agent nodes, it supports the Model Context Protocol (MCP), and n8n Cloud bills you for each execution instead of each step.

In October 2025, n8n raised \$180 million in a [Series C at a \$2.5 billion valuation](https://blog.n8n.io/series-c/), and it reported more than 230,000 active users.

## So why do so many people still search for an n8n alternative?

Three reasons come up again and again, and the search data shows them. People search for "open source", "free", and "self-hosted" n8n alternatives. n8n uses a fair-code license, and the Open Source Initiative does not count it as open source.

You can run the Community Edition for free inside your company. But you can't resell it or put it inside your own product without a commercial license. n8n Cloud has no free plan after the trial ends. And when you self-host to save money, you must run, patch, and scale your own server.

The 11 tools below solve these problems. I grouped them the way people compare them: open-source tools that you host, easier hosted builders, AI-first tools, and the tool layer for agents that you build in code or run from Claude, Codex, or Cursor. I checked every price in November 2026. Prices change often, so check each vendor's pricing page before you buy.

### What n8n costs for AI work

n8n's pricing is fair for many teams. One full workflow run counts as one execution, whether it has three steps or fifty. So complex workflows cost less on n8n than on tools that charge for each step.

If you self-host the Community Edition, you get unlimited executions, and you pay only for the server. But n8n Cloud has no free plan. These are the paid plans, billed yearly:

- **Starter:** €20 a month for 2,500 executions
- **Pro:** €50 a month for 10,000 executions
- **Business:** €667 a month for 40,000 executions, with SSO. You can only self-host this plan.
- **Enterprise:** custom price

All plans include unlimited users and workflows. For current rates, see the [n8n pricing page](https://n8n.io/pricing).

The license is the other problem, and "open source n8n alternative" is one of the most searched phrases in this group. n8n uses the Sustainable Use License, which n8n calls fair code. You can use n8n inside your company and self-host it. But you can't resell it or sell it as a hosted service to your customers. If you want an OSI-approved license, look at Activepieces (MIT), Sim (Apache 2.0), and Windmill (AGPLv3) below.

The node editor also expects some skill with data structures and code. So many teams want a simpler tool or a more open one. n8n is a strong tool, but it doesn't fit every team.

### How I evaluated these tools

I wanted to find out which tool fits which job when you move AI work off n8n. So I kept n8n as the baseline, and I compared each tool with what n8n does well: self-hosting, execution-based pricing, and deep AI nodes.

I checked the same six things for each tool:

- **The license and hosting model.** Most people look for an n8n alternative because they want an open-source license, and n8n's fair-code license doesn't give them one.
- **The pricing model and the real cost.** Executions, operations, tasks, credits, and tool calls each charge for different things. So I turned each one into a simple example where it helped.
- **AI and MCP support.** This covers AI agents, Model Context Protocol support, vector stores, and the models that each tool can use.
- **The integration catalog.** I compared it with n8n's catalog, and I checked whether the connectors come prebuilt or you write them as code.
- **Who the tool is for.** Some tools suit non-technical business users, and others suit engineers who write code.
- **How well it replaces n8n on a real job.** A feature list can look good, so I checked how each tool handles real work.

### Top n8n alternatives compared at a glance

| Tool | Open source? | License and hosting | Pricing model | Free or self-host | AI and MCP | Best for |
| --- | --- | --- | --- | --- | --- | --- |
| n8n | No (fair code) | Fair code, self-host or cloud | Per execution | Free self-host, no free cloud plan | AI Agent node, MCP client and server | Technical teams that run their own AI workflows |
| Composio | No | Proprietary; cloud, VPC, or self-host | Per tool call | Free plan with 10,000 app tool calls a month | Managed auth, MCP gateway, SDKs | Work from Claude, Codex, Cursor, and other agents |
| Activepieces | Yes (core) | MIT core, self-host or cloud | Per credit, 1 credit per run | Free self-host; 1,000 free cloud credits a month | AI agents and MCP on every plan | Most teams that want an open-source n8n |
| Sim | Yes (core) | Apache 2.0 core, self-host or cloud | Per credit | Free self-host; 1,000 one-time cloud credits | Agent builder, MCP, local models | Teams whose workflows are becoming AI agents |
| Oasis | No | Cloud, VPC, and on-prem | Per seat | Free plan; enterprise self-host | Multi-agent rooms and schedules | People and agents working in one place |
| Windmill | Yes (Community Edition) | AGPLv3, self-host or cloud | Seats and compute units | Free self-host, unlimited executions | AI agent steps, MCP | Engineers who want open source and real code |
| Dify | No (source-available; restrictions apply) | Modified Apache 2.0, self-host or cloud | Per workspace | Free self-host; free Sandbox cloud plan | LLM apps, RAG, agents | LLM apps and document retrieval |
| Make | No | Proprietary, cloud only | Per credit | 1,000 credits a month | Make AI Agents, Maia, MCP | Hosted visual automation |
| Zapier | No | Proprietary, cloud only | Per task | 100 tasks a month | Copilot, Agents, MCP | The most apps and the fastest setup |
| Power Automate | No | Proprietary, cloud and desktop | Per user or per bot | 30-day trial | Copilot, desktop RPA | Microsoft 365 teams |
| Gumloop | No | Proprietary, cloud only | Per credit | 14-day trial, no free plan | AI-first nodes, MCP | Ops and growth teams with AI-heavy work |
| Lindy | No | Proprietary, cloud only | Per credit, per user | \$50 in trial credits | Agents from plain-language prompts | Email, meeting, and sales agents |

#### 1. [Composio](https://composio.dev/): the tool layer for agents you build or run

![Composio homepage: plug every app into your agents](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/01-composio.webp)

The other tools on this list give you a builder, either visual or code-first. Composio solves a different problem. You connect all your apps to Claude, Grok bot, ChatGPT and let it do all the automations. You can automate workflows, schedule tasks and more.

An n8n workflow follows fixed steps. An agent picks its next tool while it runs, so it needs a different kind of tool layer. Composio gives your agent authenticated access to more than 2,000 apps. It manages OAuth for you, so you don't have to refresh tokens yourself.

It ships Python and TypeScript SDKs, a CLI, and a [managed MCP gateway](https://composio.dev/mcp-gateway).

### Why use over n8n?

- Made for AI agents, with managed auth for more than [2,000 apps](https://composio.dev/toolkits)
- SDKs, a CLI, a managed MCP gateway, and a tool router that keeps context small
- Use your apps across agents Grok Bot, ChatGPT, Claude, etc.
- A free plan, per-tool-call pricing, and a VPC or on-premises option
- It has no visual builder, so it suits developers and people who use agents through MCP
- It doesn't replace a no-code automation tool one for one
- You still design and run the agent yourself

Composio charges per tool call. The [free plan](https://composio.dev/pricing) includes \$2 in one-time credits and up to 10,000 app tool calls a month. The Standard plan costs \$18 per seat each month, and each seat adds 10,000 tool calls to a shared pool. Enterprise adds VPC and on-premises deployment.

Many teams build their first agents on n8n, Make, or Zapier. Then they find that those tools weren't made for agents in production. If your AI automation runs through Claude Code, Codex, or another agent, Composio is the layer you need.

**Watch**

https://www.youtube.com/watch?v=vVLSkf2ZGoM

#### 2. [Activepieces](https://www.activepieces.com/): the open-source pick people choose first

![Activepieces homepage: open source automation builder](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/02-activepieces.webp)

Activepieces is the tool that people name most often when they ask for an open-source n8n alternative. Its Community Edition uses the MIT license, so you can self-host it for free with unlimited flows and runs. The code is on [GitHub](https://github.com/activepieces/activepieces).

n8n expects some technical skill. Activepieces has a simpler drag-and-drop builder, and non-technical users learn it faster.

Its biggest strength for AI work is MCP. Activepieces has more than 700 integrations, which it calls pieces, and its team writes them as TypeScript packages. Each piece also works as an MCP server, so Claude, Cursor, or ChatGPT can call it as a tool without custom setup. AI agents run on every plan, including Free. An AI Copilot drafts flows from a plain description, and human-in-the-loop steps pause a flow until someone approves it.

On the cloud, the Free plan costs \$0 and includes 1,000 credits a month, unlimited flows, and up to 5 users. You don't need a card. Plus costs \$20 a month for 10,000 credits. Team costs \$200 a month for 50,000 credits, 25 users, and SSO. Ultimate has custom pricing. A run uses 1 credit, no matter how many steps it has. AI steps cost more, unless you add your own AI keys on Plus or higher. On Free, runs wait for next month when you run out of credits. On Plus and Team, extra credits cost \$0.007 each. To put the builder inside your own product, Embed starts at \$36,000 a year. See the [Activepieces pricing page](https://www.activepieces.com/pricing).

Activepieces has SOC 2 Type II, and you can keep your data in its EU cloud or on your own servers. The two tools have similar integration coverage, but n8n's nodes often go deeper. Activepieces wins on its license and on MCP.

**Pros**

- MIT license, and free to self-host with unlimited flows and runs
- Every integration works as an MCP server, and AI agents run on every plan, including Free
- A free cloud plan with 1,000 credits a month, and 1 credit per run however many steps it has

**Cons**

- n8n's nodes often go deeper than Activepieces pieces
- Cloud runs can be slower than n8n, because flows run in sandboxed isolation
- AI steps use more credits, unless you add your own AI keys

**Watch**

https://www.youtube.com/watch?v=8ExraM9WLb8

#### 3. [Sim](https://www.sim.ai/): open-source builder for AI agent workflows

![Sim homepage: workflows for LLMs](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/03-sim.webp)

Sim is an open-source workspace for building, running, and managing AI agents. Its core uses the Apache 2.0 license, so you can self-host it, change it, and use it in commercial work. n8n treats AI as one type of node. Sim puts the agent at the center, with knowledge bases, tables, and run logs in the same workspace.

You can build in three ways: on a visual canvas, by describing the workflow in chat, or with code. Sim connects to OpenAI, Anthropic, Google, and other model providers. When you self-host it, it can also use local models through Ollama, vLLM, LM Studio, or LiteLLM. It has more than 270 integrations, and it supports MCP servers. A Human in the Loop block pauses a run until a person approves it.

The cloud Free plan gives you 1,000 credits one time. Pro costs \$25 per user each month, Max costs \$100 per user each month, and Enterprise has custom pricing, listed on [Sim's pricing page](https://www.sim.ai/pricing). Self-hosting the core has no license fee. Features in Sim's enterprise folder use a separate license, and they need an Enterprise plan for production use.

**Pros**

- Apache 2.0 core that you can self-host for free
- Made for agents, with approvals, knowledge bases, and run logs
- Works with cloud models and local models

**Cons**

- Fewer integrations and templates than n8n, Make, or Zapier
- The free cloud credits don't renew each month
- Enterprise features need a paid plan, even when you self-host

#### 4. [Oasis](https://joinoasis.com/): a shared workspace for people and AI agents

![Oasis homepage: where humans and agents come to work](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/04-oasis.webp)

Oasis gives people and AI agents shared rooms where they work together. The rooms work like team chat, and they look different from a workflow canvas.

You can add different agents, coding harnesses, and models. You can connect them to more than 900 tools and put them into teams. In each room, people and agents chat, share context, and use @mentions to assign work. An agent can finish a task, send work to another agent, or ask a person for help.

Oasis can also run this work on its own. You create a schedule with a set of steps for a team of agents. The schedule runs at a fixed time or after an event. So the same agents can work with you in a room and run repeat tasks in the background.

The main difference is how each product organizes work. n8n puts the workflow first, and each node does one job. Oasis puts the agents first. They work with people, coordinate with other agents, use tools, and run scheduled workflows. Oasis is useful when you need automation and human-agent work in one system.

**Pricing**

- **Free, \$0 a month:** Up to 3 seats, 10 integrations, 10 scheduled rooms a month, and open-source models
- **Starter, \$19 a month:** Up to 10 seats, 25 integrations, 20 scheduled rooms a month, all models, and pay-as-you-go usage
- **Pro, \$199 a month:** Up to 50 seats, 50 integrations, 50 scheduled rooms a month, plus policies, admin controls, exports, SSO, and audit tools
- **Enterprise, custom price:** Unlimited seats, integrations, and scheduled rooms, with data residency, SSO, audit logs, and dedicated support

See the [Oasis pricing page](https://joinoasis.com/pricing) for current plan details.

**Pros**

- People and many AI agents work together in shared rooms
- You can use different agents, harnesses, and models with more than 900 tools
- You can run multi-agent workflows on a schedule or after an event

**Cons**

- Its agent-first structure is different from n8n's node-based canvas
- It focuses more on multi-agent work than on general automation
- Teams that move from n8n must organize their work around agents

#### 5. [Windmill](https://www.windmill.dev/): open source and code-first, built for speed

![Windmill flow editor with a code step](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/05-windmill.webp)

Windmill is the n8n alternative for engineers who want real code and an open-source license. Its Community Edition uses AGPLv3, and you can self-host it for free with unlimited executions. Its engine is written in Rust, so it runs workflows fast. You write steps in Python, TypeScript, Go, Bash, or SQL, and Windmill turns each script's parameters into a UI and an API.

For AI, Windmill has [AI Agent steps](https://www.windmill.dev/blog/ai-agents) that work with OpenAI, Anthropic, Azure OpenAI, Google Gemini, Mistral, Groq, and more. Any Windmill script can become a tool for the agent, and its JSON schema becomes the tool definition. Agents can also call external MCP servers, and Windmill shares its own scripts and flows over MCP. Windmill AI writes whole scripts and flows from a prompt.

You can self-host the Community Edition for free with unlimited executions. It allows up to 50 users and 3 workspaces, and SSO for up to 10 users. Enterprise starts at \$120 a month. It adds audit logs, SAML, Git sync for all users, and 24/7 support, and Windmill bills it by seats and compute units. Windmill Cloud also has Free and Team plans. See [Windmill's pricing page](https://www.windmill.dev/pricing) for cloud rates.

Compared with n8n, Windmill ships far fewer prebuilt connectors. So you connect to many services by writing a short script against their API. Teams that code often like this, because they control every call. The full source is on [GitHub](https://github.com/windmill-labs/windmill).

**Pros**

- AGPLv3 open source, and free to self-host with unlimited executions
- A fast Rust engine, with real code in Python, TypeScript, Go, Bash, or SQL, and auto-generated UIs and APIs
- Strong AI features: AI Agent steps, an MCP server and client, and Windmill AI

**Cons**

- Far fewer prebuilt connectors than n8n, so you write scripts for many APIs
- Made for developers, so non-coders need more time to start
- The AGPL license adds duties if you distribute or embed Windmill

**Watch**

https://www.youtube.com/watch?v=yE-eDNWTj3g

#### 6. [Dify](https://dify.ai/): open-source platform for LLM apps and RAG

![Dify workflow studio with a question classifier and knowledge retrieval](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/06-dify.webp)

Activepieces and Windmill are general automation tools that also do AI. Dify starts from the other side. It is a platform for LLM apps, such as chatbots, retrieval agents, and assistants that answer from your own documents. If your n8n workflows are mostly prompts, knowledge bases, and agents, Dify fits that work better than a general workflow tool.

You build apps and workflows on a visual canvas. Dify manages your models, prompts, datasets, and retrieval in one place, and its agents can call tools. You can use Dify Cloud, or you can self-host it.

Dify Cloud has a free Sandbox plan with 200 message credits. Professional costs \$59 per workspace each month, and Team costs \$159 per workspace each month, listed on [Dify's pricing page](https://dify.ai/pricing/dify-cloud). Yearly billing costs less. Self-hosting is free, but you pay for servers, model tokens, and a vector database.

Check the license before you build a product on Dify. It uses a modified Apache 2.0 license. You need a commercial license to run Dify as a multi-tenant service, and you can't remove its logo from the frontend.

**Pros**

- Made for LLM apps, RAG, and agents
- Runs in the cloud or on your own servers
- Dataset and retrieval tools in one place

**Cons**

- Less suited to plain app-to-app automation
- The modified license limits multi-tenant use
- You pay for model tokens and storage on top of the plan

#### 7. [Make](https://www.make.com/): easier hosted automation with no server to run

![Make AI automation canvas](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/07-make.webp)

Make, formerly Integromat and now part of Celonis, is the n8n alternative for people who want a visual builder without a server. You drag modules onto a canvas, and you connect more than 3,000 apps. You don't host, patch, or back up anything. Make is a good choice if you tried to self-host n8n and don't want to run a server.

Make charges by credits. Each module action uses one credit, and some AI features use more. The free plan gives you 1,000 credits a month. Core starts at about \$9 a month, billed yearly, for 10,000 credits, and Pro and Teams come after it. See [Make's pricing page](https://www.make.com/en/pricing) for current rates.

Make has strong AI features. Make AI Agents react when conditions change, and the Maia assistant builds scenarios from a description. Make also supports MCP, and it connects to OpenAI, Anthropic, and Google. But heavy users report one problem. The built-in AI modules use more credits than plain steps. So for high-volume AI work, call your model through the HTTP module with your own key, and you pay less. Support comes through forums and email.

**Pros**

- A visual builder with nothing to host, so you don't run an n8n server
- More than 3,000 apps, and a free plan with 1,000 credits a month
- Real AI features: Make AI Agents, the Maia assistant, and MCP support

**Cons**

- Credit use is hard to predict as scenarios grow, and AI modules use more credits
- Cloud only, so you can't self-host it
- Complex scenarios with nested routers are harder to debug

**Watch**

https://www.youtube.com/watch?v=DS4QbTpbVKw

#### 8. [Zapier](https://zapier.com/): the most apps and the shortest setup

![Zapier canvas for a lead workflow](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/08-zapier.webp)

If n8n's integrations or setup time hold you back, Zapier is the opposite choice. It connects more than 9,000 apps, more than any other tool on this list. A non-technical person can build a working automation in minutes, and they don't need a server or code. But its pricing model costs more as you grow.

Zapier charges per task. One task is one action that runs. So a five-step Zap that runs 150 times a month uses 750 tasks. The free plan gives you 100 tasks a month and two-step Zaps. Professional starts at \$19.99 a month, billed yearly, and Team starts at \$69 a month for up to 25 users. See [Zapier's pricing page](https://zapier.com/pricing).

For AI, Copilot drafts Zaps from a prompt, and Zapier Agents run as a separate product. Zapier MCP lets AI clients such as Claude and ChatGPT use Zapier's apps. MCP tool calls use tasks from your plan, but Zapier made them free until January 5, 2027. Zapier is the easiest tool to start with. But its cost goes up fastest when an AI agent runs at high volume. For simple automations across many apps, it is worth the price.

**Pros**

- The most apps at more than 9,000, and the fastest setup for non-technical users
- Copilot drafts Zaps from a prompt, and you also get Zapier Agents and MCP
- A free plan to test with, and a large template library

**Cons**

- Per-task pricing goes up fast, and MCP tool calls will use tasks after January 5, 2027
- The free plan allows only 100 tasks a month and two-step Zaps
- You can't self-host it, and it costs a lot at AI agent volume

Related: [Zapier Alternatives in 2026](https://composio.dev/content/zapier-alternatives)

**Watch**

https://www.youtube.com/watch?v=avQMU1yJkyY

#### 9. [Microsoft Power Automate](https://www.microsoft.com/en-us/power-platform/products/power-automate): for teams that run on Microsoft 365

![Microsoft Power Automate designer with Copilot](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/09-power-automate.webp)

If your company runs on Microsoft 365, Teams, SharePoint, and Dynamics, Power Automate is the natural choice. It has first-party connectors for Microsoft apps, and it uses the sign-in and admin controls that your IT team already manages.

It does two kinds of automation. Cloud flows connect apps through triggers and actions, as n8n does. Desktop flows use robotic process automation (RPA) to click and type in old desktop apps that have no API. n8n can't do that. Copilot helps you build flows from a description.

Microsoft lists a 30-day free trial. Power Automate Premium costs \$15 per user each month, and the Process plan for unattended bots costs \$150 per bot each month, both paid yearly. Many Microsoft 365 licenses also include basic Power Automate use. See [Microsoft's pricing page](https://www.microsoft.com/en-us/power-platform/products/power-automate/pricing).

**Pros**

- Deep connections to Microsoft 365, Teams, SharePoint, and Dynamics
- Desktop RPA for apps that have no API
- Data loss prevention, environments, and audit logs for IT teams

**Cons**

- Less useful outside the Microsoft stack
- Licensing mixes per-user, per-bot, and add-on charges
- Simple flows can take more setup than in Zapier or Make

**Watch**

[Build a Power Automate cloud flow using Copilot (click-through demo)](https://learn.microsoft.com/en-us/training/modules/introduction-power-automate/8-build-cloud-flow-copilot)

#### 10. [Gumloop](https://www.gumloop.com/): AI-first automation for non-developers

![Gumloop homepage: automate any workflow with AI](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/10-gumloop.webp)

In Gumloop, the AI model is the center of every flow, and the connectors give it data. You drag nodes onto a canvas to build agents and workflows. You can add OpenAI, Anthropic, or Google models to any node, and an AI assistant called Gummie builds a flow from a plain description. Gumloop has fewer native integrations than Zapier or Make, so it adds an HTTP node and MCP for other apps. It has SOC 2.

Gumloop no longer has a free plan. New accounts start with a 14-day trial of Pro, and the trial needs a card. Pro starts at \$37 a month and includes 20,000 credits. Every node uses credits, and AI nodes use more. So check the credit cost in the canvas before you run a loop. Extra credits cost \$0.005 each. See [Gumloop's pricing page](https://www.gumloop.com/pricing).

Teams at Shopify and Instacart use Gumloop. It fits an operations or growth person who automates research and content work that needs real reasoning. But it is too much for a plain trigger-then-action automation.

**Pros**

- An AI-first canvas where models are the center of every flow
- Gummie builds a working flow from a plain description
- Strong for research, enrichment, and content work that needs reasoning, with SOC 2

**Cons**

- Fewer native integrations than Zapier or Make
- Credit spend is hard to predict on AI-heavy nodes
- Too much for a simple trigger-then-action automation, and it has no free plan

**Watch**

https://www.youtube.com/watch?v=pNjZhhG00yk

#### 11. [Lindy](https://www.lindy.ai/): AI agents for email, meetings, and sales

![Lindy homepage: Hire Lindy, get it done](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/best-n8n-alternatives-for-ai-automation/11-lindy.webp)

Lindy skips most of the building. You describe the task in plain language, and Lindy creates an agent that does it. For example, the agent can triage your inbox, book meetings, write follow-ups, and update your CRM. You can still edit the steps yourself.

n8n gives you nodes, and you design each workflow. Lindy gives you an agent from a prompt or a template. So it suits people who want a working assistant for a common task. It suits them better than people who want to build complex logic.

New users get \$50 in free credits for 7 days. After that, Lindy bills each active user from \$29.99 a month for 3,000 credits. Some visitors see \$49.99 a month for 5,000 credits, so check [Lindy's pricing page](https://www.lindy.ai/pricing).

**Pros**

- Builds an agent from a plain-language prompt
- Ready-made templates for email, meetings, and sales
- Little setup for common tasks

**Cons**

- Credits add up at high volume
- Less control than n8n for complex logic
- You must give it access to your email and calendar

### Other options worth knowing

Some tools fit a narrow need. They didn't make the main list, but they can be the right choice for you.

- **Node-RED** (Apache 2.0) is a free, self-hosted tool for event-driven flows. Teams use it for devices, sensors, and MQTT. It has no official managed cloud, so you run it yourself.
- **Langflow** is an open-source visual builder for models, retrieval, and agents. Developers use it to build AI apps with Python components.
- **Kestra**, **Apache Airflow**, and **Temporal** run data pipelines and long jobs. You write workflows in code or YAML, and they handle retries and schedules.
- **Workato** and **Tray.ai** are enterprise integration platforms. They add governance, SLAs, and audit controls, and their prices fit large companies. Workato's self-service Pro plan starts at \$75 a month.
- **Google Workspace Studio** is Google's tool for AI agents in Gmail, Docs, Sheets, Drive, and Chat. You describe a task in plain language, and Gemini builds the flow. It comes with Google Workspace business and enterprise plans. It works best inside Google Workspace. For work across many other apps, n8n or the tools above fit better.

#### What happened to Pipedream and Flowise?

Earlier versions of this list included Pipedream and Flowise. Both changed in 2026.

- **Pipedream Workflows** shuts down on March 31, 2027. It no longer accepts new signups or subscriptions, and it gets no new features. Pipedream Connect, its MCP servers, and its API proxy continue.
- **Flowise** reached end of life on August 31, 2026. Its team froze the code in July and archived the GitHub repository in August. The Apache 2.0 code is still on GitHub, so you can fork it. But nobody maintains it now.

If you use either tool, plan your move now. Sim and Dify cover most Flowise use cases. Windmill, Activepieces, and Make cover most Pipedream workflows. And if your agents used Pipedream to reach your apps, Composio does that job.

| What makes you leave n8n | Narrow it down | Start with |
| --- | --- | --- |
| You run your work from Claude Code, Codex, Cursor, or another agent | You want your agent to use your apps | Composio |
| You want an OSI-approved open-source license | You want a simple visual builder | Activepieces (MIT) |
| You want an OSI-approved open-source license | Your workflows are becoming AI agents | Sim (Apache 2.0) |
| You want an OSI-approved open-source license | You want real code and speed | Windmill (AGPLv3) |
| You don't want to run a server | You want a hosted visual canvas | Make |
| You don't want to run a server | You want the most apps and the fastest setup | Zapier |
| You don't want to run a server | Your company runs on Microsoft 365 | Power Automate |
| Your work is AI first | You build LLM apps and RAG | Dify |
| Your work is AI first | You want no-code AI work for ops teams | Gumloop |
| Your work is AI first | You want a ready agent for email and meetings | Lindy |
| Your work is AI first | People and agents must work together | Oasis |
| Your company runs on Google Workspace | You automate Gmail, Docs, and Sheets | Google Workspace Studio |

### How to pick

Start from the thing that blocks you on n8n.

- **The license is the problem.** Activepieces (MIT), Sim (Apache 2.0), and Windmill (AGPLv3) are open source. Activepieces is the easiest of the three. Sim fits agent work, and Windmill fits engineers.
- **Running a server is the problem.** Make gives you a hosted canvas, and Zapier gives you the most apps with the least setup. Power Automate fits teams on Microsoft 365.
- **Your work is AI first.** Dify fits LLM apps and retrieval. Gumloop suits non-developers who do AI-heavy work, and Lindy gives you a ready agent for email and meetings.
- **You use an AI agent to do the work.** Composio connects your agent to your apps, so you can spend your time on the agent.

### How to move off n8n

You don't have to move everything at once. Use these steps:

1. List your n8n workflows.
2. For each one, note the trigger, credentials, code steps, and AI calls.
3. Pick one workflow that matters, but that isn't critical.
4. Build it in two tools from your shortlist.
5. Test it with real data, and include one error and one retry.
6. Compare the cost at your real monthly volume.
7. Move the other workflows one at a time.
8. Turn off each n8n workflow only after its new version runs without errors.

### Frequently asked questions

#### 1. What is the best n8n alternative?

No one tool is best for everyone, because each tool solves a different problem. Activepieces is the closest open-source swap. Sim fits teams whose workflows are becoming AI agents, and Windmill fits engineers who write code. Make and Zapier are the easiest hosted builders, and Power Automate fits Microsoft 365 teams. Composio is the best fit when you are building agents in code rather than visual workflows.

#### 2. What is the best open-source n8n alternative?

Activepieces uses MIT, Sim's core uses Apache 2.0, and Windmill uses AGPLv3. You can self-host all three for free. Activepieces is the most direct swap for n8n's visual builder. Sim is the pick for AI agent workflows, and Windmill is the pick if you want to write real code. Node-RED (Apache 2.0) is another option for event-driven flows.

#### 3. What is the best free n8n alternative?

Self-host Activepieces, Sim, Windmill, or Node-RED, and you pay only for the server. For hosted free plans, Composio gives you up to 10,000 app tool calls a month. Activepieces and Make each give you 1,000 credits a month, and Zapier gives you 100 tasks a month. Gumloop no longer has a free plan.

#### 4. Is Activepieces a good n8n alternative?

For most teams, yes. It has an MIT license, a simpler builder, and AI agents and MCP on every plan. Its cloud plans charge one credit per run, however many steps the run has. n8n still has deeper integrations and more control over code. So a team that works in JavaScript or Python may prefer n8n or Windmill.

#### 5. What is the best n8n alternative for non-technical users?

Make and Zapier are the easiest to learn, because you don't run a server and their builders are made for business users. Lindy is the fastest way to get a working agent for email or meetings. Activepieces is the easiest open-source option.

#### 6. Is there a HIPAA-compliant n8n alternative?

You can self-host an open-source tool such as Activepieces, Windmill, or Sim in your own compliant environment. Some vendors also offer HIPAA support on enterprise plans. Ask each vendor for a signed business associate agreement (BAA) before you handle protected health data.

#### 7. What is the best n8n alternative for AI agents and MCP?

If you run your work through Claude Code, Codex, or another agent, Composio gives it authenticated access to your apps through SDKs and a managed [MCP gateway](https://composio.dev/content/best-mcp-gateway-for-developers). Sim is the strongest open-source agent builder on this list. Activepieces turns every integration into an MCP server, and Windmill shares its scripts and flows over MCP.

#### 8. Is n8n open source?

No. n8n uses the Sustainable Use License, which n8n calls fair code. You can see and self-host the code, but the license limits commercial use. So the Open Source Initiative doesn't count it as open source.

#### 9. Is there a Google alternative to n8n?

Yes. Google Workspace Studio lets you build AI agents for Gmail, Docs, Sheets, Drive, and Chat from a plain-language description. It comes with Google Workspace business and enterprise plans. It works best inside Google Workspace, and n8n is still stronger for work across many other apps.

#### 10. What happened to Pipedream Workflows and Flowise?

Pipedream Workflows stopped taking new signups, and it shuts down on March 31, 2027. Flowise reached end of life on August 31, 2026, and its repository is archived. See "What happened to Pipedream and Flowise?" above for alternatives.

#### 11. Which n8n alternative is cheapest?

It depends on your volume. Self-hosted Activepieces, Sim, Windmill, and Node-RED have no license fee, but you pay for servers and upkeep. For hosted tools, compare the cost of your real workflows. Make and Zapier count each step, while Activepieces counts each run.

### Sources

- [n8n plans and pricing](https://n8n.io/pricing)
- [n8n Series C funding announcement](https://blog.n8n.io/series-c/)
- [Composio](https://composio.dev/) and [Composio pricing](https://composio.dev/pricing)
- [Composio AI agent tools](https://composio.dev/content/ai-agent-tools)
- [Activepieces pricing](https://www.activepieces.com/pricing)
- [Activepieces on GitHub](https://github.com/activepieces/activepieces)
- [Sim pricing](https://www.sim.ai/pricing) and [Sim on GitHub](https://github.com/simstudioai/sim)
- [Oasis pricing](https://joinoasis.com/pricing)
- [Windmill pricing](https://www.windmill.dev/pricing)
- [Windmill AI agent steps](https://www.windmill.dev/blog/ai-agents)
- [Windmill on GitHub](https://github.com/windmill-labs/windmill)
- [Dify Cloud pricing](https://dify.ai/pricing/dify-cloud)
- [Make pricing](https://www.make.com/en/pricing)
- [Zapier plans and pricing](https://zapier.com/pricing)
- [Power Automate pricing](https://www.microsoft.com/en-us/power-platform/products/power-automate/pricing)
- [Gumloop pricing](https://www.gumloop.com/pricing) and [Gumloop credits](https://docs.gumloop.com/core-concepts/credits)
- [Lindy pricing](https://www.lindy.ai/pricing)
- [Google Workspace Studio](https://workspace.google.com/blog/product-announcements/introducing-google-workspace-studio-agents-for-everyday-work)
- [Pipedream Workflows shutdown notice](https://pipedream.com/docs/workflows)
- [The Future of Flowise](https://flowiseai.com/sunset)
