---
sidebar_position: 12.92
title: Loose Pieces
slug: /loose-pieces
description: Beans, petals or crisps that burst outwards when the page opens, then drift slowly behind and in front of the content and fade wherever there are words to read.
---

# Loose Pieces

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Loose Pieces in the **Animation Engine** group.
Sites that already use them keep them. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A wall of small things covers the screen as the page opens, shakes and bursts outwards. After that a few keep drifting
down the page: small and sharp behind the content, large and blurred in front of it.

<img src="/img/animation-engine/loose-pieces/burst.webp" alt="The whole screen covered by roasted coffee beans, the moment before they fly apart" width="1280" />

*Needs Animation Engine 1.6.22 or later. It is in the builder palette under **Animation Engine**.*

It suits anything that comes in handfuls: coffee beans, petals, crisps, sweets, leaves, screws.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/loose-pieces/)**.

## Set it up

1. Prepare one picture with all the pieces on it (see below).
2. Add **Loose Pieces** anywhere on the page. It takes up no room.
3. Under **Pieces**, choose the picture and say how many columns, rows and different pieces it has.
4. Under **Where**, make the pieces weaker in sections with a lot to read.

## The sheet of pieces

One see-through WebP or PNG that holds the pieces in an even grid, read row by row. For pieces that turn, put each step of
the turn in its own cell, one piece after the other. A sheet of 10 columns and 9 rows with 3 different pieces has 30 steps
of turning for each. One single piece also works: 1 column, 1 row.

| Option | What it does |
| --- | --- |
| **Sheet of pieces** | The picture. |
| **Columns**, **Rows**, **Different pieces** | How to read it. |
| **Burst when the page opens** | Switched off, the pieces simply drift. |
| **Size in the burst** | In px. |

## Drift

<img src="/img/animation-engine/loose-pieces/drift.webp" alt="Small sharp beans behind a large headline and blurred ones in front, around a blue cup" width="1280" />

| Option | What it does |
| --- | --- |
| **Pieces behind the content**, **Smallest**, **Largest** | How many, and their sizes in px. |
| **Blurred pieces in front**, **Their size**, **Their blur** | These stay near the sides of the screen. 0 pieces = none in front. |
| **Drift speed** | 0% = they only move with the scroll. |
| **The mouse pushes them aside** | Pieces near the pointer give way. |
| **On phones: how many**, **how large** | In % of the numbers above. |

## Where

| Option | What it does |
| --- | --- |
| **Strength behind the content**, **Strength in front** | For the whole page. |
| **Stronger or weaker in** | Sections with their own strength, by CSS ID. It changes gradually from one section to the next. |
| **Keep clear of** | The pieces fade near the words. Empty covers subheadings, paragraphs, lists, tables, forms and buttons; the page's main title (H1) is left out on purpose. Write your own CSS selectors, or `none`. |
| **They fade within** | How near the words they start to fade, in px. |

To let pieces cross the words of one section, give it the CSS class `upw-pieces-ok`.

## The sections must be see-through

The pieces behind the content show only where a section has no background colour of its own. Set the colour on the page
instead. To change it from section to section, use [Scroll Color Shift](/animation-engine/scroll-color-shift), which
recolours the page.

## Good to know

- With reduced motion there is no burst and no drift, only a few still pieces.
- The burst plays only for someone who opens the page at its top.
- Without a burst, the sheet loads after the rest of the page.
- Where the browser can, the burst is drawn off the page's main thread, so the page stays quick to respond while it plays.
- Clicks go through the pieces. Screen readers do not meet them.
- Together with a [Travelling Picture](/animation-engine/travelling-picture) on one page, both openings start at the same
  moment.
- In the Live Editor the pieces lie still.
