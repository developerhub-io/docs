---
type: page
title: Code Theme
listed: true
description: Choose a light or dark theme for the code blocks in your docs, or style code highlighting further with Custom CSS.
index_title: Code Theme
hidden: false
keywords: 
tags: customisation
---

Natively, %product% supports a light and dark theme for code blocks. We suggest using the light code theme when using [light theme](theme.md) project wide.

## Setting Light/Dark Code Theme

To change the code theme between light and dark:

- Open Project Settings → **Customisation**.
- Choose the Code Theme.
- Click **Save changes** in the top menu.

## Advanced Code Theming

{% html %}
<div class="grow-border text-left">
<div class="grow-star">⭐</div>
    Available in Pro Projects
</div>
{% /html %}

We use CodeMirror for rendering and formatting our [code blocks](../code-blocks.md), and CodeMirror provides heaps of themes for you to choose from. The list of themes is available [here](https://codemirror.net/demo/theme.html#default).

To change the code theme, you will need to import the theme stylesheet and also provide a [setting](../project-settings/advanced-settings.md) that specifies which theme to use. This ensures that your selected theme is applied correctly within the application.

- First, find a CDN providing the stylesheet of the theme for maximum performance. [cdnjs](https://cdnjs.com/libraries/codemirror) is an example.
- Import the theme stylesheet by add such a style tag using [Custom HEAD Tags](../custom-javascript.md):

```css
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.60.0/theme/ambiance.min.css">
```

- Apply the theme settings also by adding a script to your HEAD tags:

```html
<script>
    window.settings.apply({
      code: {
        darkTheme: 'ambiance',
        lightTheme: 'xq-light'
      }
    });  
</script>
```

{% callout title="Note" %}
Changes will only show in live mode
{% /callout %}

{% callout type="success" title="Own themes" %}
You can also create your own themes and use them in the same way
{% /callout %}

You might want to change the styling of the code block tabs and copy button to match the theme you have chosen.
