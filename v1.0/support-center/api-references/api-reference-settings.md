---
type: page
title: API Reference Settings
listed: true
description: 
index_title: API Reference Settings
hidden: false
keywords: 
tags: 
---

Along with [code generation](code-generation.md), each API Reference has settings which you can manage. To open them, open the API reference's [settings](../project-settings/managing-api-references.md#api-reference-settings); they are toggles. Most sit in the **Display** card; the playground and OAuth2 toggles sit in the **API Playground** card. Changes save as soon as you flip a toggle.

{% image url="../../../assets/api-reference-settings.png" /%}

## Allow Download

The **Allow download** toggle allows the API Reference to be downloadable by showing a button at the top of the page.

## Show API Playground

The **Show API Playground** toggle, in the API Playground card, enables the [API Playground](../try-it-out.md) to test APIs right from the API Reference. The **OAuth2 authentication** toggle next to it adds [OAuth 2.0 authentication](../try-it-out.md#oauth-20-authentication) to the playground.

## Show Content-Type Header

For operations (OAS3 only) that have request body, turning on **Show Content-Type header** shows a header in every request example defining the content-type. For example:

```bash
curl --request POST \
 --url https://api.example.com/pets \
 --header 'Content-Type: application/json' \
 --data '{"name": "Rex"}'
```

When it is off, an example still shows the header where the request needs it to be sent as the right type. File uploads never show it, since the library adds it itself.

## Show Accept Header

For operations (OAS3 only), turning on **Show Accept header** shows a header in the example defining the accepted response media type. For example:

```bash
curl --request GET \
 --url https://api.developerhub.io/api/v1/page?version_id={version_id}&version_slug={version_slug}&documentation_id={documentation_id}&documentation_slug={documentation_slug}&page_slug={page_slug}&format={format} \
 --header "Accept: application/json"
```

## One Endpoint Per Page

On by default for a new API Reference. When **One endpoint per page** is on, readers see one endpoint at a time. The API Reference opens on an overview of its title, description, servers and authentication, followed by each tag with its description and links to the endpoints under it. Choosing an endpoint, from either the index or the overview, gives it the page to itself.

Turn it off to stack every endpoint on a single page. An existing API Reference keeps the layout it already has.

While it is on, each endpoint has its own address, `https://<project>/<reference>/<endpoint>`, which search engines list as a page of its own. Links to an endpoint keep working whichever way this is set, including older ones ending in `#<endpoint>`.

While this is on, **Expandable** ([Allow Tags to Expand](api-reference-settings.md#allow-tags-to-expand)) has no effect, since only one endpoint is ever on screen.

## Allow Tags to Expand

If your API Reference is dense, loading thousands of items could be slow. To optimise for performance, you can turn on the **Expandable** toggle to allow tags to expand. By allowing tags to expand, you can load an API Reference of any size without performance hit.

When tags are allowed to expand, only the first tag opens. Every other tag shows its description alongside a table of the operations available under it, and a **Show** button to expand its operations.

{% image url="../../../assets/api-tags-expandable.png" /%}

## Allow Index to Collapse

When **Index collapsible** is on, the tags in the index are collapsible.

## Auto-Capitalize Tags

When **Auto-capitalize tags** is on (default), the tags will be auto-capitalized with an uppercase for every word.

## Show Request Example Code Samples

**Show request code samples** is on by default. When off, only an example URL or request body is shown, instead of allowing the reader to pick a code library to see a code sample.
