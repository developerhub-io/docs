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
- Configure your DNS records as in [Configure DNS](configure-dns.md) page.
- When your documentation is published, then you can view it at either your custom domain or DeveloperHub.io subdomain.

## HTTPS Support

Your custom domain is always served over HTTPS. The first visit after you set up the custom domain can take a few seconds while its SSL certificate is created. After that, the website loads at normal speed.

If Cloudflare proxies your custom domain, set its SSL/TLS encryption mode to **Full**. In **Flexible** mode your docs are caught in a redirect loop and never load.

## Site Verification

If you would like to enable Google Search Console, or any other Google product to your custom domain, you might need to verify the site ownership.

To enable the ownership, select the alternative methods option when prompted on Google's tools and choose using DNS verification.

If you are unable to use DNS verification, then you can then verify your ownership by adding a META tag by using [Custom HEAD Tags](../custom-javascript.md). However, you would either need to wait up to 7 days for the META tag to show for Google Site Verification bot, or you can [contact us](../contact-us.md) to speed up the process.
