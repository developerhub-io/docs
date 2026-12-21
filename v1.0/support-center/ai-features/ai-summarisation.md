---
type: page
title: AI Meta Descriptions
listed: true
description: Have AI write each page's meta description when it is published, how a description you write yourself wins, and what is sent to the LLM.
index_title: AI Meta Descriptions
hidden: false
keywords: 
tags: ai
---

With AI meta descriptions on, AI writes each page's [meta description](../seo.md#meta-description) when the page is published. Search engines show it under the page's title, and [llms.txt](llms-txt.md) and the [Reader MCP Server](mcp-server/reader-mcp-server.md) give it to AI agents choosing which page to read. Without them, a page's description is made from its opening text.

## Enabling AI Meta Descriptions

AI meta descriptions come with plans that have AI features, and are on by default in new projects. An admin can turn them on or off:

- Open Project Settings → **AI** → **AI Agents \& MCP**, then the **Editor** tab.
- Under **Writing**, turn **AI meta descriptions** on or off.
- Click **Save changes** in the top menu.

Once they are on, AI writes a description for every published page in the background. After that, it writes a page's description again each time the page is published with a changed title or text. A [translated](../localisation.md) page gets a description written in its own language. Turning them off puts every page back on the description made from its opening text at once.

AI meta descriptions do not spend [AI credits](../ai-features.md#ai-credits).

## Writing Your Own

A description you write yourself always wins, and AI never changes it. To see the description a page uses, open the page in the editor, click {% icon classes="fas fa-info-circle" /%} **Page Info** in the right sidebar and open the **Settings** tab. **Written by AI** next to **Description** means AI wrote it. See [Meta Description](../seo.md#meta-description) to write your own, or to go back to the one AI writes.

## What data is sent to the LLM?

The page's title and the text of its published version are sent to the LLM (OpenAI GPT models), and so are those of its translations. Drafts are not sent.
