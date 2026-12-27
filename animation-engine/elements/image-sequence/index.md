---
sidebar_position: 11.5
title: Image Sequence
slug: /image-sequence
---

# Image Sequence

Scrub through a sequence of frames as the visitor scrolls — the **product-reveal** effect (a 3D object or product spinning/assembling as you scroll). Frames load as they are needed and are drawn to a `<canvas>`.

:::tip[Try it live]
Play with every option — frames, mode, scroll length, direction, fit and background — in the **[interactive playground ⚡](./playground.mdx)** (it scrubs a real preloaded frame set on a canvas, exactly like the runtime).
:::

## Add it

Builder palette → **Animation Engine** → **Image Sequence**.

See both new modes live: **[Image Sequence demo](https://demos.unysonplus.com/animation-engine/image-sequence/)**.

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

### Lighter frames for phones

*Needs Animation Engine 1.6.8 or later.*

A phone shows the sequence much smaller, so it does not need the full pictures. Make a second zip of the same sequence with
smaller pictures, with fewer of them, or both, and upload it to **Lighter frames for phones**. Screens up to 767 px wide
load that set and never download the big one. Leave it empty and phones use the main frames.

As a guide, a 293-picture sequence of 8.4 MB became 3.0 MB for phones with every second picture at 540 px wide.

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
| **Playback** | **Mode** | **Pin & scrub** (sticks the sequence full-screen and plays it as you scroll through it) · **Scrub while in view** (plays as the element passes the viewport) · **Autoplay loop** (plays on its own, like a silent looping video) · **Drag to turn 360°** (visitors drag, swipe or use the arrow keys to turn it, like a product viewer) · **Play on arrival, then scroll** (plays the first part by itself, then follows the scroll; see [Play on arrival](#play-on-arrival-then-scroll)) |
| | **Frames per second** | *Autoplay* and *Play on arrival*: 4–60, default 24 |
| | **Loop** | *Autoplay* only: Loop (back to frame 1) · Ping-pong (forwards, then backwards) |
| | **Turn all the way round** | *Drag to turn* only: on, the last frame joins the first (a full 360° turn); off, it stops at both ends (a door opening, a lid lifting) |
| | **Also turn with the scroll** | *Drag to turn* only, off by default: the pictures turn about a third of the way while the element crosses the screen, and a drag adds to that. It shows visitors that the product can be turned. *Needs Animation Engine 1.6.20 or later.* |
| | **Scroll length (screens)** | How much scrolling the pinned sequence spans — higher = slower scrub |
| | **Smooth** | *Pin & scrub* and *Scrub while in view* only, off by default. The sequence glides to where the scroll is and each picture blends into the next. See [Smooth](#smooth). |
| | **Direction** | Forward · Reverse |
| | **Still picture** | Automatic · First · Middle · Last · End of the entrance. What visitors see when their device asks for less motion, or when JavaScript is off. |
| **Arrival** | | The settings of *Play on arrival, then scroll*, [below](#play-on-arrival-then-scroll) |
| **Frames** | **Lighter frames for phones** | Optional second zip, used on screens up to 767 px wide |
| **Style** | **Fit** | Cover (fill, crop) · Contain (letterbox) |
| | **Height** | Element height in every mode except *Pin & scrub* and *Play on arrival* (always full-screen) |
| | **Background** | Shown behind letterboxed frames |
| **Effects** | | Opacity, shadow, outline, transform and filters for the whole element |
| **Advanced** | | CSS ID, CSS class, Custom CSS (write `selector` for this element) and position. *Needs Animation Engine 1.6.8 or later.* |

## Set it up

1. Render or export your sequence as evenly-sized frames (e.g. a product rotating over ~60–120 frames).
2. Add **Image Sequence** → point it at the frames (upload or URL pattern).
3. **Pin & scrub**, set the **Scroll length**, and **Save**.
4. Scroll the page — the frames play, pinned full-screen.

## Smooth

*Needs Animation Engine 1.6.8 or later.*

Without it, each scroll step shows the nearest picture at once: exact, but a mouse wheel moves in jumps, so a few pictures
are skipped each time. With **Smooth** on, the sequence glides to the new place and blends each picture into the next, so it
looks like a film. When the scroll stops it always comes to rest on one whole, sharp picture.

Turn it on for pours, spins and other movement with few pictures. Leave it off when every picture is a separate step that
should not mix with the next, such as a set of diagrams.

## Autoplay and Drag to turn

**Autoplay loop** turns the element into a lightweight looping animation: a frame set instead of a video file, so it
plays the same in every browser, with no play button and no sound track. It pauses while it is off screen and while the
tab is hidden, so it costs nothing when nobody is looking.

**Drag to turn 360°** is the classic product spin. One drag across the full width of the element plays the whole set
once; let go mid-drag and it glides to a stop. It also works with a finger (vertical swipes still scroll the page) and
from the keyboard: focus it with Tab, then **← / →** step one frame, **Shift + ← / →** ten frames, **Home / End** jump
to the first and last frame. For a full turn, render the frames around a full circle with *Turn all the way round* on; for a
movement with two ends (a box opening), turn it off.

## Play on arrival, then scroll

*Needs Animation Engine 1.6.20 or later.*

For the top of a page: a product puts itself together when the visitor arrives, moves a little while nobody does anything,
and comes apart again as they scroll on. One set of frames does all of it, in two parts: the **entrance**, then the
**sway**.

1. Render the frames in that order: the product being built, then the finished product turning slowly one way.
2. Set **Mode** to **Play on arrival, then scroll** and open the **Arrival** tab.
3. Set **The entrance ends at** to the point where the product is finished, for example 80%.

| Arrival option | Default | |
| --- | --- | --- |
| **The entrance ends at (%)** | 100 | A percentage, so a phone set with fewer frames works too. At 100 there is no sway. |
| **Sway** | 10 s | How long the frames after the entrance take to play forth and back. 0 = it stands still. |
| **Lean with the mouse** | No | The same frames follow the mouse a little from side to side |
| **Scrolling takes it back to (%)** | 0 | How much of the entrance is left at the end of the scroll. 100 = scrolling does not change it. |
| **Grow on the way out** | 1 | Up to 3 times as large, from the point set with **across** and **down** |
| **Fade out from / Gone at** | 0 / 0 | The part of the scroll in which it fades. Both 0 = no fade. |

The entrance starts once about a second of it has loaded, and after 6 seconds at most. A visitor who scrolls before it is
over goes straight to the finished product.

**Move the words with it.** Put the element and your words in one Flexbox of their own. That Flexbox is told how far the
pictures are, for use in its Custom CSS:

| | |
| --- | --- |
| `--seq-play` | 0 to 1 while the entrance plays |
| `--seq-scroll` | 0 to 1 while the visitor scrolls on |
| `.is-seq-arrived` | A class it gets when the entrance is over |

```css
selector h1 { opacity: calc(var(--seq-play, 1) * (1 - var(--seq-scroll, 0))); }
```

Always give the finished state as the second value (`1` and `0` above): it is what visitors see who asked for less motion.

**Play it again.** Link any text or button in the same Flexbox to `#replay`.

## Performance & accessibility

- **Frames load step by step.** The picture in view comes first. The rest start when the element is within about two screens of the visitor: a few spread over the whole sequence, then the ones in between, so it can be scrubbed early and sharpens as it fills in. A sequence far down the page costs one picture until then.
- **The pictures are drawn by a background worker** (since Animation Engine 1.6.30), so a playing film does not hold the page up on devices without a graphics chip. The film looks and plays the same. Browsers that cannot do this, pictures from another site and the Live Editor use the page's own drawing, as before. See [Performance](/animation-engine/performance).
- **Reduced motion** shows a single picture (the one chosen in **Still picture**) and downloads only that one: no scrubbing, no autoplay, no entrance (a `#replay` link is hidden).
- **Without JavaScript**, the same still picture shows in place of the sequence.
- *Drag to turn* still answers the visitor's own drag under reduced motion, since they start it.
- *Drag to turn* is keyboard-reachable and announces itself as a 360° viewer to screen readers.
- For long sequences prefer the **URL pattern** (no per-file uploads) or a zip, reasonably compressed frames, and a lighter set for phones.
