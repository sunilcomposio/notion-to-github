---
title: "10 Best Design Skills for Claude Code and Codex"
source: https://www.notion.so/composio/10-Best-Design-Skills-for-Claude-Code-and-Codex-433f261a6dfe80e7ae55d2d8152b2ac5
notion_page_id: 433f261a-6dfe-80e7-ae55-d2d8152b2ac5
last_synced: 2026-12-14T10:39:44Z
---

> **Updated December 2026:** We swapped out about half of the old list. OpenAI took down its frontend skill, some of the old picks just aren't used much anymore, and a bunch of new design skills took off on GitHub. This version is based on what people are actually using right now.

> TL;DR
>
> - Claude Code and Codex still default to the same look: purple gradient, Inter, four cards in a grid. Design skills override that default with explicit constraints.
> - Start with Anthropic's frontend-design for UI. It is the floor, it is free, and it now sits at around 1.2M installs.
> - Add Impeccable to critique and polish an existing UI, and Taste Skill when you want a new marketing page with real art direction.
> - Design is more than web pages. Figma and Google now ship official skills that let agents work inside their design tools, and there are great skills for posters, logos, diagrams and video.
> - Skills streamline what you already know about design. They do not replace taste.

If you've done any design with Claude Code or Codex, whether a dashboard or a landing page, they will look almost identical. Purple and white gradient, Inter font, same colour palette. Four cards in a grid. A faint hover state if you're lucky.

At this point anyone can spot a vibe-coded page. Every prompt produces the median, and the median is exhausted.

So what's the solution? Skills. They are [SKILL.md](http://skill.md/) files that work in Claude Code, Codex, Cursor and pretty much every other coding agent now. They load into context when relevant and override the model's default aesthetic instincts with explicit constraints.

A lot has changed since the first version of this post. Design skills became some of the most-starred repos on GitHub this year. And they are not just about web pages anymore: there are now skills that design inside Figma and Google Stitch, make posters and logos, draw diagrams and even render video.

Below are the 10 skills worth installing right now. It's a mix of what the community is installing most and the official picks that actually matter. Each one covers a different job, so you won't find two skills doing the same thing. If Codex is your main agent, we have a separate roundup of Codex skills worth installing, and one for Claude Code skills.

And if your design work is spread across Figma, Linear, Notion and Slack, stick around for the section after the list on connecting all of them to your agent.

Let's get into it.

