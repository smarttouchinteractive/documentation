---
order: 20
---

# SEO and Redirects

## SEO fields

In the block editor for a standard post or page, open the **SEO Settings** document panel:

- **Title** overrides the document title when populated.
- **Description** outputs a meta description when populated.
- **Hide From Search Engine** outputs `noindex,nofollow`.

Save or publish the post and inspect the page's actual `<title>` and meta tags. Search engines may choose their own snippets, and noindex is a request to crawlers rather than access protection. If another SEO plugin or theme also outputs these tags, review potential duplicates.

SmartTouch custom post types with a `slug` or URL `parent` receive an SEO meta box in their post editor; see [Post Types in the CMS](<Post Types/CMS.md>).

## Redirect rules

Under **SmartTouch > Settings > Redirects**, enter one rule per line:

```text
Redirect 301 /old-page /new-page
Redirect 302 /temporary https://example.com/destination
```

The parser accepts `Redirect`, a three-digit status, a source path, and a destination separated by whitespace. Supported codes are `301`, `302`, `307`, and `308`; other three-digit codes become `301`. Invalid lines are ignored.

- Matching is by request path, with an alternate trailing-slash form; it is not a wildcard or regular-expression matcher.
- Source query strings are not used to distinguish rules. Incoming query parameters are added to the destination.
- Destinations can be site-relative paths or absolute HTTP(S) URLs.
- Redirects run when WordPress reaches `template_redirect`; server/CDN rules or caching can affect the result.

Save, then test in a private browser or with an HTTP client. Check the final destination and status, avoid redirect loops, and remember that browsers and intermediaries may cache permanent redirects.
