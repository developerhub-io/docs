---
type: page
title: AI Assistant
listed: true
description: AI Assistant answers readers' questions about your docs and API endpoints, with sources, from its sidebar or the search dialog.
index_title: AI Assistant
hidden: false
keywords: 
tags: ai
---

An intelligent assistant that helps readers find answers through natural conversation. This feature uses OpenAI GPT models to provide contextual answers about your documentation and API endpoints.

Formerly called AI Search.

{% image url="../../../assets/reader-ai-assistant.png" /%}

## AI Assistant Features

AI Assistant allows the readers to ask a questions about the docs and API endpoints, delivering GPT-powered responses. Features of AI Assistant:

- Answers from both documentation and API references.
- Can ask questions in any language, regardless if the documentation is written using that language or not.
- Responds using the language of the question.
- Provides a source list for further reading.
- Links the pages an answer draws on, so a reader can open one without leaving the conversation.
- Answers from the documentation each reader can see, including [audience-gated](../conditional-content.md) content once the reader is identified.
- The reader can ask follow up questions.

## AI Assistant Experience

When [AI Assistant is enabled](ai-search.md#enabling-ai-assistant), an **Ask AI** button appears next to the search bar. Clicking this button opens an assistant sidebar on the right side of the screen.

The assistant provides a conversational interface where readers can:

- Ask questions about the current page they're viewing.
- Ask questions about the documentation in general.
- Ask questions about specific API endpoints.
- Engage in follow-up conversations to clarify or expand on answers.

The assistant responds with detailed explanations and examples when possible, and provides source references for further reading.

### Ask AI From Search

The search dialog has an **Ask AI** row that turns the reader's search into a question: searching "webhooks" offers "Can you tell me about webhooks?". Choosing the row, or pressing {% key key="⌘" /%}/{% key key="Ctrl" /%} + {% key key="Enter" /%}, asks AI Assistant that question in its sidebar.

When the search is already a question, starting with a word such as how, what or why, or ending in a question mark, the **Ask AI** row comes first and Enter asks it. The search results still show below.

## Enabling AI Assistant

AI Assistant needs a plan that includes it. To enable or disable it:

- Open Project Settings → **AI** → **AI Agents \& MCP**, then the **Readers** tab.
- Under **AI Assistant**, turn **AI Assistant** on or off.
- Click **Save changes** in the top menu.

Once AI Assistant is enabled, it might take a couple of minutes until it is useable.

## Search Update Frequency

New or deleted content would be effectively available within 30 minutes for AI Assistant.

## Validating Responses

To validate responses provided by AI Assistant, a log of all questions and answers can be downloaded.

To download the log:

- Open Project Settings → **AI** → **AI Agents \& MCP**, then the **Readers** tab.
- Next to **Download AI Assistant logs**, select the duration to download the logs for.

The logs contain a UID which is an anonymous identifier of the user. It can help understand the different questions a user has asked.

## Limitations of AI Assistant

- Prone to provide incorrect, misleading or incomplete answers.
- No analytics are collected yet.
- AI Assistant only works on [Next UI](../customising-visuals.md#next-ui) and [Matcha UI](../customising-visuals.md#matcha-ui).

## What Data Is Sent to the LLM?

When enabling AI Assistant for a project, the entirety of the content that readers can access is sent to the LLM. Whenever content is re-indexed, the new content would be sent to the LLM.
