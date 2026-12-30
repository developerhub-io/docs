---
type: page
title: Using Custom Domain
listed: true
description: Serve your docs from a custom domain under your own website, always over HTTPS, and verify the site for Google Search Console.
index_title: Using Custom Domain
hidden: false
keywords: 
tags: 
---

## What is a custom domain?

For example, if your website is hosted at hooli.com, then you can have your documentation hosted at `box.hooli.com`.

Your documentation reader will never have to leave your website and you still get the amazing experience of DeveloperHub.io documentation.

## How does it work?

Custom domain is available for paid plans. To set it up:

- Open Project Settings → **Hosting & Domain**.
- In the Custom domain field, enter a domain such as `box.hooli.com` that exists under your own existing domain where you would like to have your documentation published on.
- Click **Save changes** in the top menu.
- Add the records shown in the **DNS records** card at your DNS provider. The card also checks whether they are there. See [Configure DNS](configure-dns.md).
- When your documentation is published, then you can view it at either your custom domain or DeveloperHub.io subdomain.

## HTTPS Support

Your custom domain is always served over HTTPS. The first visit after you set up the custom domain can take a few seconds while its SSL certificate is created. After that, the website loads at normal speed.

If the **DNS records** card lists a [verification record](configure-dns.md#verification-record) or a [CAA record](configure-dns.md#caa-records), you must add it to get the certificate.

If Cloudflare proxies your custom domain, set its SSL/TLS encryption mode to **Full**. In **Flexible** mode your docs are caught in a redirect loop and never load.

## Site Verification

If you would like to enable Google Search Console, or any other Google product to your custom domain, you might need to verify the site ownership.

To enable the ownership, select the alternative methods option when prompted on Google's tools and choose using DNS verification.

If you are unable to use DNS verification, then you can then verify your ownership by adding a META tag by using [Custom HEAD Tags](../custom-javascript.md). Publish the tag, then verify the site in Google's tools.

{% callout title="Rolling out" %}
Until your site moves to [server rendering](../hosting.md#how-your-docs-are-served), the META tag can take up to 7 days to show for the Google Site Verification bot. [Contact us](../contact-us.md) to speed up the process.
{% /callout %}
