---
order: 70
---

# Forms and Tracking

## Add a NexGEN form

The SmartTouch Form block uses NexGEN CRM rather than a generic WordPress form builder.

1. Configure the NexGEN **Client ID** under **SmartTouch > Settings** and save. This loads the NexGEN script and can populate the block's client ID.
2. Create or identify the form in NexGEN and obtain its **Form ID**.
3. Add a **Form** block and enter/check the Client ID and Form ID in **Form Settings**. The editor requests the form definition from the SmartTouch service.
4. Configure options such as labels versus placeholders, submit text, disclaimer, and reCAPTCHA badge behavior where available.
5. Select a rendered field in the editor to adjust its desktop/mobile width, default value, or visibility. **Hidden Field Values** exposes configurable hidden fields.
6. Publish and submit a test lead. Confirm the result in NexGEN, the form's success/failure behavior, and any configured tracking.

The block also offers a conditions formula, webhook, and callback function fields. These are advanced integration settings passed to the NexGEN component; configure them according to the service's own requirements rather than assuming WordPress processes them. The GA4 Tracking panel supplies optional label, builder, community, floorplan, and spec metadata. Verify event collection in the actual analytics environment.

## Link actions

The SmartTouch Button link editor offers actions such as a URL, opening a popup, opening an image/gallery lightbox, or opening a video. For a popup, create and publish a template first, then choose **Open Popup** and select it. For a gallery choose media; for video enter a supported URL. Preview and test each action on the published page.

The link editor includes event tracking settings. An **event name** is required to enable the link's tracking configuration; label and other context fields are optional. The block outputs tracking data attributes. Actual reporting depends on the site's loaded tracking integrations and their configuration.

In supported rich text, the **SmartTouch Tracking** format provides a link with URL, new-tab/nofollow controls, and optional event metadata. Select text, open the formatting control, enter the link and tracking details, then save and test it.

Google Tag Manager, Meta Pixel, and Bing UET site IDs are set separately under [Settings and Integrations](<Settings and Integrations.md>). Avoid entering personal or sensitive data in event labels, hidden fields, URLs, or analytics metadata.
