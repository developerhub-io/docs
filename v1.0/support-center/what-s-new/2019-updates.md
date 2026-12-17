---
type: page
title: 2019 Updates
listed: true
description: Every DeveloperHub product update released in 2019, listed by date.
index_title: 2019 Updates
hidden: false
keywords: 
tags: 
---

### 15 Dec

- {% badge text="New" type="success" /%} **Comments**: Comments are available for all users. [Comments](../comments.md) provide a complete workflow in DeveloperHub, from ideation to publishing and re-iteration.
- {% badge text="New" type="success" /%} **Granular HTML IDs**: Documentation and pages have HTML IDs which you can use to set specific CSS rules.

### 9 Dec

- {% badge text="New" type="success" /%} **Comments**: We are rolling out a comments system for our beta users. Let us know if you'd like to be included in early features.
- {% badge text="New" type="success" /%} **Code Block - Django**: Added Django formatting for code blocks.
- {% badge text="Improvement" /%} **IE11 - Tables**: Added better support for viewing tables in IE11 and earlier.

### 25 Nov

- {% badge text="New" type="success" /%} **Page linking in Tables**: Tables now support [page links](../writing-documentation/page-linking.md).

### 23 Nov

- {% badge text="Bug Fix" type="error" /%} **Category dropdown**: Dropdown was hiding behind content.
- {% badge text="Bug Fix" type="error" /%} **Markup in Code block**: Code blocks with "None" set as language did not render markup correctly. Now None language actually renders everything as markup (html/xml).

### 20 Nov

- {% badge text="Bug Fix" type="error" /%} **API Badge**: API Badge for API links did not render correctly in lists.

### 12 Nov

- {% badge text="New" type="success" /%} **Callout Links**: Callout links became underlined and bold.

### 10 Nov

