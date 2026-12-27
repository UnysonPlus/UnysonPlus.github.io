---
sidebar_position: 12.7
title: Hanging Badge and Passes on a Strap
slug: /hanging-badge
description: A two-sided pass on a printed strap that swings as visitors scroll, can be pulled and turned over, and a row of small cards clipped to a strap.
---

# Hanging Badge and Passes on a Strap

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Hanging Badge or Passes on a Strap in the **Animation Engine** group.
Sites that already use them keep them. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

Two elements that share one idea: cards that hang, and swing.

- **Hanging Badge** is a pass on a printed strap, with a photo and a name on the front and your details on the back. It
  drops in, swings as the visitor scrolls, can be pulled and thrown, and turns over.
- **Passes on a Strap** is a printed strap across the page with small cards clipped to it: talks, clients, awards,
  services. Each card swings by itself when it is pushed, dragged or scrolled past.

<img src="/img/animation-engine/hanging-badge/badge.webp" alt="An opening screen with a heading on the left and a staff pass with a portrait hanging from a printed red strap on the right" width="1280" />

*Needs Animation Engine 1.6.17 or later. Both are in the builder palette under **Animation Engine**.*

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/hanging-badge/)**.

## Hanging Badge

1. Put a **Hanging Badge** in the empty half of your opening section.
2. On **Front**, choose a photo (a portrait cut out of its background looks best) and type a short name.
3. On **Back**, add a line and up to four details: an email address, a phone number, where you are.
4. On **Look**, set the strap's text and colours. Set **Colour in the slot** to the section's colour, so the slot looks cut
   out of the card.

| Option | What it does |
| --- | --- |
| **Photo**, **Behind the photo**, **Picture behind the photo** | The portrait and what shows through around it. Empty colour = your theme's primary colour. |
| **Big name**, **Small text, left / right** | The front. A new line in the small text is a new line on the card. |
| **Big name** (Back), **Line below it**, **Details** | The back. An empty name repeats the front's. |
| **Front / Back colour, surface, text** | A colour, an optional tiling picture of paper, plastic or cloth, and how the two mix. |
| **Text on the strap**, **Strap colour**, **Strap text colour** | The text repeats along the strap. Empty = a plain strap. |
| **Card width** (computers, tablets, phones) | In px. The card gets smaller by itself where there is no room. |
| **Size of the big name** | 0 = as large as fits. A long name is always made small enough to fit. |
| **Hangs at** | How far from the left of its space it hangs. Phones always use the middle. |
| **Height** (and on phones) | 0 = fills the box it is in. |
| **Button to turn it over / back**, **Button position** | The button's two labels and its corner. **Button position (tablet)** gives it another place from 768 to 1199 px, for example in the middle when the badge stands in the middle there. On phones it is always in the middle. |
| **Turns over by itself on scroll** | Turns to the back after a set distance and to the front again on the way up. For a badge that stays on screen beside scrolling text. |

### A badge that stays while the text scrolls

Use a two-column row with two screens of text on the left. Make the right column **sticky** with a height of one screen,
put the badge in it, and switch on **Turns over by itself on scroll**. The visitor reads the first screen beside the front
and the second beside the back.

## Passes on a Strap

<img src="/img/animation-engine/hanging-badge/passes.webp" alt="Six small coloured cards clipped to a red strap that hangs across the whole page" width="1280" />

Put it in a full-width section without side padding, so the strap runs from edge to edge. Add a pass for each talk, client
or service: a title, a short text and a small line at the bottom, each with its own colours.

| Option | What it does |
| --- | --- |
| **Passes** | Title, text, small line, card colour and text colour. |
| **Title tag** | H2, H3, H4 or plain text. |
| **Text on the strap**, **Strap colour**, **Strap text colour** | As on the badge. |
| **Card surface** | A tiling picture for every card, and how it mixes with the card's colour. |
| **Passes on one strap** (computers, tablets, phones) | More passes than this get another strap below. |
| **Card width**, **Card height** (and on phones) | A card with more text grows. A card gets narrower where the cards would touch. |

## Good to know

- All text is real text in the page, for search engines and screen readers. Only the side that shows can be read or
  reached with the keyboard, and the button says what it will do.
- A tap or click on the badge turns it too. On touch screens, swiping up and down still scrolls the page.
- With reduced motion nothing swings and the badge turns at once. In the Live Editor it hangs still; the button still works on the page itself.
- Without JavaScript both sides of the badge stand next to each other and the passes become plain rows of cards.
- Nothing runs while everything is still or off the screen.
