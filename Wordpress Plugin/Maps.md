---
order: 60
---

# Maps

SmartTouch includes two different map workflows. Google Maps is a general marker-based block; Interactive Maps manages lot shapes and statuses using a map post and SVG.

## Google Maps block

1. Set a Google Cloud API key in **SmartTouch > Settings > General Settings**, with the required Google APIs, billing, and restrictions configured.
2. Add a **Google Maps** block in the block editor.
3. Use its controls to set map position, zoom, ratio, map type, controls, and styling. Configure categories and markers as needed.
4. Optionally select an InfoWindow template for marker content; see [Popups and Templates](<Popups and Templates.md>).
5. Preview and publish, then test marker interaction and the map on different screen sizes.

The block supports marker/category visibility, overlays, map style presets, clustering and map UI options. Marker, category, and style data are stored in shared WordPress settings, so changes can affect other maps using them. Map rendering relies on Google services and an authorized key. API restrictions and browser/network errors can prevent loading.

## Interactive lot maps

1. Enable interactive maps in SmartTouch Settings and create an entry under **Interactive Maps**.
2. In Settings, select matching base artwork and an SVG vector map. Enter north/east/south/west placement coordinates, configure optional rotation, and define status rows.
3. Save the map. The plugin examines SVG shapes in a group named `Lots`; named shapes use `data-name` to associate lots. It creates or reuses lot posts and writes identifiers/status attributes into the SVG file. A `Lot Numbers` group can associate matching names.
4. Use **Manage Lots** to open lots and select their statuses. Save updates and refresh the panel if needed.
5. Add an **Interactive Map** block to a page, choose the map, adjust ratio and overlay, and publish. Test lot clicks and status styling.

The base and vector art must share dimensions and alignment. Keep backups of source SVG files because the plugin writes attributes into the uploaded vector file. Renaming a status does not update existing lot values automatically. The block's optional **Details Source Code** names a PHP file in the theme's `custom` directory without `.php`; otherwise the plugin uses its default lot details template.

For the built-in post and field definitions, see [Interactive Maps post types](<Post Types/Interactive Maps.md>). The map also depends on Leaflet and SmartTouch-hosted satellite tiles; test network access and site-specific templates.
