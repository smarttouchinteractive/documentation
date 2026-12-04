# Post types and custom fields

SmartTouch uses a theme-level `post-types.json` file to define custom post types, their WordPress editing screens, and options pages. A **post type** represents a collection of entries, such as communities; a **field type** controls how one piece of information is edited, such as an image or a selection.

## Start here

1. [Define a post type or options page](Configuration.md): complete JSON outlines and every top-level option.
2. [Use post types in WordPress](CMS.md): create, edit, filter, and publish entries, and retrieve values in a theme.
3. Choose [field types](Fields/index.md):
   - [Text, numbers, dates, and simple values](Fields/Basic.md)
   - [Images, files, video, links, and addresses](Fields/Media.md)
   - [Selections and relationships](Fields/Choice.md)
   - [Groups, tabs, repeaters, and custom panels](Fields/Layout.md)
4. [Understand the built-in interactive map post types](<Interactive Maps.md>).

## How the file works

Create `post-types.json` at the root of the **active theme**, not the plugin. Each top-level key is the machine name for one post type or options page. Each definition contains `name`, `menu`, and a `fields` object. Field keys identify the stored values and must be unique within their containing object.

```json
{
  "community": {
    "name": "Community",
    "menu": "Communities",
    "icon": "dashicons-admin-home",
    "fields": {
      "city": {
        "label": "City",
        "type": "text",
        "help": "Enter the community's city."
      }
    }
  }
}
```

In WordPress, **Communities** becomes a menu with a list of entries. A Community entry has a title and a City field. The `community` and `city` keys are identifiers for code and saved data; changing them later is not a data migration.

Keys accepted by the supplied schema use lowercase letters, digits, and underscores. Use short, unique post type keys; WordPress limits registered post type names to 20 characters. The schema file, `post-types.schema.json`, is distributed separately from this documentation. To get editor completion, add `"$schema"` at the root of your JSON with the actual URL or path where that schema is hosted. The schema checks configuration, not editor-entered content; WordPress does not automatically validate this file against it.

SmartTouch merges the bundled interactive map definitions into theme definitions unless interactive maps are hidden. The saved `sitefields` option is merged afterward and can replace a definition with the same top-level key.

## Common field options

All field examples in the field guides are entries inside a definition's `fields` object. All fields require `label` in the schema. `type` may be omitted for an informational label and help text with no input.

| Option | Value and behavior |
| --- | --- |
| `label` | String shown above or next to the control. |
| `type` | Field type from the guides. |
| `help` | String shown with the label. |
| `sub` | String below the control. |
| `span` | Integer 1–12; the field width in a 12-column grid. Default: 12. |
| `icon` | Dashicon string, an SVG object `{ "view": "...", "path": "..." }`, or `false` to hide the usual field icon. |
| `default` | Initial value for supported fields when no value exists. Its shape must match the field; changing it does not overwrite existing data. |
| `required` | Boolean passed to supported inputs/selectors. It is not universal server-side validation. |
| `placeholder` | Placeholder for simple inputs and textarea. |
| `pattern` | HTML pattern for simple inputs and the video URL input. Browser support depends on input type. |
| `conditions` | Object of root data paths and values. All conditions must match to show the field. Boolean values test truthiness; empty arrays and objects are false. Other values use loose equality. Hidden field values are retained. |
| `class` | Extra CSS class on the field. On simple inputs, `dmstodd` enables coordinate paste conversion. |
| `boxed`, `seamless` | Boolean presentation options; `boxed` wraps the input and `seamless` applies seamless styling. |

For example, the following field is shown only when the root `featured` value is truthy:

```json
{
  "featured": { "label": "Featured", "type": "boolean" },
  "headline": {
    "label": "Featured headline",
    "type": "text",
    "span": 6,
    "conditions": { "featured": true }
  }
}
```

The editor cleans saved data against the current field definitions when it opens. Plan and test migrations before renaming or removing fields, especially nested fields. The current [tabs cleanup](Fields/Layout.md#tabs) can remove values from other tabs; use groups instead.
