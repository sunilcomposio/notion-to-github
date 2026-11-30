# Jev vs Parallel Decisions API: Accuracy, Speed, Pricing, and When to Use Each

Parallel's launch demo has a pretty funny moment.

They asked Jev whether Parallel offers EU data residency. Jev said **no**, 86% sure.

Parallel had already launched EU data residency on October 14, but Jev doesn't search the web, so it just answered from what it already knew. 😑

Then they asked their own new API the same question. It said **yes**, 100% sure, with links to the pages it found.

![Jev answers no from model memory while Parallel Decisions answers yes from the live web, with sources](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/01-jev-vs-parallel-eu-residency.webp)

Kinda unfair, honestly. Nobody ever gave Jev a single page about it.

But that's the whole pitch of the [**Parallel Decisions API**](https://parallel.ai/products/decisions), which launched on October 25, 40 days after Jev. Same typed questions, same probabilities, except it searches the web before it answers.

Here's the thing, though.

Nine days later, a [dude](https://fdeinterviews.com/blog/parallel-decisions-api-web-grounded-decisions-tested) asked Parallel which version `jev-latest` points to. Parallel said 1.13, 99.9% sure. TypeSafe already had Jev 1.14. 🫠

So neither one is really great at everything. I mean, these are still AI models, and in my experience, these don't always work the way the benchmarks hype them in actual real-world problems.

> ℹ️ This is my third one of these. I compared Jev with [OpenAI Decisions](https://composio.dev/content/jev-vs-openai-decisions-api) and Gemini Decisions. Those two were mostly about price and media. This one is a bit different, because the two models aren't even answering from the same information.

---

## TL;DR

![Diagram: Jev judges only your data, while Parallel Decisions runs a web search before answering](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/02-where-the-answer-comes-from.webp)

|  | Jev | Parallel Decisions |
| --- | --- | --- |
| What it reads | Only what you send in `state` | Your `state` plus a live web search |
| Model | `jev-1.14.0`, and you can pin it | No model choice, just `mode: "fast"` |
| Question types | Choice, Score, Noul, Box (experimental) | Choice, Score, Noul, plus refusals |
| Price | \$0.042 / 1M input tokens, output free | \$1 / 1,000 requests, up to 100 questions each |
| Questions per call | No fixed cap, limited by context | 1 to 100 |
| Citations | None | Yes, for the whole request |
| Images | Experimental | No |
| Median latency | \~127 ms | \~0.56 s, search included |
| Composio Instant | Yes | Yes |

If I had to sum it up in one line:

> 💁 Jev judges what you already have. Parallel goes and looks it up first.

If the answer is already in your ticket, message, or record, pick **Jev**. It's faster and crazy cheaper.

If the answer is on the public web, like whether a vendor supports SSO, or you want to stay updated on things that change frequently, pick **Parallel**. It saves you from having to build the search part yourself.

A lot of agents need both, and that's fine.

---

## What is Jev?

![Jev by TypeSafe banner](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/03-jev-by-typesafe.webp)

Quick refresher, since I've covered Jev [a few times](https://composio.dev/content/how-to-build-a-real-time-ai-chat-moderator-with-jev) now.

Jev is TypeSafe AI's "System One" model. It doesn't write text. You send a `state` and some typed questions, and you get back typed answers with probabilities.

It has [four question types](https://docs.typesafe.ai/primitives): **Choice**, **Score**, **Noul** (yes/no) and an experimental **Box** for images.

Input costs \$0.042 per million tokens, and output is free. You can pin `jev-1.14.0`, which matters once you've tuned thresholds against it.

The important bit for this comparison:

> 💁 **Jev only knows what you put in `state`.** It doesn't browse, and it doesn't fetch the URLs you pass it. If the answer isn't in your input, it falls back on whatever it picked up in training.

That's that.

## What is Parallel Decisions API?

![Parallel Web Systems homepage](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/04-parallel-homepage.webp)

Parallel Web Systems makes search and research APIs for agents. Decisions is their take on a decision model.

You call `POST https://api.parallel.ai/v1/decisions` with a `state` and up to 100 named questions. Parallel runs **one** web search for the whole request, judges every question against what it found, and returns:

- typed answers with probabilities
- a `citations` list with URLs and excerpts
- a per-question `refusal` when it won't answer, inside a normal HTTP 200

The [launch post](https://parallel.ai/blog/decisions-api) is pretty direct about why it exists. It says models like Jev "lack real-time context."

![Parallel launch post saying models like Jev lack real-time context](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/05-parallel-real-time-context-quote.webp)

You only get three knobs: `after_date`, `location` and `include_excerpts`. That's it.

Pricing is flat: **\$1 per 1,000 requests**, whether a request has 1 question or 100.

One more thing. Parallel doesn't say what model sits behind the search. The docs mention refusals coming from a "downstream provider," and that's about all we know. I wouldn't assume it's Jev or any other model under the hood.

## Where Jev and Parallel actually differ

They look almost identical from the outside. Same `state`, same `questions` map, same question names.

But there's a few differences that's worth covering.

### Parallel always searches, and you can't turn it off

There's no "skip retrieval" flag.

So if you send Parallel a support ticket that already has everything it needs, it still searches the web. You pay for that search, and the web results can mix into a judgement that should only depend on the ticket.

Jev has the opposite problem. Ask it something that isn't in your input, and it will still answer from whatever it remembers.

### Batching means two different things

On Jev, extra questions over the same state are nearly free. TypeSafe's own cookbook found that batching 13 questions into one call came out about 12x cheaper and 12x faster than 13 separate calls.

On Parallel, batching shares the **evidence**. Five questions about one company means one search for all five, which is great.

But Parallel's [best practices](https://docs.parallel.ai/decisions/best-practices) tell you to send unrelated entities as separate requests. Squeeze 100 different companies into one request and they all share one search. 👀

![Parallel Decisions best practices: use separate requests for unrelated entities](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/06-parallel-decisions-best-practices.webp)

### The citations cover the whole call

You do get sources, which Jev can't give you at all.

But [Parallel's docs](https://docs.parallel.ai/decisions/decisions-quickstart) say the list "does not map individual sources to answers." So if you're filling 5 CRM fields from one request, you only know which pages it read.

### Only Jev lets you pin a version or check its confidence math

Jev lets you pin a version and documents its [confidence formula](https://docs.typesafe.ai/confidence).

Parallel has no version to pin. A `confidence` field shows up in some responses Parallel has published itself, but it isn't in the docs.

So on Parallel, read `probabilities` and ignore `confidence` for now.

## The same SSO check through both

This is the question that shows the difference best: does a company currently support SAML SSO?

```python
import os, requests

STATE = {"company": "Acme", "website": "https://acme.example"}

QUESTIONS = {
    "saml_sso": {
        "type": "choice",
        "instructions": "Does the company in `company` currently support SAML SSO?",
        "criteria": {
            "supported": "Official docs or pricing say SAML SSO is available",
            "not_supported": "The company says SAML SSO is not offered",
            "unknown": "Not enough evidence either way",
        },
    },
}

jev = requests.post(
    "https://api.typesafe.ai/v1/systemone",
    headers={"Authorization": f"Bearer {os.environ['TYPESAFE_API_KEY']}"},
    json={"model": "jev-1.14.0", "state": STATE, "questions": QUESTIONS},
).json()

parallel = requests.post(
    "https://api.parallel.ai/v1/decisions",
    headers={"x-api-key": os.environ["PARALLEL_API_KEY"]},
    json={"state": STATE, "questions": QUESTIONS,
          "advanced_settings": {"after_date": "2026-01-01"}},
).json()

print(jev["answers"]["saml_sso"])
print(parallel["answers"]["saml_sso"], parallel["citations"])
```

The question body is identical, which is honestly kinda nice.

But Jev only ever sees two strings, a company name and a URL. The most honest answer it can give is `unknown`. If you don't offer that option, it guesses from the memory.

Parallel goes and reads pages, answers, and hands you the links.

To get the same answer from Jev, you fetch the vendor's SSO or security page yourself and put the text in `state`. That's an extra search call, but you get to choose the sources.

![Parallel Decisions sample response with request-level citations](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/07-parallel-sample-response-citations.webp)

## Accuracy: which one makes better calls?

The number everyone shares is from Parallel's own benchmark, [PWS-Decisions](https://github.com/parallel-web/pws-decisions-benchmark): 300 questions about facts on the public web.

| PWS-Decisions (Parallel's run) | Accuracy |
| --- | --- |
| GPT-6 Luna + web search | **97.3%** |
| Parallel Decisions | 76.2% |
| Perplexity Decisions (no web) | 50.9% |
| Random guessing | 42.4% |
| OpenAI Decisions (no web) | 41.7% |
| Jev 1.14 (no web) | 33.4% |

![PWS-Decisions benchmark leaderboard of decision APIs](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/08-pws-decisions-leaderboard.webp)

Jev scoring **below random** looks brutal. But look at the setup: every decision model except Parallel ran with no web context at all.

So this mostly measures access to the web, not how good each model is at judging. Jev confidently answered from stale memory, which is exactly what you'd expect.

A few more things to know about this benchmark:

- Parallel built it, and 200 of the 300 questions are private.
- Parallel has published [two different scores](https://parallel.ai/blog/decisions-openrouter) on the 100 public questions, 78.33% and 92.0%, with no explanation for the gap.
- An LLM with search still beat it by 21 points. It took about 13x longer (7.42 s median) and cost about 16x more (\$16.52 per 1,000 questions). 🤧

On a test where the answer is already in the input, Parallel ran a [231-question JevBench set](https://parallel.ai/blog/pws-decisions-benchmark): **Jev 88.3%, Parallel 89.6%**. That's basically a tie, and Parallel didn't document which JevBench set it used.

Jev also has independent numbers, like 66.23 on the Artificial Analysis Decision Index. Parallel isn't on any of those boards yet.

> ⚠️ The test I actually want doesn't exist yet: Jev fed the exact same pages Parallel read. That's the only way to see whether Parallel's edge is better judgement or just the search. Nobody has published it.

## Speed

These two aren't doing the same amount of work, so read this table carefully.

| Setup | What's measured | Latency |
| --- | --- | --- |
| Jev alone | [LiteLLM](https://docs.litellm.ai/blog/jev-auto-router-benchmark), 240 calls on 1.13 | p50 127 ms, p95 231 ms |
| Jev alone | Artificial Analysis, per task | 92 ms |
| Parallel | Parallel's own benchmark run | p50 0.56 s, p95 0.71 s |
| Parallel | Independent test via MCP from India, 8 calls | 0.76 to 1.03 s |
| Search + Jev | Not published anywhere | One search call plus \~100-300 ms |

![Parallel Decisions latency chart, P50 0.64 s](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/09-parallel-latency.webp)

Jev is about 5x faster, but that's mostly because it isn't searching anything.

![Jev latency chart, P50 0.08 s](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/10-jev-latency.webp)

The fair comparison is Parallel against an LLM that searches, and there Parallel wins easily: about half a second against 6 to 7 seconds.

My take:

- **Chat moderation, routing, agent guardrails:** Jev. 127 ms feels instant inside an agent loop.
- **Background enrichment:** Parallel's half a second is totally fine there.

## Pricing

The two price completely different things. Jev bills tokens, and Parallel bills requests.

| Workload | Jev | Parallel | Search + Jev |
| --- | --- | --- | --- |
| 100K support tickets (\~500 tokens each) | **\$2.10** | \$100 | n/a |
| 1M chat messages (\~150 tokens each) | **\$6.30** | \$1,000 | n/a |
| 100K companies, 5 web questions each | Can't answer | **\$100** | \~\$134 |

For Search + Jev, I assumed one \$0.001 search per company, plus about 8K tokens of page text going into Jev.

There's a simple break-even:

> 💁 One Parallel request (\$0.001) costs the same as about **23,810 Jev input tokens**.

![TypeSafe Jev 1.14 and 1.13 model specs and pricing](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/11-jev-current-models.webp)

So for anything already in your input, Jev is cheaper by a mile. For anything on the web, a single search in your own pipeline already costs as much as a whole Parallel request, so Parallel usually comes out cheaper.

Watch the rate limit too. Parallel allows [600 requests per minute](https://parallel.ai/pricing) on its standard plans. A million requests takes about **28 hours** at that pace.

And as always, the API bill probably isn't the cost that hurts. 🙂 If 2% of 100K company checks need a human at \$0.50 each, that's \$1,000 of review against \$100 of API.

## The easiest way to test both: Composio Instant

![Composio Instant homepage](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/12-composio-instant-homepage.webp)

Both are on [Composio Instant](https://composio.dev/pricing/for-you/instant-tools), so you don't need a TypeSafe or Parallel account to try them:

- `JEV_EVALUATE_STATE` at \$0.042 per 1M input tokens
- `PARALLEL_MAKE_DECISIONS` at \$0.001 per request with up to 100 questions

Same prices as using it directly, from one Composio balance with no extra markup and most importantly without a percentage of work. 🫶

> 🙈 Try it out [right now](https://composio.dev/instant). You'll love it.

> ℹ️ Instant is still experimental and off by default. Turn on **Instant Toolkits** in your [project settings](https://docs.composio.dev/docs/instant-tools) first.

```python
from composio import Composio

composio = Composio()
session = composio.sessions.create(
    user_id="user_123",
    toolkits=["jev", "parallel"],
    instant={"toolkits": {"enable": ["jev", "parallel"]}, "return_instant_charge": True},
)

# Same STATE and QUESTIONS as above
jev = session.execute(
    "JEV_EVALUATE_STATE",
    arguments={"model": "jev-1.14.0", "state": STATE, "questions": QUESTIONS},
    account="instant_account",
)
parallel = session.execute(
    "PARALLEL_MAKE_DECISIONS",
    arguments={"state": STATE, "questions": QUESTIONS},
    account="instant_account",
)

print(jev.instant_charge, parallel.instant_charge)
```

A few things to know from the tool schemas:

- The Jev tool defaults to `jev-latest`, so pass the model ID explicitly.
- It supports Noul, Choice and Score. Box isn't exposed there.
- The Parallel tool exposes `include_excerpts` but not `after_date` or `location`. If you need date or country filters, call Parallel directly.
- Parallel's response keeps `citations` and `decision_id`, so you don't lose the audit trail.

Composio adds no markup on provider usage, but regular tool-call charges can still apply.

## Developer experience and switching

|  | Jev | Parallel |
| --- | --- | --- |
| Endpoint | `POST api.typesafe.ai/v1/systemone` | `POST api.parallel.ai/v1/decisions` |
| Auth | Bearer token | `x-api-key` header |
| Model field | `jev-1.14.0` | None |
| Extra answer type | None | `refusal` |
| Extra output | Documented `confidence` | `citations`, `decision_id` |
| SDKs | Official Python and TypeScript | REST, Vercel AI SDK, MCP |

Parallel has one nice extra for agents: a `web_decisions` tool on its [MCP server](https://parallel.ai/mcp) at `mcp.parallel.ai/mcp`, which you can use without an API key at low limits. Plug it into Claude Code and your agent can do quick fact checks with no setup.

Switching the code takes maybe 20 minutes. Change the URL and auth header, drop `model`, and handle `refusal`.

Switching the **behavior** is the real work:

- Parallel answers from the web, not just your `state`, so the same input can get a different answer.
- Your thresholds won't carry over. Re-tune them on your own labelled data.
- Box and images don't exist on Parallel.

## Where both fall short

![FDEInterviews test results for Parallel Decisions](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/13-fdeinterviews-parallel-tests.webp)

**Jev** only knows what you give it, and when it's missing something, it doesn't say so. It just answers from memory, confidently. TypeSafe's [jaggedness page](https://docs.typesafe.ai/model-jaggedness/jev-1.13) also lists math, counting, dates, double negatives and noisy context as weak spots.

**Parallel** trusts whatever the web says most.

- In the FDEInterviews test, the `jev-latest` answer was wrong at 0.995 and 0.999 across two calls, because older pages outnumbered the docs.
- Adding a bit more context to `state` flipped another answer from right (0.995) to wrong (0.278).
- Projects with similar names also ended up in the citations.

Parallel even published [one of its own misses](https://parallel.ai/articles/perplexity-decisions-api-vs-parallel), which I respect. 🙌 It put Datadog's headcount in the 1,000 to 4,999 band, even though Datadog's 10-K says about 8,100. Asking that question on its own missed again.

There's also no domain allowlist. You can't tell Parallel to trust only a company's own site, so check the citation domains in your code before writing anything to a CRM.

And for both: a perfectly typed answer can still be wrong. Don't let either one approve something you can't undo.

## So, Jev or Parallel Decisions API?

Both are great, and I'll list them why:

### Pick Jev if:

- The answer is in your input: tickets, messages, RAG chunks, agent traces.
- You make a lot of decisions, and latency and cost matter.
- You want version pinning and documented confidence.
- You need images or boxes in a prototype.

### Pick Parallel if:

- The answer lives on the public web and changes over time: SSO, funding, hiring, headcount.
- You ask several questions about the same company or entity.
- You want source links without building a search pipeline.

### Use Search + Jev if:

- You need to control which sites count as evidence.
- You already have the documents cached or indexed.

### Pick neither if:

- The task needs math, dates, or a written explanation.
- One wrong answer could cost real money. Use an LLM with search, or a human.

## Conclusion

Here's the part I find funny.

On October 14, Parallel [published a post](https://parallel.ai/blog/are-all-system-one-models-created-equal) comparing decision models on its own production tasks. Jev came first.

![Parallel ranking of decision models on its production tasks, with Jev first](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/jev-vs-parallel-decisions-api/14-parallel-system-one-ranking.webp)

Eleven days later, Parallel launched Decisions.

I don't read that as Parallel trying to beat Jev at judging. It's Parallel adding the one thing Jev can't do: going out and reading the web.

My takeaway is pretty simple:

- **Jev** for anything already in your app. It's fast, cheap and pinnable.
- **Parallel** for anything you'd otherwise have to Google. It gives you one call with links back.
- **Both** for agents that need each, with a human for anything you can't undo.

And since both are on Composio Instant, you can test them on your own data in an afternoon. 🫡

That's it for this comparison. I'll see you in the next one. ✌️
