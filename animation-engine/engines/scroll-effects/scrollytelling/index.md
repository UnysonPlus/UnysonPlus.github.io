---
sidebar_position: 8.7
title: Scrollytelling
slug: /scrollytelling
---

# Scrollytelling

:::tip[Try it live]
Scrub a pinned-media story in the **[Scrollytelling playground](./playground.mdx)** — drag the
vertical scroll and the pinned panel swaps to each step; try all 23 CSS transitions (crossfade, zoom,
slide, flip, cube, iris, blinds, glitch…) and tune the side, transition, intensity, direction and
progress. It runs the real pin + per-step layer transitions.
:::

The scroll-story pattern of many product launch pages (and the classic "image pixel loading" reveal): **pin one column of a Section as a media panel** while the other column's **steps scroll past**, and the pinned media **transitions to match the active step**. It's the most recognizable "premium site" scroll device — a pinned visual that narrates as you read.

## Live demo

**→ [See it in the Animation Engine demos](https://demos.unysonplus.com/animation-engine/scrollytelling/)** — an interactive showcase you can explore.

## Where to find it

It's a control of the **Section** and the **Flexbox** (a pinned story only makes sense on a whole band of the page, not on a single element): open the **Section** or **Flexbox** → **Animations** tab → **Add Animation** → **Scroll** → **Scrollytelling**, then pick a style from the tile grid (remove it with the card's **×**).

It ships with the engine and loads its assets **only** on pages that use it.

## Two layouts

The **Layout** option picks how the story is built:

- **Media Panel + Steps** (the default, and the classic layout): one column pins as a media panel while the
  other column's steps scroll past. The rest of this page describes it first.
