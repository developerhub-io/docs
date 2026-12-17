---
type: page
title: Editor MCP Server
listed: true
description: Connect Claude, ChatGPT, Cursor or another AI client to the Editor MCP server to find, write and publish your pages and API references.
index_title: Editor MCP Server
hidden: false
keywords: 
tags: ai
---

The **Editor MCP server** lets your team edit a project from an AI client. Connect Claude, ChatGPT, Cursor, Codex, or any other MCP-compatible agent, and it can find your pages, read them, write them, publish them and check them for broken links, and create and publish your API references, without you leaving the tool you are already working in.

This is the counterpart to the [Reader MCP Server](reader-mcp-server.md). That one exposes your published docs so an agent can search them; this one exposes the editor so an agent can change them.

{% callout type="warning" title="Admins only" %}
Only project admins can turn the Editor MCP server on or off.
{% /callout %}

## Enabling the Editor MCP server

- Open Project Settings → **AI** → **AI Agents \& MCP**, then the **Editor** tab.
- Under **Editor MCP server**, turn on **Editor MCP server**.
- Click **Save changes** in the top menu.

Once the setting is saved on, the card expands to show the connection details for your AI client.

Turning the setting off again stops AI clients from working in the project.

## Connecting your AI client

### Claude

%product% is in Claude's [connector directory](https://claude.ai/directory/connectors/developerhub). In Claude, open **Plugins** in the sidebar, search for **%product%**, open it and click **Connect**. Claude then asks you to [sign in](#signing-in) to %product% and approve access.

### ChatGPT

%product% is in ChatGPT's [plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6afdaa2b80f48191a367e9466d11a6e8). In ChatGPT, open **Plugins** in the sidebar, search for **%product%**, open it and click **Install plugin**. ChatGPT then asks you to [sign in](#signing-in) to %product% and approve access.

### Claude Code, Codex, Cursor and other clients

The server is at `https://ai.developerhub.io/mcp` and uses the Streamable HTTP transport. It is also listed in the official MCP Registry as `io.developerhub/editor`.

For Claude Code:

```bash
claude mcp add --transport http developerhub https://ai.developerhub.io/mcp
```

