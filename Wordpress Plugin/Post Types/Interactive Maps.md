---
order: 70
---

# Built-in interactive map post types

When interactive maps are enabled, SmartTouch merges its built-in definitions with the theme's `post-types.json`. Theme definitions can override values in those defaults. The separate `sitefields` option can replace an entire top-level definition afterward.

## `stim_maps`: Interactive Maps

This is the visible **Interactive Maps** menu. Each Map entry has the following built-in configuration:

| Field | Type | CMS use and saved structure |
| --- | --- | --- |
| `settings` | `group`, `parent: false` | Collapsible, initially collapsed section. Its children are saved at the map's top level rather than inside `settings`. |
| `note` | Informational | Reminds editors that base and vector maps need matching dimensions and alignment. |
| `basemap` | `image` | Select the visual JPG, PNG, or WebP map artwork. |
| `vectormap` | `image` | Select the SVG vector map. |
| `placement` | `group` | `north`, `east`, `south`, and `west` number fields, saved inside `placement`. Coordinate paste conversion is enabled. |
| `rotate` | `number` | Map rotation in degrees. |
| `status` | `repeat` | Each item has `name`, boolean `details`, and colors `color`, `color_hover`, `border`, `border_hover`, `number`, and `number_hover`. These control lot status presentation. |
| `managelots` | `custom` | The Manage Lots panel loads when `vectormap` is present and refreshes when it changes. |

In the CMS, add an Interactive Map, expand Settings, choose matching base and vector files, enter placement coordinates, configure status rows, and publish/save the map. Use the Manage Lots panel to manage the map's lots. Renaming a status does not automatically update existing lots; update affected lots individually.

## `stim_lots`: Lots

`stim_lots` is a hidden-menu post type managed through the map workflow. Its built-in `status` field is `related_parent` with `options: "status.name"`. It reads status names from the actual WordPress parent map's saved `status` repeater, then stores the selected name on the lot.

The `related_parent` field relies on WordPress `post_parent`; it is not controlled by the URL `parent` option. Map and lot behavior also depends on the map assets and templates, not only the schema. Hiding the menu does not make the post type private.
