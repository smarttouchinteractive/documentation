---
order: -10
---

# Developer Guide

## Theme integration

The plugin reads `post-types.json` from the active theme's root and merges it with the built-in interactive map definitions when enabled. Use [Post Types](<Post Types/index.md>) and [Fields](<Post Types/Fields/index.md>) for configuration, storage shapes, and CMS behavior.

The **Custom Code** block takes a filename without `.php` and renders `custom/<filename>.php` from the active theme. Its configured Reference is available to the included template as `$reference`; the renderer also supplies `$atts` from request data when present. Custom post field panels and interactive map lot details use separate custom template workflows; see [field layout](<Post Types/Fields/Layout.md#custom>) and [Maps](Maps.md).

Custom templates execute PHP and may affect public output. Deploy them as trusted theme code, escape output for its context, validate inputs, and test with the site's permissions and cache.

## Build assets

The source project uses npm and WordPress Scripts. Install dependencies from the repository's `package.json` in a development environment, then use:

```text
npm run build
npm run build:all
npm run start
```

`build` builds the common entry points into `common/build`; `build:all` also runs the listed individual block builds. `start` watches common entry points; individual block scripts such as `start:button` and `build:button` are in `package.json`. Deploy the relevant built assets with the PHP and block metadata. The PHP loader references `common/build` assets and registered block directories, not the source JS directly.

## Data and APIs

| Data | Storage / access |
| --- | --- |
| Plugin settings | WordPress options including JSON string `SmartTouch Settings`; several additional settings are registered for REST. |
| Custom post fields | JSON string in post meta `json`; `get_post_json()` returns raw or processed data. |
| Options page fields | JSON string in the WordPress option named by the definition's top-level key. |
| Map markers, categories, and styles | Shared WordPress settings used by Google Maps blocks. |
| Popup and InfoWindow templates | WordPress posts of types `smarttouch_popup` and `st_infowindow`. |
| Legacy Homes and Custom Content | Separate `ST ...` WordPress options. |

The plugin registers REST routes in the `smarttouch`, `smarttouch/v1`, and `smarttouch-posttypes` namespaces for functionality including popup rendering, images, related-post queries, and interactive maps. Route behavior and permissions are implementation-specific; do not assume all routes are authenticated or stable public APIs. Review the deployed implementation and apply the site's access and network controls before integrating against them.

## Troubleshooting checklist

- **Settings or editor UI missing:** check the user's capability, browser console, WordPress REST requests, and deployed build assets.
- **Form not loading:** check client/form IDs, service availability, the NexGEN script, and network errors; test actual submissions.
- **Map not loading:** check Google key restrictions and APIs or, for interactive maps, the map record, SVG groups, satellite tile requests, and JavaScript errors.
- **Popup not opening:** confirm the template is published, the action targets it, and its layout preserves the popup/close structure.
- **Images missing:** check attachment metadata, generated files, upload permissions, image support, and cache.
- **Custom post values missing:** compare the active theme's schema and saved data; review field cleanup and [tabs limitations](<Post Types/Fields/Layout.md#tabs>) before saving an entry.

When diagnosing a production issue, work from a backup or staging copy and avoid exposing credentials or customer data in logs and examples.
