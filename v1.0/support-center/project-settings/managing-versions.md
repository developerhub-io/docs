---
type: page
title: Managing Versions
listed: true
description: Create, clone, publish, lock and delete versions, copy pages between them, move readers to a new version and hide the version picker.
index_title: Managing Versions
hidden: false
keywords: 
tags: 
---

Using %product%, you can version your documentations. The default version is called v1.0, it is up to you to define how you call your versions. Semantic versioning is not required, so you can use words such as "beta", "alpha" and "latest" along actual version numbers.

Versioning is very powerful. When pages are [linked](../writing-documentation/page-linking.md) inside a version, and that version is cloned, all the page links are updated accordingly to the match the new version.

## Version Settings

The version you are writing in is named in the editor's page bar. Click it to switch versions. **Manage versions** {% icon classes="fas fa-cog" /%} in the same menu holds the open version's actions: publish or unpublish it, lock it, duplicate it, or open its **Version settings**.

{% image url="../../../assets/page-bar-version-menu.png" /%}

Every version is also listed in **Settings**, under **Versions \& Sections**, with its documentation sections and API references under it. Click **Settings** on a version's row to open its settings, or **…** for its actions.

{% image url="../../../assets/settings-versions-sections.png" /%}

## Creating Versions

To create a new version:

1. In the page bar, open the version menu.
2. Click **New version**.
3. Give it a name.
4. Choose **Clone from** the version you have open to copy its documentation sections, API references and pages, or **Create from scratch** to start empty.

{% callout type="success" title="What has happened?" %}
When you clone a version, every documentation, API reference and page under the source version is copied to the new version.
{% /callout %}

## Cloning Through the API

You can also clone a version through the [API](/v1.0/api/ref), which is useful for cutting a new version from a release pipeline. It copies the same content the editor does and leaves the new version unpublished, so you can review it before it goes live. The API key needs the `version.edit` permission.

Publishing the clone is a separate call needing the `version.publish` permission. Everything inside a cloned version starts unpublished, so publish its documentation and API references too, or readers will find the version empty.

## Copying Pages to Another Version

When pages are written after a version was cut, you can copy them into that version instead of recreating them.

1. In the index, click the menu {% icon classes="fas fa-ellipsis-v" /%} on the page to copy and choose **Move**. To copy several, [select them](../structuring-documentation.md#selecting-several-elements) first. Everything under a page or category comes with it.
2. Pick the **Version** and the **Section** to copy into.
3. Choose **Copy**, then confirm.

Copies keep their publish state, so a page published here is published in the other version too.

If a page with the same slug is already in that section, choose what happens to it:

- **Replace**: overwrite its content with the copy. Its [history](../page-history.md) keeps what it said before.
- **Skip**: leave it as it is. Pages under it are still copied.
- **Keep both**: add the copy beside it, under a new URL.

To move the pages rather than copy them, choose **Move** instead of **Copy**.

If the copies link to pages the other version does not have, you are told how many, so you can [check that version's broken links](../writing-documentation/page-linking.md#broken-links-in-a-version).

To copy a whole documentation section, see [Copy Documentation to Version](../documentation-settings.md#copy-documentation-to-version).

## Publishing Versions

Versions by default are not published. To publish (or unpublish):

- In the page bar, open the version menu and choose **Manage versions**, then **Publish version** or **Unpublish version**.
- Or use **Publish** / **Unpublish** at the top of the version's settings.

When a version gets published, only published documentation and API references in the version would be viewable by readers. Unpublishing a version makes the version and all its contents unviewable by readers, but it does not modify the publish state for its documentation and API references.

Unpublished versions show an `Unpublished` pill in the version menu and in Versions \& Sections.

Unpublishing or deleting your only published version takes your docs site offline until you publish a version again.

## Deleting Versions

To delete a version:

1. Open the version's settings.
2. In the Danger zone card, click **Delete version**.
3. Confirm your deletion.

{% callout type="warning" title="Warning" %}
Once a version is deleted, it cannot be retrieved back.
{% /callout %}

## Ordering Versions

To change a version order in the picker:

- Open **Settings**, then **Versions \& Sections**.
- Drag the version from the handle {% icon classes="fas fa-grip-vertical" /%}.
- Drop the version in the desired place.

If the version is ordered first and is published, then it will be the default version to load for your readers.

The default version does not show its slug in the live page links, for example, if version 1.0 was default for this documentation project then:

`https://docs.developerhub.io/support-center/managing-versions` would implicitly mean that it should load the default version, which is version 1.0. Using `https://docs.developerhub.io/v1.0/support-center/managing-versions` would yield the same result.

## Hiding the Version Picker

If your project only ever has one version, or you would rather readers did not move between versions themselves, you can take the version dropdown out of the reader's top navigation.

To hide it:

- Open Project Settings, then the **Customisation** pane.
- In the Look and feel card, toggle **Hide version picker**.

The reader preview at the top of the pane updates as you toggle, so you can see the top navigation without the picker before you save.

Hiding the picker only removes the dropdown. The versions themselves are untouched: their publish state stays as it is, and readers can still open any published version through a link that carries its slug, such as `https://docs.developerhub.io/v1.0/support-center/managing-versions`.

## Moving Readers to New Version

If your readers have bookmarked pages from older versions, or are unaware that your documentation is versioned, then you might want to notify them using a banner at the top of the page that there is a newer version. You can do so using [an advanced setting](advanced-settings.md) by setting `warnings.oldVersion` to `true`.

{% image url="../../../assets/reader-old-version-banner.png" %}
Banner suggesting to the reader that there's a newer version
{% /image %}

## Locking Versions

Versions can be locked when they no longer should have their documentation and API references editable. When a version is locked, documentation and API references cannot be:

- Created.
- Edited.
- Removed.
- Published.

This also applies to changes made using the [API](/v1.0/api/ref).

To lock or unlock a version:

- In the page bar, open the version menu and choose **Manage versions**, then **Lock version** or **Unlock version**.
- Or, in the version's settings, toggle **Locked** in the Editing card and click **Save changes** in the top menu.

A `Locked` pill shows in the version menu and in Versions \& Sections. The Save draft and Publish buttons in pages are replaced by a disabled "Locked" button.

## Version Reports

Version reports can be downloaded which includes a list of all pages with the following information:

- Title
- Creator
- Updater
- Created date
- Updated date
- Is in draft state
- Is published

To download a version report:

- Open the version's settings.
- In the Reports card, click **Download CSV** next to Pages report.
