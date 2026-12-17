---
type: page
title: Custom Footer
listed: true
description: Add your own HTML footer below your docs to match your website, for a single project or for every project in an organisation.
index_title: Custom Footer
hidden: false
keywords: 
tags: customisation
---

{% html %}
<div class="grow-border text-left">
<div class="grow-star">⭐</div>
    Available in Pro Projects
</div>
{% /html %}

Apply a custom footer to match your website.

Unlike [Documentation Footer](../documentation-settings/documentation-footer.md), this footer is placed outside of the documentation container and is written using HTML. Thus, the custom footer is a webpage itself with its own styles and scripts.

## How to set a custom footer

To customise footer:

- Open Project Settings → **Customisation**.
- In the Custom code card, click **Edit footer**.
- Enter the custom HTML, then click **Save \& publish** in the top menu.
- Refresh the page to see the changes.

The footer can also be set to use full width from the same page.

The custom HTML is contained in an iFrame. It should contain a head and body. We recommend that you link your website styles and scripts rather than writing them in the footer as this would allow your footer to be cached.

{% callout type="warning" title="Links" %}
If you have any links in the footer, make sure that you use `target="_parent"` to navigate inside the parent, not the iframe itself.
{% /callout %}

{% callout type="warning" title="Use Only HTTPS" %}
Load assets only from HTTPS sources, otherwise your readers will see a "Not Secure" badge next to the browser URL.
{% /callout %}

## Organisation Footer

If your projects belong to an organisation, the owner can maintain one footer shared across them from [Organisation Settings](../organisation-settings.md#custom-footer) → **Custom Footer**.

A project does not inherit it automatically. To opt in, open Project Settings → **Customisation** and turn on **Use organisation footer**. The organisation footer is rendered in place of this project's own rather than alongside it, so a project that has written its own stops showing it while the toggle is on.
