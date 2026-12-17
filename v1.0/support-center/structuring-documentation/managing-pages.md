---
type: page
title: Managing Pages
listed: true
description: Add pages and subpages, reorder, move, duplicate, delete and restore them, and change a page's slug or index title.
index_title: Managing Pages
hidden: false
keywords: 
tags: 
---

Each %product% documentation can have infinite pages. We support a two-level structure of pages which makes it easier for the reader to navigate through.

## Adding Page

To add a new page to a documentation, click on New then Page {% icon classes="far fa-file" /%} at the bottom of the index. After writing the title and contents, you will be able to save the page. The new page will be saved at the bottom of the index, but you can re-order it.

## Adding Subpage

To add a new subpage to an existing parent page, click on the plus sign {% icon classes="fas fa-plus" /%} that is next to the parent page. After writing the title and contents, you will be able to save the page. The new subpage will be saved at the bottom of the parent page index, but you can re-order it.

## Re-ordering Pages

To re-order a page, simply drag and drop it anywhere in the index.

{% callout title="Info" %}
Parent pages with subpages cannot be re-ordered into another parent page
{% /callout %}

{% callout type="warning" title="Automatic Save" %}
Index order is saved automatically, no prompt is given
{% /callout %}

## Deleting Page

To delete a page, click on the menu icon {% icon classes="fas fa-ellipsis-v" /%} next to it, then select Delete {% icon classes="fas fa-trash" /%}. You will be prompted to delete the page.

{% callout title="Info" %}
Parent pages with subpages cannot be deleted until all its subpages are deleted
{% /callout %}

{% callout type="success" title="Page Links" %}
If the page you are deleting is linked from another page, we'll notify you before you delete it.
{% /callout %}

## Restoring a Deleted Page

To bring back a page deleted in the last 30 days, click on New at the bottom of the index, then select Deleted pages {% icon classes="fas fa-trash-restore" /%}. The list shows who deleted each page and when. Click **Restore** next to the page you want back.

The page comes back as it was, published or not. It returns at the bottom of the index rather than to its old place, so re-order it afterwards. If another page has taken its slug in the meantime, it comes back with a numbered one, such as `overview-2`.

Restoring is available to admins and publishers.

## Moving Page to Another Documentation

To move a page to another documentation, click on the menu icon {% icon classes="fas fa-ellipsis-v" /%} next to it, then select Move {% icon classes="fas fa-file-import" /%}. Pick the **Section** to send it to and confirm. Choose **Copy** instead of **Move** to leave the page where it is as well.

If you move a parent page, all subpages will be moved with it as well. Links to a moved page are [updated for you](../writing-documentation/page-linking.md#when-a-page-moves-or-is-renamed).

The page arrives at the bottom of the destination index, as a top-level item. To place it under a category there, move it first and then re-arrange it. Moving is available to admins and publishers. A [category](categories.md#moving-categories-to-another-documentation) moves the same way. To move or copy a page to another version, see [Copying Pages to Another Version](../project-settings/managing-versions.md#copying-pages-to-another-version).

{% callout type="warning" title="Matching slugs" %}
A page keeps its slug when it moves. If the destination documentation already has a page using that slug, the move is refused and nothing is moved, so rename one of the two first, or copy it instead and keep both. This covers everything travelling along, whether subpages or the pages inside a category.
{% /callout %}

## Linking Pages

Pages can link other pages in the documentation, see [Page Linking](../writing-documentation/page-linking.md) to learn more.

## Editing Page Slug

The page slug is the part of the URL which identifies that page. For example, the current page has the slug `managing-pages`. The page slug is kept as-is after a title is set first, regardless of the next changes to the title. This helps in maintaining the SEO ranking for that page.

If you needed to change the page slug:

- From the index, select the page whose slug is to be changed.
- Under the page title in the editor, click on the slug {% icon classes="fas fa-link" /%}.
- Set the new slug.

## Duplicating Pages

To duplicate a page:

- From the index, click on the menu icon {% icon classes="fas fa-ellipsis-v" /%}next to the page to be duplicated.
- Select Duplicate.

## Renaming Page Index

To rename a page in the index only:

- From the index, click on the menu icon {% icon classes="fas fa-ellipsis-v" /%}next to the page to have its index renamed.
- Select Edit Title {% icon classes="fas fa-pencil-alt" /%}
- Type in the Title and confirm.
