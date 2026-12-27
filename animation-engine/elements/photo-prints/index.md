---
sidebar_position: 12.8
title: Photo Prints
slug: /photo-prints
description: Photos as paper prints scattered over the page, with a list of names. Each print turns over to show a note and a link, and the first photo can open the page full screen.
---

# Photo Prints

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Photo Prints in the **Animation Engine** group.
Sites that already use them keep them. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

Photos lie scattered over the page like prints on a table, with their names beside them. Pointing at a name lifts its
print and fades the others. A click brings the print to the middle and turns it over: a handwritten note, two short lines
and a link are on the back.

With the opening switched on, the first photo fills the screen with your headline on it. As visitors scroll, it shrinks
into a print while the others fly in around it.

<img src="/img/animation-engine/photo-prints/table.webp" alt="Twelve photo prints scattered over a yellow page, with the names of the places in two columns beside them" width="1280" />

*Needs Animation Engine 1.6.20 or later. It is in the builder palette under **Animation Engine**.*

It suits anything people choose by looking: trips, rooms, dishes, projects, the members of a team.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/photo-prints/)**.

## Set it up

1. Add **Photo Prints** to a section of its own.
2. Under **Prints**, add a print for each photo: the photo, a name, and what the back says.
3. Under **Title**, write the line above the prints.
4. Under **Opening**, write the headline that lies over the first photo, or switch the opening off.
5. Under **Look**, choose the page colour and the fonts.

You do not have to place anything: up to twelve prints are scattered for you, with a separate arrangement for phones.

## Prints

<img src="/img/animation-engine/photo-prints/open.webp" alt="One print turned over in the middle of the page, with a handwritten note, a month, a price and a link; the other prints are faded" width="1280" />

| Option | What it does |
| --- | --- |
| **Photo**, **What the photo shows** | The picture and its description. An empty description uses the one saved in the Media Library. |
| **Name** | Written on the print and shown in the list. |
| **Shape** | Width divided by height: 0.8 is upright, 1 is square, 1.33 is wide. Empty = the photo's own shape. |
| **Note** | The handwriting on the back. A long note is written smaller until it fits. |
| **First line**, **Second line** | Two short facts, such as a month and a price. |
| **Link**, **Text of the link** | The link at the bottom of the back. |
| **Place**, **Place on phones** | From the left, from the top, width and turn, in % and degrees. Each one left empty is chosen for you. |

## Title

| Option | What it does |
| --- | --- |
| **Title**, **Title is a** | The line above the prints and its heading level. |
| **Line below it** | One short sentence. It is left out on phones and on low screens, where the prints need the room. |
| **Title from the top** | Leaves room for a header that lies over the page. |
| **List of names** | In two columns beside the prints, below them on phones. Switched off, the names stay for the keyboard and for screen readers. |
| **Fill in a form field** | A CSS selector, such as `[name="place"]`. The name of the print that is turned over is written into that field, so a form further down the page already knows the choice. In a drop-down, the choice with the same name is selected. |

## Opening

<img src="/img/animation-engine/photo-prints/opening.webp" alt="A harbour town photographed across the water, filling the whole screen, with a white headline in the sky" width="1280" />

| Option | What it does |
| --- | --- |
| **Open with the first photo** | Switched off, the prints simply lie there. |
| **Scroll length** | How many screens of scrolling the opening takes. |
| **Headline**, **Text**, **Buttons** | What lies over the photo. A new line in the headline is a new line on computers. |
| **Words at the**, **Width of the words**, **Words from the top** | Put the words on the calm side of the photo. On phones they always use the full width. |
| **Colour of the words** | White unless you choose another. |

Give the first print a large, wide photo with a calm area for the words, about 2000 px wide.

## Look

| Option | What it does |
| --- | --- |
| **Page colour** | Behind the prints. The other prints fade towards it when one is chosen. |
| **Text**, **Paper**, **Text on the paper**, **Chosen name** | The other colours. Empty ones follow your theme. |
| **Handwriting font**, **Heading font** | The name of a font your site already loads. Empty = a handwriting font of the visitor's computer, and your theme's heading font. |
| **Round corners of the photo** | In px. |
| **Height without the opening** (and on phones) | In % of the screen. |

## Good to know

- The names are real buttons. With the keyboard, Tab moves from a name to the link on its open print, and Escape, a click
  elsewhere or scrolling turns the print back. A screen reader only meets the back of a print while it is open.
- With reduced motion there is no flight: the first photo is a normal opening screen and the prints lie below it.
- Without JavaScript the prints stand in a row with their notes below them.
- The first photo loads first and the others wait for it, so the opening does not slow the page down.
- In the Live Editor the prints lie still, so you can reach every one.
- **For developers:** the element sends `upw:print-open` (`detail.index`, `detail.name`) and `upw:print-close`.
