---
sidebar_position: 11.5
title: Image Sequence
slug: /image-sequence
---

# Image Sequence

Scrub through a sequence of frames as the visitor scrolls — the **product-reveal** effect (a 3D object or product spinning/assembling as you scroll). Frames are preloaded and drawn to a `<canvas>`.

:::tip[Try it live]
Play with every option — frames, mode, scroll length, direction, fit and background — in the **[interactive playground ⚡](./playground.mdx)** (it scrubs a real preloaded frame set on a canvas, exactly like the runtime).
:::

## Add it

Builder palette → **Animation Engine** → **Image Sequence**.

## Frames

Pick **Frames from**:

- **Uploaded frames** — upload the frames in order (drag to reorder). Best for short sequences.
- **Numbered URL pattern** — a template with `%d` where the frame number goes (e.g. `https://site.com/seq/frame_%d.jpg`), plus **count**, **start number**, and **zero-pad digits**. Best for long (100+) sequences without uploading each file.

## Options

| Tab | Option | Notes |
| --- | --- | --- |
| **Playback** | **Mode** | **Pin & scrub** (sticks the sequence full-screen and plays it as you scroll through it) · **Scrub while in view** (plays as the element passes the viewport) · **Autoplay loop** (plays on its own, like a silent looping video) · **Drag to turn 360°** (visitors drag, swipe or use the arrow keys to turn it, like a product viewer) |
| | **Frames per second** | *Autoplay* only: 4–60, default 24 |
| | **Loop** | *Autoplay* only: Loop (back to frame 1) · Ping-pong (forwards, then backwards) |
| | **Wrap around** | *Drag to turn* only: on, the last frame joins the first (a full 360° turn); off, it stops at both ends (a door opening, a lid lifting) |
| | **Scroll length (screens)** | How much scrolling the pinned sequence spans — higher = slower scrub |
| | **Direction** | Forward · Reverse |
| **Style** | **Fit** | Cover (fill, crop) · Contain (letterbox) |
| | **Height** | Element height in every mode except *Pin & scrub* (which is always full-screen) |
| | **Background** | Shown behind letterboxed frames |

## Set it up

1. Render or export your sequence as evenly-sized frames (e.g. a product rotating over ~60–120 frames).
2. Add **Image Sequence** → point it at the frames (upload or URL pattern).
3. **Pin & scrub**, set the **Scroll length**, and **Save**.
4. Scroll the page — the frames play, pinned full-screen.

## Autoplay and Drag to turn

**Autoplay loop** turns the element into a lightweight looping animation: a frame set instead of a video file, so it
plays the same in every browser, with no play button and no sound track. It pauses while it is off screen and while the
tab is hidden, so it costs nothing when nobody is looking.

**Drag to turn 360°** is the classic product spin. One drag across the full width of the element plays the whole set
once; let go mid-drag and it glides to a stop. It also works with a finger (vertical swipes still scroll the page) and
from the keyboard: focus it with Tab, then **← / →** step one frame, **Shift + ← / →** ten frames, **Home / End** jump
to the first and last frame. For a full turn, render the frames around a full circle with *Wrap around* on; for a
movement with two ends (a box opening), turn it off.

## Performance & accessibility

- **Preloaded** frames drawn to a canvas for flicker-free scrubbing; loads only on pages that use it.
- **Reduced motion** shows a single static frame (no scrubbing, no autoplay). *Drag to turn* still answers the visitor's own drag, since they start it.
- *Drag to turn* is keyboard-reachable and announces itself as a 360° viewer to screen readers.
- For long sequences prefer the **URL pattern** (no per-file uploads) and reasonably compressed frames.
