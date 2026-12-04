---
order: 90
---

# Settings and Integrations

Open **SmartTouch > Settings** as an administrator. Edit the appropriate tab and use the save control at the top. Settings are stored in the `SmartTouch Settings` WordPress option as JSON.

## General Settings

| Section | Settings and effect |
| --- | --- |
| SmartTouch NexGEN | **Client ID** loads the NexGEN form script and supplies a default client ID to the Form block. **Visistat ID** is also stored; this plugin code does not itself emit a Visistat script from that setting. |
| Tracking Codes | Google Tag Manager, Facebook Meta Pixel, and Bing UET IDs add their corresponding front-end snippets when set. Check the site's existing tags to avoid duplicates. |
| Domain Verification Codes | Google, Facebook Meta, and Bing values output their corresponding verification meta tags in the document head. Enter the verification value supplied by each service. |
| API Integrations | **Google Cloud API Key** is used by Google Maps and the YouTube block. Enable and authorize the relevant Google APIs and any required billing. **Facebook Meta SDK App ID** initializes the Facebook SDK on the front end. |

IDs and public browser API keys are exposed to visitors as part of page output. Do not put secret keys or passwords in these fields. Restrict Google keys for the site's intended usage. Tracking and cookies may require a consent solution appropriate to the site; this plugin's settings alone do not configure consent.

## Social Media

Enter the site's Facebook, Instagram, X, YouTube, LinkedIn, Pinterest, Houzz, and Yelp URLs. The Social Icons and Navigation blocks can use these links. Save and inspect the published page after changing them.

## Code Inserts

The three editors insert code before `</head>`, after `<body>` via `wp_body_open`, or before `</body>` via `wp_footer`. The active theme must call the corresponding WordPress hooks. Code is output directly; only trusted administrators should edit it. Check for duplicate scripts, valid markup, consent requirements, and errors before publishing.

## Redirects

Enter one `Redirect` rule per line; see [SEO and Redirects](<SEO and Redirects.md>) for syntax and matching behavior.

## Visibility switches

- **Hide Legacy Settings** hides the Homes and Custom Content menus and their settings tabs; it does not delete their stored data.
- **Hide Interactive Maps** prevents the bundled map definitions from being merged into the theme definitions. Existing map content is not deleted. Check site-defined overrides and existing pages before changing it.
- **Hide Native WP Blocks** is present in the settings UI, but the corresponding server-side block-filter implementation is commented out in the current code. Do not rely on it to hide blocks.

When legacy features are visible, the Homes tab controls available Homes features and the Custom Content tab configures legacy data sets. See [Legacy Content](<Legacy Content.md>).