![](https://framerusercontent.com/images/5ilv71ClKtsegl8rWADMILyTugU.jpg)

## Which design skill should you use?

Start with the first two. The rest depend on what you are making.

| Skill | Best for | Works with |
| --- | --- | --- |
| frontend-design | Everyone. The baseline aesthetic guardrail for UI | Claude Code, Codex, Cursor |
| Impeccable | Critiquing and polishing existing UI | Claude Code, Codex, Cursor, Gemini CLI, Copilot, OpenCode |
| Figma's official skills | Letting the agent design directly in Figma | Claude Code, Codex, Cursor |
| Taste Skill | Art-directed marketing and company sites | Claude Code, Codex, Cursor |
| Google Stitch skills | Designing in Stitch and keeping a [DESIGN.md](http://design.md/) in sync | Claude Code, Codex, Cursor, Gemini CLI, Antigravity |
| Anthropic's Design plugin | Critique, UX copy, research synthesis and dev handoff | Claude, Claude Code |
| Canvas Design | Posters, covers and social graphics | Claude Code, Codex, Cursor |
| Logo Design | Logos and brand identity | Claude Code, Codex, Cursor, Gemini CLI, Copilot |
| Diagram Design | On-brand diagrams that don't look AI-made | Claude Code, Codex, Cursor, Copilot |
| HyperFrames | Motion graphics, slides and video | Claude Code, Codex, Cursor, Gemini CLI |

### How to install a design skill

Most skills here install one of three ways. Run the command in your project root, then start a new session so the agent picks the skill up.

- The skills CLI, which works across most agents: `npx skills add owner/repo`
- A Claude Code marketplace: `/plugin marketplace add owner/repo`, then `/plugin install` from the list it returns
- A skill's own installer, like `npx impeccable install`

Confirm the skill loaded by asking the agent which skills it currently has in context. If it does not list the one you just added, restart the session.

## 1. [Frontend-design (Anthropic)](https://github.com/anthropics/skills/tree/main/skills/frontend-design)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/01-image.jpg)

Still the canonical starting point for UI, and now with roughly 1.2M installs, up from 277k back in March. It makes the model commit to an aesthetic direction before writing any CSS, and it bans the fonts and layouts that give vibe-coded pages away.

OpenAI's parallel frontend-skill is no longer an option. OpenAI removed it from openai/skills in April and deprecated the whole repo in June. On Codex, just install Anthropic's version through the skills CLI. It works fine there.

### What frontend-design does: Bans overused fonts and forces an aesthetic direction

- Bans overused fonts (Inter, Roboto, Arial, Space Grotesk) before any code is written
- Forces the model to commit to an explicit aesthetic direction up front: brutalist, editorial, retro-futuristic, maximalist
- Calls out common AI design clichés by name, including motion overload
- Provides litmus checks: one visual anchor per screen, scannable headlines, motion only where it adds hierarchy

Best for: everyone building UI. This is the floor, not the ceiling.

> 💡NB: banning fonts is a band-aid for a training-data problem, not a design philosophy. Seniors know taste comes from understanding constraints, not from a blocklist. Still the right starting point, because it's the floor everyone agrees on. It just isn't the whole answer anymore.
>
> install: `/plugin install frontend-design@claude-plugins-official` in Claude Code, or `npx skills add anthropics/skills --skill frontend-design` for Codex, Cursor and others.

## 2. [Impeccable](https://impeccable.style/)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/02-image.jpg)

Most design skills collapse everything into a single vocabulary, but a landing page and a dashboard live by contradictory rules. Impeccable still treats them as separate problems, with brand and product modes.

It has also grown a lot since May. Stars nearly doubled to around 125k, the command list now sits at about 24, and the anti-pattern detector went from 27 rules to roughly 60. In a Subframe study of over a thousand Reddit threads, it was the most-recommended design skill by a wide margin.

### What Impeccable does: A design vocabulary for critiquing and polishing UI

- Runs in two modes: brand (marketing, portfolios, editorial) and product (app UI, dashboards, internal tools)
- Bundles about 24 commands, including `critique`, `audit`, `polish`, `typeset`, `bolder`, `quieter`, `animate`, `harden`
- Ships about 60 deterministic anti-pattern rules across typography, colour, layout and motion
- Captures your design decisions into a [DESIGN.md](http://design.md/), and now handles native iOS and Android screens too
- Works across Claude Code, Cursor, Codex, Gemini CLI, Copilot and OpenCode

Best for: anyone improving an existing UI, and teams who ship both a marketing site and a product.

> 💡NB: the brand-vs-product split is exactly how seniors actually think. In head-to-head tests it is also the one skill that visibly changes a design instead of just tidying it. Heads up: Impeccable Pro (with the new Loop feature, \$20/mo) launched on Dec 10, but the core skill stays free and open source.
>
> install: `npx impeccable install` or `npx skills add pbakaus/impeccable`.

## 3. [Figma's official skills](https://github.com/figma/mcp-server-guide)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/03-image.jpg)

The old version of this list had a skill for turning Figma files into code. Figma now goes the other way too. Through its `use_figma` tool, Claude Code, Codex and other MCP clients can create and edit design assets that stay linked to your design system.

In other words, the agent doesn't just read your Figma file anymore. It can design in it.

You will find all the skills in the [`skills`](https://github.com/figma/mcp-server-guide/tree/main/skills) sub-directory.

### What Figma's skills do: Let the agent work directly on the Figma canvas

- `/figma-use` is the foundation skill that every other Figma skill builds on
- `/figma-generate-design` creates new designs using your existing components and variables
- `/figma-generate-library` builds or updates a design system library from your codebase, including tokens, light/dark themes and components
- Also ships design-to-code skills for going from a Figma frame to production code
- Community skills build on top, like `/create-voice` from Uber's Ian Guisard, which generates screen reader specs

Best for: teams whose source of truth is a real Figma file and design system.

> 💡NB: the gap between design intent and shipped UI is where junior teams lose all their craft. This closes it from both sides. Two catches: writing to the canvas needs a paid or Education Figma plan, and Figma has said it will eventually become a usage-based paid feature. It is free while in beta.
>
> install: `claude plugin install figma@claude-plugins-official` sets up Figma's MCP server and its skills together.

## 4. [Taste Skill](https://github.com/Leonxlnx/taste-skill)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/04-image.jpg)

The fastest-growing design skill of the second half of 2026, now at roughly 128k stars. It hit #1 on weekly GitHub Trending for JavaScript in November. That is some insane growth.

Version 2 rebuilt it around curated references instead of rules. It deals three art directions based on a study of 247 hand-picked sites, builds with real credited images, then checks the page in headless Chrome at three widths and fixes what it finds.

### What Taste Skill does: Art direction from real references, verified in a browser

- Picks three art directions per build from 20 researched directions
- Builds with real, credited images instead of placeholder gradients
- Screenshots the page at three widths and fixes the top problems over up to three rounds
- Since v2.1, also handles dashboards and app screens

Best for: new marketing and company sites where you are happy to trade time and tokens for a stronger result.

> 💡NB: this is the closest thing to hiring an art director, and it is slow like one. A typical build runs 30 to 45 minutes and a few hundred thousand tokens, and it needs Node 22 and Chrome. Also worth knowing: its own blind test scored 7.7 against 7.8 for no skill at all. Taste is still taste.
>
> install: `/plugin marketplace add Leonxlnx/taste-skill`, then `/plugin install taste-skill@taste-skill`. Or `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`.

## 5. [Google Stitch skills](https://github.com/google-labs-code/stitch-skills)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/05-image.jpg)

Figma isn't the only design tool your agent can work in now. Google's stitch-skills repo gives agents a set of official workflows for Stitch, Google's AI design tool, and it's one of the most-starred design repos on GitHub this month.

What makes it stand out is how much of it revolves around [DESIGN.md](http://design.md/): a plain-markdown file that describes your brand's colours, type, spacing and components so any agent can follow them. Google open-sourced the [DESIGN.md](http://design.md/) spec in April, and these skills read, write and apply it.

### What Stitch skills do: Design in Stitch, and keep your design rules in one file

- About 16 skills split into three plugins: design, build and utilities
- `code-to-design` turns existing React or Vue code into an editable Stitch design
- `extract-design-md` pulls a [DESIGN.md](http://design.md/) out of your frontend source code
- `design-md` writes a [DESIGN.md](http://design.md/) from a Stitch project, and `manage-design-system` applies it across screens
- `stitch-loop` builds page after page in the same style, so page 8 still matches page 1

Best for: teams already using Stitch, and anyone who wants their design rules in one file every agent can read.

> 💡NB: [DESIGN.md](http://design.md/) is quietly becoming the way agents agree on what your brand looks like. Rules tell the agent what not to do. A [DESIGN.md](http://design.md/) tells it what to do. If you don't use Stitch, the VoltAgent awesome-design-md repo has ready-made ones for brands like Stripe and Linear to learn from. One catch: every Stitch skill needs the Stitch MCP server connected.
>
> install: `npx skills add google-labs-code/stitch-skills`, or as Claude Code plugins with `npx plugins add google-labs-code/stitch-skills --target claude-code`.

## 6. [Anthropic's Design plugin](https://github.com/anthropics/knowledge-work-plugins/tree/main/design)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/06-image.jpg)

Everything above is about pixels. This one is about the rest of a designer's job: the critique, the copy, the research and the handoff.

It bundles Anthropic's design skills into one official plugin. It works in Claude and in Claude Code, and it can pull designs straight from Figma.

### What the Design plugin does: The designer's process, from research to handoff

- `/critique` gives structured feedback on usability, visual hierarchy, accessibility and consistency
- `/ux-copy` writes and reviews microcopy, error messages, empty states and onboarding flows
- `/research-synthesis` turns interviews, surveys and usability tests into actionable insights
- `/handoff` generates developer specs: measurements, tokens, states, interactions and edge cases
- `/accessibility` and `/design-system` cover WCAG audits and design system upkeep

Best for: designers who own the process end to end, not just the pixels.

> 💡NB: strong on process, and that is the point. The value is in the unglamorous parts, like handoff specs, UX copy and research synthesis, that juniors skip and seniors live by. It's also an easy way to cover accessibility without a separate skill.
>
> install: `claude plugin marketplace add anthropics/knowledge-work-plugins`, then `claude plugin install design@knowledge-work-plugins`.

## 7. [Canvas Design (Anthropic)](https://github.com/anthropics/skills/tree/main/skills/canvas-design)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/07-image.jpg)

Not everything you design is a web page. Canvas Design makes static visuals instead: posters, covers and social graphics, built with deliberate typography, grid and colour.

It starts by writing a short design philosophy for the piece, then builds a composition that actually expresses it. So you get something with a point of view, not just a stock-looking banner.

### What Canvas Design does: Posters, covers and social graphics

- Writes a design philosophy first, then composes the visual around it
- Exports finished pieces as PNG or PDF
- Covers launch graphics, event posters, book and report covers, and social assets
- Lives in Anthropic's official skills repo, which gained over 16k stars in the past month alone

Best for: founders and small teams who need on-brand graphics without opening a design tool.

> 💡NB: the philosophy-first step is what makes this work. Juniors start with a layout. Seniors start with an idea and let the layout follow. This skill makes the agent do the same.
>
> install: `npx skills add anthropics/skills --skill canvas-design`

## 8. [Logo Design](https://github.com/kaankiziltug/logo-design-skill)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/08-image.jpg)

Ask a coding agent for a logo and you'll usually get a gradient circle with a letter in it. This skill fixes that.

It turns your agent into a disciplined identity designer, taking you from the first brief to production-ready SVG files and brand guidelines. It's at about 9k stars, smaller than the giants above, but it's the go-to in its niche.

### What Logo Design does: Logos and brand identity, from brief to SVG

- Walks through a real identity process: brief, concepts, refinement, final files
- Ships logo design principles, SVG craft rules and testing tools
- Includes a reference library of 1,400+ logos so the agent isn't guessing what "good" looks like
- Outputs production-ready SVGs plus brand guidelines
- Works with Claude Code, Gemini CLI, Codex CLI, Cursor and GitHub Copilot

Best for: side projects, early startups and anyone who needs a real brand mark before hiring a designer.

> 💡NB: the reference library is the whole game. Seniors never design a logo without looking at hundreds of others first. This gives the agent that same habit.
>
> install: `/plugin marketplace add kaankiziltug/logo-design-skill`, then `/plugin install logo-design@logo-design-skill`.

## 9. [Diagram Design](https://github.com/cathrynlavery/diagram-design)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/09-image.jpg)

Most agent-generated diagrams are placeholder garbage. This one isn't.

Cathryn Lavery built it because every diagram Claude made looked like a vibe-coded ugly mess. She open-sourced it, and it blew up. On Dec 2 it topped GitHub's daily trending chart with more than 1,600 new stars in a single day.

### What Diagram Design does: Editorial diagrams that match your brand

- Draws diagrams as a single self-contained HTML + SVG file, using your brand's colours
- Covers dozens of diagram types: flowcharts, architecture, sequences, timelines and more
- Light, dark and editorial modes, with no shadows and no "Mermaid slop"
- Imports from [draw.io](http://draw.io/), Mermaid, Excalidraw and PlantUML, and exports to PNG or SVG
- Works in Claude Code, Codex, Copilot, Cursor, Factory Droid, Qoder and Pi

Best for: architecture docs, pitch decks and blog posts where the diagram needs to survive a review.

> 💡NB: narrow scope, high-quality output. A senior would rather have one skill that produces shareable diagrams than ten that produce pretty Mermaid charts no one reads.
>
> install: `npx skills add cathrynlavery/diagram-design`, or in Claude Code: `/plugin marketplace add cathrynlavery/diagram-design`, then `/plugin install diagram-design@diagram-design`.

## 10. [HyperFrames (HeyGen)](https://github.com/heygen-com/hyperframes)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/10-image.jpg)

Design doesn't stop at static visuals either. HyperFrames is a set of about 22 skills that teach your agent to write HTML, CSS and JS compositions, then render them to MP4. It's at around 98k stars, and the core skill has roughly 1.9M installs.

### What HyperFrames does: Motion graphics, slides and video from code

- Turns HTML/CSS/JS compositions into rendered MP4 video
- Covers motion design, captions, transitions, slideshows and pitch decks
- Includes a Figma import skill that brings your brand tokens and components into video
- Lints and previews before rendering, so you're not waiting on broken exports

Best for: launch videos, product demos, social clips and decks that need to match your brand.

> 💡NB: if you never touch video, skip it. If you make demos or launch content, it is probably the most fun skill on this list.
>
> install: `npx skills add heygen-com/hyperframes` (choose the core skills), or `claude plugin marketplace add heygen-com/hyperframes`, then `claude plugin install hyperframes@hyperframes`.

## Connect your design tools with Composio

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/top-design-skills/11-image.jpg)

Every skill above helps your agent design better. None of them help it reach where your design work actually lives.

The spec is in Notion, the source of truth is in Figma, the tickets are in Linear, and the review happens in Slack. [Composio](https://composio.dev/) connects Claude Code, Codex and Cursor to 2,000+ apps, so the agent can work across all of them in one session instead of you copy-pasting between tabs.

What that looks like in practice:

- Pull Figma assets and design specs straight into the agent's context
- Sync design tokens across Linear, Notion and your repo without manual copy-paste
- Post review screenshots and progress updates to Slack automatically
- Let Composio handle auth for every app, while its Firewall blocks instructions hidden in tool results before your agent reads them

It pairs well with pretty much every skill on this list. Install Impeccable or Taste Skill for the craft, and let Composio do the stitching between tools.

> ℹ️ Install: set it up in one command with the [Composio CLI](https://composio.dev/cli), or follow the [Claude Code plugin guide](https://docs.composio.dev/docs/claude-code-plugin).

## What changed since the May version

- Google Stitch skills and Logo Design are new additions.
- OpenAI's frontend-skill is gone. OpenAI took it down in April and stopped maintaining its whole skills repo in June.
- We swapped the old Figma implement design skill for Figma's own skills. The old one lived in OpenAI's repo, and Figma's version now goes both ways: it can turn your designs into code, and it can also design straight in Figma.
- Playwright is out and Taste Skill is in. Playwright is still great, but it's a testing tool, not a design skill. Taste Skill also checks its own work in a real browser now, so you get most of that benefit anyway.
- The Owl-Listener and Julian Oczkowski packs made way for Anthropic's Design plugin. It does a similar job, but it's official and it's one install instead of two.
- theme-factory is gone. It was basically a copy of an Anthropic skill that very few people used. Canvas Design takes its place and adds something the list was missing: posters and graphics.
- The Excalidraw skill made way for Diagram Design. They do the same thing, but Diagram Design is the one people actually got excited about this year.
- AccessLint is out. The Design plugin already runs accessibility checks, so we used that spot for HyperFrames and video.
- Logo Design is new, for anyone who needs a logo or a basic brand kit.

## Frequently asked questions

### What is the best frontend skill for Claude?

Anthropic's frontend-design is still the best starting point. It is free, has around 1.2M installs, and bans the fonts and layouts that make generated pages look identical. Add Impeccable for critique and polish, and Taste Skill when you are building a new marketing page from scratch.

### Are there design skills beyond web UI?

Figma and Google Stitch both have official skills for working inside their design tools. Figma's official skills let the agent design directly on the canvas, Canvas Design makes posters and social graphics, Logo Design handles brand marks, Diagram Design draws on-brand diagrams and HyperFrames renders video and slides.

### How do you add a design skill in Claude Code?

Run `/plugin install frontend-design@claude-plugins-official` in Claude Code, or `npx skills add anthropics/skills --skill frontend-design` in any agent, then start a new session. For community skills, use `npx skills add owner/repo` or add a marketplace with `/plugin marketplace add owner/repo`. Confirm it worked by asking the agent which skills it has in context.

### Can Claude design directly in Figma?

Yes. Figma's official plugin gives Claude Code, Codex and other MCP clients a use_figma tool, so the agent can create designs with your existing components and even build a design system library from your codebase. Writing to the canvas needs a paid or Education Figma plan.

### Is there a Claude design skill?

There are several. Anthropic ships frontend-design and Canvas Design officially, plus a Design plugin for critique, UX copy and handoff. Claude Code also has a built-in `/design` command for exploring visual directions before code. Community favourites include Impeccable, Taste Skill, Diagram Design and HyperFrames.

## End Note

Taste comes from humans. I use many design skills, and they still never figure out my unique taste. Even the makers of the most popular skills here say it themselves: skills enforce rules, they don't create taste. That's fine, and you shouldn't expect them to. Skills help you streamline what you already know, and that's honestly a 2x productivity boost.

The other thing skills don't fix is where your work lives. If you want Claude Code and Codex to reach Figma, Linear, Notion and GitHub in the same session, [Composio](https://composio.dev/) connects all of them through one integration, so the agent can pull a spec and push a screenshot without you moving between tabs.

If we missed a skill the community loves, let us know. ✌️
