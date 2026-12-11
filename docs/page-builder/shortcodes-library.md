---
title: Shortcodes Library in the page builder
sidebar_label: Shortcodes Library
sidebar_position: 2
description: Add the extra elements you want to the page builder's element list, several at a time, insert one straight into a page, and bring back the Classic Layout columns.
---

# Shortcodes Library in the page builder

The page builder starts with the elements most pages need. The rest wait in the **Shortcodes Library**, so the
element list stays short. Open it with the **Shortcodes Library** button above your page.

<img src="/img/page-builder/shortcodes-library.png" alt="The Shortcodes Library window: element cards with tick boxes grouped by tab, a bar with Select all, Activate and Deactivate buttons, and a panel describing the chosen element" width="1080" />

Activating an element adds it to the element list for everyone who edits the site. It changes nothing on your pages,
and neither does deactivating it.

## Add one element

1. Click a card. The panel on the right says what the element does, and links to its demo when there is one.
2. Click **Activate**. The element appears in its tab straight away. A green tick marks the active ones.

## Add several at once

Tick the box on each card you want, then click **Activate** in the bar at the bottom. To tick faster:

- **Select all** beside a heading ticks that group.
- **Select all** in the bottom bar ticks every card showing. Search first and it ticks only the results.

**Deactivate** takes the ticked elements back out of the list. **Reset to essentials** deactivates every extra you activated.

## Insert an element without leaving the Library

Double-click a card, or click **Insert into page** in the panel. The element is activated if it needs to be, added to
your page, and the Library closes.

## Elements you can download

The **Download more** group holds elements that are not on your site yet. Activating one downloads it first. If you
activate several, they download one after another, and the Library tells you if any failed. Save your page, then click
**Reload** to see them in the element list.

To remove a downloaded element for good, click its card and then **Delete**. This erases its files from your site, so it
goes back to **Download more**. You can't delete an element a page is using; take it off the page first. To hide an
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
- `upw_sc_picker_demo_paths`: the demo links, as an array of shortcode tag → path on the demo site, such as
  `'gallery_3d' => 'motion-gallery'`.
