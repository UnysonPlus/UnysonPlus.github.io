---
sidebar_position: 12.996
title: Living Grass
slug: /living-grass
description: A field of 3D grass that sways in the wind and bends away from the pointer, then springs back - behind a headline or round a product.
---

# Living Grass

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Living Grass in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A field of 3D grass seen from just above it. Every blade is drawn on its own: the wind rolls across the field in slow
gusts, so lighter waves of tips travel through it, and the grass bends away from the pointer and springs back, with a
little overshoot, once the pointer has moved on. The far grass fades into the sky at the horizon.

It suits gardens, farms, golf, camping and outdoor brands, and seasonal pages: put a headline over it, or stand a
product on the mound in the middle.

**See it live:** the [Living Grass demo](https://demos.unysonplus.com/animation-engine/living-grass/).

*Needs Animation Engine 1.6.24 or later.*

<img src="/img/animation-engine/living-grass/meadow.webp" alt="A green meadow under a pale blue sky, rolling hills of grass to the horizon, with a parted strip on the right where the pointer has passed" width="660" />

## Add it

Builder palette → **Animation Engine** → **Living Grass**.

1. It works at once: a green meadow on rolling hills under a blue sky.
2. Choose the **Placement**:
   - **Inline element**: a block of its own, with a **Height**.
   - **Section background**: the field fills its section, behind the heading and buttons you put in the same section.
     Size it with the section's **Min Height**.
3. Pick the **Ground**, the colours and the wind (below).

The horizon sits a little above the middle of the box, so a heading near the top stands on the sky.

## Settings

| Tab | Setting | What it does |
|---|---|---|
| Field | **Ground** | **Flat** (a plain field to the horizon), **Rolling hills** (the default) or **A mound in the middle**, a rise to stand a product on. |
| Field | **Grass height** · **Blade thickness** | Taller or shorter, thinner or wider blades. |
| Field | **How thick the field is** | The number of blades. Phones always draw fewer. |
| Field | **Colour at the roots** · **Colour at the tips** | Each blade runs from the root colour to the tip colour. Dark green to straw gives a summer field; olive to gold, a wheat field. |
| Field | **Colour variety** | How much the blades differ: 0 = all alike, 1 = a mixed meadow with some yellower blades. |
| Sky | **Behind the grass** | **A sky** in two colours, or **Nothing**, so the section's own background shows above the field. |
| Sky | **Sky at the top** · **Sky at the horizon** | The sky's two colours. The far grass fades into the horizon colour, so the two always meet softly. |
| Wind & pointer | **Wind** | How far the grass leans. 0 = still air (the pointer still parts it). |
| Wind & pointer | **Wind speed** | How fast the gusts roll across the field. |
| Wind & pointer | **Bend away from the pointer** · **Pointer reach** | The grass parts round the pointer and springs back after it; Pointer reach sets how wide the parting is. |
| Placement | **Placement** · **Height** | See above. |
| Placement | **Picture without WebGL** | Shown where the field cannot be drawn (very old browsers), and to visitors who ask for less motion. |
| Placement | **Quality** | **Auto** draws a full field on a strong computer and far fewer blades on a phone or a weak device. High, Medium and Low fix it. |

## How it behaves

- **On phones** the field has fewer blades and the finger parts the grass as it moves.
  <img src="/img/animation-engine/living-grass/meadow-phone.webp" alt="The meadow on a phone, the grass parted in a curve where a finger passed" width="195" />
- **Less motion:** visitors who ask their device for less motion see one still frame of the field (or your
  **Picture without WebGL**, when you chose one). Nothing moves.
- **Off screen** it stops drawing, and it starts only when it comes near the screen, so a field lower down costs
  nothing until then.
- **On a slow device** it thins the field by itself until it runs smoothly.
- It is decoration: screen readers skip it, so put the message in real text.

## Tips

- Use **one** per page, as the hero or one strong section: it draws every frame while on screen.
- Over a headline, dark text on the sky reads best; keep the heading in the top third.
- For a product, choose **A mound in the middle** and put the product picture in the same section, centred.
- To match a brand, change the root and tip colours rather than the sky: a blue-green field under a pale sky still
  looks like grass.
