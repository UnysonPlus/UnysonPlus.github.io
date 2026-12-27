---
sidebar_position: 4.9
title: Scroll Reveal
slug: /scroll-reveal
---

# Scroll Reveal

:::tip[Try it live]
Play with the reveals in the **[Scroll Reveal playground](./playground.mdx)**: the basic clip-path
wipes and the Canvas **Pixelate In**, with live duration / delay / easing (and coarseness / steps /
speed for Pixelate). Hit **Replay** to watch it un-mask again.
:::

**Un-mask an element**, the engine's one reveal system. **27 styles** in five kinds, per element, no library:

- **20 clip-path wipes**: directional wipes, diagonals, splits, shapes that grow from the centre, and strips.
- **3 edge reveals** (new in Animation Engine 1.5.81): **Scan**, a band of dissolving pixels behind a glowing
  line; **Cloud Cut**, a billowing cloud edge; and **Soft Edge**, a feathered wipe. Each travels up, down,
  left or right.
- **2 image reveals**: **Pixelate In** resolves an image from chunky pixel blocks to sharp, and
  **Dissolve In** fills it in block by block in random order.
- **Pointer Reveal** (1.5.81): only a soft circle around the pointer shows the element.
- **Pixel Wipe** (1.6.35): a wave of squares covers the element, then clears off it. See [below](#pixel-wipe).

Most styles can **play once** as the element scrolls into view, or **follow the scroll**, opening as you
scroll down and closing again as you scroll back.

## Live demo

**→ [See it in the Animation Engine demos](https://demos.unysonplus.com/animation-engine/scroll-reveal/)** — an interactive showcase you can explore.

## Where to find it

It's a **per-element** control: open any element (Section, Column, or a leaf like a heading, image or icon box) → **Animations** tab → **Add Animation** → **Scroll** → **Scroll Reveal**, then pick a style from the tile grid (it has a search box; hover a tile to preview it larger). Remove it with the card's **×**.

The module ships with the engine and loads its runtime **only** on pages that actually use a reveal — and only the one style's CSS/JS.

## The styles

**26 styles**:

| Style | What it does |
| --- | --- |
| **Wipe Left / Right / Up / Down** | The element's `clip-path` opens from one edge — a clean directional wipe. |
| **Diagonal**, **Diagonal (top-right)**, **Diagonal (bottom-left)**, **Diagonal (bottom-right)** | A corner-to-corner polygon wipe, from each of the four corners. |
| **Split Horizontal** / **Split Vertical** | Opens from the middle line outward, like doors (left and right, or top and bottom). |
| **Iris (circle)** | A circle grows from the centre outward. |
| **Box Expand**, **Rounded Box**, **Diamond**, **Ellipse**, **Triangle** | That shape grows from the centre until it uncovers the whole element. |
| **Chevron** | An arrow-shaped wipe that sweeps in from the left edge. |
| **Corner Iris** | A circle grows out of the top-left corner. |
| **Blinds (strips)** / **Bars (strips)** | The element opens as a set of strips: horizontal ones like venetian blinds, or vertical bars. |
| **Pixelate In** *(images)* | Canvas 2D pixel-resolve — the image draws at a fraction of its size with smoothing off (blocks), then steps up to full resolution. Best on an element with an `<img>`. |
| **Dissolve In** *(images)* | Canvas 2D random-block reveal — the image starts empty and its blocks fill in, in random order, until it is whole. Best on an element with an `<img>`. |
| **Scan** | A scan line sweeps across with a strip of dissolving pixels behind it, and the element appears behind the strip. |
| **Cloud Cut** | The element is uncovered by a billowing cloud edge, like clouds parting. |
| **Soft Edge** | A wipe with a feathered edge instead of a hard line. |
| **Pointer Reveal** | Hidden except for a soft circle that follows the pointer. |
| **Pixel Wipe** | A wave of squares sweeps across and covers the element, then the squares clear off it in the same direction, leaving the element in place. Works on anything: pictures, headings, whole groups. |

## Options

**The 20 clip wipes** share these options:

- **Play** *(all but Blinds and Bars)*: once when it scrolls into view (default), or
  [follow the scroll](#follow-the-scroll).

- **Duration (s)** — how long the wipe takes (0.2–2s). The default is **0.7s**, and that is
  deliberately brisk: a long wipe means a longer stretch where the element is still mostly
  clipped, and on a photo that reads as *an image that hasn't loaded* rather than as an effect.
  If you push this past about a second, scroll the page afterwards and check how it feels on
  arrival, not just in the editor.
- **Delay (s)** — wait after the element enters view before it starts.
- **Easing** — Ease / Ease Out / Ease In Out / Linear / Smooth-out (default) / Overshoot.
- **Replay on scroll** — re-run the wipe every time the element re-enters the viewport (otherwise it plays once).

**Pixelate In** has its own set (a stepped resolve has no easing):

- **Block coarseness (px)** — size of the starting pixel blocks (larger = chunkier start): 20–200, default 100.
- **Steps** — how many resolution steps from blocks to sharp: 3–8, default 5.
- **Step speed (ms)** — time per step: 40–300, default 80.
- **Replay on scroll** — re-run the resolve on re-entry.

**Dissolve In** has its own set too:

- **Block size (px)** — size of each dissolve block (smaller = finer grain): 8–80, default 24.
- **Batch speed (ms)** — the gap between each batch of blocks appearing: 10–120, default 40.
- **Replay on scroll** — re-run the dissolve on re-entry.

## Edge reveals: Scan, Cloud Cut, Soft Edge

<img src="/img/animation-engine/scroll-reveal/scan.webp" alt="Scan reveal half way: a photo shown above a glowing cyan line, with a band of scattered pixels below it" width="800" />

**Scan** sweeps a glowing line across the element. Behind the line a band of pixels dissolves in, thinning out
toward the hidden side, so the picture seems to be read in by a scanner.

<img src="/img/animation-engine/scroll-reveal/cloud-cut.webp" alt="Cloud Cut half way: the photo uncovered from the bottom up, its top edge shaped like soft clouds" width="800" />

**Cloud Cut** uncovers the element with a soft, billowing cloud edge, a gentle way to bring in a photo or a
whole section.

<img src="/img/animation-engine/scroll-reveal/soft-edge.webp" alt="Soft Edge half way: the photo uncovered from the left with a wide feathered edge" width="800" />

**Soft Edge** is a plain wipe with a feathered edge.

All three share these options:

- **Direction**: *Downward (from the top)*, *Upward (from the bottom)*, *To the right (from the left)* or
  *To the left (from the right)*. Scan starts downward, Cloud Cut upward and Soft Edge to the right.
- **Play**: *Once, when it scrolls into view* (default) or *Follow the scroll* (see below).
- **Duration (s)**: 0.3 to 3. Defaults: Scan 1.2, Cloud Cut 1.4, Soft Edge 0.9.
- **Delay (s)**, **Easing** and **Replay on scroll**, as for the wipes.

And each has its own:

- **Scan**: **Dissolve band (px)**, how deep the strip of dissolving pixels is (20 to 300, default 90);
  **Pixel size (px)** (3 to 30, default 8); **Scan line colour** (default a light cyan; leave it empty for no
  line).
- **Cloud Cut**: **Cloud size (px)**, how tall the cloud edge is (40 to 400, default 200). Larger clouds suit
  full-width sections; smaller ones suit cards.
- **Soft Edge**: **Feather (px)**, how wide the fade is (10 to 400, default 120).

<img src="/img/animation-engine/scroll-reveal/scan-left.webp" alt="Scan travelling to the left with a gold line and larger pixels" width="800" />

*Scan travelling to the left, with a gold line, 12px pixels and a 160px band.*

## Follow the scroll

Every clip wipe (except the two strip styles, Blinds and Bars) and every edge reveal has a **Play** option. Set it
to **Follow the scroll** and the reveal is tied to the scroll position instead of a timer: it starts as the
element's top comes up from the bottom of the screen, is fully open once that top reaches about 40% from the
top of the screen, and closes again when the visitor scrolls back. Duration, delay, easing and replay do nothing
in this mode. It suits big pictures and section-wide reveals that you want the reader to "drive".

## Pointer Reveal

<img src="/img/animation-engine/scroll-reveal/pointer-reveal.webp" alt="Pointer Reveal: an empty area with a soft circle showing part of the photo where the pointer is" width="800" />

The element is hidden except for a soft circle around the pointer, like a torch over a dark picture. Use it on
something decorative, such as a picture laid over another picture or a hidden detail in a hero. Don't use it on
text that people need to read.

- **Circle size (px)**: the circle's radius, 40 to 400, default 140.
- **Soft edge (%)**: 0 is a hard circle; 100 fades all the way from the centre. Default 40.
- **Follow speed**: how quickly the circle catches up with the pointer, 0.05 to 1 (1 = at once). Default 0.2.
- **When the pointer leaves**: *The circle closes* (default) or *The circle stays where it was*.
- **On phones and tablets**: touch screens have no pointer to hover with, so by default they **show the element
  whole**. Choose *The circle follows a finger* to keep the effect: a tap opens the circle where the finger
  touched, and it stays there, even while the page scrolls, until the next tap (a tap outside the element
  closes it). A dragging finger scrolls the page, so the circle cannot follow a drag far.

## Pixel Wipe

<img src="/img/animation-engine/scroll-reveal/pixel-wipe.webp" alt="Three moments of a Pixel Wipe on a phone: dark squares cover a picture from the top down, then clear off it from the top down, then the picture of a spray bottle stands whole." width="609" />

A wave of small squares sweeps across the element until it is covered, the element appears underneath, and the
squares clear off it in the same direction. The front of the wave is ragged, so it reads as pixels rather than a
straight wipe. It plays once when the element comes into view (a sixth of it on the screen), at its own pace.

| Option | Notes |
| --- | --- |
| **Square size (px)** | 8 to 120, default 28 |
| **Square colour** | Empty = the element's text colour. A brand colour or the next section's background colour work well |
| **Direction** | Left to right (default), right to left, bottom to top, top to bottom |
| **Ragged edge (%)** | 0 = a straight front; higher = a looser, scattered front. Default 50 |
| **Duration (s)** | The whole wipe, in and out: 0.3 to 4, default 1.2. The element appears half way through |
| **Replay on scroll** | Run it again each time the element comes back into view |

- **Where:** on any element's Scroll Reveal picker, and on Sections and Flexboxes.
- **Reduced motion:** a plain fade.
- **Without the script** (or in the editor) nothing is hidden: the element simply shows.
- The squares are drawn on one `<canvas>` laid over the element while the wipe runs, and cleared at the end.
- Scrollytelling has the same change between its scenes: see [Scrollytelling › Pixel Wipe](/animation-engine/scrollytelling#pixel-wipe).

*Pixel Wipe: Animation Engine 1.6.35 and later.*

## How it works

The clip wipes are pure **CSS `clip-path`**: the element starts clipped (per direction) and the runtime adds an `is-in` class when the layout box scrolls into view, transitioning the clip to full. (A plain IntersectionObserver can't be used — a zero-area clip reports ratio 0 — so a passive, rAF-throttled scroll check on the *layout* box is used instead.)

The wipe **starts the moment the element's top edge comes up over the bottom of the screen**, so
you watch it open as it scrolls into view, whichever way you are scrolling. (An earlier version
started it well below the screen so it would be finished before the reader arrived; that ran most
reveals off-screen when scrolling down, and they were only seen when scrolling back up.) With
**Replay** on, an element is hidden again only once it is wholly off the screen, never while you
can see it.

If you scroll fast, an element can reach the middle of the screen still part-way open. A shorter
**Duration** (0.6–0.9s) keeps up with brisk scrolling. **Pixelate In** draws the `<img>` onto a `<canvas>` with image-smoothing off and steps the resolution up; **Dissolve In** draws it onto a `<canvas>` that starts empty and fills its blocks in random order. The edge reveals draw two CSS mask layers, a texture strip (the pixels, the clouds or the feather, made once per
element as a small SVG) and a solid block behind it, and move them together; once the reveal finishes the mask is
removed, so a revealed element costs nothing more. **Follow the scroll** turns a wipe's start and end shapes
into a paused animation whose time is the scroll position.

Everything honours **reduce motion**: the element is shown at once, fully revealed. The one exception is
**Pointer Reveal**, which keeps working because the visitor moves it themselves.
