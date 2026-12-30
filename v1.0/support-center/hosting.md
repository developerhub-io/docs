---
type: page
title: Hosting
listed: true
description: Host your docs on a DeveloperHub subdomain, a custom domain or under your website, and see how pages are rendered and delivered.
index_title: Hosting
hidden: false
keywords: 
tags: 
---

%product% makes hosting a breeze for you. We offer multiple ways in which you can have your docs hosted:

{% cards %}
{% card title="Custom Domain" text="Host on your own domain, such as docs.pied-piper.com" link="hosting/using-custom-domain.md" /%}
{% card title="Under a Path" text="Host under a path, such as pied-piper.com/docs" link="hosting.md#hosting-under-an-existing-website" /%}
{% card title="Subdomain" text="Under our domain, such as pied-piper.developerhub.io" link="project-settings.md#changing-subdomain" /%}
{% /cards %}

You can also host multiple projects on the same site.

{% callout type="warning" title="Changing hosting settings" %}
If you modify hosting settings after your docs have already been published, then make sure that you are able to redirect any external links to your new docs. Also, redirecting helps to keep your SEO ranking unaffected.
{% /callout %}

## How Your Docs Are Served

%product% renders your docs pages on its servers and delivers them through a content delivery network (CDN) with locations around the world:

- **Readers** see a page's text as soon as it arrives, before any JavaScript runs, from a location near them.
- **Search engines and AI crawlers** get the same complete page as readers, without having to run JavaScript. See [SEO](seo.md#optimised-for-seo).
- **What you publish** reaches both, usually within seconds.

When you [host under an existing website](hosting.md#hosting-under-an-existing-website), readers go through your own server first, so its speed counts too.

{% callout title="Rolling out" %}
We are moving docs sites to server rendering and the CDN in stages, so yours may not be there yet. We move it for you, and your URLs stay the same. A few custom domains need one more DNS record first: see [Verification Record](hosting/configure-dns.md#verification-record).
{% /callout %}

## Which Hosting Option is Better?

Your readers would like to get a familiar URL when they visit your docs, so we always encourage you to host the docs on a domain that you own, like `pied-piper.com`.

However, it isn't only readers that access your docs. In fact, all kinds of bots and crawlers access it as well to index it for search engines. Allowing the search engines to crawl is very important for your search ranking. For search engines, every host is a different entity, that is unrelated to the root domain. For example, `docs.pied-piper.com` has a completely different ranking than `pied-piper.com`.

If you are starting with a docs site for the first time at `docs.pied-piper.com`, then you're starting with a fresh slate. Your ranking still has to grow from the start. So we recommend that you use [Hosting under an Existing Website](hosting.md#hosting-under-an-existing-website) hosting option so you can pick up the ranking from your root domain at `pied-piper.com` since that is probably where all the marketing has been done previously.

If you already had a docs site and you're moving to %product%, then you are picking up the ranking you already had.

In conclusion: Use [Hosting under an Existing Website](hosting.md#hosting-under-an-existing-website) if possible, otherwise it's totally fine to host [Using Custom Domain](hosting/using-custom-domain.md).

## Hosting under %product% Subdomain

To set or change the subdomain:

1. Open Project Settings → **Hosting & Domain**.
2. Edit the Subdomain input.
3. Click **Save changes** in the top menu. If the subdomain is already taken, then you will be notified.

## Hosting under your own Custom Domain

Follow the steps in [Using Custom Domain](hosting/using-custom-domain.md).

## Hosting under an Existing Website

{% callout title="Access to Server" %}
You must have access to your server configuration files to host under an existing website
{% /callout %}

If you already have a website, for example `pied-piper.com` and you would like to host your docs under `pied-piper.com/docs`, then you can do this by modifying the basepath and setting up a reverse proxy from your servers. A step-by-step guide is as follows:

- On %product%:
  1. Open Project Settings → **Hosting & Domain**.
  2. Edit Base path. Enter where you want your docs to live, such as `docs` or `hooli`. It could be a deeper subdirectory, such as `docs/project1`.
  3. Edit Custom domain. Enter the host where the existing website lives, such as `pied-piper.com` or `support.pied-piper.com`.
  4. Click **Save changes** in the top menu.
- On your server:
  - Set up a reverse proxy to `you.developerhub.io`, such as with nginx. Use this name as it is, not your project's own subdomain. Here is an example configuration:

```bash {% title="docs.conf" %}
server {
  server_name <custom-domain>; # e.g. server_name support.pied-piper.com

  location /docs {
    proxy_pass https://you.developerhub.io;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Uri $request_uri;
    proxy_set_header X-User-Agent $http_user_agent; # Required if using a CDN
  }
}
```

Make sure that you do not add trailing forward slashes for `location` URI and `proxy_pass` URI as indicated in the example. Adding them may break SEO or domain settings.

{% callout type="warning" title="Warning" %}
HTTPS must be used, so ensure that your existing website already has a valid certificate.
{% /callout %}

{% callout title="Info" %}
You do not need to modify [DNS records](hosting/configure-dns.md) or to follow [Using Custom Domain](hosting/using-custom-domain.md) to host under an existing website.
{% /callout %}

You may also use the approach above to set up your own custom redirection rules if needed, leaving the base path empty.

### Setting up your application firewall when hosting under an existing website

Until your site moves to [server rendering](hosting.md#how-your-docs-are-served), we open your pages through your website to render them for search engines. If you have an application firewall running, whitelist the `DeveloperHub.io SSR` user agent for all URLs in the docs site. See [SEO troubleshooting](seo.md#getting-a-403-or-an-unexpected-bot-result).

## Hosting Multiple Projects under One Site

To host multiple projects under one site, you can set multiple projects to be on a single subdomain or a single custom domain. You must be the owner of all these projects. If you are under an enterprise plan, then all of the projects must be in the same organisation.

For example, you may setup three projects to be as such:

- Project: Product Documentation
  - Custom domain: `docs.pied-piper.com`.
  - No base path.
  - Accessible at `https://docs.pied-piper.com/`.
- Project: Knowledge Base
  - Custom domain: `docs.pied-piper.com`.
  - Base path: `kb`.
  - Accessible at `https://docs.pied-piper.com/kb`.
- Project: Release Notes
  - Custom domain: `docs.pied-piper.com`.
  - Base path: `release-notes`.
  - Accessible at `https://docs.pied-piper.com/release-notes`.

When multiple projects are hosted under a subdomain or a domain, {% icon classes="fas fa-sitemap" /%} will show next to the setting input.

## Performance Troubleshooting

If your docs site is loading slow, then you might want to check any middleware (such as Cloudflare) that you are using to serve the domain. Also, if you are using reverse proxy then ensure that your servers are performant. Furthermore, if you are using any middleware, ensure that the middleware is passing the query string to our servers, otherwise some functionality might not work.

If you have a CDN of your own in front of your docs, set it to pass docs pages through without storing them. We clear our CDN when you publish, but we cannot clear yours, so readers could keep getting old pages.

Our own docs load in under 200ms from Europe. Our largest docs load in under 1s from San Fransisco.

Furthermore, Cloudflare's rocket loader might cause the site to not load any scripts or styles. Please disable it if you encounter issues.