Or install the %product% [plugin for Claude Code](../../github-sync/write-markdoc-with-ai.md#claude-code), which adds this server along with the %product% Agent Skills.

For Codex:

```bash
codex mcp add developerhub --url https://ai.developerhub.io/mcp
```

For Cursor and other clients that take a configuration file:

```json
{
  "mcpServers": {
    "developerhub": {
      "url": "https://ai.developerhub.io/mcp"
    }
  }
}
```

The same install steps are in your own [Account Settings](../../account-settings.md) → **Integrations** → **AI clients**.

### Signing in

The first time a client connects, it opens a browser page asking you to **Allow access**. The page names the client that is asking, the account you are about to grant access as, and the address approving sends the authorisation to. Only continue if you started the connection yourself from a client you trust.

Every editor connects with their own %product% account and the agent acts as that person, so it reaches only the projects they can already edit, and only those with the Editor MCP server turned on.

Each client you approve stays connected for 30 days, even if you log out of the editor, and then asks you to approve it again. To disconnect one sooner, open [Account Settings](../../account-settings.md) → **Integrations** → **AI clients** and click **Disconnect** beside it under **Connected clients**.

### Using an MCP key

An MCP key is for an AI client that cannot sign in through a browser, such as automation running as a service account. A key acts as your account, so it can only do what your role allows in each project.

To create one:

- Open [Account Settings](../../account-settings.md) → **Integrations** → **AI clients**.
- Under **MCP keys**, click **Create key**.
- Name the key, choose when it expires (30 to 365 days), and untick any tools it should not use.
- Click **Create key**, then copy the key. It is shown only once.

The panel then shows ready-made setups for Claude Code, Codex and other clients. Each sends the key as an `Authorization: Bearer <key>` header and skips the browser sign-in.

A key's tools cannot be changed later: create a new key and revoke the old one. A tool added to the server after you create a key is switched on in it. A tool you switched off still shows in the AI client, but is refused. Changing or resetting your password revokes all your keys. To stop a key before it expires, click **Revoke** beside it.

## What an agent can do

{% table %}
{% row %}
{% cell header=true colwidth=[273] %}
Tool
{% /cell %}
{% cell header=true %}
What it does
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`list_projects`
{% /cell %}
{% cell %}
Lists the projects you can edit. Every other tool needs a project, so an agent starts here.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`list_versions`
{% /cell %}
{% cell %}
Lists a project's versions.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`clone_version`
{% /cell %}
{% cell %}
Copies a version, with its documentation and API references, into a new one.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`list_documentation_sections`
{% /cell %}
{% cell %}
Lists the documentation sections in a version, and whether each is published.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`list_api_references`
{% /cell %}
{% cell %}
Lists the API references in a version, whether readers see each, and whether it has a draft not yet published.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`list_pages`
{% /cell %}
{% cell %}
Lists the pages in a version, optionally filtered by title or slug.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`find_page_by_slug`
{% /cell %}
{% cell %}
Resolves a page from its slug.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`find_text`
{% /cell %}
{% cell %}
Finds exact text across every page in a version, drafts included.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`search_pages`
{% /cell %}
{% cell %}
Runs a relevance search over the published pages in a version.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`get_page`
{% /cell %}
{% cell %}
Reads a page's editable body as Markdoc, and where the page sits in the index.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`create_page`
{% /cell %}
{% cell %}
Creates a page, optionally under an existing page or in a category and at a given position. It starts unpublished, and can start [hidden from the index](../../writing-documentation/hidden-pages.md), which needs the publisher role.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`move_page`
{% /cell %}
{% cell %}
Moves a page within its documentation section, with the pages under it, or hides it from the index or shows it again. Hiding or showing needs the publisher role.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`edit_page`
{% /cell %}
{% cell %}
Changes a page's body, title, slug, or any combination of the three.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`publish_page`
{% /cell %}
{% cell %}
Publishes a page's draft, replacing what readers see. The version it replaces comes back only from [page history](../../page-history.md). A page that was unpublished is shown to readers again.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`unpublish_page`
{% /cell %}
{% cell %}
Unpublishes a page, keeping its content and draft.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`publish_section`
{% /cell %}
{% cell %}
Publishes a documentation section.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`unpublish_section`
{% /cell %}
{% cell %}
Unpublishes a documentation section, hiding its pages from readers.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`publish_version`
{% /cell %}
{% cell %}
Publishes a version.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`unpublish_version`
{% /cell %}
{% cell %}
Unpublishes a version, hiding everything in it from readers.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`delete_page`
{% /cell %}
{% cell %}
Deletes a page.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`list_deleted_pages`
{% /cell %}
{% cell %}
Lists the pages deleted from a documentation section in the last 30 days, and who deleted each.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`restore_page`
{% /cell %}
{% cell %}
Brings a deleted page back as it was, at the bottom of its section. Needs the publisher role.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`upload_image`
{% /cell %}
{% cell %}
Adds an image file from the agent's machine to the [Image Library](../../image-library.md), to show on a page. See [adding images](#adding-images).
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`create_api_reference`
{% /cell %}
{% cell %}
Creates an [API reference](../../api-references.md) from an OpenAPI spec, as a draft that readers do not see until it is published. See [API references](#api-references).
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`edit_api_reference`
{% /cell %}
{% cell %}
Replaces the draft OpenAPI spec of an API reference.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`publish_api_reference`
{% /cell %}
{% cell %}
Publishes an API reference's draft spec, replacing what readers see. The spec it replaces comes back only from the reference's history in the editor. A new or unpublished reference is shown to readers.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`unpublish_api_reference`
{% /cell %}
{% cell %}
Unpublishes an API reference, keeping its spec and draft.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`check_broken_links`
{% /cell %}
{% cell %}
Checks a single page, or a whole version, for [broken links](../../writing-documentation/page-linking.md#listing-broken-links).
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`list_backlinks`
{% /cell %}
{% cell %}
Lists the pages that [link to a page](../../writing-documentation/page-linking.md#listing-linked-pages-backlinks), whether each link is live or only in a draft, and any headings it points at.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`get_markdoc_syntax`
{% /cell %}
{% cell %}
Returns the Markdoc reference the agent writes against.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`list_audiences`
{% /cell %}
{% cell %}
Lists the project's audiences, for [adaptive content](../../conditional-content.md).
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`validate_markdoc`
{% /cell %}
{% cell %}
Checks a body for content that would be silently dropped, without writing it.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`get_search_analytics`
{% /cell %}
{% cell %}
Reads what readers [search for](../../search-analytics.md) in your published docs.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`get_most_viewed_pages`
{% /cell %}
{% cell %}
Lists the pages of your published docs that are [viewed](../../page-views.md) the most, with who read them.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`get_page_views`
{% /cell %}
{% cell %}
Reads how many views one page got, and who read it.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`get_project_feedback`
{% /cell %}
{% cell %}
Reads the [feedback](../../feedback.md) across a project: the totals, the best and worst rated pages, and recent comments.
{% /cell %}
{% /row %}
{% row %}
{% cell colwidth=[273] %}
`get_page_feedback`
{% /cell %}
{% cell %}
Reads the ratings and comments on a single page.
{% /cell %}
{% /row %}
{% /table %}

## Drafts, renames and deletions

Body edits are written to the page's **draft**, so nothing an agent writes is visible to readers until it is published, and publishing is a separate, explicit step. Two things work differently, and both are worth knowing before you point an agent at a live project:

- **Titles, slugs and places in the index are not drafted.** A rename, a move or hiding a page takes effect straight away, published pages included. Changing a slug changes the page's URL, so have the agent run `list_backlinks` first to see what links to it.
- **Deleting a page takes it off your site.** An agent has to pass the page's current slug back as confirmation, so it cannot delete a page it has not looked up. `restore_page` brings it back within 30 days, but at the bottom of its section rather than its old place; `move_page` can put it back. `list_backlinks` shows which pages would be left with a broken link.

An agent can unpublish your only published version, and that takes your docs site offline until a version is published again. To stop an agent publishing, unpublishing or deleting at all, connect it with an [MCP key](#using-an-mcp-key) that has those tools switched off.

## Writing Markdoc

Page bodies are [Markdoc](../../github-sync/markdoc-format.md) in %product%'s own dialect, which is not interchangeable with generic Markdoc. An agent writing from general knowledge produces something that saves but is wrong: custom blocks decay into literal text, and links with no text disappear.

The server carries the answer with it. `get_markdoc_syntax` returns the dialect reference with a worked example of every block, and `validate_markdoc` reports what a body would lose before anything is written. When an agent edits your pages from a Git repository instead, the [Agent Skills](../../github-sync/write-markdoc-with-ai.md) teach it the same dialect.

## Adding images

`upload_image` adds an image file from the agent's machine to the project's [Image Library](../../image-library.md), ready to show on a page. The agent uploads the file itself with a command such as `curl`, so it needs a shell that can reach Amazon S3. An AI client without one, such as a chat app, cannot add images: add them in the editor instead.

An image already on the web needs no upload, since a page can show it by its address.

## API references

An agent can create an [API reference](../../api-references.md) from an OpenAPI spec, such as the one in your code repository, and update it whenever the spec changes. `create_api_reference` and `edit_api_reference` both save the spec as a draft, which readers do not see until `publish_api_reference` publishes it.

A large spec goes up as a file, the same way as [an image](#adding-images), so the agent needs a shell that can reach Amazon S3. An AI client without one can still send a small spec as text.

## Analytics and feedback

Five tools read what your readers did rather than what your pages say, so you can ask an agent what to write next as well as ask it to write.

`get_search_analytics` returns what readers [searched for](../../search-analytics.md), defaulting to the terms that found nothing, which is the quickest way to spot a topic you have not covered. `get_most_viewed_pages` and `get_page_views` return which pages are [viewed](../../page-views.md) the most and how many views one page got, split by who read them. `get_project_feedback` and `get_page_feedback` return the ratings and comments readers left, across a project or on one page. Ratings with no comment written on them are left out by default, since the totals already count them.
