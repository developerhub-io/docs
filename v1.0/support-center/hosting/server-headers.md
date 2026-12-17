---
type: page
title: Server Headers
listed: true
description: Add server headers, such as security headers and a Content Security Policy, to the responses your docs site sends.
index_title: Server Headers
hidden: false
keywords: 
tags: 
---

You may want to set up extra server headers for security purposes. The headers are returned when a client requests your docs site.

Some server headers apply to the entire custom domain that your docs are hosted on. If the same custom domain also serves other content (for example, a marketing site or app under different paths), these headers may affect those areas too.

## How to set up Server Headers?

To set up server headers:

- Open Project Settings → **Hosting \& Domain**.
- In the Server headers card, edit the inline list:
  - Each header must be on one line.
  - Each header must have the header name and value separated by `:`.
  - You cannot modify certain headers, such as `Cache-Control` or `Server`.
  - Any invalid header will be removed.
- Click **Save changes** in the top menu.

It may take up to 5 minutes for changes to take effect.

## Example Security Headers

These are some security headers that you may want to apply.

{% callout type="warning" title="Caution" %}
Make sure you fully understand what each header is. Using headers incorrectly could cause your entire custom domain to be **irreversibly broken**. %product% is not liable for any damages due to misconfiguration.
{% /callout %}

```yaml {% title="Headers" %}
Strict-Transport-Security: max-age=31536000
X-Frame-Options: DENY
Referrer-Policy: no-referrer
```

## Content Security Policy

Content security policy (CSP) can be set up using Server Headers.

{% callout type="warning" title="Warning" %}
Content security policy should only be configured by security professionals. Any misconfiguration might break your docs site or limit features. Furthermore, expect that you should keep updating the content security policy as %product% advances with new features.
{% /callout %}

To enable inline styles and scripts, you must add a nonce configuration for `style-src`  and `script-src` directives. The nonce configuration must be `nonce-%NONCE%` where our backend servers will replace `%NONCE%` for every session with a random nonce.

An example starter content security policy for projects is:

```ruby {% title="Content Security Policy" %}
default-src 'self';
script-src 'self' 'nonce-%NONCE%' https://*.developerhub.io;
style-src 'self' 'nonce-%NONCE%' https://cdnjs.cloudflare.com/ajax/libs/font-awesome/ https://*.developerhub.io;
base-uri 'self';
connect-src 'self' https://*.developerhub.io https://www.google-analytics.com;
img-src 'self' https://*.developerhub.io;
font-src 'self' https://cdnjs.cloudflare.com/ajax/libs/font-awesome/ https://fonts.gstatic.com;
frame-src 'self';
base-uri 'self';
object-src 'none';
```

Modify as needed for your security and project needs.

%product% adds the nonce for you wherever you write your own styles and scripts: [Custom CSS](../customising-visuals/custom-css.md), [Custom HEAD Tags](../custom-javascript.md), the [custom footer](../customising-visuals/custom-footer.md), [HTML blocks](../custom-html.md) and [landing pages](../landing-page.md), so leave it off your own tags. A `nonce="%NONCE%"` you wrote yourself only works in the custom footer; anywhere else, the tag keeps it as written and the policy blocks it.

In an [HTML block that renders in an iFrame](../custom-html.md#iframe-in-html-block), style elements with a `<style>` tag rather than `style` attributes, which this policy blocks.
