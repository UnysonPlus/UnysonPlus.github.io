---
sidebar_position: 12.99989
title: Cover Reveal
slug: /cover-reveal
description: A product under a cover with a pulsing button. One click and the cover lifts up and away (or slides off, or fades) while the product brightens and settles, then a caption appears. For a launch, a new model or a limited edition.
---

# Cover Reveal

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Cover Reveal in the **Animation
Engine** group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

The unveiling, on a web page. A photo shows the product under a cloth, dimmed, with a pulsing ring and a label in the
middle: "Click to lift the cover". When the visitor clicks, the cover lifts up and away (it rises, squashes, blurs and
fades over about a second and a half) while the product under it brightens and settles. Then a caption appears in the
corner, e.g. "Lumen GT *Edition One* · 99 cars".

<img src="/img/animation-engine/cover-reveal/steps.webp" alt="Three frames of the same box. First, a car under an oxblood silk cover in a pale grey studio, with a white ring and the label Click to lift the cover. Second, the cover blurred and rising out of the top of the frame while the pearl white car beneath shows. Third, the uncovered car with the caption Lumen GT Edition One, 99 cars, at the bottom left, Edition One in oxblood." width="1100" />

*Needs Animation Engine 1.6.24 or later.*

**See it live:** the [Cover Reveal demo page](https://demos.unysonplus.com/animation-engine/cover-reveal/) shows the
cover lifting up, a cover that slides off to the left beside one that fades, and a reveal that fills a column beside a
taller text.

## Add it

Builder palette → **Animation Engine** → **Cover Reveal**.

1. In **Photos**, upload the **Covered photo** and the **Uncovered photo**, with their alt text.
2. In **Words**, write the **Button label** and the **Caption**. Put a part of the caption in `<em>…</em>` to give it
   the second colour.
3. In **Look**, choose how the cover goes and the shape of the box.

### Taking the photos

Two photos from the same place, in the same light: one with the cover on, one without. Only the cover should change, so
the product appears exactly where it was hiding. With a generated image, make the uncovered photo first, then ask for
the same picture with a cloth over the product.

## How the cover goes

| Choice | What happens |
| --- | --- |
| **Lifts up and away** (the default) | The cover rises, squashes, leans a little, blurs and fades, as if pulled up off the product. |
| **Slides off to the left** | The cover slides off sideways and fades. |
| **Fades** | The cover simply fades away. |

In each, the product starts at 60% brightness and a little closer, and brightens and settles as the cover goes. The
caption appears a second after the click.

## Screen readers, keyboard, less motion and no JavaScript

- The button is a real button: Tab reaches it, Enter or Space lifts the cover, and it says it is pressed. Once the
  cover is off, the button goes and the keyboard moves on to the caption.
- The caption is read out when it appears.
- With **reduce motion** on, the two photos simply crossfade and the ring does not pulse.
- Without JavaScript there is no cover: the product and its caption show from the start.

## Options

### Photos

| Option | What it does |
| --- | --- |
| **Covered photo**, **Covered photo alt text** | The product under its cover. |
| **Uncovered photo**, **Uncovered photo alt text** | The same picture without the cover. |
| **Picture focus (across)**, **(down)** | Where the photos are cut when the box is a different shape: 0 keeps the left / the top. |

### Words

| Option | What it does |
| --- | --- |
| **Button label** | Under the ring. |
| **Caption** | Appears once the cover is off. `<em>` gives a part the second colour. Empty = none. |
| **Caption place** | Bottom left, centre or right. |
| **Caption colour**, **Caption second colour** | Near-black and oxblood by default: pick colours that read on the uncovered photo. |
| **Button colour** | The ring and the label text (white by default). |

### Look

| Option | What it does |
| --- | --- |
| **How the cover goes** | See above. |
| **Shape** | The photo's own shape (the default), 16:9, 3:2, 4:3, square, 4:5, or **Fill the column**: as tall as the column it is in, for a photo beside a block of text. |
| **Smallest height** | 160 to 800 px (300 by default). On screens up to 600 px wide it is not used, so the box keeps its ratio and the whole product shows (since 1.0.1). |
| **Corners** | 0 to 40 px. |
| **Background** | Shows only while the photos load. |

## Good to know

- The cover lifts once. Reloading the page covers it again.
- For a first screen that swaps products in a room, use [Showroom Stage](/animation-engine/showroom-stage). To uncover a
  picture by dragging across it, use [Wipe Reveal](/animation-engine/wipe-reveal).