- **Full-screen Stage (scenes)**: **every column becomes a full-screen scene**. Scene 1, scene 2 and so on
  play in order as the visitor scrolls, pinned to the screen, with an optional **Backdrop** (an image
  sequence, a video or an image) scrubbing behind them. Build a Stage story with **one column per scene**.
  See [Full-screen Stage](#full-screen-stage) below.

## How it works — two columns, mapped by index

In the **Media Panel + Steps** layout, Scrollytelling rides your Section's existing **columns**. Build the Section with **two columns**:

- **One column is the media panel** (the pinned side). Its **direct children are the media layers** — stack **N images**; only the active one shows.
- **The other column is the steps** (the scrolling side). Its **direct children are the step blocks** — **N captions** (headings / text).

The mapping is **by index**: **step 1 shows media 1, step 2 shows media 2**, and so on. Just keep the counts aligned. The **Media side** option chooses which column is the pinned media (left / right / top).

:::tip[Keep each step to one element]
So the steps line up 1-to-1 with the media, make **each step a single element**. A **Special Heading** with a **CSS Class** set (Advanced tab) wraps its title + subtitle into one block — perfect for a step. If a caption renders as several sibling elements, the module still maps them proportionally, but one-element-per-step gives the cleanest pacing.
:::

## Styles

**30 transition styles** — how the pinned panel changes between steps:

| Group | Styles |
| --- | --- |
| **Fade & scale** | Crossfade, Zoom, Zoom Blur, Blur Swap, Duotone, Dissolve, Ken Burns |
| **Slide & motion** | Slide, Push, Cover, Curtain, Split, Horizontal Track |
| **3D** | Flip (3D), Cube (tumble), Tilt 3D, Page Turn |
| **Reveal / mask** | Clip Wipe, Iris, Barn Doors, Blinds |
| **FX** | Glitch, Flash, Scan (CRT), Color Shift |
| **Advanced** | Parallax Depth, Pixelate Resolve, Frame Sequence, Liquid (WebGL), Mist (WebGL), Pixel Wipe |

A few are special: **Frame Sequence** and **Horizontal Track** are driven by continuous scroll *progress* (a flipbook / filmstrip); **Liquid** is a real-time WebGL displacement warp (falls back to a plain crossfade where WebGL isn't available); **Mist** changes full-screen pictures through a cloud (see [below](#mist)); **Color Shift** hue-shifts the whole panel per step; **Pixelate Resolve** re-uses the Canvas pixel-in reveal.

## Options

| Option | Notes |
| --- | --- |
| **Media side** | Which column is the pinned media — **Media Left**, **Media Right**, or **Media Top** (stacked full-width). The other column holds the steps |
| **Media height** | Height of the pinned panel as a fraction of the viewport (60–100vh, default 100) |
| **Pin offset** | Gap from the top of the viewport where the panel pins — clears a sticky header (0–160px) |
| **Activate at** | Where in the viewport a step becomes active — its trigger line (20–80%, default 50) |
| **Transition** | Crossfade / transition duration between media states (0.2–1.2s, default 0.6) |
| **Intensity** | Strength of the chosen style — zoom amount, parallax rate, blur radius, drift distance, etc. (0–1, default 0.5) |
| **Progress indicator** | An optional step rail synced to the active step — **Dots** (default), **Bar**, **Scene menu** (Stage only, see [below](#scene-menu)) or **None**. Click a dot to smooth-scroll to that step |
| **Direction** *(directional styles only)* | For Slide / Push / Cover / Clip Wipe / Curtain — which way the transition travels: **Default**, **Up**, **Down**, **Left**, **Right** |

## Full-screen Stage

With **Layout: Full-screen Stage (scenes)**, each column of the Section is a scene that fills the screen,
and the scenes play one after another while the stage stays pinned. Elements inside a scene can be moved
across its slice of the scroll with [Scroll Keyframes](/animation-engine/scroll-keyframes). These options
apply to the Stage layout only:

| Option | Notes |
| --- | --- |
| **Scene length (screens)** | How much scrolling each scene owns: 0.5–3, default 1. Higher = slower, more cinematic pacing |
| **Hand-off to next section** | How the story ends as you scroll past it: **Hold last frame (hard cut)** (default), or **Fade to section colour (smooth)**, which dissolves the ride into this Section's background so it flows into the next section. Tip: set the Section's background colour to match the next section |
| **Hand-off starts at (%)** | Fade only: how far through the story the fade begins, 50–95 %, default 78 |
| **Backdrop (stage)** | A media layer behind the scenes, scrubbed by story progress: **None**, **Image sequence — uploaded frames** (upload the frames in order), **Image sequence — numbered URL pattern** (a URL with `%d` for the frame number, plus Frame count, First frame number and Zero-pad digits; best for long sequences), **Video (scrubbed)** (an uploaded file or a URL; the video is paused and scrubbed by the scroll), or **Image (fixed)**. Each has a **Fit**: Cover or Contain |
| **Backdrop Motion** | Moves the backdrop as the story scrubs, like a camera gliding across it: **None (fixed)**, **Pan**, **Dolly (zoom in)** or **Pan + Dolly** |
| **Pan direction** | Pan and Pan + Dolly only: Left, Right, Up or Down |
| **Motion intensity** | How far the backdrop pans and how much it zooms: 0–100, default 50 |

### Drawing over the film

Since Animation Engine 1.6.34 a Stage with an image-sequence or image backdrop tells the elements inside it where the
film is, so an element can draw over the film's last picture. [Hold to spray](/animation-engine/hold-spray) uses this. For your own code:

- The Section gets `__storyFilm`: `{ wrap, fit, count, restFrom, index, size, atEnd, hold, repaint() }`. `wrap` is the
  backdrop element (put your canvas in it, and it moves with Backdrop Motion), `size` is the shown picture's own
  `[width, height]`, and `atEnd` is true while the last picture shows.
- **A film that rests on its last picture:** to keep the last picture on screen for a while, end the frames with copies of
  it (the same picture added again in the uploaded frames, or copies of the file in a phone .zip). The rest starts at the
  first copy: that is `restFrom`, and `atEnd` is true through all of it.
- The Section sends **`upw:story-frame`** (`index`, `count`, `atEnd`) each time a different picture is drawn.
- Set `hold` to `true` to keep the film on its last picture while the visitor scrolls back (until something you draw is
  finished), then set it to `false` and call `repaint()`.

### Scene menu

The **Scene menu** shows the visitor where they are in the story: a row of scene names along the bottom of the stage, with
a line that fills as they scroll. The name of the current scene is highlighted, and clicking a name goes to that scene. Use it when
the scenes have names worth reading, such as the hours of a day, the steps of a process or the parts of a product.

<img src="/img/animation-engine/scrollytelling/scene-menu.jpg" alt="A full-screen mountain scene with a row of six scene names along the bottom; Trail is highlighted and the line above it is partly filled" width="1100" />

To turn it on, set **Layout** to **Full-screen Stage (scenes)** and **Progress indicator** to **Scene menu (names, Stage only)**. It has
two settings of its own:

| Option | Notes |
| --- | --- |
| **Scene names** | One name per line, in the order of the scenes. An empty line uses that scene's own heading; a scene with neither is called "Scene 1", "Scene 2" and so on |
| **Scene menu highlight colour** | The colour of the current name and the progress line. Empty = the text colour |
| **Show every name on phones** | On phones the menu normally shows only the current name. Switch this on to show every name as a row of buttons; a long name wraps onto a second line instead of being cut |

For example, a hotel page with six scenes could use:

```
Dawn
Breakfast
Trail
Sauna
Supper
Fire
```

- **Phones and long names:** on phones, or when the names do not all fit in the row, only the current name shows. The other scenes
  keep their piece of the line, and a tap on it still goes there. With **Show every name on phones** every name stays (1.6.33+).
- **When the scenes are stacked** instead of pinned (phones), the menu stays at the bottom of the screen on a background of its own and
  follows the scene in the middle of the screen.
- **Text colour:** white over a backdrop, otherwise the colour of the stage's text.
- **Keyboard and screen readers:** the names are real buttons in reading order, and the current one is announced.
- **Reduced motion:** the scenes are shown as a normal stack without the menu.
- **In the Media Panel + Steps layout** there are no scenes to name, so the dots show instead.

*Scene menu: Animation Engine 1.6.9 and later.*

### Mist

**Mist (WebGL)** is made for a Stage of full-screen pictures, such as the places a product belongs or the rooms of a house. When the
scene changes, a cloud bursts from a point of the picture, covers the old picture and clears on the new one. It plays at its own
pace (1.7 seconds by default) as soon as the scene changes; it does not follow the scroll, so it never stops half-way.

<img src="/img/animation-engine/scrollytelling/mist.webp" alt="Left, a full-screen picture of a red perfume spray among figs half covered by a white and peach cloud that is clearing, with the word Fig and a line of text in the middle and the scene names Salt, Fig and Cedar along the bottom. Right, the same on a phone: a green spray in a wet forest, the cloud still clearing at the bottom, with the word Cedar." width="930" />

Pick **Mist (WebGL)** in the Scrollytelling picker and set **Layout** to **Full-screen Stage (scenes)**. Each scene holds only its
words; the pictures come from the style's own list:

| Option | Notes |
| --- | --- |
| **Pictures, one per scene** | In the order of the scenes. They fill the screen behind the scenes. Empty = each scene's own first picture (shown at the largest size it offers, so set that element to a large size) |
| **Pictures for phones** | Optional, in the same order: taller or lighter pictures for screens up to 767 px wide |
| **The cloud starts at: across / down (%)** | A point in the picture, such as a spray's nozzle or a chimney. It stays on that spot of the picture at every screen size, however much of the picture the screen shows |
| **On the phone pictures: across / down (%)** | The same point on the phone pictures |
| **Cloud colour** | Empty = a warm white |
| **How long the change takes (s)** | 0.6 to 3 |

- **Words over the pictures** are white with a soft shadow, as over a backdrop.
- **The pictures load** when the story is within two and a half screens, not with the page.
- **On phones** the scenes may stack instead of pinning; the pictures then stay in view behind them and the cloud still plays at each change.
- **No WebGL, or a picture from another site** that the browser will not let the page draw: the pictures change without the cloud.
- **Reduced motion:** the scenes are shown one under the other, each on its own picture.
- It also works in the **Media Panel + Steps** layout, where it changes the panel's pictures.

*Mist: Animation Engine 1.6.33 and later.*

### Pixel Wipe

When the scene changes, a wave of small squares sweeps across the picture until it is covered, the next scene comes in
underneath, and the squares clear off it in the same direction. Like Mist, it plays at its own pace as soon as the scene
changes (twice the **Transition** length), not with the scroll. It works in both layouts: over the media panel, or over
the whole Stage.

<img src="/img/animation-engine/scrollytelling/pixel-wipe.webp" alt="Left, a media panel half way through a Pixel Wipe: dark squares cover the left of a picture and clear towards the right, beside the step headings Two and Three. Right, a full-screen Stage half way through the change: green squares scattered over a picture of a spray bottle." width="912" />

| Option | Notes |
| --- | --- |
| **Square size (px)** | 8 to 120, default 32 |
| **Square colour** | Empty = the text colour |
| **Ragged edge (%)** | 0 = a straight front; higher = a looser, scattered front. Default 50 |
| **Direction** | The way the wave travels. Default = to the right (from the left edge) |
| **Transition length** | The wave takes twice this, in and out |

- **The first scene** shows without a wipe; every change after it, forward or back, plays one.
- **On phones**, where a Media Panel's pictures stand in a stack, there is nothing to hide, so no wipe plays.
- **Reduced motion:** the scenes change without the wipe.
- The same effect on ordinary elements and sections: [Scroll Reveal › Pixel Wipe](/animation-engine/scroll-reveal#pixel-wipe).

*Pixel Wipe: Animation Engine 1.6.35 and later.*

## Set it up

1. Add a **Section** and split it into **two columns** (e.g. `1/2` + `1/2`).
2. In the **media column**, stack **N Images** (one per step). Blank the image **width/height** so they fill the panel.
3. In the **steps column**, add **N step blocks** (a **Special Heading** per step, each with a CSS Class so it's one element).
4. On the **Section** → **Animations** tab → **Add Animation** → **Scroll** → **Scrollytelling** → pick a **style**, set **Media side**, and (optionally) a **Direction** and **Progress** rail.
5. **Save** and view the page — scroll: the media panel pins while the captions scroll, and the image transitions per step.

## On a Flexbox

Everything on this page also works on a **Flexbox** (and on a Grid or Block, which are the same element). Where a Section
uses its columns, a Flexbox uses the **items placed directly inside it**:

- **Media Panel + Steps:** put **two items** in the Flexbox: one Flexbox that holds the images, and one that holds the
  steps. Give each a width (`1/2` and `1/2`), or leave both on Auto and they share the row evenly. The steps always run
  down the page, whatever direction their Flexbox is set to.
- **Full-screen Stage:** put **one item per scene**. A scene keeps its own background, direction and alignment, so a
  scene can be a row with words beside a picture, a grid, or a single centred heading. The Flexbox's own gap, padding
  and Content Width do not apply to the Stage, which always fills the screen.
- The items may also sit one level down, when the Flexbox (or Section) holds nothing but one inner Flexbox.
- **A Stage with only one scene** needs one Flexbox around that scene: outer Flexbox, then a wrapper, then the scene.
  Without the wrapper, each element of the scene would become a scene of its own. (Animation Engine 1.6.0 and later.)

Put the effect on the **outer** Flexbox, not on the items.

*Flexbox support: Animation Engine 1.5.99 and later.*

## Performance & accessibility

- **Loads only when used** — the core + base CSS ship only on pages with a Scrollytelling section, and each **style adds only its own CSS/JS partial** on demand.
- **Pure CSS pin** — `position: sticky` + one `IntersectionObserver`; no scroll library. The advanced styles add a small Canvas/WebGL partial.
- **Reduced motion** — visitors who prefer reduced motion get a clean **linear stack** (media shown statically above each step; no pin, no transitions).
- **Mobile** — below a breakpoint the pin is dropped and the story reads as a normal stack; honours the engine's **Disable heavy effects on mobile** setting (Theme Settings → Site-wide UX → Animation Engine).
- **Editor-safe** — inside the Page Builder the section shows its media + steps normally so editing stays simple; the pin/transition run on the front end.
