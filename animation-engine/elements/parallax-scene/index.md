---
sidebar_position: 11.9
title: Parallax Scene
slug: /parallax-scene
description: A layered foreground/background scene — stacked images that drift at different depths on scroll or with the pointer, reveal on entrance, sway gently, and can pin full-screen.
---

# Parallax Scene

**Parallax Scene** builds a diorama from stacked images: hills, trees, a character, clouds, and words that stand between them. Each layer drifts at its own **depth** as the page scrolls (or as the pointer moves), **reveals** with its own entrance when the scene comes into view, and can **sway** gently all the time, like leaves in a breeze. Use it for an art-directed hero, a backdrop behind content, or a full-screen scene that holds while you scroll through it.

## Where to find it

Builder palette → **Animation Engine** → **Parallax Scene**. It needs the Animation Engine extension. The edit window has two tabs: **Layers** and **Scene**.

## Layers tab

Add layers **back to front** with **Add layer**. Each layer is a **Picture** or **Words** (see [Words between the layers](#words-between-the-layers)). Usually you anchor each one to the bottom edge, give it a depth and an entrance, and optionally a sway. A transparent PNG or WebP works best, because the layers overlap.

**Position**

| Option | Default | What it does |
| --- | --- | --- |
| **Layer image** | — | The picture for this layer. |
| **Horizontal anchor** | Center | **Left**, **Center**, **Right**, or **Full width** (stretches across the scene). |
| **Offset X (%)** | 0 | Nudge sideways (−50 to 50). |
| **Vertical anchor** | Bottom | **Bottom**, **Center** or **Top**. |
| **Offset Y (%)** | 0 | Nudge up or down (−50 to 50). |
| **Width (% of scene)** | 40 | 5–140. Ignored when the anchor is Full width. |
| **Stacking (z-index)** | 1 | 0–20. Higher = in front. |
| **Flip horizontally** | No | Mirror the image. |
| **Opacity** | 100 | 0–100. |

**Motion**

| Option | Default | What it does |
| --- | --- | --- |
| **Parallax depth** | 30 | 0–100. 0 = fixed; higher = travels further on scroll (a closer, foreground layer). |
| **Entrance** | Rise up | How the layer reveals when the scene scrolls into view: **None**, **Rise up**, **Drop down**, **From left**, **From right**, **Fade**, **Scale in**. |
| **Exit** | Leave the way it entered | How it leaves as the scene scrolls back out: **Leave the way it entered** (mirrors the entrance), **Stay (parallax only)**, **Rise up**, **Drop down**, **To left**, **To right**, **Fade**, **Scale out**. |
| **Entrance / exit delay (ms)** | 0 | 0–1200. Give each layer a bigger delay to stagger them. |
| **Idle sway** | None | A gentle, always-on motion: **None**, **Sway (rotate)**, **Bob (up/down)**, **Drift (side)**. Good for foliage. |
| **Sway amount** | 3 | 0–12. |

## Words between the layers

Set a layer's **Kind** to **Words** and it holds real text instead of a picture: a headline that stands behind a person
and in front of the mountains, and moves at its own depth. Search engines and screen readers read it like any heading.

<img src="/img/animation-engine/parallax-scene/words-between-layers.webp" alt="A woman with raised arms on a rock in front of mountains. The white words ABOVE IT ALL stand behind her and in front of the mountains, on a computer and on a phone." width="1081" />

To make the picture above you need one photo, used twice:

1. **The photo with the person painted out** (the back layer): Full width, Vertical anchor Top, depth 8, entrance Fade, exit Stay.
2. **The words**: Kind **Words**, Full width, Vertical anchor Top, Offset Y 30, depth 30, stacking 2.
3. **The person cut out of the same photo** (a transparent PNG), placed exactly where they stood: Horizontal anchor Left,
   with Offset X, Offset Y and Width taken from the photo; depth 60, stacking 3.

Each layer moves by its own depth, so the person slides over the words and the words over the mountains as the page scrolls.
A cut-out tool tells you where the person sat in the photo (left, top, width as fractions): multiply by 100 for the offsets.

| Option | Default | What it does |
| --- | --- | --- |
| **Kind** | Picture | **Picture** or **Words**. |
| **Words** | — | The text. A new line starts a new line. |
| **Tag** | H2 | **H1**, **H2**, **H3** or **Paragraph**. Use H1 when these words are the page title. |
| **Size (% of the scene width)** | 12 | 2–40. The words grow and shrink with the scene, so they keep their place between the pictures on every screen. |
| **Font** | Heading font | The theme's **Heading font** or **Body font**. |
| **Weight** | 800 | 300–900. |
| **Letters** | As typed | **As typed** or **Capitals**. |
| **Letter spacing** | 0 | −10 to 30, in hundredths of the letter size. |
| **Align** | Center | **Left**, **Center** or **Right**, inside the layer's width. |
| **Colour** | White | Theme colours stay linked to Theme Settings. |

Position, depth, entrance, exit and sway work exactly as for a picture layer.

## Scene tab

| Option | Default | What it does |
| --- | --- | --- |
| **Placement** | In flow | **In flow (a band on the page)**; **Fixed to viewport bottom** (content scrolls over it); or **Pinned** (holds full-screen while you scroll, then the layers scroll up and blur away). |
| **Scene height** | `60vh` | Any CSS length: `60vh`, `480px`, or `100vh` for a full-screen hero. For Pinned, this is the held height (use `100vh`). |
| **Hold length (Pinned only)** | Comfortable (2.5×) | How long it stays pinned, as multiples of its height: **Short (1.5×)**, **Medium (2×)**, **Comfortable (2.5×)**, **Long (3.5×)**, **Epic (5×)**. |
| **Motion source** | Scroll | **Scroll**, **Pointer**, **Scroll + Pointer**, or **None (static)**. |
| **Intensity (px)** | 60 | 0–240. How far the deepest layers travel at full scroll or pointer movement. |
| **Let clicks pass through** | Yes | Recommended when the scene sits behind content. |

## Example

A forest hero: Scene height `100vh`, Placement **Pinned**, Hold **Comfortable**. Layers, back to front:

1. A sky: Full width, depth 5, entrance Fade.
2. Far hills: depth 20, entrance Rise up.
3. Trees: anchored Left and Right (two layers), depth 50, Idle sway **Sway**, amount 3.
4. A character: anchored Center, depth 80, delay 300 ms.

## Limits

- **Reduce motion:** the parallax is skipped, and the sway and entrances are frozen. The layers just show.
- The layer images are decorative (empty alt text and hidden from screen readers). Put the meaning in a Words layer, or in real text near the scene.
- With JavaScript off, every layer shows in place, without its entrance.
- Large layer images weigh the page down; size them close to how wide they actually show.
