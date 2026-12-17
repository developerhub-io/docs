---
type: page
title: Managing API References
listed: true
description: Create, delete and reorder the API references in a version, and open each one's settings.
index_title: Managing API References
hidden: false
keywords: 
tags: 
---

%product% generates beautiful and powerful API References from your API specification files. See our [Swagger Petstore](https://swagger.developerhub.io/v1.0/swagger-petstore/ref) demo here.

See [Uploading References](../uploading-references.md) to learn how to add an API reference to your version.

## API Reference Settings

API references are picked in the same section menu as documentation sections, in the editor's page bar. With an API reference open, **Manage sections** {% icon classes="fas fa-cog" /%} in that menu holds its actions and its **Section settings**.

Every API reference is also listed in **Settings**, under **Versions \& Sections**, beneath the version it belongs to. Click **Settings** on its row to open its settings.

## Creating API References

To create an API reference:

1. In the page bar, open the section menu.
2. Click **New API reference**.
3. Choose one:
   - **Create from scratch**: start with an empty OpenAPI definition.
   - **Upload OpenAPI**: upload an existing file. See [Uploading References](../uploading-references.md).
   - **Merge references**: combine two or more existing references. See [Merging API Definitions](../merge-api-definitions.md).

## Deleting API References

To delete an API reference:

- Open the API reference's settings.
- In the Danger zone card, click **Delete reference**.
- Confirm your deletion.

{% callout type="warning" title="Warning" %}
Once an API reference is deleted, it cannot be retrieved back.
{% /callout %}

## Ordering API References

To change an API reference order in the picker:

- Open **Settings**, then **Versions \& Sections**.
- Drag the reference from the handle {% icon classes="fas fa-grip-vertical" /%}.
- Drop the reference in the desired place.

If the reference is ordered first, is published and there are no documentations, then it will be the default reference to load for your readers.
