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

See both new modes live: **[Image Sequence demo](https://demos.unysonplus.com/image-sequence-player/)**.

## Frames

Pick **Frames from**:

- **A zip of frames**: one `.zip` with all the pictures. The easiest way for any length. See [Upload a zip](#upload-a-zip).
- **Uploaded frames** — upload the frames in order (drag to reorder). Best for short sequences.
- **Numbered URL pattern** — a template with `%d` where the frame number goes (e.g. `https://site.com/seq/frame_%d.jpg`), plus **count**, **start number**, and **zero-pad digits**. Best for long (100+) sequences without uploading each file.

### Upload a zip

*Needs Animation Engine 1.5.63 or later.*

1. Number the pictures (`frame-1.webp`, `frame-2.webp` … `frame-60.webp`) and zip them. A folder inside the zip is fine.
2. In the element, set **Frames from** to **A zip of frames** and upload the zip to **Frames zip**.
3. Save and view the page. The frames play in the order of their names (`frame-2` comes before `frame-10`).

The zip stays one item in the Media Library, so 60 frames do not become 60 items. Replace the zip and the new frames are
used; delete it and its frames go too.

| Limit | |
| --- | --- |
| Pictures | WebP, JPG, PNG or AVIF. Anything else in the zip is left out. |
| Frames | Up to 600 |
| Size | Up to 8 MB a frame and 250 MB unpacked, and your host's own upload limit for the zip |

If something is wrong with the zip, the element says what in the page builder; visitors see nothing in its place. On a
multisite network, the network admin may need to add `zip` to **Network Settings → Upload file types**.

### Make the frames in Blender

With the AI Dev Kit and [Blender](https://www.blender.org) 4.2 or later (free), one command turns a 3D model full circle
and gives you the zip:

```
node studio-cli.mjs blender frames speaker.glb --frames 60 --out speaker.zip
```

It takes a `.blend`, GLB, glTF, FBX, OBJ, STL, PLY or USD file, or a Blender Python script, so you can also ask your AI
agent: *"Make a 360° spin of speaker.glb for an Image Sequence."* The pictures have a see-through background, so the
element's **Background** colour shows behind the product.

| Setting | Default | |
| --- | --- | --- |
| `--frames` | 48 | How many pictures. 36 to 72 suit a full turn. |
| `--width`, `--height` | 1000 | Pixels |
| `--turn` | 360 | Degrees turned. Less than 360 for a part turn (switch off *Turn all the way round*). |
| `--elevation` | 14 | How far above the object the camera is, in degrees |
| `--margin` | 1.08 | Space round the object. 1 fills the picture. |
| `--quality` | 82 | WebP quality, 1 to 100 |
| `--animation` | | Use the model's own animation instead of turning it |

As a guide, 60 frames of a simple product at 1000 × 900 came to 1 MB and took about 4 minutes. Try `--frames 8` first:
it also saves a preview picture.

## Options

| Tab | Option | Notes |
| --- | --- | --- |
| **Playback** | **Mode** | **Pin & scrub** (sticks the sequence full-screen and plays it as you scroll through it) · **Scrub while in view** (plays as the element passes the viewport) · **Autoplay loop** (plays on its own, like a silent looping video) · **Drag to turn 360°** (visitors drag, swipe or use the arrow keys to turn it, like a product viewer) |
| | **Frames per second** | *Autoplay* only: 4–60, default 24 |
| | **Loop** | *Autoplay* only: Loop (back to frame 1) · Ping-pong (forwards, then backwards) |
| | **Turn all the way round** | *Drag to turn* only: on, the last frame joins the first (a full 360° turn); off, it stops at both ends (a door opening, a lid lifting) |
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
to the first and last frame. For a full turn, render the frames around a full circle with *Turn all the way round* on; for a
movement with two ends (a box opening), turn it off.

## Performance & accessibility

- **Preloaded** frames drawn to a canvas for flicker-free scrubbing; loads only on pages that use it.
- **Reduced motion** shows a single static frame (no scrubbing, no autoplay). *Drag to turn* still answers the visitor's own drag, since they start it.
- *Drag to turn* is keyboard-reachable and announces itself as a 360° viewer to screen readers.
- For long sequences prefer the **URL pattern** (no per-file uploads) and reasonably compressed frames.
