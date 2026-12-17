---
sidebar_position: 4
title: "Host Google Fonts locally in WordPress"
sidebar_label: "Hosting web fonts locally"
description: "Serve Google Fonts and Bunny Fonts from your own WordPress site: no font-service requests, the font list inside the page, and the first fonts preloaded. One switch in the Asset Optimizer."
keywords: [host google fonts locally, self-host google fonts wordpress, preload fonts wordpress, local web fonts]
---

# Hosting web fonts locally

A page that takes its fonts from a font service pays for it three times before a heading can be drawn
in its own typeface:

1. a stylesheet on the service's server, which only lists the font files;
2. a connection to a **second** server, where the files are;
3. the font files themselves, which the browser could not ask for until step 1 had answered.

**Host web fonts on this site** keeps a copy of those fonts on your own site and serves that copy
instead. The list of fonts becomes part of the page, the files travel over the connection the visitor
already has open, and the one or two fonts the first screen needs are requested before anything else.
Your visitors' browsers also stop contacting the font service at all, which some privacy rules ask
for.

It is on the **CSS** tab of **Asset Optimizer**, under *Delivery*, and it is off until you switch it on.

## What it changes on the page

Before, in the page's `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Figtree:wght@300..900&display=swap" />
```

After:

```html
<link rel="preload" as="font" type="font/woff2" href="https://example.com/wp-content/uploads/unysonplus/asset-optimizer/fonts/1a2b3c4d-figtree.woff2" crossorigin>
<style id="fw-ao-fonts-6f5ffeb1be33a1dc">@font-face { font-family: 'Figtree'; … src: url(https://example.com/wp-content/uploads/unysonplus/asset-optimizer/fonts/1a2b3c4d-figtree.woff2) format('woff2'); unicode-range: … }</style>
```

- **The stylesheet link is replaced** by the same list of fonts, pointing at files on your site. A
  short list goes straight into the page; a long one (over about 12 KB, which takes many families)
  is linked as a file on your site instead.
- **Up to two fonts are preloaded**: for each font family, in the order your page names them, the
  upright file for the script your site is written in. A family that comes as one variable file is
  one preload; for a family with a file per weight, the regular weight is chosen.
- **The hints to the font service are removed** (`preconnect` and `dns-prefetch`), since nothing
  uses those connections any more. A copy of the link inside `<noscript>` is removed too.
- **Everything else in the list is kept as the service wrote it**: the weights, the
  `font-display` you asked for, and the `unicode-range` lines that let a browser download only the
  scripts a page really uses.

## The first view still uses the service

Downloading a set of fonts from another server can take several seconds, and no visitor should wait
for that. So the first time a page with a new font list is viewed, the page is sent exactly as
before, and the copy is made **after** the response has gone out. Views after that use the copy.

After switching the option on, open a page, wait a few seconds and reload it: the second view should
have no address of the font service in its source. If a download fails (the service did not answer,
the folder cannot be written), the page simply keeps using the service and the copy is tried again
an hour later.

The copy is renewed every 90 days. **Clear cache** on the Asset Optimizer screen removes it at once,
so the next views make it again; the automatic clears after a plugin or theme update leave the fonts
alone, because fonts do not change with your site's code.

The files are kept in `wp-content/uploads/unysonplus/asset-optimizer/fonts/`.

## Which fonts it covers

| Covered | Not covered |
| --- | --- |
| Google Fonts and Bunny Fonts linked as a stylesheet, however the link got into the page (Typography in Theme Settings, a plugin, a pasted `<link>`) | A font service named inside a CSS file with `@import` |
| The same link when [Load web-font stylesheets without blocking](/extensions/asset-optimizer/css#load-web-font-stylesheets-without-blocking) had already made it non-blocking | Fonts loaded by a script (a font-loader snippet, an embed) |
| | Adobe Fonts and other services whose licence does not allow a copy |

The page is not touched in the dashboard, in the page builder and Live Editor, or on addresses in
**Exclude URLs**.

## Check it after switching it on

- **Look at the first screen** on a phone and a desktop. It should look the same, with the headings
  appearing in their typeface sooner.
- **If your site is not written in Latin letters**, check that the preloaded files are the right
  ones. They are chosen from the Site Language in *Settings › General* (Cyrillic for Russian,
  Ukrainian and Bulgarian, Greek, Hebrew, Arabic, Thai and Vietnamese are recognised; every other
  language gets Latin). A browser's developer tools warn in the console about a preloaded file the
  page did not use.
- **If a font is embedded in your stylesheet as well as linked**, remove one of the two. The same
  family declared twice makes a browser download it twice, whichever way it is served.

## How much it helps

It depends on where the font sits in the page's first second. Where the largest thing on the first
screen is a heading in a web font, the font file is what the heading waits for, and taking two
connections out of its way matters most. Where the font stylesheet was already loaded without
blocking and the first screen is mostly a picture, the score may not move at all: on one measured
test page it stayed the same, while the requests to the font service went from four to none.

## For developers

| Filter | What it changes |
| --- | --- |
| `fw_ao_local_font_services` | The services that may be copied: stylesheet host → hosts its font files come from. Default: Google Fonts and Bunny Fonts. |
| `fw_ao_local_fonts_preload_max` | How many font files are preloaded. Default `2`; `0` turns preloading off. |
| `fw_ao_local_fonts_subset` | The script whose files are preloaded (`latin`, `cyrillic`, `greek`, …). Default: from the site language. |

Only `.woff2`, `.woff`, `.ttf` and `.otf` files from the service's own hosts are stored, each under
3 MB, and a `.woff2` file is checked to be one before it is saved.
