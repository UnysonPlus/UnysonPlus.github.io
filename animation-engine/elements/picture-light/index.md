---
sidebar_position: 12.94
title: Light on a Picture
slug: /picture-light
description: Moving water light or sun rays over a photo, only where you want them - below a waterline, through a window, across a wall.
---

# Light on a Picture

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Light on a Picture in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A still photo gets moving light. **Water light** is the shifting net of bright threads you see on the floor of a
pool. **Sun rays** are slow beams with floating dust, like light coming through a window or the trees. You choose
where it falls: on the whole picture, on one side of a line, inside a shape you draw, or on the white of a mask picture.

It suits travel, spas, pools, diving, drinks, and old houses or churches with tall windows.

*Needs Animation Engine 1.6.24 or later.*

<img src="/img/animation-engine/picture-light/examples.webp" alt="Four photos with light added: water light over the tiles of a pool, sun rays across a panelled room, a beam from the window of the same room drawn with a shape, and a shaft of light from a small tower window down to the floor." width="1260" />

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/picture-light/)**.

## Add it

Builder palette → **Animation Engine** → **Light on a Picture**.

1. Choose the **Picture**.
2. In **Light**, pick **Water light** or **Sun rays**, and set the **Direction**.
3. In **Where**, choose where the light falls. For a beam through a window, choose **A shape I draw** and draw over the
   area from the window to the floor.

## Picture

| Option | What it does |
| --- | --- |
| **Picture** | The photo. It is an ordinary image on the page, with its sizes for every screen. |
| **Alt text** | What the picture shows. Empty = the alt text from the Media Library. |
| **Shape** | The picture's own, 16:9, 3:2, 4:3, square, 4:5, 9:16, or the height of the screen. |
| **Keep in view** | Which part of the picture stays when the shape cuts it: the middle, top, bottom, left or right. |
| **Rounded corners** | In px. |

## Light

| Option | What it does |
| --- | --- |
| **Kind of light** | **Water light** or **Sun rays**. |
| **Colour** | A theme colour or any other. Empty = a cool white for water, a warm white for sun rays. |
| **Strength** | How bright the light is. |
| **Size** | In %. Bigger = larger ripples or wider beams. |
| **Direction** | In degrees. Sun rays: where the light comes from (0 = straight above, 90 = from the right, 270 = from the left). Water light: where it drifts to. |
| **Speed** | In %. 0 = the light stands still. |

## Where

| Option | What it does |
| --- | --- |
| **Light falls on** | **The whole picture**, **Below a line** (under a waterline), **Above a line**, **Left of a line**, **Right of a line**, **A shape I draw** or **The white of a mask picture**. |
| **Where the line is** | In % from the top (below, above) or from the left (left, right). Below a waterline the line ripples gently. |
| **Soft edge** | In % of the picture. How gently the light fades out at the edge of its area. Also softens a shape or a mask. |
| **Fade with distance** | Below a line: the water light weakens deeper down. Sun rays: the beams weaken across the picture, away from where they come in. |
| **Your shape** | Used by **A shape I draw**. Draw it with **Draw / edit shape** (the [Vector Shape](/shortcodes/media-elements/vector-shape) editor) or paste SVG code. Its filled parts get the light, and it is stretched over the whole picture. |
| **Mask picture** | Used by **The white of a mask picture**. A picture the same size as the photo: white = light, black = none, greys in between. Upload it to your own Media Library: a mask from another site cannot be read, and the whole picture is lit instead. |

## Good to know

- The light is added on top of the picture, the way light adds to what it falls on, so it shows best on mid-tone and
  dark photos. On a white wall or a bright sky there is little to add and it hardly shows.
- With reduced motion the light stands still. Without WebGL or JavaScript the picture shows on its own.
- It is drawn only while it is on screen, and set up only when it comes near it, so a page with several costs little.
- The picture is never read by the script, so photos served from another address work too.
