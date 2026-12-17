---
type: page
title: Landing Pages
listed: true
description: Build a main landing page and custom pages with the block-based Landing Page Designer, from blocks and cards to drafts and a 404 page.
index_title: Landing Pages
hidden: false
keywords: 
tags: 
---

Help your readers find what they need the moment they arrive. Landing pages are built with a visual, block-based designer right inside %product%, so you can compose a polished entry point without writing any code.

There are two kinds of landing page:

- **Main landing page**: the page that lives at the root `/` of your docs site.
- **Custom pages**: extra pages at any path you choose (for example `/pricing` or `/start`). One custom page can also act as your [404 page](landing-page.md#404-page).

Both are designed in exactly the same way.

{% image url="../../assets/c5a764b73596445420193c9c3d50683313d56bde.png" %}
A landing page as readers see it
{% /image %}

## The Landing Page Designer

The designer shows a live preview of your page as readers will see it, with a settings panel (the inspector) on the right. You edit directly on the page.

To open the designer, do any of the following:

- In the editor's page bar, open the first menu and choose **Landing pages**. This opens the main landing page in the designer.
- Open the landing page menu next to it to switch between the main landing page and your custom pages.
- In **Settings**, under [Landing Pages](landing-page.md#managing-landing-pages), open a page's **…** menu and choose **Open in editor**.

{% image url="../../assets/73d1e6060d8b29f8dcb326d106f1610c3b1250a7.png" %}
The landing page designer
{% /image %}

Working in the designer:

- **Select a block**: click any block on the page. The inspector swaps to that block's settings.
- **Edit text**: click into a heading or text block and type. Changes are kept when you click away.
- **Reorder**: use the drag handle on a block's action column to move it up or down.
- **Duplicate or delete**: use the duplicate and delete buttons on the same action column.
- **Page settings**: click an empty area of the page, or press `Esc`, to deselect everything and show the page-level settings.

Your theme, brand colour and dark mode are inherited from your [visual settings](customising-visuals.md), so a landing page always matches the rest of your docs.

{% callout title="Who can edit" %}
Only project Publishers and Admins can edit landing pages.
{% /callout %}

## Blocks

A landing page is made of blocks stacked top to bottom. To add one, click **Add block** where you want it and pick from the library.

{% image url="../../assets/ef659032d2a45e86e6fea686657d59e04963059f.png" %}
The block library
{% /image %}

The available blocks are:

- **Hero**: a prominent header for the top of the page. Choose a variant (Centered, With media, With code, or With search) and set a title, subtitle, an optional pill label, and buttons.
- **Cards**: a grid of cards linking into your docs. The cards can be auto-generated from your content or authored by hand. See [Card Generation Strategy](landing-page.md#card-generation-strategy).
- **Changelog**: a compact "recently shipped" list pulled from one of your [changelogs](changelogs.md). It always shows the latest posts, so it stays current without re-editing the page.
- **Heading**: a section heading (H1, H2, or H3).
- **Text**: a rich-text paragraph for any prose you need.
- **Buttons**: one or more call-to-action buttons (primary, outline, or ghost styles).
- **Row**: a multi-column layout (2, 3, or 4 columns) so you can place other blocks side by side.
- **Spacer**: vertical breathing room between blocks.
- **HTML**: your own HTML and CSS, under **Advanced** in the block menu. See [HTML Block](landing-page.md#html-block).

### HTML Block

An HTML block takes your own HTML and CSS, written in the inspector's code editor. Style it with a `<style>` tag or inline styles, and start your CSS rules with a class of your own so they don't restyle the rest of the page. [Variables](variables.md) are filled in.

Scripts, `<link>` tags and event handlers such as `onclick` are removed. Add scripts and stylesheets in [Custom HEAD Tags](custom-javascript.md) instead.

To open Ask AI from your own button or link, give it `data-dh-action="ask-ai"`. It is hidden while [AI Assistant](writing-documentation/ai-search.md#enabling-ai-assistant) is off.

### Block Styling

Alongside its own options, every block shares a common set of style controls in the inspector:

- **Background**: None, Subtle, Brand, Striped, or Dark.
- **Padding**: from None to XL, controlling the vertical space the block occupies.
- **Align**: Left, Centre, or Right, for blocks where alignment applies.

## Card Generation Strategy

Cards are the most flexible block. A Cards block has a **Variant** that decides where its cards come from.

{% image url="../../assets/e39f506bf88a2fe55615e7b45f0b736849311ea7.png" %}
A Cards block and its settings
{% /image %}

### Auto

Cards are generated automatically from the structure of your project. Pick a **Source** to control how:

- **Smart Auto**: %product% chooses the best layout based on your project's structure. This is the default and a good starting point for most projects.
- **By Navigation Group**: one card per [navigation group](structuring-documentation.md).
- **By Section**: one card for each documentation or API reference in your project.
- **By Category**: one card per category inside a single documentation. Choose which documentation to draw from.
- **Hand-picked**: pin the exact sections or pages you want to feature. You can override the title and description of each.

Because auto cards are derived from your content, they update on their own as you add, rename, or reorder docs.

### Manual

Author each card yourself. A manual card carries its own title, description, link, optional eyebrow label, icon, and cover image. Use this when you want full control over what each card says and where it points, including links outside your docs.

### Chips

A compact row of label chips instead of full cards. Chips can be typed in by hand, or generated from an auto source's card titles.

### Card Display

Whatever the variant, you can fine-tune how the cards look:

- **Columns**: 2, 3, or 4 across.
- **Card style**: Stripe (a brand-coloured top bar), Flat, or Outline.
- **Pages per card**: how many child links each card lists (0 to 5).
- **Heading**: an optional label shown above the grid (for example "API References").

## Page Settings

With nothing selected (click an empty area or press `Esc`), the inspector shows settings for the whole page:

- **Page width**: Narrow, Default, or Wide.
- **Background**: Subtle, None, or Gradient.

The page's title, path and meta description are in [its settings](landing-page.md#managing-landing-pages). To open them, click **Settings** at the foot of the inspector.

## Drafts and Publishing

Your changes are saved automatically as a **draft**, which is not visible to readers. When you are happy with the page:

- Click **Publish** to make the current design live.
- Use **Save draft** to keep working without publishing.
- **Discard** a draft to roll back to the last published version.

To see the page as a reader would, click **View Landing Page** in the top bar. It opens in a new tab.

## Custom Pages

Custom pages are additional landing pages that live at a path of your choosing. They are designed with the same block-based designer as the main landing page.

To create one:

1. In the editor's page bar, open the first menu and choose **Landing pages**.
2. Open the landing page menu next to it and click **New landing page**.
3. Enter the path the page should live on, such as `pricing` (omit your project's basepath if you have one).
4. The page opens in the designer, ready to build.

## Managing Landing Pages

Every landing page is listed in **Settings**, under **Landing Pages**: the main landing page first, then your custom pages. Click **Settings** on a page's row to change everything other than its design.

From the editor, choose **Manage landing pages** {% icon classes="fas fa-cog" /%} in the landing page menu of the page bar to open the settings of the page you are on.

{% image url="../../assets/settings-landing-pages.png" %}
Landing Pages in Settings
{% /image %}

In a page's settings you can change:

- **Title** and **Description** (the meta description used by search engines).
- **Path**, for a custom page.
- **Enabled**: when it is off, readers can't open the page.
- **Use as 404 page**, for a custom page. See [404 Page](landing-page.md#404-page).
- **Use custom HTML page**: see [Custom HTML](landing-page.md#custom-html).

Click **Save changes** in the top menu when you are done.

To delete a custom page, click **Delete landing page** in the Danger zone card. This cannot be undone.

## 404 Page

A custom page can be designated as your project's 404 page. When a reader visits a URL that does not exist, they are shown this page instead.

To set one up:

1. Open the [settings](landing-page.md#managing-landing-pages) of the custom page you want to use.
2. In the Display card, turn on **Use as 404 page**.
3. Click **Save changes** in the top menu.

When a page is used as the 404 page, its own path is ignored.

{% callout title="One 404 page" %}
Only one 404 page can exist in a project.
{% /callout %}

## Custom HTML

If you would rather hand-code a page with your own HTML, CSS, and JavaScript, you can switch any landing page (the main landing page or a custom page) to a custom HTML page instead of the block-based design. See [Custom Landing Page](landing-page/custom-landing-page.md).
