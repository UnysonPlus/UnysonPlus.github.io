---
title: Importing & converting
sidebar_position: 5
slug: /troubleshooting/importing-and-converting
description: Fixes for Unyson+ importers and the Site Converter — skipped re-imports, missing images, a restyled admin, and menus disappearing after a theme switch.
---

# Importing & converting

## A re-import skipped my page ("manually edited — preserved")

**Symptom:** re-running an importer reports a page as skipped / preserved.

**Cause:** that's the **manual-edit guard** working as intended. The importer fingerprints the builder
JSON it writes (`_upw_import_hash`); on a later run it **skips** any page whose current builder JSON
differs (which means you edited it), so your work is never clobbered.

**Fix / override:**

- Re-import a single page: `UPW_ONLY=<slug>`.
- Force-overwrite: `UPW_FORCE=1` — but only after folding your manual edits back into the source JSON.

See [Importers & demo system](/importers-and-demos).

## Site Converter imported no images

**Cause depends on the source:**

- **JS apps (React / Vite / Lovable):** the static HTML is a shell, so the scanner mines the page's
  script bundles for asset URLs. Very heavy Wix-style sites still expose few images statically — use the
  **URL-list** mode and supply the image URLs.
- **SVG sites:** WordPress blocks SVG upload by default, so inline-SVG graphics yield zero bitmap
  fetches. Their graphics live inline in the markup, which is expected.

## The admin got restyled after a conversion / custom CSS

**Symptom:** the WordPress dashboard picks up styling it shouldn't after a conversion.

**Cause:** **Theme Settings → Miscellaneous → Custom CSS** goes into one stylesheet that loads on the site **and in
wp-admin**, so a bare `body{}` / `h1{}` rule would restyle the dashboard too.

**Since Shortcodes 1.16.83 this is handled for you.** Every rule in Custom CSS whose selector starts with `html`,
`body` or an element name (`h1`-`h6`, `p`, `a`, `ul li`, `img`…) is limited to the front end when the stylesheet is
written, so `h2 { font-size: clamp(…) }` sizes the site's headings and leaves the admin's alone. It works inside
`@media`, `@supports`, `@layer` and `@container` too, adds no specificity (so your rules still win and lose exactly
as before), and leaves classes, ids, `:root`, `*`, `@keyframes` and `@font-face` as written.

| You write | It becomes |
| --- | --- |
| `h2 { … }` | `:where(body:not(.wp-admin)) h2 { … }` |
| `body { … }` | `body:where(:not(.wp-admin)) { … }` |
| `html { … }` | `html:where(:not(:has(.wp-admin))) { … }` |
| `.card h2 { … }` | unchanged |

**Still see it?** Update to the latest version and save Theme Settings once (the stylesheet is written again). A rule
starting with `:root`, `*` or `:is(…)` is not scoped: write `body:not(.wp-admin) …` in front of it yourself. CSS added
another way (a child theme's stylesheet, a plugin) is not touched by this.

## My header/footer disappeared after activating a theme

**Symptom:** menus vanish from the header or footer after switching themes.

**Cause:** WordPress stores menu-location assignments as theme mods, so activating **any** new theme
clears them.

**Fix:** re-assign your menus (*Appearance → Menus*), or, after a Site Converter / Theme Builder theme,
re-run the **menu import**, which re-assigns them.
