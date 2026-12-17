---
type: page
title: Templates
listed: true
description: Turn an existing page into a template so new pages start with the same format and structure, and share or delete templates.
index_title: Templates
hidden: false
keywords: 
tags: 
---

If you find yourself writing pages with the same format and structure, then you can use Templates to simplify your experience.

{% image url="../../assets/template-create-dialog.png" /%}

By using Templates, you can make an already existing page into a template, so the same format and structure can be applied on new pages.

## Create a Template

To create a template:

1. Select the page you want to make a template of or create a new one and save it.
2. In the page bar above the title, click **Create a template of this page** {% icon classes="fas fa-archive" /%}.
3. Give the template a title. The template would be saved now.

## Using a Template

To use a template:

1. Create a new page.
2. In the page bar above the title, click **Create from Template** {% icon classes="fas fa-inbox" /%}. It shows on a new page until the page is first saved.
3. Select one of the existing templates you have already created, and click **Choose**. The template would be applied onto the page.

## Delete a Template

To delete a template:

1. Create a new page.
2. In the page bar above the title, click **Create from Template** {% icon classes="fas fa-inbox" /%}.
3. Find the template you wish to delete, and click the {% icon classes="fas fa-times" /%} icon next to it.
4. Confirm your choice.

## Share a Template Link

If you are usually building pages from templates, you might want to use a template link. The template link loads the documentation, creates a new page at the bottom of the index, and loads up the template. The new page stays unsaved until you save it, so closing it without saving leaves nothing behind.

To do this, use such a link:

```none
https://app.developerhub.io/{project_slug}/{version_slug}/{documentation_slug}/new?create_from_template_id={template_id}

## Example from this documentation
https://app.developerhub.io/developerhub.io/v1.0/support-center/new?create_from_template_id=10
```

Note that all parts of the link before `?` are the exact same as any page link you have open in the editor. If you just load up the desired documentation in the editor, copy the link and add the query, that would be a template link.

Where `template_id` is shown as **ID** at the top right of the template's preview when you are selecting a template:

{% image url="../../assets/template-choose-dialog.png" /%}

## Known Limitations

{% callout type="error" title="Page Linking" %}
If a template has a [page link](writing-documentation/page-linking.md) in its contents, then the page link would only be valid for the version it was created in. You might want to create different template pages for different versions if you must have an internal page link in it.
{% /callout %}
