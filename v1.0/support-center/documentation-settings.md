---
type: page
title: Documentation Settings
listed: true
description: 'Settings for each documentation section: its description, collapsible index and categories, last updated dates, and copying it to a version.'
index_title: Documentation Settings
hidden: false
keywords: 
tags: 
---

Each documentation can have different settings. These settings affect their function. Documentation [publishing state](project-settings/managing-documentation.md#publishing-documentation) can also be controlled.

{% callout type="warning" title="Deprecation (11 Dec 2023)" %}
Minimal layout is no longer supported. Only wide layout is available. Also, index is always scrollable.
{% /callout %}

## Description

You may manually set a description for your Documentation. The description will be read by search engines and shown in search results. To set the description:

- Open the documentation's [section settings](project-settings/managing-documentation.md#section-settings).
- In the Identity card, edit **Description**.
- Click **Save changes** in the top menu.

## Collapsible Index

By default, the index of your documentation is all expanded. That means that the child pages (second-level pages) are always showing.

If your documentation has a long index, you might want to consider setting the index to collapsible. To achieve that:

- Open the documentation's [section settings](project-settings/managing-documentation.md#section-settings).
- In the Display card, turn on **Collapse parent page indices**.
- Click **Save changes** in the top menu.

{% callout title="Only in live mode" %}
The index will always be expanded in edit mode. This setting only has an effect in live mode.
{% /callout %}

## Collapsible Categories

By default, all categories of your documentation would be expanded.

To change this behaviour and allow categories to be collapsed:

- Open the documentation's [section settings](project-settings/managing-documentation.md#section-settings).
- In the Display card, turn on **Collapse categories**.
- Click **Save changes** in the top menu.

{% callout title="Manually Toggle Categories?" %}
If you want the categories to be manually toggle-able, add a [HEAD tag](custom-javascript.md) containing a script with `window.settings.categoryToggle = true`.
{% /callout %}

## Show Page Last Updated

To enable your readers to see who updated the page last, and when was it updated, you can enable Show Page Last Updated setting. To achieve that:

- Open the documentation's [section settings](project-settings/managing-documentation.md#section-settings).
- In the Display card, set **Show last-updated** to one of **Disabled**, **Date \& author** or **Date only**.
- Click **Save changes** in the top menu.

{% image url="../../assets/reader-last-updated.png" %}
Date only, shown at the foot of the page
{% /image %}

## Copy Documentation to Version

If needed, you can copy a documentation section to a version. The same documentation slug should not exist in the destination version. To copy the documentation section to a version:

- In the page bar, open the section menu and choose **Manage sections**, then **Copy to another version**.
- Pick the version.
