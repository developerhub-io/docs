---
type: page
title: Unlisting
listed: false
description: Why a page is unlisted, so readers cannot see or reach it, and how to unlist a page or list it again.
index_title: Unlisting
hidden: false
keywords: 
tags: 
---

An unlisted page is a page that your readers can not see yet or reach. It can only be edited by your teammates.

{% image url="../../../assets/page-state-unpublished.png" %}
Unlisted Page
{% /image %}

## How could a Page get Unlisted?

A page can be unlisted because:

- It was never published yet. After a page is created and first saved as a draft, it would still be unlisted until first published.
- A teammate has unlisted the page.
- If it is a subpage, a teammate has unlisted its parent page.

## How to Unlist a Page?

To unlist a page that is listed:

- In the index, open the **Options** {% icon classes="fas fa-ellipsis-v" /%} menu for the page to be unlisted.
- Click on **Unlist** {% icon classes="fas fa-eye-slash" /%}.

To list the page back again:

- In the index, open the **Options** {% icon classes="fas fa-ellipsis-v" /%} menu for the page to be unlisted.
- Click on **List** {% icon classes="fas fa-eye" /%}.

## Hiding Page

If you wish to hide a page from the index, but keep it available for readers if they access it through a URL or a [page link](page-linking.md), then you can do so using [Custom CSS](../customising-visuals/custom-css.md). Every item in the index has specific CSS classes that help you apply certain CSS rules to it. For example, to hide this page from the index, we can use:

```css
.customise.live .node_<page_id> {
  display: none;
}
```

{% callout type="warning" title="Warning" %}
Making sure to use `.live` CSS class, otherwise you will not be able to see or modify the index in the editor as well.
{% /callout %}
