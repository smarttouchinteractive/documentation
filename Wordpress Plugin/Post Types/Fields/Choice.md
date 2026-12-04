---
order: 30
---

# Selections and relationships

These examples are entries inside `fields`. See [common field options](../index.md#common-field-options) for shared presentation and validation settings.

## Select

```json
{
  "status": {
    "label": "Status",
    "type": "select",
    "required": true,
    "default": "open",
    "options": [
      { "value": "open", "label": "Open" },
      { "value": "closed", "label": "Closed" }
    ]
  },
  "features": {
    "label": "Features",
    "type": "select",
    "multiple": true,
    "options": [
      { "value": "pool", "label": "Pool" },
      { "value": "park", "label": "Park" }
    ]
  }
}
```

In the CMS, choose one option or, with `multiple: true`, choose several. Single selections can normally be cleared unless `required` is true; multiple selections can be cleared. Raw data is the option's `value`, or an array of values for a multiple select. Processed post data maps each value to an object with `value` and `label`.

| Option | Meaning |
| --- | --- |
| `options` | Required array of `{ "value": string or number, "label": string }`. Values should be unique. |
| `multiple` | Boolean; default false. Use an array for a multiple `default`. |
| `required` | Passed to the selector. |
| `default` | Choice value or, for multiple selection, an array of values. Without it, the initial value is `null` or `[]`. |
| `creatable` | Boolean allowing editor-created choices. Test carefully: the current single-value creatable control has an issue restoring a custom value, and created options are not written back to the schema. |

When a saved value is not in the options, the non-creatable editor may clear it. Plan a migration before changing values.

## Related post

```json
{
  "community": {
    "label": "Community",
    "type": "related",
    "required": true,
    "query": {
      "post_type": "community",
      "post_status": "publish",
      "orderby": "title",
      "order": "ASC",
      "include": ["city"]
    }
  },
  "plans": {
    "label": "Plans",
    "type": "related",
    "multiple": true,
    "query": { "post_type": "plan" }
  }
}
```

The editor loads a searchable list of matching posts. Select one or multiple posts. Raw data is a post ID or an array of IDs; processed post data returns `{ "value": ID, "label": "Post title" }` for each ID. The queried post types should have compatible SmartTouch field definitions because the endpoint reads their post JSON.

| Option | Meaning |
| --- | --- |
| `query` | Object passed to `WP_Query`. Defaults: `post_type: "page"`, `posts_per_page: -1`, `post_status: "publish"`, `orderby: "title"`, `order: "ASC"`. Specify a post type explicitly for custom content. |
| `query.include` | Field key or array of keys appended to option labels. |
| `query.filters` | Field key or array intended for dependent filtering; the endpoint does not reliably populate these fields. Do not rely on it without testing. |
| `multiple`, `required`, `default` | Multiple IDs, required selector, or initial ID(s). Defaults to `null` or `[]`. |
| `options` | Optional array of static `{value, label}` choices prepended to queried choices. |
| `linked` | Object mapping a target post type to a top-level field key for reciprocal updates on post save. Example: `"linked": {"plan": "community"}`. This is not a nested path and does not run when saving options pages. Test with the site's data before use. |

### Parent-based URLs

The post type definition's `parent` can refer to a **single** `related` field, for example:

```json
{
  "plan": {
    "name": "Plan",
    "menu": "Plans",
    "icon": "dashicons-admin-home",
    "parent": "community",
    "fields": {
      "community": {
        "label": "Community",
        "type": "related",
        "query": { "post_type": "community" }
      }
    }
  }
}
```

The selected post supplies the parent part of the plan URL. This is not WordPress's `post_parent` relationship. Both the parent type's slug and WordPress rewrite rules affect the resulting URL; verify permalinks after changing the setup.

## Related parent value

```json
{
  "status": {
    "label": "Lot status",
    "type": "related_parent",
    "options": "status.name",
    "multiple": false
  }
}
```

This selector reads the actual WordPress parent post's raw JSON. Here, `status.name` takes the `name` from each object in the parent's `status` array. The resulting strings are both the displayed labels and saved values. `options` is a required dot-separated path resolving to an array; `multiple`, `required`, and `default` have the same selector roles as above. With `multiple`, the stored value is an array.

The parent post must already be set as WordPress `post_parent` and have the expected array. The definition-level URL `parent` option does not set it. This field is used by the built-in [interactive map lots](<../Interactive Maps.md>).
