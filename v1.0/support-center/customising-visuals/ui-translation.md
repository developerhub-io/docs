---
type: page
title: UI Translation
listed: true
description: Change or translate the interface text readers see in your docs, by setting the section's locale or overriding text with JavaScript.
index_title: UI Translation
hidden: false
keywords: 
tags: customisation
---

If you wish to change %product% UI text that shows to your readers, which defaults to English, then you can modify it through two ways:

- Changing the Locale in the documentation section's settings.
- Modifying the [javascript](../custom-javascript.md).

## Which Text Can be Changed?

{% image url="../../../assets/reader-ui-translation-de.png" /%}

All text on the UI that we provide that shows to your reader can be translated. This includes text in landing page, search, table of contents as well as the version and section pickers.

The text that is available to be translated is detailed as such:

```javascript
{
  navbar: {
    home: 'Home',
  },
  tableOfContents: {
    title: 'On This Page'
  },
  search: {
    title: 'Search',
    singularResult: 'Showing ? search result',
    results: 'Showing ? search results',
    all: 'All',
    startTyping: 'Start typing to search...',
    searchTags: 'Search Tags',
    askAi: 'Ask AI',
    ai: {
      title: 'Search or ask a question',
      pressEnterToAsk: 'Press enter to ask',
      questionAbout: 'Can you tell me about {words}?',
      aiEnabled: 'AI enabled',
      askingAi: 'Asking AI',
      disclaimer: 'AI answers may be incorrect, incomplete or misleading. Refer to the sources.',
      answer: 'Answer'
    }
  },
  landingPage: {
    showAll: 'Show All',
    view: 'View',
  },
  documentations: 'Documentation',
  references: 'References',
  versions: 'Versions',
  page: {
    nextToRead: 'Next to read',
    relatedPages: 'Related pages',
    update: {
      lastUpdated: 'Last updated',
      by: 'by',
      on: 'on'
    },
    feedback: {
      prompt: 'Was this page helpful?',
      placeholder: 'Do you want to tell us more?',
      send: 'Send',
      skip: 'Skip',
      thankYou: 'Thank You!',
      yes: 'Yes',
      no: 'No'
    }
  },
  warnings: {
    oldVersion: 'You are viewing an older version. Click here to view the latest'
  },
  consent: {
    accept: 'Accept',
    text: 'We serve cookies on this site to analyse traffic and optimise your experience. By using the website you agree to the +Privacy Policy+.'
  },
  '404': {
    largeText: '404',
    smallText: 'It seems you are lost',
    button: 'Go back'
  }
}
```

## Translate UI Text

To specify in which language should the UI text show in:

- Open the documentation's [section settings](../project-settings/managing-documentation.md#section-settings).
- In the Display card, next to **Locale**, select the language to translate the UI text to.
- Click **Save changes** in the top menu.

Each documentation can have its own translation. On a project using [Translation](../localisation.md), the interface follows the language each reader picks instead, and this setting is not used.

At the moment, we have support for English, French, Deutsch, Spanish and Portuguese. If there is a language which you need for your documentation which we do not provide yet, then please [contact us](../contact-us.md).

## How to Customise UI Text

{% html %}
<div class="grow-border text-left">
<div class="grow-star">⭐</div>
    Available in Pro Projects
</div>
{% /html %}

By using [custom javascript](../custom-javascript.md), you can modify any or all of the default translations. For example, you can add a script to your HEAD tags to override table of contents and search results as such:

```html {% title="Javascript" %}
<script>
  window.translations.apply({
  	tableOfContents: {
      title: "Tabla de contenido"
    },
    search: {
      results: "Mostrando ? resultados de búsqueda",
      singularResult: "Mostrando 1 resultado de búsqueda"
    }
  });
</script>
```

{% callout title="Info" %}
Some translations contain variables such as `search.results` which will be replaced by the number of search results. The question mark indicates where the number will be replaced and must be kept in the translation. Likewise, `search.ai.questionAbout`, the question the search dialog's **Ask AI** row offers, must keep `{words}` where the reader's search goes.

Other translations such as `consent.text` have plus signs where a URL should be added.
{% /callout %}

### Change Translation According to Content

To change the UI text according to which version or which documentation is selected, then you can do that with [custom javascript](../custom-javascript.md). Example code that you can use:

```html {% title="Javascript" %}
<script>
	document.addEventListener('onsectionchange', function (event) {
        if (event.detail.type === 'documentation') {
            if (event.detail.slug === 'EN') {
				window.translations.tableOfContents.title = 'On This Page';
            } else if (event.detail.slug === 'DE') {
				window.translations.tableOfContents.title = 'Inhaltsverzeichnis';
            }
        }
    });
</script>
```
