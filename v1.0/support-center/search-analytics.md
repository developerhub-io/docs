---
type: page
title: Search Analytics
listed: true
description: See what readers search for and which searches find nothing, and add a failed term as a keyword to the page readers opened next.
index_title: Search Analytics
hidden: false
keywords: 
tags: 
---

{% html %}
<div class="grow-border text-left">
<div class="grow-star">⭐</div>
    Available in Pro Projects
</div>
{% /html %}

What is the value of documentation that lacks the essential information your readers require? Search analytics serve as critical indicators, helping you determine whether your documentation effectively meets its intended purpose. By analysing these insights, you can make informed decisions to enhance your content, ensuring that it aligns with the needs of your audience.

{% image url="../../assets/search-analytics-dashboard.png" /%}

## What is in Search Analytics?

We gather information about how your readers use the [lightning-fast search](using-search.md), and we crunch the numbers for you. Here is what you can find here:

- The count of searches.
- The count of search users.
- The rate of searches that resulted in no hits.
- The top terms used for searches, with their click count and average position when clicked.
- The top terms that resulted in no hits.
- The count of clicks.
- The average position of search clicks.
- The no click rate.
- The top searches that resulted in no clicks.

Use **Searches** / **Clicks** at the top to switch between search and click metrics, and **1M** / **3M** to view the past month or 3 months.

Search terms that are likely not related to your documentation are not counted as terms with no results, in Insights or the [docs digest](project-settings/advanced-settings.md#docs-digest-email).

## Searches That Found Nothing

Next to the top terms with no results, **Fix with AI Agent** opens the [AI Agent](ai-agent.md) with those terms, ready for you to send, so it can write the content your readers are missing.

Under a term, **Readers then opened** names the page most readers opened after searching again with other words. **Add as keyword** adds the term to that page's [keywords](using-search.md#page-keywords), so searching it finds the page next time. The keyword goes live at once, with no draft to publish, and search picks it up within 15 minutes. Readers sometimes move on to another topic, so check the page fits the term before adding it. **Undo** takes it off again.

## Where is Search Analytics?

Search analytics is the **Search** tab of [Insights](collaboration/dashboard.md). Click **Insights** in the editor's top bar, then open **Search**.

## Troubleshooting Analytics

### Analytics not Showing

If you are getting an error while loading analytics, it could be because of adblockers which are blocking the requests to get analytics from our third-party search partner. Please disable adblockers when using our site to resolve the issue.
