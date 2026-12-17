---
type: page
title: Importing References
listed: true
description: Upload an OpenAPI 2 or 3 file in JSON or YAML to add or replace an API reference, with best practices and what to do if validation fails.
index_title: Importing References
hidden: false
keywords: 
tags: 
---

To upload a new reference or to override an existing reference, you may either do it using our [API](project-settings/api-key.md) or through the editor as such:

- In the editor's page bar, open the section menu.
- Click **New API reference**.
- Choose **Upload OpenAPI**.
- Choose a valid OpenAPI 2/3 (Swagger) JSON or YAML file.
- Wait until validation and parsing is complete.

On parsing completion, you will be notified that the reference has been created. If parsing or validation failed, an error will appear.

{% callout title="Overwrite by Name" %}
If you upload a reference with the same title, then your reference will be overwritten and updated. Your old reference will not be available anymore.
{% /callout %}

## Best Practices for API References

Ensure that every operation has a unique operation ID. Operation IDs are used in %product% for linking to endpoints.

### Validation Fail

We will notify you of detailed validation errors if any do exist. To interactively fix them, open the reference in our [API Editor](edit-references.md). The issues panel at the bottom lists every error and jumps to the offending line on click.

### Limitations

Maximum upload size allowed is 8MB.
