---
type: page
title: SEO
listed: true
description: How your docs are built for search engines: titles, meta descriptions, social images, sitemap, indexing settings, the SEO report and fixes.
index_title: SEO
hidden: false
keywords: 
tags: 
---

Search is one of the main ways readers discover documentation. %product% is built to be crawlable and indexable out of the box, with sensible defaults and a small set of project-level controls.

## Optimised for SEO

%product% documentation portals are optimised for SEO by default:

- Clean, stable URLs
- Semantic structure and headings
- Canonical URL support to reduce duplication (especially with versioning)
- Pages rendered on our servers, so search engines, AI crawlers and SEO tools get the full text, title and description without running JavaScript
- The same page for crawlers and readers, up to date with what you last published, usually within seconds
- Fast delivery through a [content delivery network](hosting.md#how-your-docs-are-served)

{% callout title="Rolling out" %}
We are moving docs sites to server rendering in stages, and there is nothing you need to change in your docs. Until yours moves, crawlers get a separately rendered copy of each page, which can be up to 7 days old.
{% /callout %}

Our pages typically score highly on Google Lighthouse SEO audits:

{% image url="https://uploads.developerhub.io/prod/02/tkxojqodsrgjtvcg92sum06d8yffmxpq0n02kbwiekx8chtdwa9qv8rslva99krk.png" width=600 %}
Google's Lighthouse SEO test on our pages
{% /image %}

## Page Structure and Headings

Pages use semantic headings:

- The page title is the H1.
- Additional headings (H2, H3, etc.) are used as authored in the editor.

This helps search engines understand the content hierarchy.

## Titles, Descriptions, and Social Previews

This section covers the most common questions about how metadata is derived and what you can customise.

### Title Tag (Browser Tab Title)

The `<title>` tag is controlled globally using `seo.titleFormats` in [Advanced Settings](project-settings/advanced-settings.md).

By default, it uses the format `%page% - %project%`.

### Meta Description

A page's meta description is the summary search engines show under its title. %product% also puts it after the page's link in [llms.txt](ai-features/llms-txt.md), and in the page lists the [Reader MCP Server](ai-features/mcp-server/reader-mcp-server.md) gives AI agents.

A page without a description of its own gets one each time it is published, made from its opening text: whole sentences up to 160 characters, leaving out headings, code and tables. With [AI meta descriptions](ai-features/ai-summarisation.md) on, AI writes it instead. A [translated](localisation.md) page gets one in its own language, the same way.

To see the description a page uses, open {% icon classes="fas fa-info-circle" /%} **Page Info** in the right sidebar, then the **Settings** tab. The label next to **Description** says where it came from:

- **From the page**: made from the page's opening text.
- **Written by AI**: written by [AI meta descriptions](ai-features/ai-summarisation.md).
- **Written by you**: the page's own.
- **None yet**: one is made the next time the page is published.

To write your own, click **Write your own**. The field starts from the description in use, and your description is saved when you click away. It stays as you wrote it, even when the page changes. To go back to the one made for you, click **Use the one from the page instead** or **Use the AI one instead** under the field.

An [API reference's description](project-settings/managing-api-references.md#description) works the same way, starting from the one in your OpenAPI file.

### Social Preview Image (Open Graph Image)

When a documentation link is shared (for example in Slack), the preview image is determined automatically:

- If the page contains an image, the first image on the page is used.
- If the page contains no images, the project logo is used.

{% image url="https://uploads.developerhub.io/prod/02/rlu0qs6ug3n30m3l9m7b7bak9vrpm8ml7o3ng3vehgtgseoxr1p0ryui4p0yywbw.png" /%}

## Sitemap and robots.txt

%product% provides standard discovery endpoints at the root of your docs site:

- `/robots.txt`
- `/sitemap.xml`
- `/sitemap.txt`

Where to find them depends on how your docs are hosted. Examples:

- Custom domain without a base path:
  - `https://<custom-domain>/sitemap.xml`
- Custom domain with a base path:
  - `https://<custom-domain>/<base-path>/sitemap.xml`
- %product% subdomain:
  - `https://<subdomain>.developerhub.io/sitemap.xml`

If you are [hosting under an existing website](hosting.md#hosting-under-an-existing-website), the sitemap and robots endpoints live under the documentation base path on the custom domain (and are also available on the subdomain).

If you publish more than one version and **Only Index Default Version** is off, `sitemap.xml` is an index that points to one sitemap per version.

{% callout title="Info" %}
Sitemaps are generated every 6 hours.
{% /callout %}

## Search Console (Custom Domains)

If you are using a custom domain, create a property in a search engine’s Search Console (for example [Google Search Console](https://www.google.com/webmasters/tools/home)). This provides crawl diagnostics, indexing status, and query performance for your documentation.

## Project Settings That Affect SEO

These settings live in Project Settings and are the main switches that affect indexation and canonical behaviour.

### Enable or Disable Search Indexing

If you do not want the documentation visible on search engines, turn off **Allow search-engine indexing** in Project Settings (Hosting & Domain).

### Canonical URL Strategy for Versioned Docs

By default, %product% treats the [short URL](previewing-documentation.md#url-strategy) (without the version slug) as the canonical URL.

If you want canonical URLs to include the version slug, enable **Canonicalize Short URL Form** in Project Settings (Hosting & Domain).

If you want only the default version indexed, enable **Only Index Default Version** in Project Settings (Hosting & Domain).

### Additional Meta Tags

If you need to add custom verification tags or additional SEO-related meta tags, see [Custom HEAD Tags](custom-javascript.md).

## SEO Report

The SEO report lets you review on-page SEO, such as titles and meta descriptions, across all your pages at once instead of opening them one by one.

1. Open Project Settings → **Hosting & Domain**.
2. In the **SEO report** card, click **Download** next to **This project**, or next to **All projects** for every project in the organisation that you are an admin of.

The download is a zip of spreadsheets: one for each project listing its pages, and **Project settings** with each project's SEO settings. For each page you can see the title tag and meta description that search engines get, whether the page can be indexed and why not, and whether it is in the sitemap and [llms.txt](ai-features/llms-txt.md).

## Troubleshooting

### SEO Software or the Page Source Shows an Empty Page

A public page's source has its full text in it. If yours does not, your site has not moved to [server rendering](hosting.md#how-your-docs-are-served) yet, and its text is added by JavaScript in the reader's browser. Search engines, AI crawlers and common SEO tools are recognised and get a rendered copy instead.

To see that copy, add `?_escaped_fragment_=` to the end of the URL, for example `https://docs.developerhub.io/support-center/getting-started?_escaped_fragment_=`.

If your SEO software is not recognised, configure it to use a known spider user agent such as `googlebot`, or [contact us](contact-us.md) to add support.

### Content Added by a Script Is Missing for Crawlers

Scripts in your [Custom HEAD Tags](custom-javascript.md) run in the reader's browser, so what they add to a page is not in its source. Write anything you want indexed in the page itself.

### Search Engine Reports 404s or an Old Page

If you use middleware (for example Cloudflare) in front of the docs site, it may change or store what we send. Configure it to pass docs pages through without storing them, or disable it for the docs site.

The same address also answers [AI assistants with markdown](ai-features/llms-txt.md#markdown-for-llms), so middleware that stores pages could give a reader the wrong version.

### Getting a 403 or an Unexpected Bot Result

If you use a firewall, it may block our SEO renderer until your site moves to server rendering. Whitelist the user agent `DeveloperHub.io SSR`.
