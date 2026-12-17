---
type: page
title: Find & Replace
listed: true
description: Find text across all your pages, drafts included, and replace it in one go, for example when a product or a button is renamed.
index_title: Find & Replace
hidden: false
keywords: search and replace, find text, bulk edit
tags: 
---

Find \& Replace finds text in all your pages and replaces it in one go, for example when a product or a button changes its name. It needs the Writer [role](collaboration.md#user-roles) or above.

{% image url="../../assets/find-and-replace.png" /%}

## Find Text in All Pages

1. Press {% key key="⌘" /%}/{% key key="Ctrl" /%} + {% key key="F" /%} in the editor. You can also open the version menu in the page bar and choose **Find \& Replace**, or type "find" in the [Quick Switcher](quick-switcher.md).
2. In **Find**, type at least 4 characters. To tell upper and lower case apart, turn on **Aa**.
3. Under **In**, keep **Whole version** or choose one documentation section.
4. Click **Find**, or press {% key key="Enter" /%}.

Click a result to open its page. The search is still there when you open Find \& Replace again.

{% callout title="When your cursor is in a page" %}
{% key key="⌘" /%}/{% key key="Ctrl" /%} + {% key key="F" /%} then looks [in that page](find-and-replace.md#find-in-one-page) first. Press it again to look in all pages.
{% /callout %}

## Replace Text in All Pages

1. Find the text, and check the pages listed. Replacing changes every one of them.
2. Type the new text in **Replace with**, or leave it empty to remove the text.
3. Click **Replace…**, then confirm.

The changes are saved as [drafts](writing-documentation/draft-mode.md#all-drafts-in-a-version), so readers see them once you publish. To undo the change on a page, revert to the edit before it in [Edit history](page-history.md).

## What is Searched?

- The text of your pages, drafts included, with text in [blocks](writing-documentation/blocks.md) such as callouts, code blocks and [Custom HTML](custom-html.md).
- In Custom HTML the code itself is searched, so Replace can also change a tag or a class name. Check those results before you replace.
- Formatting makes no difference: searching for `pied piper` also finds "pied **piper**".
- The search is for the exact text, so a typo finds nothing.
- Link addresses, image addresses and the labels of [inline blocks](writing-documentation/blocks.md) are listed separately, under **In links and attributes**. Replace does not change them.
- Page titles, [synced blocks](synced-blocks.md), API references and changelogs are not searched. To find a page by its title, use the [Quick Switcher](quick-switcher.md).

## Find in One Page

With your cursor in a page, press {% key key="⌘" /%}/{% key key="Ctrl" /%} + {% key key="F" /%} to find text in that page, or {% key key="Ctrl" /%} + {% key key="H" /%} to replace it too. Press {% key key="Enter" /%} to go to the next match.

What you replace here is an edit like any other: save the page to keep it.
