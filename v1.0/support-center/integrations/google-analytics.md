---
type: page
title: Google Analytics
listed: true
description: Track page views of your docs in Google Analytics by adding a Google Analytics 4 or Universal Analytics ID.
index_title: Google Analytics
hidden: false
keywords: 
tags: 
---

Paid plan users can integrate %product% with Google Analytics to track page views. You can use both Universal Analytics or Google Analytics 4 IDs.

{% image url="https://uploads.developerhub.io/prod/02/4vm4qz62osva8789xx3ezjgwllm931hwcydyg28gss1wvvrcouqfzcvzm7u46edg.png" width=300 /%}

## Setting up Google Analytics

- Open Project Settings → **Integrations**.

{% image url="../../../assets/integrations-google-analytics.png" /%}

- You should already have a property set up for the documentation subdomain on Google Analytics.
- In the Analytics card, paste the ID from Google Analytics into **Google Analytics**. [Google Analytics 4](https://support.google.com/analytics/answer/9539598?hl=en) measurement IDs look like `G-XXXXXXXX`. Google tag (`GT-`), Google Ads (`AW-`) and older [Universal Analytics](https://support.google.com/analytics/answer/7476135) (`UA-XXXXXX-YY`) IDs are accepted too.
- Click **Save changes** in the top menu.

{% callout type="success" title="Congratulations" %}
You can now track page views on Google Analytics.
{% /callout %}
