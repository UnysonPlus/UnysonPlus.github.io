---
sidebar_position: 10
title: Model Viewer (3D)
slug: /model-viewer
---

# Model Viewer

:::tip[Try it live]
Orbit a real 3D model in the **[Model Viewer playground](./playground.mdx)** — drag to rotate a
sample product model, toggle auto-rotate, pick a starting angle and field of view, and tune the
lighting (environment, tone mapping, exposure, shadows). It runs Google's real `<model-viewer>`.
:::

An interactive **3D model** (glTF / GLB) visitors can orbit, zoom and inspect — with auto-rotate, image-based lighting, a ground shadow, a poster placeholder, hotspots and optional **AR**. Powered by Google's `<model-viewer>` (vendored, loaded only when used).

## Live demo

**→ [See it in the Animation Engine demos](https://demos.unysonplus.com/animation-engine/model-viewer/)** — an interactive showcase you can explore.

## Add it

Builder palette → **Animation Engine** → **Model Viewer**. Upload a `.glb` / `.gltf` in the Media Library (the engine enables those file types) or paste a model URL.

## Options by tab

| Tab | What you configure |
| --- | --- |
| **Model** | Model URL or Media upload · Alt text · **Poster image** · Height · Material / color switcher, with a **Default variant** |
| **Camera** | Let visitors orbit / drag · Disable zoom · Disable pan · Auto-rotate (speed, delay) · Starting angle · Field of view · **Zoom-in limit** / **Zoom-out limit** · **Min / Max camera orbit** |
| **Lighting** | Environment lighting (Neutral / Legacy / Custom HDR / None) · **Show environment as background** · Tone mapping · Exposure · Ground shadow & softness |
| **Playback & AR** | Play embedded animation (clip name) · Interaction hint · **Enable AR** · AR placement (floor / wall) · AR scale |
| **Hotspots** | Add labelled hotspots (label, detail, link, 3D position) · fade behind the model |
| **Parts** | **Exploded view** (the model's parts come apart on scroll, with a button, or always) · **Glass parts** (see below) |
| **Scroll Choreography** | **Choreograph on scroll** — the model travels across the page as the visitor scrolls (see below) |
| **Styling** | Background (transparent / solid) · Margin & Padding |

## Scroll Choreography

Turn on **Choreograph on scroll** (Scroll Choreography tab) and the model leaves its box: it is pinned in a
fixed, transparent layer and its **position, rotation, size and opacity follow the scroll**, so it can drop
in, glide from corner to corner, spin and fade as the visitor scrolls past the following sections. While
it's on, drag-to-orbit and auto-rotate are off (the scroll owns the motion).

| Option | What it does |
| --- | --- |
| **Layer (z-index)** | −5…50 (default 2). The model's stacking order: give a section a *higher* z-index in its own settings to put its text in front of the model, a lower one to put it behind. |
| **Model size (%)** | 15–100 (default 60). The model box's base size, as a % of the smaller screen side; each keyframe's Scale multiplies it. |
| **Scroll length (screens)** | 1–10 (default 3). How many screen-heights of scrolling the whole choreography spans, from where the element sits. |
| **Scroll smoothing** | 0–90 (default 18). 0 locks the model to the scrollbar; higher values let it glide toward its target. |
| **Show choreography guide** | Shows a marker in the scroll for each keyframe while you set it up. Turn it off before publishing. |
| **Keyframes** | The model's pose at points in the scroll. Each has **At (scroll %)**, **X position** and **Y position** (−100…100 % of the screen), **Scale** (10–300 %), **Rotate — turntable** (−720…720°, past ±360 for several turns), **Rotate — tilt** (−80…80°), **Opacity** and **Easing** into the pose (Linear, Smooth, Ease out, Ease in). The model moves smoothly between them, in scroll order. |

## Parts: exploded view and glass

The **Parts** tab works with the separate objects a model is made of: a watch's case, dial, hands and glass, a
camera's body and lens. It can move them apart so visitors see how the product is put together (an **exploded
view**), and turn chosen parts into **glass**.

<img src="/img/animation-engine/model-viewer/exploded-watch.webp" alt="A 3D watch shown whole with a clear glass crystal over the dial, and the same watch taken apart into layers: case back, movement, case with straps, dial, hands, bezel and glass" width="975" />

### What the model needs

An exploded view needs a model built from **separate, named parts**. In Blender (or any 3D tool) that means each
piece is its own object with a clear name (`case`, `dial`, `glass`) and the model is exported as one GLB. A model
saved as a single merged mesh has nothing to pull apart. Parts are the model's top-level objects; a part made of
several pieces (a strap with its buckle) moves as one if those pieces sit under one parent object.

To see the names inside a model, turn on **Show part names**, open the page while signed in, and look in the
browser console (F12): it lists every part and material name.

The AI Dev Kit's [`blender glb`](/animation-engine/blender-tools#web-glb-for-model-viewer) exports a model this way
from Blender: it keeps every name, compresses the file, lists the parts it found (the names to type in the rows below)
and warns about parts still carrying Blender's default names.

### Exploded view

| Option | What it does |
| --- | --- |
| **Exploded view** | **Off** (default) · **On scroll**: the parts come apart as the model scrolls up the screen · **With a button**: a “Take it apart” button in the corner toggles it · **Always apart**: the model is shown taken apart. |
| **On scroll** | **Come apart and stay apart** (fully apart once the model's middle reaches the middle of the screen) or **Apart in the middle, back together as it leaves**. |
| **How the parts move** | **Stack in layers** (default): the parts lift along one direction, like a diagram of a product's layers. **Spread out from the centre**: each part moves away from the middle of the model, further the further out it sits. |
| **Direction** | For layers: **Up** (default), **Sideways** or **Towards the front**. |
| **Distance** | 10–400 % (default 80). For layers, the gap between two layers as a % of the model's size in that direction; for spread, how far the parts travel. |
| **Parts** | Optional rows that say which layer each part goes to. Each row has **Part names** (comma-separated; end a name with `*` to match every part that starts with it, e.g. `strap*`) and a **Layer** (−10…10): 0 stays in place, 1, 2, 3… go further each step, negative numbers go the other way. Names listed in one row move together. With no rows, every part gets its own layer in order of height. With rows, the parts you leave out stay where they are. |
| **Button text** | For the button: two labels separated by a vertical bar, before and after (default `Take it apart\|Put it back together`). |
| **Keep the parts in view** | On (default): the camera is framed so the model still fits when it is fully apart. The whole model then looks a little smaller. Turn it off to frame the model as it is put together. |
| **Show part names** | Lists the model's part and material names in the browser console, for signed-in visitors only. Turn it off when done. |

**Example: the watch above.** Stack in layers, direction Up, Distance 45, and these rows:
`caseback` −3 · `movement` −2 · `gear*` −1 · `dial, indices` 1 · `hour_hand` 1.5 · `minute_hand` 2 ·
`second_hand` 2.5 · `bezel` 3.5 · `crystal` 4.5. The case, lugs, crown and straps are not listed, so they stay in
place while everything else opens up and down around them.

Names are matched loosely: capitals, spaces, `_`, `.` and `-` don't matter, and a Blender copy suffix such as
`.001` still matches.

### Glass parts

| Option | What it does |
| --- | --- |
| **Glass parts** | Names of parts or materials to turn into glass, comma-separated (`crystal`, `lens*`). Blank = none. |
| **Glass tint** | The glass colour (default a very light blue). |
| **Frosted** | 0–100 (default 5): 0 is clear, higher values are more frosted and less see-through. |

The glass is see-through with reflections, so whatever is behind it shows through: the dial under a watch
crystal, or the page itself on a transparent background. It does not bend the light behind it (refraction): the
3D library draws refracting glass as a solid white shape, so a model's own refracting glass material is switched
to this look too when it is listed here.

### Limits

- Parts move in straight lines; they don't turn or follow a path.
- Everything happens in the browser on a model you already have: nothing is changed in the file.
- With **Scroll Choreography** on as well, the exploded view still follows the element's place on the page, which
  for a choreographed model is where the element sits (its start point), not where the model is drawn.
- **Reduced motion:** the parts jump between together and apart instead of sliding (on scroll, at the halfway point).

:::tip[Getting hotspot positions]
Hotspot positions (and normals) are the `x y z` values from the free model editor at [modelviewer.dev/editor](https://modelviewer.dev/editor/) — load your model there, click a point, copy the position.
:::

## Performance & accessibility

- **Loads only when used** — the model-viewer library (which bundles its own Three.js) is enqueued only on pages with a Model Viewer.
- **Compressed models:** Draco-compressed GLBs (geometry often 5 to 10 times smaller) are decoded with a copy of the
  decoder shipped with the Animation Engine (1.5.86+), downloaded only when a model needs it, so the page never calls a
  third-party server for it. [`blender glb`](/animation-engine/blender-tools) makes them. A site can point it elsewhere
  with the `fw_shortcode_model_viewer_draco_location` filter (a folder URL ending in `/`).
- **Poster image** shows while the model streams, and as a fallback when 3D isn't supported or reduce-motion is on.
- **Reduced motion:** auto-rotate is disabled automatically.
- **AR** appears as a "View in your space" button on supporting phones (WebXR / Scene Viewer / Quick Look).
