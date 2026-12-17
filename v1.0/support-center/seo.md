---
type: page
title: SEO
listed: true
description: 'How your docs are built for search engines: titles, meta descriptions, social images, sitemap, indexing settings, the SEO report and fixes.'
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
- Bot-friendly rendering for indexing and SEO tooling

{% callout title="Info" %}
We cache bot-rendered pages every 7 days for fast serving to search engines and SEO software.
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

By default, it uses the format:

- `%page% - %project%`

### Meta Description

Each page can override its meta description from **Page Info** (right sidebar), under the **Settings** tab.

By default, the meta description is taken from the first paragraph on the page.

You can also generate a description from **Page Info → Settings → AI Generate**. For more details, see [AI SEO Helper](ai-features/ai-summarisation.md).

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

### SEO Software Suite Shows That All Pages Are Empty

%product% renders pages differently for readers vs bots. Bots include indexing spiders, site verification bots, SEO software spiders, and AI agents.

To view how a bot sees a page, add `?_escaped_fragment_=` to the end of the URL.

Example:

- Reader URL: `https://docs.developerhub.io/support-center/getting-started`
- Bot URL: `https://docs.developerhub.io/support-center/getting-started?_escaped_fragment_=`.

This does not harm SEO. It ensures crawlers receive a fully rendered HTML snapshot.

We support major search engines and common SEO tools. If your SEO software appears unsupported, configure it to use a known spider user agent such as `googlebot`, or [contact us](contact-us.md) to add support.

### When I Inspect the Page Source, the Page Is Empty

See the troubleshooting tip above. To view rendered content, either:

- Use your browser DevTools and inspect the DOM in the Elements tab, or
- Append `?_escaped_fragment_=` to the URL and then view source.

### Search Engine Reports 404s

If you use middleware (for example Cloudflare) in front of the docs site, it may interfere with serving bot-rendered pages. Disable the middleware for the docs site if possible, or configure it to preserve bot rendering behaviour.

### Getting a 403 or an Unexpected Bot Result

If you use a firewall, it may block our SEO renderer. Whitelist the user agent `DeveloperHub.io SSR`.

### Search Engine Shows "Unable to Load Project"

This can happen when the docs are cached by middleware without varying by user agent. %product% serves different responses depending on whether the user agent is a reader or a bot.

Configure caching to vary by user agent, or disable caching for the docs site.
