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
| Google Fonts and Bunny Fonts linked as a stylesheet, however the link got into the page (Typography in Theme Settings, a plugin, a pasted `<link>`) | An `@import` inside a stylesheet the optimizer does not combine or trim (an excluded or external file), or one with a media condition |
| The same link when [Load web-font stylesheets without blocking](/extensions/asset-optimizer/css#load-web-font-stylesheets-without-blocking) had already made it non-blocking | Fonts loaded by a script (a font-loader snippet, an embed) |
| Google Fonts and Bunny Fonts named with `@import` in a `<style>` block of the page, or in a stylesheet the optimizer combines or trims (since 1.2.20) | Adobe Fonts and other services whose licence does not allow a copy |

The page is not touched in the dashboard, in the page builder and Live Editor, or on addresses in
**Exclude URLs**.

### Fonts loaded with `@import` {#fonts-loaded-with-import}

A theme or a child theme often loads its fonts with a line at the top of its stylesheet:

```css
@import url("https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&display=swap");
```

That line is slower than a link: the browser has to download the stylesheet before it learns that it
must fetch a second one from the font service, and the page stays blank until both have arrived.

Since Asset Optimizer 1.2.20 this is covered. When the line is in a `<style>` block of the page, or in
a stylesheet the optimizer combines (**Combine CSS**) or trims (**Remove unused CSS**), the copy of the
fonts on your site is used instead:

- the font list goes into the page, just before that stylesheet;
- the page links a copy of the stylesheet without the `@import` line (its name ends in `-lf.css`). Your
  own file is never changed;
- nothing is requested from the font service.

As with a linked font, the first view of a page still uses the service while the copy is made. A
stylesheet that imports several font lists is switched over once all of them have been copied.

Left as they are: an `@import` with a condition after the address (`@import url(...) screen;`), and an
`@import` in a stylesheet the optimizer does not process, because that file is served as written. For
those, turn on **Combine CSS**, or load the font with a link or from **Theme Settings › Typography**.

## Only the alphabets your site uses

A font service lists one file for every alphabet a typeface can write: Latin, Cyrillic, Greek,
Vietnamese and more. A typeface drawn for Japanese, Chinese or Korean comes in over a hundred
numbered pieces. A browser only downloads the pieces a page needs, but a copy of the whole list
would still be long (well over 100 KB for such a face) and every file would be stored on your site.

So the copy keeps only what the site can use:

| Site Language (*Settings › General*) | Kept |
| --- | --- |
| Most languages (English, Spanish, German, French, Polish, Turkish…) | Latin and extended Latin |
| Russian, Ukrainian, Bulgarian, Serbian, Greek, Vietnamese, Hebrew, Arabic, Persian, Thai, Hindi, Bengali, Tamil, Georgian, Armenian, Khmer | Latin, extended Latin and that language's own script |
| Japanese, Chinese, Korean | Everything the service lists |

For the Japanese display face in our test, the font list went from 127 KB and about 120 files to
2 KB and 2 files, and the preloaded file is the Latin one the headline uses.

Good to know:

- **Text in another alphabet falls back to the next font** in your font stack. If an English site
  also shows Greek or Vietnamese text in the web font, keep that alphabet with the
  `fw_ao_local_fonts_keep_subsets` filter (below).
- **Copies made before 1.2.15 are remade by themselves** on the next page view, in the background,
  and font files no list names any more are deleted. The same happens after you change the Site
  Language or the filter.
- A typeface drawn for one script only (an Arabic face with no Latin letters, say) is kept whole,
  since trimming it would leave nothing.

## Fonts embedded in a stylesheet

Some themes and templates carry their fonts inside the stylesheet itself, as a long `url(data:font/woff2;base64,…)`
address. The page cannot be drawn until that stylesheet has arrived, so every visitor downloads the whole font before
the first paint, on every page, whether the page uses it or not.

Since 1.2.16, when **Combine CSS** is on, the Asset Optimizer moves each embedded font out of the combined stylesheet:

- The font is saved as a file of its own in `uploads/unysonplus/asset-optimizer/fonts/` (its name starts with `emb-`).
- Its `@font-face` rule points at that file. Nothing else in the rule changes: the family, weights, `font-stretch`,
  `font-display` and `unicode-range` stay as written.
- The fonts the page still names are preloaded, upright faces first, within the same limit of two as the local fonts.

This needs no switch and does not depend on **Host web fonts on this site**. Your theme's own stylesheet and settings
are not changed: only the optimizer's combined copy is.

On one measured page with two embedded variable fonts, the stylesheet the page waits for went from 142 KB to 81 KB.

**What it leaves alone**

- An embedded font under 4 KB: a request of its own would cost more than it saves.
- Formats other than WOFF2 and WOFF, and embedded pictures.
- Stylesheets that are not combined, and `<style>` blocks in the page.

**What to check:** an embedded font is there at the first paint. As a file, it can arrive a moment after the text on a
slow connection, and a rule with `font-display: swap` then shows the fallback font first. The preload makes that
unlikely for the first two fonts. If a page uses more than two embedded fonts above the fold, raise the preload limit
or turn the move off (both filters are below).

The files are removed with the rest of the cache by **Clear cache**, and written again when the next page is built.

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
| `fw_ao_local_fonts_keep_subsets` | The alphabets kept in the copy, as the service names them: `array( 'latin', 'latin-ext' )` plus the site language's script by default. Add `'greek'`, `'vietnamese'`… to keep more, or return `array( '*' )` to keep every file. Since 1.2.15. |
| `fw_ao_local_fonts_subset` | The script whose files are preloaded (`latin`, `cyrillic`, `greek`, …). Default: from the site language. |
| `fw_ao_unembed_fonts` | Whether fonts embedded in the combined stylesheet are moved to files. Default `true`; return `false` to leave them embedded. Since 1.2.16. |
| `fw_ao_unembed_fonts_min` | The smallest embedded font, in bytes, that is moved. Default `4096`. Since 1.2.16. |

Only `.woff2`, `.woff`, `.ttf` and `.otf` files from the service's own hosts are stored, each under
3 MB, and a `.woff2` file is checked to be one before it is saved.
