---
type: page
title: Page Views
listed: true
description: See who reads your published docs and which pages, from people in a browser to AI tools and MCP clients, and where to find page views.
index_title: Page Views
hidden: false
keywords: page views, analytics, AI traffic, AI crawlers, bots, visitors
tags: 
---

Page views shows who reads your published docs, and which pages they read. Every read of a page or an API reference endpoint counts, whether someone opened it in their browser, an AI tool fetched it, or an AI client read it through your [MCP server](ai-features/mcp-server/reader-mcp-server.md).

{% image url="../../assets/page-views-insights.png" /%}

## What is in Page Views?

Every view falls into one of five categories:

- **Human**: people reading your docs in a browser on a computer or phone.
- **AI agents and clients**: AI apps such as ChatGPT and Claude answering someone's question, and AI agents and tools such as Claude Code and Codex.
- **AI crawlers**: crawlers run by AI companies, such as GPTBot and ClaudeBot, collecting pages for AI training and AI search.
- **Search engines**: Google, Bing and other search engines.
- **Other bots**: SEO tools, link previews, uptime monitors, scripts and scrapers, including many that use an ordinary browser.

**Readers** shows the first two, the people and AI that needed a page right then. **Bots** shows the other three, and **All** shows everything.

For the range and version you pick, the tab shows:

- **Daily readers**: how many different people read your docs on an average day.
- **AI agents and clients**: their share of your readers, and how it changed from the first week of the range to the last.
- **Per day**: each day's views by category.
- The AI agents and clients, or AI crawlers, that read your docs the most.
- **Pages**: your pages, API endpoints and other docs URLs, with their views and who read them. **Export CSV** downloads every page, including those with no views.

On 14 December 2026 we improved how we detect bots. Some bots that were counted as human views now count as bots, so human views may be lower from that day on. A dashed line on the graph marks the day, and the change in the share of AI agents and clients only compares days from then on.

Your team's own visits are counted too. Counting sets no cookie and stores no IP address.

## Where is Page Views?

Page views is a tab of [Insights](collaboration/dashboard.md). Click **Insights** in the editor's top bar, then open **Page views**.

Each page and API reference also shows its own readers in the editor. The **Readers** button {% icon classes="fas fa-user-friends" /%} in the right sidebar counts how many times people and AI agents and clients read it in the last 30 days. Click it to see each day, how that compares with the 30 days before, and where it ranks among the pages read in its version. On an API reference it also lists the most read endpoints.

The [docs digest](project-settings/advanced-settings.md#docs-digest-email) email also sums up your page views.
