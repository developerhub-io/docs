---
type: page
title: Configure DNS
listed: true
description: Add the DNS records your custom domain needs, check them in Project Settings, and set up verification and CAA records.
index_title: Configure DNS
hidden: false
keywords: 
tags: 
---

## Why to configure DNS?

You only need to configure your DNS if you have a custom domain registered with %product%. DNS configuration is required for the custom domain to serve a %product% documentation.

## What happens when you configure Custom Domain?

After completing these steps, you should be able to access your %product% documentation through the custom domain your setup. For example, if the setup custom domain is `box.hooli.com` then your documentation will be accessible from there for your readers.

## How to configure DNS?

You need access to your DNS configuration. If you are not sure who has it, then it is most likely your IT admin.

1. Open Project Settings → **Hosting & Domain**.
2. Check that **Subdomain** is filled in. If it is empty, enter one, such as `hooli`. Your DNS record leads to it, but readers still see your custom domain.
3. Enter your **Custom domain**, such as `box.hooli.com`, then click **Save changes** in the top menu.
4. The **DNS records** card now lists each record your domain needs. Add them all at your DNS provider, using the copy buttons for the **Name** and **Value**.
5. Click **Check again** to see whether we can find them.

Every custom domain needs a CNAME record that leads it to your docs:

{% table layout="auto" %}
{% row %}
{% cell header=true %}
Name
{% /cell %}
{% cell header=true %}
Type
{% /cell %}
{% cell header=true %}
Value
{% /cell %}
{% /row %}
{% row %}
{% cell %}
Your custom domain, e.g. `box.hooli.com`
{% /cell %}
{% cell %}
`CNAME`
{% /cell %}
{% cell %}
Your project's own subdomain, e.g. `hooli.developerhub.io`
{% /cell %}
{% /row %}
{% /table %}

{% callout type="warning" title="Use the value in your settings" %}
The names above are examples. Copy the value from the **DNS records** card, as it is different for each project.
{% /callout %}

{% callout title="Info" %}
DNS configuration might take a few minutes up to a few hours, depending on your DNS provider, to be effective.
{% /callout %}

### Record Status

Each record in the card has a status:

- **Found**: the record is right.
- **Works**: your domain reaches your docs, but not through the exact record shown. The note under the record says whether to change it.
- **Not found**: add the record.
- **Different value**: the record exists with another value. Change it to the one shown.

## Verification Record

If your domain goes through a CDN of your own, such as Cloudflare's proxy, the card can list a second CNAME record, **Proves the domain is yours**. You must add this record to verify your domain and get an SSL certificate.

- In Cloudflare, set this record to **DNS only**.
- Keep the record after your domain is verified. It is checked again each time the certificate is renewed.

Most custom domains do not need it. If the card does not list it, there is nothing to add.

## CAA Records

CAA records say who may issue SSL certificates for your domain. If your domain has none, there is nothing to do. If it has any, they must allow both of our issuers:

- `letsencrypt.org`
- `amazon.com`

Where one is left out, the **DNS records** card shows the CAA record to add. Without it, we cannot issue the SSL certificate your docs need for HTTPS.

## Root Domains

{% accordion-group %}
{% accordion title="Can I use a root domain?" %}
While it might be technically possible to use a root domain such as `hooli.com` to serve your documentation, it might bring technical debt for you later on. DNS CNAME records do not play well with other DNS records such as `MX` for mail. This is a limitation of the DNS systems, not a %product% limitation.
{% /accordion %}
{% /accordion-group %}

## Need help configuring your DNS?

Let us know if you need help setting up the DNS configuration by talking to us through the Let's Talk button below 👇.
