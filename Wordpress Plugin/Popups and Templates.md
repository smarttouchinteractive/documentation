---
order: 40
---

# Popups and Templates

## Popup templates

1. Open **SmartTouch > Popup Templates** and add a popup.
2. Enter a title and edit its block content. New popups start with a layout containing a title, close area, and content area.
3. Publish the template. Add a SmartTouch Button to a page, open its link editor, choose **Open Popup**, and select the template.
4. Publish the page and test opening and closing the popup, including its content and links.

Popup templates are a non-public post type, not ordinary standalone pages. The normal popup endpoint serves published templates. Clicking outside the popup or its configured close area closes it. Popup appearance and behavior depend on the template structure and loaded SmartTouch scripts; preserve the supplied popup and close layout when customizing it.

Advanced theme code can call `window.stPopup(popupId, attributes, options)`. Options include `once` (per browser session), `delay`, and `autoclose` in milliseconds. Use published templates and test the site-specific markup and attributes. A preview mode exists in the implementation; it should not be treated as an access-control mechanism.

## InfoWindow templates

Open **SmartTouch > InfoWindow Templates**, create a template with the block editor, and publish it. In a Google Maps block, select an InfoWindow template for a marker. A published template titled `default` is used as the default in the map workflow when applicable.

Template content can contain place and custom attribute placeholders, such as `{{place:name}}`; available values depend on the marker and template setup. Verify the actual marker, output, and links in the published map. These templates are separate from Interactive Map lot details.
