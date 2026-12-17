---
type: page
title: 2020 Updates
listed: true
description: Every DeveloperHub product update released in 2020, listed by date.
index_title: 2020 Updates
hidden: false
keywords: 
tags: 
---

### 26 Dec

- {% badge text="New" type="success" /%} **API Reference**: Browsers can now cache the API Reference instead of requesting it every time from our servers.

### 25 Dec

- {% badge text="New" type="success" /%} **API Reference**: Added an option to [show content type](../api-references/api-reference-settings.md#show-content-type-header) header for requests with body.
- {% badge text="Improvement" type="warning" /%} **Raw HTML**: On saving/importing a page that has raw HTML, we now provide a verbose message which lets you know the first occurrence of raw HTML that prevented the operation.

### 24 Dec

- {% badge text="New" type="success" /%} **Dashboard**: You can now access a dashboard which provides you with latest comments and drafts pages so you can know where to start your day.
- {% badge text="New" type="success" /%} **OpenAPI3**: OpenAPI3 support is no longer in Beta 🎉
- {% badge text="New" type="success" /%} **API Reference**: Loading state now appears when switching to an API Reference for your readers.
- {% badge text="New" type="success" /%} **More Keyboard Shortcuts**: More [keyboard shortcuts](../keyboard-shortcuts.md) available to navigate through DeveloperHub.
- {% badge text="Improvement" type="warning" /%} **Quick Switcher**: Quick Switcher now looks through everything, not just the documentation you're on now.
- {% badge text="Improvement" type="warning" /%} **Quick Switcher**: You can now navigate using keyboard keys between search results.
- {% badge text="Change" type="warning" /%} **DOM \& CSS**: Many changes to DOM and CSS changes have been made to allow us to build new features. Please review your project to ensure sustained compatibility.

### 16 Dec

- {% badge text="Improvement" type="warning" /%} **Performance**: Projects with multiple versions would load magnitudes faster now.

### 9 Dec

- {% badge text="Bug Fix" type="error" /%} **Export**: Exporting a documentation having the same page title for multiple parent pages used to merge pages in one folder.

### 8 Dec

- {% badge text="Bug Fix" type="error" /%} **Overlapping Items**: Search items used to overlap with code block lines due to incorrect z-index.
- {% badge text="Bug Fix" type="error" /%} **Go to top**: Clicking on a link for landing page did not use to scroll to top.

### 7 Dec

- {% badge text="Improvement" type="warning" /%} **Import/Export**: On export we ensure that all filenames have different titles so imports would not fail due to duplicate titles.

### 2 Dec

- {% badge text="New" type="success" /%} **Search through API**: We added a [search](/api/ref#search) to let you search your documentation from your website.
- {% badge text="Bug Fix" type="error" /%} **API Reference**: Schemas of type array did not show type correctly.

### 28 Nov

- {% badge text="Change" type="warning" /%} **Max upload size**: Max upload size is now capped at 20MB.
- {% badge text="Change" type="warning" /%} **Max page size**: Max page size on upload is 2MB. Enough to have all the words in Oxford dictionary.
- {% badge text="Improvement" type="warning" /%} **Page drag \& drop**: Index autoscrolls when dragging a page and dropping it somewhere far in the index.
- {% badge text="Bug Fix" type="error" /%} **Custom event**: `onsectionchange` did not work as expected after category drag/drop changes on 1 Oct.
- {% badge text="New" type="success" /%} **Custom Javascript**: On changing [custom javascript](../custom-javascript.md), we will validate your script automatically and warn you if it is syntactically incorrect.

### 24 Nov

- {% badge text="Bug Fix" type="error" /%} **Duplicate Blocks**: Duplicating a code block and changing its content would change content for both blocks.

### 21 Nov

- {% badge text="New" type="success" /%} **Search Scope**: Modify search bar scope to search through only active documentation or reference using [advanced settings](../project-settings/advanced-settings.md).
- {% badge text="Improvement" type="warning" /%} **Variables in Search**: [Variables](../variables.md) are now resolved when searching.

### 17 Nov

- {% badge text="Bug Fix" type="error" /%} **Page Import**: Page import used to break reverting to older history.
- {% badge text="New" type="success" /%} **Specific CSS Classes**: Specific classes are now also available for links in the index to help with customising CSS.
- {% badge text="Bug Fix" type="error" /%} **Page Ordering**: Page ordering could fail after a page was inserted under a category.

### 16 Nov

- {% badge text="New" type="success" /%} {% badge text="Beta" type="warning" /%} **See who's editing**: See which teammates are viewing the page you are on and who is editing it right below the Activity tab.

### 14 Nov

- {% badge text="Bug Fix" type="error" /%} **Page Saving**: Pages could not be saved for the first time when their title had a dot in it.

### 9 Nov

- {% badge text="New" type="success" /%} **Category Pages**: Create new pages under category directly by pressing the {% icon classes="fas fa-plus" /%} next to the category title.
- {% badge text="New" type="success" /%} **Manual Category Toggling:** Ability to allow manual toggling of categories when they are collapsible.

### 5 Nov

- {% badge text="Improvement" /%} **API References**: Updated our third party tools of validation API specs, increasing success rate.
- {% badge text="Improvement" /%} **API References**: Circular references are now handled by providing the object type.
- {% badge text="Bug Fix" type="error" /%} **Export**: Project export was broken when a project contains a separator in a documentation index.

### 25 Oct

- {% badge text="New" type="success" /%} **Separator**: Add [separators](../structuring-documentation/categories.md#separators) to the index.
- {% badge text="Improvement" /%} **Index Page Link**: [Link](../structuring-documentation/external-links.md) to other parts of your documentation in the index to open the links in the same tab.
- {% badge text="New" type="success" /%} **Mobile Index**: Mobile index has been redesigned to match the full index experience instead of a minimal dropdown.
- {% badge text="New" type="success" /%} **Specific CSS Classes**: Added specific classes for each index item based on the slug and internal ID. This is to help with [hiding pages](../writing-documentation/unlisting-old.md#hiding-page) for example.

### 10 Oct

- {% badge text="Bug Fix" type="error" /%} **User roles**: Admins were not able to change other user roles from Team sidebar.
- {% badge text="Bug Fix" type="error" /%} **Landing page**: Landing page was not rendered for a few customers where they had links after categories.

### 1 Oct

- {% badge text="New" type="success" /%} **Expandable Categories**: Set categories [to collapse](../documentation-settings.md#collapsible-categories) by default.
- {% badge text="Improvement" /%} **Categories drag \& drop**: Categories now carry the pages with them when dragged and dropped.

### 3 Sep

- {% badge text="New" type="success" /%} **Analyse links**: [Analyse](../writing-documentation/page-linking.md) all links inside a version in one-go.
- {% badge text="New" type="success" /%} **Notify Breaking Links:** We'll notify you of all page links that will break when deleting a page.

### 30 Aug

- {% badge text="New" type="success" /%} **User roles**: Teammates can have different [roles](../collaboration.md#user-roles).

### 28 Aug

- {% badge text="Improvement" /%} **Images**: Images now retain highest quality on upload.

### 19 Aug

- {% badge text="Bug Fix" type="error" /%} **Cloning Version**: Cloning versions having OpenAPI 3 references was broken.

### 12 Aug

- {% badge text="New" type="success" /%} **UI Translation**: Change [UI text](../customising-visuals/ui-translation.md) for each individual documentation directly from Documentation Settings.

### 11 Aug

- {% badge text="Bug Fix" type="error" /%} **Import**: Importing files containing numbers in their file name could have aborted import.
- {% badge text="Bug Fix" type="error" /%} **Import**: Importing files having blocks followed by a separator fails to show the block.
- {% badge text="Improvement" /%} **Empty Documentation**: Documentation with no published pages no longer shows in documentation list.
- {% badge text="Bug Fix" type="error" /%} **Code Blocks**: Pressing space while changing a code block title used to close the settings.

### 9 Aug

- {% badge text="Improvement" /%} **GA Tracking**: Google Analytics tracking for custom landing page to content links.

### 4 Aug

- {% badge text="New" type="success" /%} **OneOf/AnyOf Support**: OneOf/AnyOf keywords are now supported for requests and responses when used in top-level of schema.

### 1 Aug

- {% badge text="Improvement" /%} **Faster Page Load**: For your readers, pages get cached on the client-side, eliminating network request to read pages again.

### 26 Jul

- {% badge text="Bug Fix" type="error" /%} **References - Requests:** Requests code generation incomplete when switching between API references.
- {% badge text="Improvement" /%} **References - Performance**: Faster rendering of references.

### 6 Jul

- {% badge text="Improvement" /%} **Collapsible Code Block**: Code blocks having more than 100 lines have collapsible content automatically.
- {% badge text="Change" type="warning" /%} **Privacy Policy**: We have modified our [Privacy Policy](https://developerhub.io/privacy) to include our new address.

### 30 Jun

- {% badge text="New" type="success" /%} **Index Access**: Provide access to the index of a documentation when `onsectionchange` custom event is dispatched.
- {% badge text="Change" type="warning" /%} **Customise Class CSS**: Added a second class to `.customise` which identifies the section type `documentation` , `references` or `landing-page`.

### 24 Jun

- {% badge text="New" type="success" /%} **OpenAPI 3**: OpenAPI 3 beta support is available.

### 21 Jun

- {% badge text="New" type="success" /%} **Local Image Imports**: Images in an `assets` local folder can be imported in the %product% import ZIP file.
- {% badge text="Improvement" /%} **Imports**: %product% imports can be unordered.

### 16 Jun

- {% badge text="New" type="success" /%} **Allow Reference Download**: Introduced option to allow API References to be downloaded publicly.

### 10 Jun

- {% badge text="New" type="success" /%} **Inline Block in Headings**: Added support for inline blocks in headings.
- {% badge text="Bug Fix" type="error" /%} **Page Selector Updating**: Page selector did not update sometimes previously when new pages are added in the same session.

### 6 Jun

- {% badge text="Bug Fix" type="error" /%} **Page Heading Slugs:** When linking between pages, headings with symbols were generating slugs incorrectly.
- {% badge text="Improvement" /%} **Page Loading Position:** When jumping to a heading after a page load, now it positions better to the heading top if the page has lots of content.

### 3 Jun

- {% badge text="Bug Fix" type="error" /%} **Code Block Saving:** Edits were not saved correctly inside code blocks.
- {% badge text="Improvement" /%} **Code Block Tabs**: Titled code blocks with no syntax highlighting would still show tab title.

### 2 Jun

- {% badge text="Bug Fix" type="error" /%} **Code Blocks Hiding:** Code blocks contents hide irregularly at some page loads.
- {% badge text="New" type="success" /%} **New Code Language**: Added YAML language.

### 1 Jun

- {% badge text="New" type="success" /%} **Code Languages**: Added Scala, Squirrel and XML. Added HTML as a language (instead of general Markup).
- {% badge text="Improvement" /%} **Streamlined Coding**: All code blocks are tiny IDEs now with syntax highlighting enabled in edit mode, respect for indentation, key bindings and smarter syntax formatting. Code block changes do not need an extra save click anymore. Syntax highlights where you edit. Pasting code from external sources leaves no extra new lines. 🎉
- {% badge text="New" type="success" /%} **Code Style**: `--code-font`  and `--code-font-size` can be modified using [Custom CSS](../customising-visuals/custom-css.md) to modify code font and code font-size all around the platform.

### 27 Mar

- {% badge text="Change" type="warning" /%} **Code Font**: Modified the font used for code to be *Roboto Mono* as it has better compatibility. Inline code also has this font rather than default font.
- {% badge text="Improvement" /%} **Font Fallback**: Added font fallback for better compatibility.
- {% badge text="Improvement" /%} **Response Schema colours**: Arrays and files show in purple font colour rather than default black.

### 26 Mar

- {% badge text="Improvement" /%} **Drag and Drop**: Blocks can be dragged from the {% icon classes="fas fa-arrows-alt" /%} icon.
- {% badge text="Improvement" /%} **Drag and Drop**: Versions, documentation and references can be dragged from the {% icon classes="fas fa-grip-vertical" /%} icon.
- {% badge text="Improvement" /%} **Quick Switcher**: Quick switcher orders pages by newer to older for faster search.

### 25 Mar

- {% badge text="Improvement" /%} **Copy blocks**: Added minimal support for copying blocks between pages or same page.
- {% badge text="Improvement" /%} **Keyboard accessibility**: More keyboard accessibility support for adding inline blocks, variable listing, page link listing and others.

### 23 May

- {% badge text="New" type="success" /%} **Keyboard Keys**: Add keyboard keys as inline blocks to content {% key key="↵" /%}
- {% badge text="Improvement" /%} **Inline Blocks**: Easier accessibility using keyboard between selections.
- {% badge text="Bug Fix" type="error" /%} **Icons Rendering**: Icons in editor mode would show invalid after refresh, but fine in live mode.

### 22 May

- {% badge text="New" type="success" /%} **Icons**: Add Font Awesome [icons](../icons.md) to content {% icon classes="fas fa-check" /%}

### 20 May

- {% badge text="Improvement" /%} **Translations**: Added ability to [translate](../customising-visuals/ui-translation.md) "Next to read" and "Last updated by \{\{author\}\} on \{\{date\}\}".

### 18 May

- {% badge text="Improvement" /%} **Security**: Increased key size for project protection for higher security.
- {% badge text="New" type="success" /%} **ZIP mime:** API References handling of ZIP mime type in example responses.
- {% badge text="New" type="success" /%} **Export API**: Projects can be exported using [API](../api-references.md#getexports-project) for select plans.

### 17 May

- {% badge text="New" type="success" /%} **Badges**: Add [Badges](../badges.md) as inline blocks to your pages.
- {% badge text="Bug Fix" type="error" /%} **Callout Text**: Callout text was unselectable in reader mode.

### 12 May

- {% badge text="Bug Fix" type="error" /%} **Font Picker**: Font picker dialog was not opening.
- {% badge text="Bug Fix" type="error" /%} **Colour Picker**: Colour picker dialog was not functional.

### 6 May

- {% badge text="New" type="success" /%} **Youtube Related Videos**: [Our youtube block](../videos.md) now defaults to having `rel=0` parameter on which shows only related videos from the same channel.
- {% badge text="Improvement" /%} **Compatibility**: Enhanced compatibility for IE9-10 and Safari 10.
- {% badge text="New" type="success" /%} **CSV Support**: Code blocks now support CSV
- {% badge text="New" type="success" /%} **Reference CSV Support**: References now show CSV responses correctly.
- {% badge text="New" type="success" /%} **Quick Switcher button:** Quick switcher button shows in the left-bottom corner.
- {% badge text="Bug Fix" type="error" /%} **Inline Code:** Inline code using toolbar was broken.

### 3 May

- {% badge text="Improvement" /%} **We are faster**: Loading DeveloperHub should be 15% faster now!

### 27 Apr

- {% badge text="New" type="success" /%} **Quick Switcher**: Find your pages faster with our [quick switcher](../quick-switcher.md) by clicking `⌘/Ctrl`  + `K`. Check the [keyboard shortcuts](../keyboard-shortcuts.md).

### 26 Apr

- {% badge text="New" type="success" /%} **Validate OpenAPI**: We started validating strictly the OpenAPI spec you upload, and return the validation errors if any in the platform.
- {% badge text="New" type="success" /%} **Page Linking - Keyboard Shortcut**: You can now move up/down with keyboard when selecting a page to link.
- {% badge text="Bug Fix" type="error" /%} **(+) not showing:** Whenever you're on an empty line, the (+) for adding blocks will show now.

### 25 Apr

- {% badge text="Bug Fix" type="error" /%} **Table of Contents**: Previously, table of contents could collapse below content when a big table is in the page between 1250px-1300px window width.

### 23 Apr

- {% badge text="New" type="success" /%} **UI Translation**: Translate the [UI text](../customising-visuals/ui-translation.md).
- {% badge text="Bug Fix" type="error" /%} **Importing tables**: Importing tables containing markdown does not show HTML tags anymore.

### 21 Apr

- {% badge text="New" type="success" /%} **Headings linking**: On linking pages, headings show in the list to link to a [specific heading](../writing-documentation/page-linking.md#changing-link-title-specifying-heading). Previously, you'd have to get the heading fragment from the URL.

### 20 Apr

- {% badge text="New" type="success" /%} **Lists in Tables**: Tables support Markdown notation for lists.

### 13 Apr

- {% badge text="New" type="success" /%} **Exporting Tables Modified**: HTML will be stripped out of any exported table. Markdown will be preserved.

### 10 Apr

- {% badge text="New" type="success" /%} **Custom Landing Page**: Craft your own [custom landing page](../landing-page/custom-landing-page.md).

### 9 Apr

- {% badge text="Change" type="warning" /%} **Important CSS Change**: Modified `.card` in our landing page CSS into `.landing-card`. Please make the needed modifications if you use this selector.

### 30 Mar

- {% badge text="New" type="success" /%} **Pascal support**: Code blocks now support Pascal.

### 29 Mar

- {% badge text="New" type="success" /%} **Titled code blocks**: Add titles to your [code blocks](../code-blocks.md) to indicate content regardless of code language.

### 28 Mar

- {% badge text="New" type="success" /%} **Show page updates**: Your readers can now check at the bottom of each page when the page was last updated and by whom. Enable this through Documentation Settings.

{% image url="https://uploads.developerhub.io/prod/02/hykd48w00eyt5cicsd37zyxlhpmcoae3ls99t0wapmix5b4un3ikvah6k8uwyq37.jpg" /%}

### 23 Feb

- {% badge text="Improvement" /%} **Better Slack notifications**: Slack notifications are grouped by documentation.
- {% badge text="New" type="success" /%} **Documentation slug**: Documentation slug can now be changed from Documentation settings.
- {% badge text="Improvement" /%} **Tables export**: When tables are now exported, they are in Markdown format rather than HTML.
- {% badge text="Bug Fix" type="error" /%} **Deletion**: Previously deleting a project, version, documentation or page could fail when there are comments.

### 13 Jan

- {% badge text="New" type="success" /%} **Disable live markdown rendering**: Disable live markdown rendering if you wish, in case you're placing too many underscores in variable names, for example.
