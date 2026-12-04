---
order: 10
---

# Legacy Homes and Custom Content

The **Homes** and **Custom Content** menus are legacy data editors. They are separate from the theme's JSON-defined [post types](<Post Types/index.md>). **Hide Legacy Settings** removes these menus and their related settings tabs from view; it does not migrate or delete their stored data.

## Homes

When enabled, **SmartTouch > Homes** exposes tabs based on the enabled Homes features. The implementation includes Builders, Collections, Communities, Floorplans, Specs, and Team tabs.

Select an item or add one, edit its available fields, and use the screen's save control. Depending on the type, fields include names, statuses, content, links, photos, galleries, associated records, location, and NexGEN CRM option IDs. Enable the needed feature types in **SmartTouch > Settings > Homes** before expecting their tabs.

Records are stored in WordPress options such as `ST Builders`, `ST Communities`, `ST Floorplans`, and `ST Spec Homes`. Theme code and site-specific blocks determine how they appear publicly. Hiding or changing a feature is not a data migration; check dependencies before replacing legacy content with custom post types.

## Custom Content

In **SmartTouch > Settings > Custom Content**, define a data set and its fields. Supported field choices in this legacy editor include text, rich text, text area, image, photo, and gallery. Save the settings.

Open **SmartTouch > Custom Content** to edit data for those configured sets and save changes. Data sets are stored in the `ST Custom` option. Their use on the front end depends on site-specific code; defining a data set does not automatically create a custom post type or a public page.
