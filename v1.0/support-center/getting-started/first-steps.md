---
type: page
title: First Steps
listed: true
description: Create your project, bring the docs you already have, and choose whether to write in the editor, in GitHub or with your own AI agent.
index_title: First Steps
hidden: false
keywords: onboarding, sign up, signup, get started, create a project, new project
tags: 
---

There is more than one way to start with %product%. Write from scratch or bring the docs you already have, then write them in the editor, in your own GitHub repository, or with your own AI agent.

You don't have to work out how to set any of it up. When you sign up and create your project, our onboarding asks where your docs are now and how your team will write, then sets your project up for exactly that.

{% html %}
<div class="text-left">
<a class="doc-button" href="https://app.developerhub.io/signup" target="_blank">Sign up now 🚀</a>
</div>
{% /html %}

## Creating Your Project

Sign up with your email address or your Google account. You are then asked for your name, your job title, your company and a subdomain.

Your company's name becomes your project's name, and the subdomain is your docs' starting address: `acme` gives you `acme.developerhub.io`. You can [connect your own domain](../hosting/using-custom-domain.md), such as `docs.acme.com`, later.

If your company does not allow %product%'s AI to process your docs, tick **Turn off AI features**. Your project then starts with the [AI Agent](../ai-agent.md), [AI Writing Tools](../writing-documentation/ai-writer.md), [AI Assistant](../writing-documentation/ai-search.md) and [Self-Updating Docs](../self-updating-docs.md) off. Your team's own AI tools, such as Claude Code or ChatGPT, keep working, and you can turn %product%'s AI back on in Project Settings.

## Bringing Your Docs

Starting fresh? Your project opens with a sample page and a sample API reference to build on.

If you already have docs, tell us where they are now and choose how they move:

- **Import them now**: our [importers](../importing-documentation.md) bring your docs across from the most common tools.
- **Move them with your own AI agent**: Claude Code, Cursor or Codex converts them from any tool with our [migrate-docs skill](../importing-documentation/import-from-any-tool.md), and you check the result before it comes in.
- **We move them for you**: send us a link to your docs and a person on our team does the move. Set up the rest in the meantime; nothing you write is overwritten when your docs arrive.

## Choosing How You Write

Pick the way your team works. The onboarding recommends one based on where your docs are now, and you can combine them later.

- **In the editor**: write and publish in a [visual editor](../writing-documentation/formatting-text.md), with nothing to install.
- **Docs as code**: your docs live as Markdown files in your own GitHub repository, kept in sync with the editor, and every push publishes. See [GitHub Sync](../github-sync.md).
- **With your own AI agent**: Claude Code, Codex, Cursor, Claude or ChatGPT write and edit your pages through our [Editor MCP Server](../ai-features/mcp-server/editor-mcp-server.md).
- **Generated from your code**: your AI agent reads your code and writes your first docs. If you already have docs, it checks them against your code and fixes what is out of date.

## Setting Up

The last screen is a short checklist for the way you chose, such as connecting your GitHub repository, connecting your AI agent, or the first prompt to give it. Your project is ready from the start, so none of it has to be done before you open it.

Every way also offers to keep your docs up to date as your code changes: a few lines for your agent's `AGENTS.md` or `CLAUDE.md`, or [Self-Updating Docs](../self-updating-docs.md), which reads your pull requests and drafts the doc changes they need.

## Already Have a Project?

The onboarding runs when you create your first project. Everything it sets up is also in Project Settings, so you can add any of it to a project you already have: [GitHub Sync](../github-sync.md), the [Editor MCP Server](../ai-features/mcp-server/editor-mcp-server.md), [importing documentation](../importing-documentation.md) and [Self-Updating Docs](../self-updating-docs.md).

Working with others? [Invite your team](../collaboration.md). Want a hand? [Contact us](../contact-us.md) and we will set it up with you.
