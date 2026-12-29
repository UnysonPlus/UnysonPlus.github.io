---
sidebar_position: 12.99997
title: Dust to Form
slug: /dust-form
description: A pinned 3D scroll scene. As the page scrolls, a cloud of pigment flies onto the surfaces of a model and turns to stone, the solid lit model fades in, and the camera moves in, under up to three captions.
---

# Dust to Form

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Dust to Form in the **Animation
Engine** group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A scroll scene that tells a "from nothing to something" story. The scene stays on screen while the visitor scrolls:
first a cloud of coloured pigment hangs in the air, then each grain flies onto the surface of a 3D model and turns to
the colour of stone as it lands, while the leftover pigment settles as a thick ribbon of ink along the floor. Then the
solid model fades in, lit by the sun, with soft shadows and fog in the distance, and the camera moves in for the last
stretch. Up to three short captions take turns at the bottom, with a thin progress line under them.

It comes with a built-in model, a **Colonnade** of stone columns (some broken) receding into the fog, and takes your
own 3D model as a `.glb` file.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** [the Dust to Form demo page](https://demos.unysonplus.com/animation-engine/dust-form/).

<img src="/img/animation-engine/dust-form/examples.webp" alt="Three moments of Dust to Form. Left: a colonnade made of grey pigment dots, with a ribbon of blue pigment along the floor, captioned Then it finds a form. Middle: the same colonnade as solid white stone with soft shadows, captioned Then we give it a room. Right: an alarm clock model in white stone with a wisp of blue pigment beside it, captioned Then it takes shape." width="1200" />

## Add it

Builder palette → **Animation Engine** → **Dust to Form**. Put it in a **full-width section** on its own (a Flexbox
with full width, or a classic section with a full-width column): the scene fills the width it is given, and it is tall
(it is as long as its scroll length). The captions line up with a 1280 px content column.

## Scene

| Option | What it does |
| --- | --- |
| **Model** | **Colonnade (built in)**, or **My own model (.glb)**. |
| **Your model** | The `.glb` file. It is scaled to fit and stood on the floor in the middle. Keep it under about 5 MB and 200,000 triangles; Draco-compressed files work. |
| **Keep the model's own colours** | Off (the default): your model turns to stone in the **Stone** colour, like the Colonnade. On: it fades in with its own materials and textures. |
| **Scroll length** | How far the visitor scrolls while the scene plays, in % of the screen height. 360 (the default) is three and a half screens. |
| **Space for a fixed header** | Keeps the scene this many pixels below the top of the window, so a sticky header does not cover it. |
| **Ink ribbon on the floor** | The leftover pigment settling as a ribbon of ink, which then fades into the distance. |
| **Pigment particles** / **On phones** / **Ribbon particles** | How many grains (in thousands). The defaults are 26,000 on computers and 11,000 on phones, plus 11,000 for the ribbon (fewer than half on phones). More looks denser and costs more. |

## Camera and light

| Option | What it does |
| --- | --- |
| **Camera move** | **Sweep** swings in from the right and ends looking straight in. **Push in** comes straight towards the model. **Orbit** circles round from the left. **Custom** uses the five points below. |
| **Custom: camera at the start / in the middle / at the end** | Where the camera is at the start, at about 60% of the scroll, and at the end. Three numbers each: across, up, towards you. |
| **Custom: looking at, start / end** | What the camera looks at, at the start and at the end. |
| **Sunlight from** | Upper left (the default), upper right, straight above, or low from the front left. The shadows fall the other way. |

For **Custom**, the Colonnade is about 4 high, its two rows stand at -1.75 and 1.75 across and run from 2.6 back to
-20; your own model is scaled to fit a ball 12 across, standing on the floor at the middle. The defaults in the fields
are the Sweep move for the Colonnade.

## Colours

| Option | Default | What it colours |
| --- | --- | --- |
| **Pigment** | blue `#2330e6` | The flying cloud and the ribbon. |
| **Landed pigment** | grey-blue `#858cb8` | What a grain turns to as it lands. |
| **Stone** | `#eceff8` | The solid model. |
| **Background and fog** | `#e6e9f3` | The scene's background; far things fade into it. Use a light colour from your page. |
| **Page colour above** | none | Optional: the colour of the section above, so the scene blends in from it instead of starting with an edge. |
| **Shadows** | `#2a3170` | The soft shadows on the floor. |
| **Light from below** | `#5560b4` | The cool light bouncing up from the floor onto the stone. |

## Captions

| Option | What it does |
| --- | --- |
| **Caption 1 / 2 / 3** | Short lines shown one at a time at the bottom. Put the words to colour in `<b>…</b>`: `Every show begins <b>as pigment.</b>` Leave one empty to skip it. |
| **Caption 2 from** / **Caption 3 from** | How far through the scroll each takes over (30% and 64% by default). |
| **Caption tag** | `p` (the default), `h2` or `h3`, when the captions are the section's headings. |
| **Caption colour** / **Coloured words** | The text colour (empty = the page's), and the colour of the words in `<b>` (empty = the pigment colour). |
| **Progress bar** | The thin line under the captions that fills as the scene plays. |
| **Fade out at the bottom** | The scene fades into the page at its lower edge. |

## How the scroll plays

| Scroll | What happens |
| --- | --- |
| 0–50% | The grains leave the cloud one after another and land on the model. |
| 42–66% | The solid model fades in. |
| 60–80% | The landed grains fade out, leaving the stone. |
| 62–100% | The camera moves from the middle point to the end point. |
| 75–100% | The ribbon fades into the distance. |

## Behaviour and limits

- **three.js is fetched only when the scene comes near the screen**, so it costs nothing on the rest of the page. It is
  the Animation Engine's own copy, the one the WebGL Object uses, and a page with both loads it once.
- **Phones** get fewer grains, a wider camera lens (so the whole model still fits a tall screen), and smaller shadow maps.
- **Reduced motion:** the grains do not swirl in the air; the scene still follows the scroll, because the visitor moves it.
- **Without JavaScript or WebGL** the captions show one under the other on the background colour, with no tall scroll.
- The scene draws only while it is on screen.
- **Your own model:** very detailed models (many hundreds of thousands of triangles) take longer to prepare, because
  the grains are placed on its surfaces when the page loads. A model with its own colours that uses see-through glass
  may look odd while it fades in.

## Tips

- Keep each caption to a few words; it is read while the picture moves.
- Set **Background and fog** to a colour close to your page and **Page colour above** to the section above, and the
  scene appears to grow out of the page.
- A model that is taller than wide (a statue, a bottle) suits **Push in**; a wide one (a building, a car) suits **Sweep**
  or **Orbit**.
