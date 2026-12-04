---
order: 20
---

# Groups, tabs, repeaters, and custom panels

The objects shown below are entries in `fields`; nested `fields` use the same schema and [common options](../index.md#common-field-options). The structure of these fields also changes the shape of the saved JSON.

## Group

```json
{
  "pricing": {
    "label": "Pricing",
    "type": "group",
    "collapsible": true,
    "collapsed": false,
    "fields": {
      "min": { "label": "Minimum", "type": "number", "format": "usd", "span": 6 },
      "max": { "label": "Maximum", "type": "number", "format": "usd", "span": 6 }
    }
  }
}
```

The CMS displays a section containing both fields; if `collapsible` is true, the label toggles it. `collapsed: true` starts it closed. By default the saved data is nested, e.g. `{"pricing":{"min":"200000","max":"300000"}}`. `fields` is required; `default`, if provided, should be an object.

Set `parent: false` on a top-level group to display it without adding a containing key: its children are stored at the root. PHP flattens such groups into the editor cleanup schema. Avoid duplicate child keys when flattening. Nested flattened groups are not reliably handled by cleanup, and processed post data does not traverse a group that has no stored group object. `seamless` is a shared presentation option.

## Tabs

```json
{
  "details": {
    "label": "Details",
    "type": "tabs",
    "tabs": [
      {
        "label": "General",
        "fields": { "headline": { "label": "Headline", "type": "text" } }
      },
      {
        "label": "Contact",
        "fields": { "phone": { "label": "Phone", "type": "tel" } }
      }
    ]
  }
}
```

The editor shows a tab for each entry. `tabs` is required and must contain at least one `{label, fields}` object. By default all tab child values share the `details` object, for example `{"details":{"headline":"Welcome","phone":"555-0100"}}`; use distinct keys across tabs. `default`, if used, should be an object.

**Current limitation:** on opening an existing entry, editor cleanup processes each tab against the same object in turn and can remove values belonging to other tabs. Saving can persist that data loss. Avoid using tabs with fields in multiple tabs until this is fixed; use groups instead. Avoid `parent: false` on tabs as well: PHP's cleanup schema flattens groups, not tabs. Processed `get_post_json` values do not recurse through tab definitions.

## Repeat

```json
{
  "contacts": {
    "label": "Contacts",
    "type": "repeat",
    "single": "Contact",
    "layout": "grid",
    "gridspan": 4,
    "fields": {
      "name": { "label": "Name", "type": "text" },
      "email": { "label": "Email", "type": "email" }
    }
  }
}
```

Editors choose **Add Contact**, fill in each item, and use the item controls to reorder, copy, or delete it. `fields` is required. `single` is the label after “Add”. `layout` is `list` or `grid`; grid items use `gridspan` 2–6 on a 12-column grid, default 4. `default`, if supplied, should be an array of objects.

Raw data is an array, for example:

```json
{
  "contacts": [
    { "__uuid": "example123", "name": "Pat", "email": "pat@example.com" }
  ]
}
```

The editor assigns `__uuid` for item ordering. Treat it as editor-managed metadata, not content.

## Custom

```json
{
  "dashboard": {
    "label": "Dashboard",
    "type": "custom",
    "help": "Tools for this entry.",
    "updateon": ["status"]
  }
}
```

For a field key `dashboard`, the plugin looks for `custom/dashboard.php` in the active theme, falling back to the plugin's `custom` directory. The template receives `$postid` and `$postdata` and returns HTML to the editor; scripts in that HTML are executed. `updateon` is an array of root data keys: the panel loads and refreshes when their values change. Without `updateon`, the current editor does not initiate the request.

Custom panels are intended for post editors; options pages do not initialize `postid`. Their implementation is site-specific, so verify permissions, output, and behavior before deployment.
