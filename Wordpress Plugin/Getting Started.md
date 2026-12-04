---
order: 100
---

# Getting Started

## Requirements and installation

- The plugin declares WordPress **6.0 or later** and PHP **8.0 or later**.
- Install the release package through **Plugins > Add New > Upload Plugin**, or deploy the plugin directory to `wp-content/plugins/smarttouch`, then activate it.
- Use a compatible active theme. Custom post type definitions and custom PHP blocks are read from the active theme's directory.
- Front-end and editor assets must be present in the plugin's `common/build` and relevant block build directories. Some features also load external scripts and require network access.

Before upgrading an existing site, back up its database and uploads, check compatibility on staging, and verify key pages. The plugin checks its configured SmartTouch update feed through WordPress; an update is not a substitute for testing.

## Where to work

Users with `manage_options` can access **SmartTouch** in the WordPress admin:

- **Settings**: integrations, social links, redirects, code inserts, and feature visibility.
- **Popup Templates** and **InfoWindow Templates**: block-based templates for popups and map markers.
- **Homes** and **Custom Content**: legacy data editors when legacy settings are not hidden.

Site-defined custom post types and options pages can have their own admin menus. Interactive Maps also has its own menu when enabled. Other users' access depends on their WordPress capabilities.

## First configuration

1. Open **SmartTouch > Settings**, configure only the integrations the site needs, and save.
2. Set up any required external services, such as a NexGEN client and form or a Google Cloud API key. Restrict keys appropriately and configure the required APIs and billing with the provider.
3. Add SmartTouch blocks in the WordPress block editor and preview desktop, tablet, and mobile layouts.
4. Configure custom post types in the theme if the site needs structured records; see [Post Types](<Post Types/index.md>).
5. Test published pages, forms, maps, popups, and analytics as applicable.

## Site-wide behavior

The plugin disables comments and pingbacks, hides WordPress comment administration and comment feeds, and removes comment support from post types. It restricts the front-end main WordPress search query to standard posts. It enables SVG uploads and applies its own image processing; see [Images and Media](<Images and Media.md>).

The plugin hides the normal activation action for a specified list of file-management and competing image-optimization plugins and shows an administrative notice. It also recommends Simple Custom Post Order for ordering content. Verify compatibility before activating other plugins; do not assume every possible conflicting plugin is detected.
