---
sidebar_position: 12.93
title: Brush Stroke
slug: /brush-stroke
description: A brush travels along a path and leaves real ink behind it - a circle round your words, an underline, a signature flourish or a shape of your own.
---

# Brush Stroke

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Brush Stroke in the **Animation Engine** group.
Sites that already use it keep it. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A brush comes into view and paints: it circles a heading, underlines it, signs under it, or follows a shape you drew. The
ink is made of bristles, so it is heavier where the brush presses, thins as it lifts away, and runs dry in streaks if you
want it to. When the stroke is done the brush lifts off the page.

It suits anyone whose work is made by hand: calligraphy, beauty, food, art, crafts.

*Needs Animation Engine 1.6.24 or later.*

<img src="/img/animation-engine/brush-stroke/examples.webp" alt="Four finished strokes: a black circle round the words Made by hand, a red underline under Slow food, every day, a small signature flourish under Yours truly, and a dry circle on its own with streaks." width="1280" />

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/brush-stroke/)**.

## Add it

Builder palette → **Animation Engine** → **Brush Stroke**.

1. Type the words in **Words**, or leave it empty for a stroke on its own.
2. Pick a **Path**: a circle round the words, an underline, a signature flourish or a shape of your own.
3. Pick an **Ink colour** in **Look**. Empty follows the text colour around it.

## Content

| Option | What it does |
| --- | --- |
| **Words** | The words the brush circles or underlines. They are real text, so search engines and screen readers read them. Empty = the stroke on its own. |
| **Words are a** | H1 to H4 or a paragraph. The size and font come from your theme for that tag. |
| **Alignment** | Left, centre or right. |
| **Path** | **Circle round the words**, **Underline**, **Signature flourish** (a few loops and a swash below the words) or **A shape of my own**. |
| **Your shape** | Used by "A shape of my own". Draw it with **Draw / edit shape** (the [Vector Shape](/shortcodes/media-elements/vector-shape) editor) or paste SVG code. The brush follows the shape's first line or path, from where it starts. With words, the shape is fitted round them. |
| **Width without words** | In px. How big the stroke is when there are no words. |

## Look

| Option | What it does |
| --- | --- |
| **Ink colour** | A theme colour or any other. Empty = the text colour around it. |
| **Thickness** | In px, where the brush presses hardest. It is made thinner on phones. |
| **Dryness** | 0 = wet, solid ink. Higher = the brush runs dry and the bristles leave streaks, more of them towards the end of the stroke. |
| **Show the brush** | Turn it off for the ink alone. |
| **Brush picture** | Empty = an ink brush, its tip dipped in the ink colour. For your own, use a see-through PNG, WebP or SVG. |
| **Tip across**, **Tip down** | Where the tip is in your picture, in % from the left and from the top, so the ink comes out of the tip. Not used by the ink brush. |
| **Brush size** | Its height in px. It is made smaller on small screens. |

## Motion

| Option | What it does |
| --- | --- |
| **It paints** | **When it comes into view** (once) or **With the scroll** (the stroke grows as the element moves up the screen, and scrolling back takes it away). |
| **Duration** | In seconds, when it paints on arrival. |
| **Delay** | In seconds, after it comes into view. |

## Good to know

- With reduced motion the finished stroke shows at once, with no brush. Without JavaScript the words show without ink.
- The stroke is fitted to the words as they are set on the screen, so it follows them when the font loads, the window is
  resized or the heading wraps onto two lines.
- A short heading suits a circle; a long one suits an underline. A signature suits a closing line such as a name.
- The ink is drawn on a canvas behind the words, so it never covers them.
