---
type: page
title: Draft Mode
listed: true
description: Save page changes as a draft and publish them when they are ready, follow a page's life cycle and see every draft in a version.
index_title: Draft Mode
hidden: false
keywords: 
tags: 
---

Draft mode empowers your editors with enhanced capabilities, offering the flexibility to write without restrictions and the ability to publish content at the optimal moment. It serves as a staging environment for pages, enabling ongoing work and review until they are fully prepared for publication.

Writing documentation with a pen is a thing of the past. Editors seek the ability to make adjustments seamlessly without the fear of making errors.

### How is it different than changing publish setting?

Unpublishing a page completely renders it inaccessible to readers. In contrast, a page can remain published with the latest stable content while simultaneously having a draft mode that you can continue to work on. This allows for a seamless transition between publishing content and developing new updates without disrupting access to the current version.

## Page Life-Cycle

Each page could have three states:

- [Unpublished](unlisting.md) {% icon classes="fas fa-circle red-text" /%} : The page has never been published or was unpublished.
- Listed, published.
- Listed, in draft mode {% icon classes="far fa-file-alt" /%}.

## Listed, published

Once you publish the unlisted draft page, it becomes listed. Listed means that it is visible to your readers. Also, the changes that were in draft mode are now applied and published.

{% image url="../../../assets/page-state-published.png" %}
Published page
{% /image %}

A published page shows a green **Live** badge in the page bar, and the **Published** {% icon classes="fas fa-forward" /%} button is greyed out because there is nothing new to publish.

## Listed, in draft mode

If you edit a page that was listed and published, it goes back into draft mode. That means that your readers still can access the page, and can read the contents of the page as when it was listed, but your teammates can keep on making edits that are only visible to them.

Publish when you are ready!

{% image url="../../../assets/page-state-draft.png" %}
Draft page
{% /image %}

Draft pages show a draft page icon in the index. The page bar reads **Draft ahead of live**, with **Show Published** to compare against what readers see, and the **Publish** {% icon classes="fas fa-forward" /%} button publishes your changes.

## All Drafts in a Version

Each version has a **Drafts** page listing every page with changes readers can't see yet. To open it, open the section menu in the editor's page bar and choose **View drafts**. It shows that section's drafts; choose **All sections** to see the whole version.

{% image url="../../../assets/drafts-page.png" /%}

Each row says who made the last change and how, such as "Imported by you on 1 Dec". **Compare** opens the page marked against what readers see, or **Preview** for a page that has never been published.

Tick the pages you want, then:

- **Publish** to publish them all at once.
- **Discard drafts** to take them back to what readers see. Each draft is kept in [Edit history](../page-history.md) as **Discarded draft**. A page that has never been published keeps its draft, since there is nothing to go back to.

**Publish drafts**, under **Manage sections** in the same menu, opens this page with every draft in the section ticked.

## Draft Pages History

Every draft is saved in the page history and is indicated as a draft version.

To throw away your unpublished draft and go back to the published version:

1. Click on {% icon classes="fas fa-history" /%} Show Published under the page title.
2. Click **Discard Draft**, then confirm.

The draft is not lost. It is kept in [Edit history](../page-history.md) as **Discarded draft**, so you can bring it back by reverting to that entry.

## More

Check out the [keyboard shortcuts](../keyboard-shortcuts.md) for saving and publishing faster.
