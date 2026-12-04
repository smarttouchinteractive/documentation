---
order: 80
---

# SmartTouch Blocks

In the WordPress block editor, use the inserter to add a SmartTouch block, select it, and adjust its toolbar and sidebar controls. Availability depends on the editor context and plugin assets. Many controls use desktop, tablet, and mobile settings; preview each size and check the published page as well as the editor.

## Layout and content

| Block | Purpose and common controls |
| --- | --- |
| **Group** | Container for nested content with width, background, overlay, alignment, and spacing settings. |
| **Content** | Content container with width, alignment, and line spacing. |
| **Grid** | Arrange inner blocks using columns, rows, areas, gaps, and alignment. |
| **Flex** | Arrange inner blocks using direction, wrapping, gaps, ordering, and alignment. |
| **Block** | A nested layout item used by SmartTouch containers; its settings include a reference ID and alignment. |
| **Cover** | Cover layout with image, ratio, scale, opacity, and content layout options. |
| **Panels** | Switchable panels with tab, panel, border, spacing, and sizing settings. |
| **Button** | Add a label, link action, optional icon, and shared style preset. Presets include responsive colors, typography, spacing, outline, and sizing. |
| **Navigation** | Build navigation links and subnavigation, choose layout and colors, and optionally include social media links. |

Use the block's own controls to add and organize nested items. Button presets are shared site settings, so changing a preset can affect other buttons that use it. See [Forms and Tracking](<Forms and Tracking.md>) for link actions.

## Images and media

| Block | Purpose and common controls |
| --- | --- |
| **Image** | Select an image and adjust ratio, fit, scale, rounding, title, caption, and optional expansion. |
| **Gallery** | Album/gallery presentation with tabs, layout, columns, spacing, and click options. |
| **Photo Gallery** | Photo/album layouts with columns, gap, ratio, click behavior, and optional show-more controls. |
| **Carousel** | Sliding media with columns, step, gap, transition, arrows, and optional expansion. |
| **Slideshow** | Slides with loop, autoplay, speed, effects, navigation, pagination, and optional thumbnails. |
| **Video** | Video URL, autoplay, muted/background behavior, ratio, and controls. |
| **YouTube** | Video or playlist by ID. The editor also offers Channel, but the current server renderer has no channel implementation. A Google Cloud API key is required by the renderer, including for a single video. |
| **iFrame** | Embed a source URL with configurable width and ratio; the external site must permit embedding. |

Gallery and slideshow blocks use nested photo/slide items. Use meaningful alt text and test playback and focus behavior. Media availability, autoplay, and embedding restrictions also depend on browsers and providers. The YouTube playlist renderer requests up to 50 items and caches the response in the theme's `cache` directory for five minutes.

## Integrations and custom content

| Block | Purpose |
| --- | --- |
| **Form** | Embed and configure a NexGEN form; see [Forms and Tracking](<Forms and Tracking.md>). |
| **Google Maps** | Configure a Google map, markers, categories, styling, and overlays; see [Maps](Maps.md). |
| **Interactive Map** | Display a configured interactive lot map and optional details template; see [Maps](Maps.md). |
| **Social Icons** | Display configured social links with orientation, style, size, and gap controls. |
| **Custom Code** | Render a PHP file from the active theme's `custom` directory by filename without `.php`; intended for developers. |

The Accent block exists in source but its server registration is commented out, so it is not included in the supported catalog above. Blocks can depend on JavaScript, external libraries, services, and theme styles; a saved block alone does not guarantee its front-end feature is available.
