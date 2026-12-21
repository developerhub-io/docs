---
type: page
title: llms.txt
listed: true
description: Turn on llms.txt to give large language models an index of your docs with each page's description, and any page as Markdown.
index_title: llms.txt
hidden: false
keywords: 
tags: ai
---

{% callout type="warning" title="Beta" %}
This is a beta feature. Your [feedback](../contact-us.md) is appreciated.
{% /callout %}

The file named `llms.txt`, located at the base of your project path, is integral for enabling large language models (LLMs) to effectively process and understand your documentation. It's the equivalent of your docs but its intended audience is a computer rather than a human. `llms.txt` is generated using a standard format from your docs.

## Enabling llms.txt

`llms.txt` support is enabled by default for new projects. To enable `llms.txt`:

- Open Project Settings → **AI** → **AI Agents \& MCP**, then the **Readers** tab.
- Under **LLM friendliness**, turn on **Enable llms.txt**.
- Click **Save changes** in the top menu.

`llms.txt` file can be found at the base of your project.

For projects without a basepath: `https://<project-url>/llms.txt`.

For projects with a basepath: `https://<project-url>/<basepath>/llms.txt`.

If your project has more than one version, each published version has its own `llms.txt`. The one above covers the [default version](../project-settings/managing-versions.md#ordering-versions). For any other version, add its slug before `llms.txt`, for example `https://<project-url>/v2.0/llms.txt`. Each file links to the others.

Under its title, `llms.txt` has a one-line summary of your docs. It is your [landing page](../landing-page.md#managing-landing-pages)'s description, or, when the landing page is off, the **Description** in your first [documentation section](../project-settings/managing-documentation.md)'s settings.

When the [Reader MCP Server](mcp-server/reader-mcp-server.md) is on, the line after the summary gives its address, so an agent that starts from `llms.txt` can connect to it and search your docs.

{% callout title="Info" %}
`llms.txt` is updated every 5 minutes
{% /callout %}

## Markdown for LLMs

When llms.txt is enabled, pages are also readable in markdown format if `.md` is added to the end of a URL. For example, if you visit this page with `.md` added to the end of its URL, then you can read its markdown equivalent:

[https://docs.developerhub.io/support-center/llms-txt.md](https://docs.developerhub.io/support-center/llms-txt.md)

An AI assistant that fetches one of your pages because someone asked it about your docs is given the markdown at the page's own URL, without the `.md`. Assistants such as ChatGPT, Claude, and Perplexity read your docs this way; crawlers that index the web for search or training still get the page itself.

Every page also tells AI agents where to find `llms.txt` and the page's markdown, in a line that readers do not see.

A documentation section's URL answers with a list of the pages inside it, so an assistant can find its way around before reading anything.

`llms.txt` also lists every endpoint of each API reference, with a link that reads just that endpoint rather than the whole definition, so an assistant can go straight to the one it needs.

Links are followed by a short description, so an assistant can pick the page it needs before reading any. A page's is its [meta description](../seo.md#meta-description): your own, else the one made for it when it was published. An API reference's is its [description](../project-settings/managing-api-references.md#description), and an endpoint's is the description in your OpenAPI file where it says more than the endpoint's summary. In a [translated](../localisation.md) `llms.txt`, a translated page's description is in that language.

Turning llms.txt off also takes `get_site_overview` away from [WebMCP](webmcp.md), and its `read_page` can no longer read a single API reference endpoint, though it still reads your documentation pages. The [Reader MCP Server](mcp-server/reader-mcp-server.md) does not depend on llms.txt and works the same either way.

## Limitations of llms.txt support

- We only support `llms.txt` for now. `llms-full.txt` is not supported yet.
