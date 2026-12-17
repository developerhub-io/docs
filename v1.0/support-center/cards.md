---
type: page
title: Cards
listed: true
description: Highlight main points with cards that link to your content, laid out as a grid of up to three per row or as a full-width list.
index_title: Cards
hidden: false
keywords: 
tags: 
---

Cards are a great way to highlight main points and provide links to them.

To create a card layout:

{% synced id="open-block-menu" /%}

- Select Cards.

You can switch between a grid and list layout by clicking the {% icon classes="fas fa-eye" /%} icon at the top right. When in grid layout, the card layout can fit in its width a maximum of 3 cards. When in list layout, each card takes the entire width.

To create a new card, click on the {% icon classes="fas fa-plus" /%} icon to the left of the card layout.

Each card has a title, text and link which can be set up by clicking the {% icon classes="fas fa-ellipsis-v" /%}on the card. The link can be internal or external. Internal links should look like `/support-center/cards`, `/api`, or `/custom-page` and should not include the project's basepath or the version.

## Cards Example

Grid layout:

{% cards %}
{% card title="Synced Blocks" text="Single-sourcing tool to write content once and use it multiple times" link="synced-blocks.md" /%}
{% card title="Tabs" text="Split content into multiple tabs for ease of reading" link="tabs.md" /%}
{% card title="Custom HTML" text="Add anything to the page. Anything at all!" link="custom-html.md" /%}
{% /cards %}

List layout:

{% cards view="list" %}
{% card title="Synced Blocks" text="Single-sourcing tool to write content once and use it multiple times" link="synced-blocks.md" /%}
{% card title="Tabs" text="Split content into multiple tabs for ease of reading" link="tabs.md" /%}
{% card title="Custom HTML" text="Add anything to the page. Anything at all!" link="custom-html.md" /%}
{% /cards %}
