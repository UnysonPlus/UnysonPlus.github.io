---
sidebar_position: 12.99996
title: Ink Smoke
slug: /ink-smoke
description: Drifting ink that fills the section you drop it in, behind or over the content. It blooms open when the section comes into view, drifts slowly, and swirls where the visitor moves the pointer.
---

# Ink Smoke

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Ink Smoke in the **Animation Engine**
group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

Ink that moves like ink in water. Drop the element into a section and the whole section fills with a small fluid
simulation: a burst of ink blooms open when the section first comes into view, it curls and thins away slowly, a soft
new swirl drifts in every few seconds, and the visitor's mouse (or finger) stirs it wherever it goes. Two colours, one
for the thick ink and one for the feathered edges, and a fine printed grain make it read as pigment, not as a glow.

Use it behind a big heading in a first screen, or as a small accent of ink in the corner of a closing section.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** [the Ink Smoke demo page](https://demos.unysonplus.com/animation-engine/ink-smoke/).

<img src="/img/animation-engine/ink-smoke/examples.webp" alt="Two sections with Ink Smoke. At the top, a big heading, New painting, given room, with a cloud of blue ink drifting over its right half, thick and grainy in the middle with pale feathered swirls at the edges. Below, a section with the heading Behind the content, in a classic section, and a smaller cloud of deep pink ink in the right corner, sitting under the heading's last word." width="1000" />

## Add it

Builder palette → **Animation Engine** → **Ink Smoke**. Put it anywhere in the section, in any column: it takes no
room in the layout, and the ink fills the whole section (or only its column, see **Fills**). It works in Flexbox
sections and classic sections alike.

## Ink

| Option | What it does |
| --- | --- |
| **Layer** | **Behind the content**: the ink sits under the text and buttons, over the section's background colour or picture. **Over the content**: it drifts across the text too. Clicks and text selection still go through it either way. |
| **Fills** | **The section** (the default) or **the column** the element is in. |
| **Dense ink** / **Thin ink** | The colour where the ink is thickest, and the colour of its thin edges. The defaults are a deep and a bright blue. |
| **Most opaque** | The ink never covers more than this (90% by default), so text under it stays readable. Lower it for a lighter wash. |
| **Printed grain** | A fine speckle inside the ink, like a print. 0 is smooth. |
| **Fades** | How long the ink lingers before it thins away: slowly, normally or quickly. |

## Opening

| Option | What it does |
| --- | --- |
| **Opening bloom** | The burst of ink when the section first comes into view. Turn it off to let the ink build up from the drift and the pointer only. |
| **Across** / **Down** | Where it blooms, in % of the section from its left and top edges. |
| **Strength** | How big and how strong it is. 100 fills a full-screen first screen; 40 to 50 makes a small accent in a corner. |
| **On phones: across / down / strength** | The same three for phones: any screen under 800 px wide when the ink blooms (it checks the width each time, so a narrowed desktop window uses them too). A phone is narrow, so a bloom in the middle covers the text: move it to an empty corner and make it smaller. |

## Motion

| Option | What it does |
| --- | --- |
| **Stirred by the pointer** | Moving the mouse across the section, or dragging a finger, swirls the ink. |
| **Drifts by itself** | A soft new swirl every three to six seconds, so the section never goes still. Off, the ink settles and thins away after the bloom until the visitor moves the pointer. |

## Behaviour and limits

- **Off screen it stops.** The simulation runs only while the section is on screen.
- **Reduced motion.** When the visitor's system asks for less motion (and the Animation Engine's setting respects it),
  the bloom is drawn once and settled into a single still picture of ink; it does not move or follow the pointer.
- **Without WebGL 2** (very old browsers and phones), or without JavaScript, nothing is drawn and the section looks as
  it would without the element. The element is decoration, so screen readers skip it.
- **Phones** run a lighter simulation (a smaller grid), so it stays smooth.
- **One per section** is the intended use; two in one section would draw two layers of ink.
- **Over the content** sits above the section's own content but inside the section, so it never covers a sticky header
  or the next section.

## Tips

- On a light page, use a dark dense colour and a brighter thin one, the way ink thins out on paper. On a dark section,
  light colours work too.
- Over a heading, keep **Most opaque** at 90 or lower and put the bloom beside the words, not on them: the text stays
  readable through the thin edges.
- For a quiet closing section, turn **Drifts by itself** off and set **Strength** to about 45 in a corner.
