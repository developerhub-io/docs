---
type: page
title: Managing Documentation
listed: true
description: Create, publish, reorder and delete documentation sections, change their settings and export one as a PDF.
index_title: Managing Documentation
hidden: false
keywords: 
tags: 
---

Documentations are containers of documentation pages. Each big topic of your project should be contained in a documentation.

## Section Settings

The documentation section you are writing in is named in the editor's page bar, after the version. Click it to switch sections. **Manage sections** {% icon classes="fas fa-cog" /%} in the same menu holds the open section's actions: publish its drafts, publish or unpublish it, copy it to another version, or open its **Section settings**.

{% image url="../../../assets/page-bar-section-menu.png" /%}

Every section is also listed in **Settings**, under **Versions \& Sections**, beneath the version it belongs to. Click **Settings** on a section's row to open its settings.

## Creating Documentation

To create a documentation:

1. In the page bar, open the section menu.
2. Click **New documentation**.
3. Give it a title.

## Publishing Documentation

Documentation by default are not published. To publish (or unpublish):

- In the page bar, open the section menu and choose **Manage sections**, then **Publish section** or **Unpublish section**.
- Or use **Publish** / **Unpublish** at the top of the section's settings.

When a documentation is unpublished, an `Unpublished` pill shows in the section menu and in Versions \& Sections.

## Exporting a Documentation as PDF

The section's settings have an **Export** card with an **Export as PDF** button. It opens the [PDF Export](../pdf-export.md) pane with only that documentation section selected, so you can hand someone a PDF of one section rather than the whole version.

## Deleting Documentation

To delete a documentation:

- Open the section's settings.
- In the Danger zone card, click **Delete documentation**.
- Confirm your deletion.

{% callout type="warning" title="Warning" %}
Once a documentation is deleted, it cannot be retrieved back.
{% /callout %}

## Ordering Documentation

To change a documentation order in the picker:

- Open **Settings**, then **Versions \& Sections**.
- Drag the documentation from the handle {% icon classes="fas fa-grip-vertical" /%}.
- Drop the documentation in the desired place.

If the documentation is ordered first and is published, then it will be the default documentation to load for your readers.
