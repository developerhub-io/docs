---
type: page
title: POWr Integration
listed: false
description: A Custom HEAD Tags script that adds a POWr feedback form below the content of every page.
index_title: POWr Integration
hidden: false
keywords: 
tags: 
---

Custom HEAD tag:

```html
<script src="https://www.powr.io/powr.js?platform=<<platform>>"></script>
<script>
  window.powrform = null;
	document.addEventListener('onpagechange', function (event) {
    if (window.powrform) {
    return;
    }
    var master = document.querySelector('app-documentation-content>.master');
    var form = document.createElement('DIV');
    form.classList.add('powr-feedback-form');
    form.id = '<<id>>';
    master.insertAdjacentElement('afterend', form);
    window.powrform = form;
  });
</script>
```
