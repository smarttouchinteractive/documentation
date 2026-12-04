---
order: 30
---

# Images and Media

## Upload processing

SmartTouch replaces WordPress's normal intermediate image-size generation with its own image processing. For image attachments, when the WordPress image editor successfully processes an upload, the plugin saves a WebP full image and generates a thumbnail plus sizes named `w320`, `w640`, `w960`, `w1280`, `w1600`, and `w1920`. Images wider than 3840 pixels are reduced to 3840 pixels for the full WebP. A requested size may reference the full file when the original is not wider than that size.

The processing path updates the attachment's file and MIME type and can remove the original uploaded file after conversion. **Keep original source files and maintain backups of uploads.** Conversion depends on the server's WordPress image editor and WebP support; failure can leave different results. Existing attachments are not necessarily reprocessed simply because the plugin is activated.

SVG uploads are enabled and handled as scalable images; their named sizes reference the SVG rather than generating raster variants. Upload only trusted SVGs. Non-image documents, such as PDFs, are not processed as images.

The plugin disables WordPress's large-image threshold and normal intermediate sizes, which can affect themes and plugins expecting default thumbnail sizes. Test image workflows and compatibility after installation or upgrades.

## Using media

- Choose media in the block editor or in [image, gallery, and document fields](<Post Types/Fields/Media.md>). Supply meaningful alt text in the media library.
- Image and gallery controls may offer ratio, focal point, fit, scale, and lightbox options depending on the block.
- Video and YouTube blocks depend on external providers; iframe content must allow embedding. Browser and provider restrictions can prevent autoplay.
- Interactive maps use uploaded SVG artwork and may modify the uploaded SVG's attributes. Keep a separate source copy.

## On-demand optimized images

The plugin also has an image endpoint used by its image-rendering workflows. It can produce cached variants under `wp-content/uploads/stcache` and may return an original path when optimization is unavailable. Writable uploads storage, server image support, file accessibility, and available disk space affect results.

If an image fails to appear, check the original attachment, generated metadata/files, WordPress image-editor support, browser console/network errors, cache, and the theme's use of image sizes. Do not remove cache or uploads blindly; follow the site's backup and maintenance procedures.
