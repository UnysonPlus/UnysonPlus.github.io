---
title: Shortcodes Library in the page builder
sidebar_label: Shortcodes Library
sidebar_position: 2
description: Add the extra elements you want to the page builder's element list, several at a time, insert one straight into a page, and bring back the Classic Layout columns.
---

# Shortcodes Library in the page builder

The page builder starts with the elements most pages need. The rest wait in the **Shortcodes Library**, so the
element list stays short. Click **Library** above your page, then the **Shortcodes** tab. (It is one tab of
[the Library](./library.md), beside layouts and templates.)

<img src="/img/page-builder/shortcodes-library.png" alt="The Library window on its Shortcodes tab: element cards with tick boxes grouped by tab, a bar with Select all, Activate and Deactivate buttons, and a panel with a preview and the ready-made versions of the chosen element" width="1220" />

Activating an element adds it to the element list for everyone who edits the site. It changes nothing on your pages,
and neither does deactivating it.

## Add one element

1. Click a card. The panel on the right says what the element does, and links to its demo when there is one.
   Elements that move also play a short preview there.
2. Click **Activate**. The element appears in its tab straight away. A green tick marks the active ones.

## Add several at once

Tick the box on each card you want, then click **Activate** in the bar at the bottom. To tick faster:

- **Select all** beside a heading ticks that group.
- **Select all** in the bottom bar ticks every card showing. Search first and it ticks only the results.

**Deactivate** takes the ticked elements back out of the list. **Reset to essentials** deactivates every extra you activated.

## Ready-made effects

Some elements come with **ready-made versions**: finished effects such as a black hole background or a marker stroke behind a
heading. They are listed in the panel under the element that makes them.

1. Click the element, or search for the effect by name, such as "black hole".
2. Click a version to see its preview and how it behaves on a phone.
3. Click **Add to page**. It is added at the end of your page, and the Library stays open.

They need the Animation Engine. See [the full list](/animation-engine/effects-library).

## Insert an element without leaving the Library

Double-click a card, or click **Insert into page** in the panel. The element is activated if it needs to be, added to
your page, and the Library closes.

## Already active from the start

With the [Animation Engine](/animation-engine) on, its **Motion Gallery** is in the element list from the start, and first
in its tab: it has the most designs, so it is the one most people look for. Once you activate or deactivate any element,
the list is yours and nothing is added to it.

## Elements you can download

Cards with a small **download sign** in the corner are not on your site yet. They sit in the same group as the elements they
belong with, so a new animation is found under **Animation Engine**, whether it came with the plugin or not.

1. Click the card. The panel says **To download**, and shows the size when it is over 1 MB. Most have a link to a
   sample site, where you can see the element working first.
2. Click **Download**. If you tick several and click **Activate**, they download one after another, and the Library tells
   you if any failed.
3. Save your page, then click **Reload** to see them in the element list.

<img src="/img/page-builder/shortcodes-library-download.png" alt="The Library window with Burn Reveal chosen in the Animation Engine group: its icon with a download sign in the corner of the card, a moving preview, a To download label, a link to a sample site in the panel and a Download button" width="1220" />

Some elements are part of an extension. Until that extension is on, and new enough, the panel says what is needed and the
button waits. An element built on another one brings it along: Passes on a Strap also downloads Hanging Badge.

To remove a downloaded element for good, click its card and then **Delete**. This erases its files from your site, so its
card shows the download sign again. You can't delete an element a page is using; take it off the page first. To hide an
element but keep its files, use **Deactivate** instead.

To update a downloaded element, see [Shortcode Library](/shortcodes/shortcode-library).

## Elements already used on your site

An element used on any page, draft or template always stays in the list. Its card has no tick box, and the panel says
**In use on your site**. To deactivate or delete it, take it off those pages first: once nothing uses it, the panel shows
**Deactivate**.

## Classic Layout

The **Classic Layout** tab (Section, Container and the column widths such as 1/2 and 1/3) is the older column grid. New
pages are better built with the Section, Flexbox and Grid in the **Layout Elements** tab, so Classic Layout now lives in
the Library.

- **If your site already uses it,** there is nothing to do: the tab stays.
- **If it doesn't,** the tab is hidden. Activate the **Classic Layout** card to bring it back.

Either way, existing pages look and edit exactly as before.

## Who can change it

Activating and deactivating elements needs an administrator account.

## For developers

- `upw_sc_picker_essentials`: the elements always shown, as an array of shortcode tag → `true`.
- `upw_sc_picker_mode`: return `'all'` to show every element and turn the trimming off.
- `upw_sc_picker_default_activated`: the extra elements that are active until someone changes the list, as an array of
  shortcode tags. Default: `array( 'gallery_3d' )`.
- `'first_in_tab' => true` in the `page_builder` array of an element's `config.php` puts it first in its tab, in the
  element list and in the Library.
- `upw_sc_picker_demo_paths`: the demo links, as an array of shortcode tag → path on the demo site, such as
  `'gallery_3d' => 'motion-gallery'`.
