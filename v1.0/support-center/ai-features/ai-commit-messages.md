---
type: page
title: AI Commit Messages
listed: true
description: AI Commit Messages annotate each change in a page's history with a summary of what changed. How to turn them on and what data is sent.
index_title: AI Commit Messages
hidden: false
keywords: 
tags: ai
---

In %product%, AI can automatically annotate the history of every page, making it easier for you to track and understand the changes and activities that have taken place.

{% image url="../../../assets/ai-commit-messages-history.png" /%}

## Enabling AI Commit Messages

An admin can turn AI commit messages on or off:

- Open Project Settings → **AI** → **AI Agents \& MCP**, then the **Editor** tab.
- Under **Writing**, turn **AI commit messages** on or off.
- Click **Save changes** in the top menu.

Every content change will have its page history annotated by AI.

## What data is sent to the LLM?

The page content diff is sent to the LLM when AI annotates page histories.
