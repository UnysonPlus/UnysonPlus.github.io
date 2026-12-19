---
title: The Library in the page builder
sidebar_label: The Library
sidebar_position: 2
description: One window in the Unyson+ page builder for everything you can add to a page - column layouts, ready-made templates, animation effects and extra elements - with one search box and a tab for each.
---

# The Library

The **Library** is one window for everything you can browse and add while you edit a page: column layouts, ready-made
templates, animation effects and extra elements. Open it with the **Library** link above your page.

<img src="/img/page-builder/library-toolbar.png" alt="The page builder toolbar with the Library, Insert Section and Sort Sections links and the screen size buttons" width="838" />

## The tabs

| Tab | What you find there | What happens when you pick one |
|---|---|---|
| **Layouts** | Empty column layouts: equal, offset, multi-row, nested and masonry. See [Insert Section](./insert-section.md). | It is added to the end of the page and the window closes. |
| **Templates** | Ready-made sections, columns and full pages, plus the ones you saved. See [Template Library](/extensions/template-library). | **Insert** adds it to the end of the page and the window closes. |
| **Shortcodes** | Every element, including extra ones to switch on or download, and the [ready-made effects](/animation-engine/effects-library) they make. See [Shortcodes Library](./shortcodes-library.md). | **Activate** adds it to your element list. **Insert into page** puts it on the page and closes the window. **Add to page** on a ready-made effect adds it and the window stays open. |

<img src="/img/page-builder/library-templates.png" alt="The Library window on its Templates tab: the three tabs and a search box at the top, filters below them, then template cards with Install and Insert buttons" width="1220" />

## Find something

- The **search box** at the top searches the tab you are on, and keeps your words when you change tabs. Layouts has no
  search box, because the pictures show everything.
- The **filters** under the tabs narrow the list, for example **Full pages** in Templates.

The window opens on Layouts the first time. After that it opens on the tab you used last.

## Insert Section is the shortcut to Layouts

A new section is what most people add most often, so **Insert Section** keeps its own link beside Library. It always
opens the Layouts tab, whichever tab you used last.

## Keyboard and phone

- **Left** and **Right arrow** move between the tabs, and **Esc** closes the window.
- On a small screen the window fills the screen and the cards stack.

## If a tab is missing

Each tab comes from an extension, and shows only while that extension is active (**Unyson+ → Extensions**):

| Tab | Comes from |
|---|---|
| Layouts, Shortcodes | The page builder itself |
| Templates | [Template Library](/extensions/template-library) |

The ready-made effects in the Shortcodes tab come from the [Animation Engine](/animation-engine). In older versions they
had an Effects tab of their own.

If an extension is active and its old button still sits beside Library, update your extensions. They work together
either way, but each one needs its newest version to move into the window.

## For developers: add a tab

An extension or theme can add its own tab from the builder's start-up event:

```js
jQuery( document.body ).on( 'fw:option-type:builder:init', function ( e, data ) {
	if ( ! window.upwLibrary || data.builder.get( 'type' ) !== 'page-builder' ) { return; }
	window.upwLibrary.add( data, {
		id: 'icons',
		label: 'Icons',
		order: 50,
		hint: 'Pick an icon to add it to the page.',
		placeholder: 'Search icons…',
		mount: function ( $pane, api ) { /* draw the tab, once */ },
		search: function ( query ) { /* filter it; query is lower case */ }
	} );
} );
```

| Field | What it does |
|---|---|
| `id`, `label`, `order` | The tab's name in code, its text, and its place. The built-in tabs use 10, 20 and 40. |
| `hint` | The line of help at the top of the tab. |
| `mount( $pane, api )` | Draws the tab. Runs once, the first time the tab is shown. `api.close()` closes the window and `api.open( id )` opens a tab. |
| `show( fresh )`, `hide()`, `close()` | Run when the tab is shown, when it is left, and when the window closes. `fresh` is true the first time since the window opened. |
| `search( query )`, `placeholder` | The shared search box. Leave both out to hide it on your tab. |
| `escape()` | Return `true` when your tab used the Esc key itself, so the window stays open. |
