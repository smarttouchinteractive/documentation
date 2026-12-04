---
order: 100
---

# Define post types and options pages

Place the following JSON structure in the active theme's `post-types.json`. Replace the schema URL with the actual URL or path to your copy of `post-types.schema.json`; alternatively omit `$schema`.

## Custom post type

```json
{
  "$schema": "https://example.com/post-types.schema.json",
  "community": {
    "name": "Community",
    "menu": "Communities",
    "icon": "dashicons-admin-home",
    "position": 21,
    "slug": "communities",
    "revisions": true,
    "columns": ["city", "status", ["Price", "pricing.min"]],
    "filters": ["city", ["Status", "status"]],
    "sortable": ["city"],
    "fields": {
      "city": {
        "label": "City",
        "type": "text",
        "required": true,
        "span": 6
      },
      "status": {
        "label": "Status",
        "type": "select",
        "span": 6,
        "options": [
          { "value": "open", "label": "Open" },
          { "value": "closed", "label": "Closed" }
        ]
      },
      "pricing": {
        "label": "Pricing",
        "type": "group",
        "fields": {
          "min": { "label": "Minimum", "type": "number", "format": "usd" },
          "max": { "label": "Maximum", "type": "number", "format": "usd" }
        }
      }
    }
  }
}
```

`community` is the WordPress post type name; `Communities` is its menu label. The City and Status inputs share a row, Pricing is a nested object, and the list screen gets columns and filters. `slug` enables public post URLs; it does not create a theme template or automatically display the field values.

## Options page

Add a second definition alongside `community` (not inside it):

```json
{
  "site_options": {
    "name": "Site Options",
    "menu": "Site Options",
    "options": true,
    "icon": "dashicons-admin-generic",
    "position": 22,
    "fields": {
      "phone": { "label": "Phone", "type": "tel" },
      "logo": { "label": "Logo", "type": "image" }
    }
  }
}
```

The top-level key is also the WordPress option name. Users with `manage_options` see a Site Options menu and a single **Save** form instead of a list of posts. Read its saved JSON with `json_decode(get_option('site_options'))`. An options page is not a post type and has no post URLs, list columns, or post revisions.

## Definition options

| Option | Type | Meaning |
| --- | --- | --- |
| `name` | String, required | Singular label, e.g. `Community`. Used in editor labels. |
| `menu` | String, required | Admin menu and collection label, e.g. `Communities`. |
| `fields` | Object, required | Field keys mapped to field definitions; see the [field guides](index.md#start-here). |
| `options` | Boolean or object | A truthy value creates an options page rather than a post type. Use `true`; object contents are not consumed. |
| `icon` | String, SVG object, or `false` | For a post type use a Dashicon string or `{ "view": "0 0 24 24", "path": "..." }`. For an options page use a WordPress menu icon string. The schema accepts `false`, but the post type registration path treats non-strings as SVG objects, so do not rely on `false` there. |
| `position` | Integer | Menu position, default `21`. |
| `slug` | String | Enables publicly queryable post URLs and sets the rewrite slug, with leading/trailing slashes removed. It does not create an archive or template. |
| `parent` | String | Top-level single `related` field key used to build URLs under the selected post. Separate from WordPress `post_parent`; see [relationships](Fields/Choice.md#parent-based-urls). |
| `has_archive` | Boolean | Sets WordPress's archive flag. A working public archive depends on permalink settings and theme templates. |
| `hidden` | Boolean | Hides the post type's menu, not the underlying content or access. |
| `revisions` | Boolean | Adds WordPress revision support. |
| `rest` | Boolean | When true, skips registration of the definition. It does **not** mean “enable REST”; registered types already set `show_in_rest`. Use this only when another component registers the post type. |
| `columns` | Array | Adds list columns: a top-level field key or `["Heading", "nested.path"]`. A string can use a `field_` prefix. A path ending in `.min` also prints sibling `.max` when present. |
| `filters` | Array | Dropdown filters for top-level fields, as `"field_key"` or `["Heading", "field_key"]`. Multiple-value fields use JSON array matching. |
| `sortable` | Array or boolean | Prefer an array of top-level field keys. It registers sortable headers and, when configured, enables the type in Simple Custom Post Order. The schema allows booleans for compatibility, but `true` is not a column list and the hook iterates it. A sortable header does not by itself implement JSON-value sorting. |

Column rendering is implemented for text, email, phone, URL, textarea, richtext, boolean, number, color, image, gallery, select, and related fields; not every field type has a list renderer. A path column displays its raw value, not type-specific formatting. Filters operate on top-level fields; use defined fields rather than nested paths.

## Permalinks and schema changes

After changing public URL configuration, refresh WordPress permalink settings if needed and verify the resulting URLs. URL and archive behavior also depend on the theme. Back up content and plan a data migration before renaming post type or field keys; opening an editor can remove values not present in the current field schema. Defaults are initial values, not migrations.
