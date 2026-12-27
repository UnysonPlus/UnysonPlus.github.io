---
sidebar_position: 12.6
title: Scroll Line
slug: /scroll-line
description: One line draws itself down the whole page as visitors scroll, through hearts, houses or your own shapes, and can end as an underline.
---

# Scroll Line

One unbroken line draws itself down the page as the visitor scrolls. On its way it draws a heart beside one section and a
house beside the next, and it can end by underlining what matters most: a price, a date, a button. Scrolling back undoes
it.

<img src="/img/animation-engine/scroll-line/through-two-sections.webp" alt="A blue line comes down the right side of a page, draws a heart beside the first section, crosses the gap and draws a tooth beside the second" width="1280" />

*Needs Animation Engine 1.6.17 or later.*

It takes two elements, both in the builder palette under **Animation Engine**:

- **Scroll Line**, once per page, anywhere on it. It sets the colour, the thickness and the motion, and takes no room.
- **Line Stop**, one for every place the line should pass. It is a
  [download](/page-builder/shortcodes-library#elements-you-can-download); sites that already use it keep it.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/scroll-line/)**.

## Add it

1. Put a **Scroll Line** on the page, for example at the top of the first section.
2. Put a **Line Stop** where the line should draw something, for example in the empty half of a two-column section. Choose
   what it draws.
3. Add more stops further down. The line joins them in the order they stand on the page.
4. To end with an underline, add a last stop with **Line across** below the text, or type that text's CSS ID in **Draw it on
   another element**.

You do not draw the way between the stops. The line finds it: down the free space beside a stop, or down the side of the
page, crossing only in the gaps between sections. It works the route out again for tablets and phones, and whenever the
page changes size.

## Line Stop

| Option | What it does |
| --- | --- |
| **What the line draws here** | **Line across** (an underline or a divider), **Heartbeat across**, or a shape: heart, tooth, leg, star, house, cup, light bulb, cloud, mountains, loop. Or **Your own**. |
| **Your own path** | The `d="…"` of one SVG path, drawn as one unbroken stroke. The line comes in where the path starts and leaves where it ends, so both are best at its left or right side. |
| **Mirror** | Swaps left and right, so the line comes in from the other side. |
| **Draw it on another element** | A CSS selector such as `#times`. A line across then underlines that element; a shape is drawn over it, as large as fits. The stop itself takes no room. |
| **Width**, **Width on phones**, **Position** | The size of the drawing and where it sits in its column. |
| **The line arrives along**, **leaves along** | **Automatic** uses the free space beside the stop. **The side of the page** sends the line out to the side, for when it would come too close to something. |

## Scroll Line

| Option | What it does |
| --- | --- |
| **Line colour** | Empty = your theme's primary colour. |
| **Thickness** (computers, tablets, phones) | In px. |
| **Dot at the tip** | A round tip that leads the line and goes when it is finished. |
| **Begins at** | The edge of the screen, or the first stop. |
| **Corner roundness** (and on phones) | In px. |
| **Distance from the side** (and on phones) | Where the line runs when it goes down the side of the page. 0 = halfway between the screen's edge and the content. |
| **First stop draws on load** | When the first stop is on the first screen, the line draws itself that far as the page opens. Scrolling draws the rest. |
| **Pen height** | How far down the screen the line is drawn, 56% unless you change it. |

## Tips

- **Leave it room.** The line needs free space at the sides of the page and between columns. On phones, 30 to 40 px of side
  padding is comfortable.
- **Put the picture first on phones.** Give the column that holds the stop **Order: First** on phones, so the drawing comes
  before its text.
- **Two to five drawings** is enough for most pages. Stops on alternate sides give the nicest route.
- Two shapes side by side in one row make a tight route. One shape a section looks better.

## Good to know

- The line lies over the page but never catches a click, and screen readers skip it. Do not let it carry meaning the text
  does not.
- With reduced motion the whole line is already drawn. In the Live Editor too, and it follows as you move things.
- Without JavaScript the line cannot be routed, so the shapes show in their places without the line between them.
- For one drawing that stays in its own box, use [SVG Draw](/animation-engine/svg-draw).
