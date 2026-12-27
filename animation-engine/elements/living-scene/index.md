---
sidebar_position: 12.995
title: Living Scene
slug: /living-scene
description: A photo that comes alive - a koi pond whose water bends the picture, light moving on the floor, fish that dart away from the pointer and lily pads pushed by the ripples.
---

# Living Scene

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Living Scene in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A photo that comes alive. The first design is a **koi pond**: slow waves bend the pond floor as if you were looking
through the surface, lines of light move across the stones, koi swim with bending bodies and soft shadows, lily pads
bob on the surface, and the pointer leaves ripples that push the pads and send the fish darting away.

It is **one engine with many designs**. A scene is made of layers (the picture, the water, the light, the creatures,
what floats, and what the pointer does), each with its own settings, and a design is a ready-made set of them. More
designs are planned: see the [roadmap](/animation-engine/roadmap#phase-14).

It suits spas, gardens, hotels, restaurants, travel and nature brands: any site whose opening picture could move.

*Needs Animation Engine 1.6.24 or later.*

<img src="/img/animation-engine/living-scene/koi-pond-real.webp" alt="A koi pond seen from above: green and turquoise stones under rippled water, five koi in orange, white, black and gold, and lily pads with pink flowers round the edges" width="660" />

## Add it

Builder palette → **Animation Engine** → **Living Scene**.

1. Leave **Design** on **Koi pond**. It works at once with its own picture of a pond floor.
2. To use your own photo, choose a **Picture**: a floor seen from straight above works best (stones, sand, tiles).
   Set the **Focal point** to the part that must stay in view when a phone crops it.
3. Choose the **Placement**:
   - **Inline element**: a block of its own, with a **Height**.
   - **Section background**: the scene fills its section, behind the heading and buttons you put in the same section.
     Size it with the section's **Min Height**.

## Scene

| Option | What it does |
| --- | --- |
| **Design** | The ready-made scene. Every part of it can be changed in the other tabs. |
| **Picture** | The photo the scene is drawn on. Empty = the design's own picture. |
| **Focal point across / down (%)** | The part of the picture that stays in view when the screen crops it. |
| **Placement** | Inline element (with a **Height** in px, 560 by default) or Section background. |

## Water & light

| Option | What it does |
| --- | --- |
| **Water** | Slow waves bend the picture, as if seen through the surface. |
| **Number of waves** | 4 to 30 (18). More waves = a busier, smaller ripple. |
| **Wave speed** | 0.1 to 3 (1). |
| **Wave height** | 0 to 2 (1). Also sets how bright the glints on the surface are. |
| **How much the picture bends** | 0 to 2 (1). |
| **Light on the floor** | Moving lines of light, like sun through the water. |
| **Light strength** / **Light pattern size** | How bright the lines are, and how large their pattern is. |
| **Water tint** | A colour mixed lightly over the floor. Empty = the design's tint. |

## Creatures

| Option | What it does |
| --- | --- |
| **Creatures** | Koi, or None. |
| **How many** | 1 to 12 (5). Phones show about half. |
| **Size** / **Speed** | 0.4 to 2.5 and 0.2 to 3 (both 1). |
| **Koi colours** | Mixed (orange, white, black, gold), Red and white, Gold, or White and black. |
| **Your own fish picture** | Optional: one fish seen from straight above, head pointing right, on a transparent background (PNG or WebP). Every fish then uses it. Empty = the koi pictures for the colours above. |
| **Depth** | How deep they swim: deeper = paler, and further from their shadow on the floor. |
| **Shadow strength** | How dark their shadows are. |

Each koi is a real koi picture, drawn in thin slices along a bending spine, so the fish bends along its length as it
turns and swims (the tail bends most) and casts a soft shadow of its own shape on the floor below it. The lily pads and
water lilies are real pictures too, in three shades so no two pads look alike; a **Flower colour** other than the
default tints the water lily picture.

## Floating

| Option | What it does |
| --- | --- |
| **On the surface** | Lily pads, or Nothing. |
| **How many** / **Size** | 1 to 16 (7), and their size. They sit round the edges, so the middle stays clear for a heading. |
| **Flowers** / **Flower colour** | A water lily on some of the pads, and its colour. |

## Pointer

| Option | What it does |
| --- | --- |
| **Ripples** | The pointer leaves rings on the water, and the rings push the lily pads, which drift back. |
| **The creatures** | Dart away from the pointer, come to it, or ignore it. |
| **Drop a pebble on click** | A click or a tap drops a bigger ring that scatters the fish. |
| **Depth with the pointer** | The floor shifts a little against the surface as the pointer moves. 0 = off. |

On a phone there is no pointer that hovers, so the scene lives by itself, and a tap drops a pebble.

<img src="/img/animation-engine/living-scene/koi-pond-real-phone.webp" alt="The koi pond on a phone: the same pond in a tall frame with fewer koi and the pads round the edges" width="195" />

## Quality and speed

| Option | What it does |
| --- | --- |
| **Quality** | Auto (sharp on a strong computer, lighter on a phone or a weak device), High, Medium or Low. |
| **Load the picture first** | Yes when the scene is the first thing on the page: the picture then loads before anything else. |

- **The picture shows at once.** It is an ordinary image on the page, so it loads first and search engines see it. The
  scene is drawn over it and fades in when its first frame is ready.
- **Only what a scene uses is loaded.** The koi and the lily pads are separate small files, loaded only when the scene
  has them. A scene further down the page starts only when it comes near the screen.
- **It stops when it is off screen** or the tab is hidden, and keeps its drawing size within limits on sharp screens.
  If a device cannot keep up, it draws smaller by itself.
- **Less motion:** visitors who ask their device for less motion see the still picture. So do browsers without WebGL.
- **Screen readers** skip it: it is decoration. Put the words that matter in a heading beside it or over it.

## Tips and limits

- Use one Living Scene per page, as the opening picture or one strong section. Each one draws every frame.
- A photo from straight above looks right; a photo taken at an angle makes the waves and fish look wrong.
- Light floors (sand, pale stones) show the light lines best; very dark floors hide them.
