---
order: 10
---

# Media, links, and addresses

These JSON examples are entries inside `fields`. All also accept the [common field options](../index.md#common-field-options). Media editors use the WordPress media library; editors need permission to select or upload the relevant files.

## Image

```json
{
  "hero": {
    "label": "Hero image",
    "type": "image",
    "help": "Choose a landscape image.",
    "ratio": "16 / 9",
    "fit": "cover",
    "allowedTypes": ["image/jpeg", "image/png", "image/webp"]
  }
}
```

In the CMS, click the image area to choose an attachment; **Remove Image** clears it. The editor displays its ID and available alt text, title, caption, and description.

| Option | Meaning |
| --- | --- |
| `allowedTypes` | Array of MIME types. Default: JPEG, PNG, WebP, and SVG. |
| `ratio` | CSS aspect ratio for the preview; editor default `16 / 10`, list-column default `16 / 9`. |
| `fit` | CSS `object-fit` for the preview; default `cover`. |
| `default` | Initial image object; normally omit it so an empty object is used. |
| `sizes` | Legacy schema property; the current field editor does not use it to generate sizes. |

The saved object can include `id`, `alt`, `title`, `caption`, `description`, `width`, `height`, `path`, `full`, `thumb`, and `optimized` filenames. The actual available image sizes depend on the attachment. For example, `path` plus `full` identifies the original file path. Do not assume every optimized size exists.

## Gallery

```json
{
  "photos": {
    "label": "Photos",
    "type": "gallery",
    "ratio": "4 / 3",
    "fit": "cover",
    "allowedTypes": ["image/jpeg", "image/png"]
  }
}
```

Click the gallery area to choose multiple images. WordPress's gallery selection controls the selection and order; **Clear Image Selections** clears all. Raw data is an array of image objects with the same general shape as an `image`. An empty gallery normally starts as `[]`. The options and defaults for `allowedTypes`, `ratio`, `fit`, and legacy `sizes` match `image`; `default` should be an array.

## Document

```json
{
  "brochure": {
    "label": "Brochure",
    "type": "document",
    "allowedTypes": ["application/pdf"]
  }
}
```

Click the document area to select a file and **Remove Document** to clear it. `allowedTypes` is an array of MIME types; without it, Word documents, DOCX documents, and PDFs are accepted. A selection saves an object containing `id`, `title`, `caption`, `description`, and `url`; the initial value is `{}`. `default`, if provided, should have the same object shape.

## Video

```json
{
  "tour": { "label": "Video tour", "type": "video", "help": "Paste a video URL." }
}
```

Enter a YouTube, Vimeo, or Wistia URL. The editor requests oEmbed information and displays a preview or an error. The saved object starts as `{"url":""}` and may include `type`, `id`, `html`, `ratio`, `title`, and thumbnail information, or `error`. `pattern` and `required` apply to its URL input; `default` should be an object. Availability of previews depends on the provider and network.

## Link

```json
{
  "cta": {
    "label": "Call to action",
    "type": "link",
    "default": { "url": "", "text": "", "target": "", "tracking": "" }
  }
}
```

Editors enter a URL, text, target (current or new tab), optional SVG icon, and GA4 event name. The saved object uses `url`, `text`, `target` (`""` or `"_blank"`), `tracking`, and optionally `icon` with `id` and `url`. `required` is passed to the URL, text, and target controls; `default` should be an object. Setting `tracking` stores a name; a separate front-end implementation must use it.

## Address

```json
{
  "address": {
    "label": "Address",
    "type": "address",
    "latitude": 30.2672,
    "longitude": -97.7431,
    "zoom": 12
  }
}
```

Editors can search using Google Places, change the address components, drag the map marker, or enter coordinates. The initial map center uses `latitude` and `longitude`; `zoom` controls its initial zoom. The map and search require Google Maps and Places to be available and configured on the admin page. Latitude and longitude inputs are required by the editor regardless of the field's `required` option.

Raw address data is an object containing `number`, `route`, `subpremise`, `city`, `state`, `zip`, `latitude`, and `longitude` when supplied. Coordinates selected on the map are numbers; manually entered coordinates may be strings. `default`, if used, should be an address object.
