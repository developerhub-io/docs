---
type: page
title: API Reference Settings
listed: true
description: The display and playground toggles of each API reference, such as downloads, headers in examples, code samples and a collapsible index.
index_title: API Reference Settings
hidden: false
keywords: 
tags: 
---

Along with [code generation](code-generation.md), each API Reference has settings which you can manage. To open them, open the API reference's [settings](../project-settings/managing-api-references.md#api-reference-settings); they are toggles. Most sit in the **Display** card; the playground and OAuth2 toggles sit in the **API Playground** card. Click **Save changes** in the top menu to apply what you change.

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

## Allow Index to Collapse

When **Index collapsible** is on, the tags in the index are collapsible.

## Auto-Capitalize Tags

When **Auto-capitalize tags** is on (default), the tags will be auto-capitalized with an uppercase for every word.

## Show Request Example Code Samples

**Show request code samples** is on by default. When off, only an example URL or request body is shown, instead of allowing the reader to pick a code library to see a code sample.
