---
order: 90
---

# Using post types in WordPress

## Add and edit entries

1. In WordPress admin, open the menu named by the definition's `menu`, for example **Communities**.
2. Choose **Add New**, enter the WordPress title, and fill in the custom fields. The field guides describe each control.
3. Save a draft or publish using the WordPress controls. Return to the list to edit an existing entry.
4. If the definition has a `slug` or URL `parent`, the editor also shows SEO title, description, and a hide-from-search-engines option. Public display depends on the theme's templates.

The title is a WordPress post title, not a custom field. A type marked `hidden` will not have a normal admin menu. Permissions and visible WordPress controls depend on the site's roles and configuration.

## Work with the list

Definitions may add field columns and filter dropdowns to the list. Select a filter value and use WordPress's **Filter** button. When a displayed value is filterable, clicking it can also apply that filter. Some value types have specialized previews, such as images or galleries.

If configured, sortable headers are registered; this does not guarantee sorting by a JSON field. Drag ordering relies on Simple Custom Post Order being installed and configured. Public rendering order is a separate concern.

## Edit an options page

Open the page named by the definition's `menu`, change its fields, and choose **Save**. Access requires `manage_options`. An options page has one set of values for the site, not separate draft/published entries. Nested field controls work like post fields, except custom panels that require a post ID are intended for post editors.

## Use values in a theme

Custom post data is stored as a JSON string in `json` post meta. The helper adds post metadata and, by default, processes some field values:

```php
<?php
$community = get_post_json(get_the_ID());
echo esc_html($community->city ?? '');
echo esc_html($community->status->label ?? '');
```

For raw field values use `get_post_json($id, true)`; a raw `select` or `related` value is the stored value or post ID, not a `{value, label}` object. Processed data converts `select` and `related` fields, including those in nested groups and repeats. It does not traverse tabs or a flattened group with no stored group object. `get_post_json` also includes properties such as `post_id`, `post_title`, `post_type`, and normally `post_link`.

To get published entries:

```php
<?php
$communities = get_custom_posts('community');
foreach ($communities as $community) {
    echo esc_html($community->post_title);
    echo esc_html($community->city ?? '');
}
```

Read options page values separately:

```php
<?php
$site_options = json_decode(get_option('site_options') ?: '{}');
echo esc_html($site_options->phone ?? '');
```

Options are raw JSON values; they are not passed through `get_post_json`. Escape output for its HTML context. Fields may be absent on older records, so handle missing values. See individual guides for value shapes.
