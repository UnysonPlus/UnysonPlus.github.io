---
sidebar_position: 3
title: "Removing unused CSS"
sidebar_label: "Removing unused CSS"
description: "A typical WordPress page uses under 15% of the CSS it downloads. Strip the rules nothing on the page can match, keep the ones your JavaScript needs, and test it properly before you rely on it."
---

# Removing unused CSS

<img src="/img/extensions/asset-optimizer/unused-css.png" alt="Remove unused CSS, and the Never remove safelist" width="1658" />

Combining solves the *number* of requests; it does not make the CSS smaller. A typical page uses under
15% of the stylesheet it downloads — the framework and every shortcode ship all the variants they
*can* render, and a page uses one of them.

Switch on **Remove unused CSS** and each page gets its own copy of the bundle with the rules nothing
on it can match taken out. WordPress's own inline block styles are trimmed at the same time — on a
page built with the page builder rather than blocks those are typically **70% unused**. On a measured
site the homepage went from **39.3 KiB to 16.3 KiB gzipped** with no rendering change at all. The
purged copy is generated the first time a page is viewed and cached from then on, so visitors never
wait for it.

:::note[Update to 1.1.84 if pages answer slowly with this on]
Versions before 1.1.84 did not reuse the copy: they rebuilt it on every view, and each view got a new
file name, so browsers and a CDN could not keep it either. On a site with a large stylesheet that added
several seconds to every page. From 1.1.84 the copy is built once per page (about ten times faster than
before, too) and every later view reuses it. If the bundle or the page's content changes, a new copy is
made; old ones are cleared out after a week.
:::

This is usually the largest single improvement available here, which is why it is step two of the
[quick setup](./#start-here).

It needs **[Combine CSS](./css#combine-css)** on. It works with either **CSS delivery** setting: with
*Inline* the trimmed stylesheet is what gets written into the page, not the full one.

:::caution[Test it before you rely on it]
This is the one setting here whose mistakes are quiet. A rule removed in error does not raise an
error: it shows up as a button with no hover, or a mobile menu that opens wrong, on a page nobody
re-tested. After switching it on, click through a few pages — open the menu, expand an accordion,
hover the buttons, tab through the links.

If something looks wrong, add `?fw_ao_nopurge=1` to the URL. That serves the full stylesheet for that
one request, so you can tell immediately whether this feature is the cause.
:::

:::note[The Live Editor is never affected]
Editing a page with the Live Editor switches the whole optimizer off for that one request, so the
editor always gets the complete stylesheet. It has to: the editor builds its interface after the page
loads, so none of it is visible to the scan that decides which rules are in use, and without this it
would come up unstyled. Your visitors still get the optimized page as normal.
:::

## Unused keyframes

A purge also drops `@keyframes` blocks that nothing left in the stylesheet can start. This matters
more than it sounds for icon fonts: a full animation set ships whether or not a single icon spins, and
it used to survive a purge that had just deleted every rule naming it.

A name is kept if **any** of these hold, so animations started from JavaScript stay safe:

- a surviving declaration names it (`animation`, `animation-name`, or the shorthand);
- the name appears anywhere in the page as a class, id or tag — so `fa-beat` survives the moment a
  `.fa-beat` element exists, which is exactly how a script animates one;
- the page's own code starts it, in a `style` attribute or a `<style>` block (since 1.2.17);
- the safelist matches it.

What gets dropped is a name that appears in neither the stylesheet nor the page. Starting one would
mean a script inventing the string at runtime; if your site does that, add the name to the safelist.
On a measured page this removed 16 of 40 keyframes blocks, about 1.9 KB.

## Unused embedded fonts

Some stylesheets carry a whole font inside them (an icon font written into the file as data). From
1.1.97 such an `@font-face` block is dropped when nothing uses its family: no rule left in the trimmed
stylesheet names it, and no inline style on the page does. On one measured site a single unused icon
font was 148 KB of a 755 KB stylesheet. Fonts that are loaded from a file are never removed, since the
browser only downloads those when they are used.

## How a rule is judged

A rule stays when every class and id it needs is on the page. Three details, all tightened in 1.1.97:

- **Protected classes count as present, not as a pass for the whole rule.** `.card.is-open` is kept
  when the page has a `card`, because a script may add `is-open` later. It is dropped when the page has
  no `card` at all. Before 1.1.97 one protected word kept the entire rule, so `.wp-editor .active` and
  thousands like it stayed on every page.
- **Attribute rules are judged by their classes too.** `.menu[aria-expanded="true"]` needs a `menu` on
  the page. A rule that tests the class attribute itself, such as `[class*="col-"]`, is kept when a
  class on the page can match it.
- **Entries you add yourself still keep the whole rule**, exactly as before.

On the measured site this took the home page's stylesheet from 755 KB to 219 KB (150 KB to about 40 KB
compressed) with no visible change on any page checked.

:::note[Cart, checkout and account pages keep the full stylesheet]
WooCommerce redraws parts of these pages after they load, with markup the scan never sees, so the
optimizer leaves their CSS whole. To skip other pages, return `true` from the `fw_ao_skip_purge`
filter.
:::

:::note[Update to 1.1.98 if a page sometimes loads with wrong spacing]
Each page has a small stylesheet of its own (the spacing and custom CSS set on its sections and
elements). Before 1.1.98 the combined file could be built with the one from the page viewed just
before, so a page occasionally came out without its own rules until its next view. With a page cache
or CDN in front, that copy could be the one that was stored. After updating, clear the caches once.
:::

## The safelist

A page is scanned as it arrives, and a lot of CSS exists for moments that scan never sees — a menu
opened, a row hovered, a slider started, an element scrolled into view. Those are protected
automatically: state classes (`is-`, `has-`, `active`, `open`…), every hover and focus rule, animation
and slider classes, the Animation Engine's effects, and anything driven by an attribute such as
`aria-expanded`.

Add to **Never remove (safelist)** only for class names your own JavaScript adds. One per line; a
plain entry keeps any selector containing that text, and slashes make it a regular expression:

```
promo-banner
/^\.seasonal-/
```

If an entry is not a usable pattern — an unclosed bracket, a stray slash — it cannot protect anything.
That used to pass unnoticed, because the only symptom was CSS still going missing. Such entries are
now ignored and reported in a notice in the WordPress admin, naming the line at fault.

## Elements that build themselves with JavaScript

Some elements create their own markup after the page has loaded — a table of contents builds its list
from the headings it finds, for instance. None of that markup exists in the page that was scanned, so
every rule written for it looks unused and is removed. What you see is an element that loads with no
styling at all: a list of plain links where there should be a laid-out table of contents.

The elements that ship with Unyson+ protect themselves, so this is already handled for them. If you
have written your own element or script that generates markup, protect its class names by adding the
prefix to **Never remove (safelist)** — one entry such as `my-widget` covers `my-widget__item`,
`my-widget__link` and the rest of the family.

Developers can register the same protection from code so it needs no setting at all; see the Asset
Optimizer reference in the AI Dev Kit for the filter.
