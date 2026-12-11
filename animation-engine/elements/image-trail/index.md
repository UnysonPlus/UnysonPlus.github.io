---
sidebar_position: 11.31
title: Image Trail
slug: /image-trail
description: An image trail effect for WordPress. Moving the mouse leaves a trail of your pictures behind it; on a phone they follow the finger or play by themselves. Six styles, no code.
---

# Image Trail

**Image Trail** brings your pictures to the pointer: as the mouse moves, it drops one picture after another, and each one stays for a moment and goes. It works in an area of its own or over a **whole Section**, behind the text.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/image-trail/)**.

## Where to find it

Builder palette → **Animation Engine** → **Image Trail**. It needs the Animation Engine extension, version 1.5.79 or later.

## Pictures tab

| Option | Default | What it does |
| --- | --- | --- |
| **Pictures** | — | Six to twelve work best (30 at most). They appear in order, then start again. Without any, plain colored cards are shown. |
| **Picture width (px)** | 200 | 60–420. Phones show them smaller. |
| **Shape** | As uploaded | As uploaded, square, portrait, landscape or circle. |
| **Rounded corners (px)** | 10 | 0–60. |
| **Words in the middle** | — | Optional text, when the element is on its own. |
| **Words are a** | Heading 2 | Heading 1–3 or a paragraph. |

<img src="/img/animation-engine/image-trail/pictures.png" alt="The Pictures tab of the Image Trail element" width="825" />

## Trail tab

| Style | How a picture comes and goes |
| --- | --- |
| **Pop** | Grows in at the pointer, shrinks away. |
| **Fade** | Appears and disappears softly. |
| **Drift** | Glides in from where the pointer came from, and drifts on the way it was going. |
| **Fall** | Lets go and tumbles down. |
| **Spin** | Spins in and out. |
| **Wipe** | Unveiled from the bottom, wiped away at the top. |

| Option | Default | What it does |
| --- | --- | --- |
| **Space between pictures (px)** | 90 | 30–300. How far the mouse moves before the next picture. |
| **Each stays for (seconds)** | 1.2 | 0.4–4. |
| **Lean (°)** | 8 | 0–30. Each picture leans a little, up to this much. |
| **Plays by itself** | On phones and tablets | When nobody is moving over it: on phones and tablets, everywhere, or never. |

<img src="/img/animation-engine/image-trail/trail.png" alt="The Trail tab of the Image Trail element" width="825" />

## Style tab

| Option | Default | What it does |
| --- | --- | --- |
| **Placement** | On its own | **On its own** has a **Height** and **Rounded corners**. **The whole section** follows the mouse anywhere in the Section the element is in. |
| **Pictures appear** | Behind the text | Behind or in front of the text. Links and buttons stay clickable either way. |
| **Picture strength (%)** | 100 | 10–100. Lower it to keep text on top easy to read. |
| **Background**, **Words color** | None | Their colors. |
| **Shadow under the pictures** | Yes | A soft shadow. |

<img src="/img/animation-engine/image-trail/style.png" alt="The Style tab of the Image Trail element" width="825" />

## Phones, speed and accessibility

- **On a phone** the trail follows the finger, and the page still scrolls. When nobody is touching it, it plays by itself (you can turn that off).
- The pictures load when the element comes near the screen, at a medium size. The trail stops when it is off screen.
- **Reduced motion:** visitors who ask for less motion see up to five still pictures instead.
- The pictures are decoration, so screen readers skip them. Put anything important in the text.

## Good to know

- Pictures of the same shape look calmest: set **Shape** rather than cropping them all by hand.
- For text over a whole section, try **Picture strength** 40–50 on a dark background.
- To show a picture for each item of a list, use the [Hover Image List](/animation-engine/hover-image-list).