- {% badge text="New" type="success" /%} **Import page**: [Import just one page](../importing-documentation.md#import-a-page-into-developerhubio) at a time from DeveloperHub.io Darkdown format.
- {% badge text="New" type="success" /%} **Export page**: [Export just one page](../exporting-documentation.md#exporting-a-page) to DeveloperHub.io Darkdown format.
- {% badge text="Improvement" /%} **Table export format**: Tables are no longer exported into our plugin format. Instead, they are exported as markdown tables.
- {% badge text="Bug Fix" type="error" /%} **Multiple uploads**: On uploading a file with same name, we no longer cancel the upload.

### 30 Oct

- {% badge text="New" type="success" /%} **Detailed internal link selector**: Internal link selector now shows slugs for pages as well.
- {% badge text="Improvement" /%} **Delete modals**: On deleting a project, version, documentation or reference, the title will be shown when confirming deletion.
- {% badge text="New" type="error" /%} **Tables**: On modifying table contents, you will be prompted to save changes.

### 15 Oct

- {% badge text="Bug Fix" type="error" /%} **API References**: Fixes to failing to render some API References. If no scopes exist, then the table does not show anymore.
- {% badge text="Bug Fix" type="error" /%} **Code Block**: Enforced only tokenising supported languages, setting to `None` otherwise.

### 11 Oct

- {% badge text="Bug Fix" type="error" /%} **Version Cloning**: Fixed a bug where versions couldn't be cloned due to historic invalid page slugs.

### 9 Oct

- {% badge text="Bug Fix" type="error" /%} **Copy**: Copy button on code blocks now copies the right content when multiple code blocks exist.

### 30 Sep

- {% badge text="Bug Fix" type="error" /%} **API References**: Indentation and required field fix.

### 17 Sep

- {% badge text="New" type="success" /%} **Tag order - References**: Tags in API References now keep their order as in the swagger file.

### 16 Sep

- {% badge text="New" type="success" /%} **Index - New:** Clicking on New in the index allows adding multiple index types.
- {% badge text="Bug Fix" type="error" /%} **Edge headings**: Headings on Microsoft Edge had extra characters.

### 25 Aug

- {% badge text="New" type="success" /%} **Duplicate blocks**: Duplicate page blocks by clicking on the duplicate icon at the top-right corner of any block.

### 21 Aug

- {% badge text="New" type="success" /%} **Change Page Slug**: Page slugs no more change with the title changes and they can be [changed manually](../structuring-documentation/managing-pages.md#editing-page-slug).

### 19 Aug

- {% badge text="New" type="success" /%} **Unpublish**: Pages can now be [unpublished](../writing-documentation/unlisting-old.md).
- {% badge text="Bug Fix" type="error" /%} **Faster Page Link Selector**: On typing `@` , the list is always up-to-date.

### 12 Aug

- {% badge text="Bug Fix" type="error" /%} **Export**: Page titles containing a slash were failing an export.

### 7 Aug

- {% badge text="Bug Fix" type="error" /%} **Placeholders**: On heavy pages, placeholders used to show in wrong places in the editor.

### 30 Jul

- {% badge text="New" type="success" /%} **Switch to created block**: On creating a new block, such as a code block, then focus switches directly so you can edit the contents without using your mouse.
- {% badge text="New" type="success" /%} **Cookie consent**: Cookie consent now will only show if you specify a privacy policy URL.
- {% badge text="New" type="success" /%} **List Indentation**: All lines in a list have now the same indentation.

### 28 Jul

- {% badge text="New" type="success" /%} **Image size warning**: On your images, we'll show you a warning if the file size is too big.
- {% badge text="New" type="success" /%} **Project loader**: We entertain you with a project loader rather than loading components - Only for editor.

### 21 Jul

- {% badge text="New" type="success" /%} **Code generation**: API References support [code generation](../api-references/code-generation.md) in bash, node.js and python.

### 20 Jul

- {% badge text="Bug Fix" type="error" /%} **Search**: Search did not update after unpublishing and publishing again.
- {% badge text="Bug Fix" type="error" /%} **Logout**: Users were unable to log out sometimes.
- {% badge text="Bug Fix" type="error" /%} **Search contents**: Automatic page linking had internal syntax in search.
- {% badge text="Bug Fix" type="error" /%} **Outdenting lists**: Outdenting and indenting lists using tab is now disabled.
- {% badge text="Bug Fix" type="error" /%} **Multi-line list items**: Use of Shift+Enter is now disabled in lists.

### 15 Jul

- {% badge text="New" type="success" /%} **New project selector**: Redesigned project selector.
- {% badge text="New" type="success" /%} **Less footer space**: Removed extra footer space if you don't have a custom project footer.

### 14 Jul

- {% badge text="New" type="success" /%} **Broken links**: Broken links alert shows on the page under title.
- {% badge text="New" type="success" /%} **Draft export**: Draft and published content is available in an export.
- {% badge text="New" type="success" /%} **Draft clone**: Cloning copies draft pages as well.

### 11 Jul

- {% badge text="New" type="success" /%} **Page linking in Blocks**: Callouts and Images support page linking in their text/caption. On cloning/exporting/importing, the link will be moved to the new version.

### 4 Jul

- {% badge text="New" type="success" /%} **Rich-text Callouts**: Callouts support bold, italic, inline code and links in their contents.

### 30 Jun

- {% badge text="New" type="success" /%} **SVG images**: SVG images are supported.

### 29 Jun

- {% badge text="New" type="success" /%} **External hooks**: For custom JS, you can [listen](../custom-javascript.md#external-hooks) to page or section changes.

### 26 Jun

- {% badge text="New" type="success" /%} **Image captions**: Images can have captions.
- {% badge text="New" type="success" /%} **Tidier table of contents**: Table of contents behaves better with long headings.
- {% badge text="New" type="success" /%} **Bolder navigation links**: Navigations links have a bolder font.
- {% badge text="New" type="success" /%} **Global keyboard shortcuts**: Save and publish [keyboard shortcuts](../keyboard-shortcuts.md) work outside of editor focus.

### 23 Jun

- {% badge text="New" type="success" /%} **Navigation links - Same tab**: The top bar navigation links can now be [configured](../customising-visuals.md#adding-links) to open in the same tab or new tab.

### 21 Jun

- {% badge text="Bug Fix" type="error" /%} **Editor formatting**: Editor now handles multiple formatting (bolding/italicising) better and whitespaces.
- {% badge text="New" type="success" /%} **Better exports**: Exports now have better name handling when there are duplicate versions/docs.

### 20 Jun

- {% badge text="Improvement" /%} **SEO enhancement**: Every page now links to the canonical page.
- {% badge text="New" type="success" /%} **Page last updated**: Last updated shows months if possible.
- {% badge text="New" type="success" /%} **Favicon upload**: Favicon upload now allows `.ico` files.

### 16 Jun

- {% badge text="New" type="success" /%} **Update billing details**: Customers can now update billing details when changing plan.
- {% badge text="New" type="success" /%} **Tab in code**: You can press the Tab key in code blocks to indent.
- {% badge text="New" type="success" /%} **Underscore to italicise**: You can use underscore to `_italicise_`.
- {% badge text="Bug Fix" type="error" /%} **Editor formatting**: Editor now handles multiple formatting (bolding/italicising) better and whitespaces.

### 9 Jun

- {% badge text="New" type="success" /%} **Draft mode**: Edit your pages whenever you wish, and [publish](../writing-documentation/draft-mode.md) at the right time.
- {% badge text="New" type="success" /%} **Unlisted pages**: On creating a new page, the page will be unlisted until published.
- {% badge text="New" type="success" /%} **Bolder title**: Titles are now bolder than before at `font-weight: 600`.
- {% badge text="Improvement" /%} **Animation**: Our editor is now smoother with new animation in documentation editor and index.
- {% badge text="New" type="success" /%} **Keyboard shortcuts**: New [keyboard shortcuts](../keyboard-shortcuts.md) for saving and publishing.
- {% badge text="New" type="success" /%} **Editor speed improvement**: Editor is now 72x faster! We're not kidding. Butter-smooth editing is our top-most priority.

### 30 May

- {% badge text="New" type="success" /%} **Landing Page Navigation**: Landing page navigation bar now fits your third or fourth navigation links if they are set automatically.

### 23 May

- {% badge text="New" type="success" /%} **Warning for unreachable versions and sections**: If a section or a page is unreachable because it has the same slug as another section, you would be warned automatically.

### 22 May

- {% badge text="New" type="success" /%} **Warning for unreachable pages**: If a page is unreachable because it has the same slug as another in the documentation, you would be warned automatically.

### 14 May

- {% badge text="New" type="success" /%} **Settings in import/export**: Our exports now contain a `settings.json` file for each documentation which contains all its settings. Imports having `settings.json` file will apply the settings.
- {% badge text="New" type="success" /%} **Cleaner copy/paste**: Copying from a website into DeveloperHub.io is now cleaner and leads to less errors.

### 10 May

- {% badge text="New" type="success" /%} **Documentation description**: Added ability to add meta description for documentation for search engines.
- {% badge text="New" type="success" /%} **Enhanced SEO**: SEO sitemaps have now an enhanced structure.

### 6 May

- {% badge text="New" type="success" /%} **Documentation URL Strategy**: [Shorter links](../previewing-documentation.md#url-strategy) to documentation, such as `https://docs.developerhub.io/support-center` are available.

### 5 May

- {% badge text="New" type="success" /%} **Sitemap**: Sitemap is now available for better SEO.

### 25 Apr

- {% badge text="New" type="success" /%} **Larger H2**: Heading 2 is now a bit larger than before.

### 23 Apr

- {% badge text="New" type="success" /%} **Objective-C added**: Code blocks now support Objective-C.
- {% badge text="New" type="success" /%} **API Badge**: Links to API References now show an API Badge.

### 21 Apr

- {% badge text="New" type="success" /%} **Inline code appearance**: Inline code now has a background, and no longer has the pink colour. Such as: `code`.
- {% badge text="New" type="success" /%} **Markdown in Table**: Markdown formatting can now be used in table fields.
- {% badge text="New" type="success" /%} **Bug fix**: Typing `@` at start of sentence shows the selector correctly with search enabled.
- {% badge text="New" type="success" /%} **Bug fix**: Some paid plan users were unable to create API keys.

### 16 Apr

- {% badge text="New" type="success" /%} **Slack Integration**: Teams can now be notified of all changes on the developer hub through a [Slack](../integrations/slack.md) integration.

### 8 Apr

- {% badge text="New" type="success" /%} **Wide Layout Threshold**: Wide layout now shows at 1240px, and the table of contents has a slightly smaller width.
- {% badge text="New" type="success" /%} **404 Page**: Updated the 404 page.

### 7 Apr

- {% badge text="New" type="success" /%} **Allow fragment without title**: Page links now allow fragment without setting the title. Note: This breaks importing older DeveloperHub.io exports.
- {% badge text="New" type="success" /%} **Jump in page**: Headings are now clickable. The link icon is removed.

### 6 Apr

- {% badge text="New" type="success" /%} **Swift Support**: Adde Swift language support.

### 3 Apr

- {% badge text="New" type="success" /%} **List Broken Links**: New list of the [broken links](../writing-documentation/page-linking.md#listing-broken-links) in Page information in the sidebar.
- {% badge text="Improvement" /%} **References**: Tooltips for response status codes show in the right place.
- {% badge text="Improvement" /%} **References**: Normalised the width of different columns to make more space for description and to align data.
- {% badge text="Improvement" /%} **References**: Normalised paddings between headings for better navigation experience between operations.
- {% badge text="New" type="success" /%} **Wide References**: References now take 100% of width.

### 1 Apr

- {% badge text="New" type="success" /%} **Landing Page - Font**: Custom font applies to Landing Page.
- {% badge text="New" type="success" /%} **Prevent Accidental Switch**: Confirmation on leaving an un-saved page to another section/landing page.

### 31 Mar

- {% badge text="New" type="success" /%} **Landing Page**: Help your readers get started with an auto-generated [landing page](../landing-page.md) containing all your resources.
- {% badge text="New" type="success" /%} **Back history**: In live mode, your browsing history is remembered and you can use the browser back button.
- {% badge text="New" type="success" /%} **Move page**: Pages can now be [moved](../structuring-documentation/managing-pages.md#moving-page-to-another-documentation) between documentations.
- {% badge text="New" type="success" /%} **Contrast Warning**: Automatic warning if link colour is not contrasting enough.

### 29 Mar

- {% badge text="New" type="success" /%} **Full Width - Images**: Images can now be set to full width.
- {% badge text="Improvement" /%} **API References Tables**: Words do not break anymore in tables. Tables with very long words are made scrollable.
- {% badge text="Improvement" /%} **Dropdown colours**: Better contrast ratio for dropdown colours on hovering and clicking. This affects the version and section pickers, specially when the header is white.

### 26 Mar

- {% badge text="New" type="success" /%} **Enhancement - Tables**: Words do not break anymore in tables. Tables with very long words are made scrollable.
- {% badge text="New" type="success" /%} **Enhancement - Layout**: On resizing to small window width, sidebar is hidden and documentation takes complete space.
- {% badge text="New" type="success" /%} **URL strategy**: If a version is the latest and is specified in the URL, then the version is kept. See [URL Strategy](../previewing-documentation.md#url-strategy).

### 22 Mar

- {% badge text="Bug Fix" type="error" /%} **Version changing**: On changing versions from the picker, page would not load according to the correct documentation.

### 21 Mar

- {% badge text="New" type="success" /%} **API Key**: Integration with CI/CD to upload references is now available through [API Key](../project-settings/api-key.md).
- {% badge text="New" type="success" /%} **List versions API**: API to list versions is available.

### 19 Mar

- {% badge text="New" type="success" /%} **Sidebar**: Our sidebar now expands on hover, and shows a hierarchy of the project.
- {% badge text="New" type="success" /%} **Scroll to top**: Automatic scroll to the top on changing pages is now implemented by default.

### 18 Mar

- {% badge text="New" type="success" /%} **Mobile index collapsed**: Index in mobile layout is now collapsed by default.

### 12 Mar

- {% badge text="Bug Fix" type="error" /%} **Google Analytics**: Google analytics did not track the first page view.
- {% badge text="New" type="success" /%} **Sticky index**: Index can be configured to be scrollable.

### 10 Mar

- {% badge text="New" type="success" /%} **Javascript in Head**: [Custom scripts](../custom-javascript.md) can be added to HEAD tag.
- {% badge text="Improvement" /%} **Edge support**: Faster reader experience for Edge users.
- {% badge text="New" type="success" /%} **Hide loading bar**: Top loading bar does not show anymore for slow connections in reader mode.

### 8 Mar

- {% badge text="New" type="success" /%} **Powershell**: Added Powershell to code block languages.
- {% badge text="New" type="success" /%} **Remember last language**: We now apply automatically the last code block language for you convenience.

### 2 Mar

- {% badge text="New" type="success" /%} **IE9+ Support**: Announcing limited support for IE9/10/11 reader experience.
- {% badge text="New" type="success" /%} **Google Sign on**: New and existing customers can sign in using Google now.

### 24 Feb

- {% badge text="New" type="success" /%} **Scrollbar behaviour**: All scrollbars are now overlaid beautifully on all browsers.
- {% badge text="New" type="success" /%} **Group history**: Page history is now grouped by dates.

### 23 Feb

- {% badge text="Bug Fix" type="error" /%} **Formatting**: Extra styled spaces before and after words no longer show markdown syntax.

### 14 Feb

- {% badge text="New" type="success" /%} **Page History:** [Go back](../page-history.md) to previous states of your pages at any time.
- {% badge text="New" type="success" /%} **More languages**: Code blocks now support Ruby, Rust, C++, VB, VB.NET, Sass, Scss, Dart, React JSX and Markdown.
- {% badge text="New" type="success" /%} **Code language selector**: Code language selector has been redesigned for easier use.
- {% badge text="New" type="success" /%} **SEO improvement**: Robots cannot see the login page of private documentations anymore.

### 6 Feb

- {% badge text="New" type="success" /%} **Print friendly**: Our documentation pages are now [optimised](../previewing-documentation.md#print-optimised) for printing.

### 5 Feb

- {% badge text="New" type="success" /%} **Custom Footer**: Support for project [Custom Footer](../customising-visuals/custom-footer.md) in HTML.
- {% badge text="Bug Fix" type="error" /%} **Table of Contents**: Removed the scrollbar from the table of contents.

### 4 Feb

- {% badge text="New" type="success" /%} **Lightweight custom HTML**: Custom HTML does not render an iframe anymore if it is not needed.
- {% badge text="New" type="success" /%} **Custom CSS**: Support for global custom CSS.

### 3 Feb

- {% badge text="New" type="success" /%} **Exporting Documentation:** Entire project can be [exported](../exporting-documentation.md) with no loss of information.
- {% badge text="New" type="success" /%} **Importing DeveloperHub.io Export:** Entire project can be [imported](../importing-documentation.md) from DeveloperHub.io export with no loss of information.
- {% badge text="New" type="success" /%} **Disabled auto linking**: The editor does not auto-link URLs anymore.

### 29 Jan

- {% badge text="New" type="success" /%} **Link Sharing**: A [secure link](../private-docs.md#link-sharing) can be shared for password protected projects.

### 27 Jan

- {% badge text="New" type="success" /%} **Four Navigation Links**: Wide layouts can have up to four navigation links.

### 26 Jan

- {% badge text="New" type="success" /%} **Wide Layout**: A wide layout is available for documentation.

### 22 Jan

- {% badge text="New" type="success" /%} **Footer**: Documentation pages can have a unified footer.

### 16 Jan

- {% badge text="New" type="success" /%} **External Links**: [External Links](../structuring-documentation/external-links.md) can be added to the sidebar.
- {% badge text="Improvement" /%} **Import fail reporting**: Enhanced the error reporting when a bad import occurs.
- {% badge text="Bug Fix" type="error" /%} **Index fail**: Prevented unlikely failures in documentation index structure.

### 14 Jan

- {% badge text="New" type="success" /%} **Categories:** [Categories](../structuring-documentation/categories.md) can be added to the sidebar.

{% image url="https://uploads.developerhub.io/prod/02/kluahfqld13l9k86w6ktcc1cfsh0lwjeyalge83x8wppsnvoul5c22wjishmuulz.png" /%}

- {% badge text="Bug Fix" type="error" /%} **Markdown formatting**: Fixes to text styling using markdown in the editor.

### 8 Jan

- {% badge text="New" type="success" /%} **Shorter Links**: Default version does not show its slug in the page link anymore. Read more in [Ordering Versions](../project-settings/managing-versions.md#ordering-versions).
- {% badge text="New" type="success" /%} **Default badges**: Versions and sections now show a default badge to indicate what loads by default.

{% image url="https://uploads.developerhub.io/prod/02/gktfwtnzj2ajogdggfrzjux1m00tj507tq988nl61uve61ehxwcp5xsn88nvf0y5.png" /%}

### 7 Jan

- {% badge text="New" type="success" /%} **Ordering versions and sections**: Versions and sections (documentations and references) can be re-ordered now to reflect their order in the picker, and which documentation loads first.
