---
sidebar_position: 18
title: Blender tools
description: Make 3D for your Unyson+ pages in Blender with your AI agent - a compressed GLB that keeps its named parts for Model Viewer, a room with its lighting baked in for an Explorable Scene, a seamless looping hero video for a Section background, and a frame set for Image Sequence.
keywords: [blender, glb, draco, model viewer, baked lighting, lightmap, explorable scene, 3d room, exploded view, hero video, background video, loop, image sequence, ai agent]
---

# Blender tools for your pages

The AI Dev Kit runs Blender in the background (no window, no add-on) and turns a model into the files four
Animation Engine features need. You ask your AI agent (Claude Code, Cursor and the like; each has its own plan), or
run one command yourself. The model can come from a Blender script the agent writes, a `.blend` you saved, or a GLB,
FBX, OBJ, STL, PLY or USD file.

| Export | What you get | Where it goes on the page |
|---|---|---|
| **Web GLB** (`blender glb`) | A compressed `.glb` that keeps every part's name | [Model Viewer](/animation-engine/model-viewer), and its [Parts tab](/animation-engine/model-viewer#parts-exploded-view-and-glass) to take the model apart |
| **Baked scene** (`blender glb --bake`) | The same `.glb`, with every light painted into one picture and the cameras kept | [Explorable Scene](/animation-engine/explorable-scene): a room visitors fly through |
| **Looping hero video** (`blender loop`) | An MP4, a WebM and a poster picture that loop with no jump | A Section's **Background > Video** |
| **Frame set** (`blender frames`) | A zip of numbered see-through WebP pictures | [Image Sequence](/animation-engine/image-sequence) (drag to turn, scroll, autoplay) |

All of them need Blender 4.2 or later on your computer (the kit finds it) and FFmpeg (the kit installs it). The
[live demo](https://demos.unysonplus.com/animation-engine/model-viewer/) shows the first two with one watch model.

## Web GLB for Model Viewer

`blender glb` exports a model for a web page:

- **Every part keeps its name and place.** Model Viewer's Parts tab moves the model's top-level objects, and its glass
  setting finds glass by name, so names matter. The export lists the parts it found and warns when one still has a
  Blender default name such as `Cube.001`, or when the whole model is one piece.
- **It is small.** The geometry is Draco-compressed and the pictures become WebP, none larger than 2048 pixels
  (you choose). A 16-part watch went from 285 KB to 54 KB with every part kept.
- **It stays private.** Model Viewer decodes Draco with a copy of the decoder that ships with the Animation Engine
  (1.5.86 and later), so the page never asks a third-party server for it.
- **Its real size is kept,** so "View in your room" (AR) shows it life-size. Modifiers (bevels, mirrors, arrays) are
  applied and animations are kept. Lights are left out, and cameras too unless you keep them.

<img src="/img/animation-engine/blender/web-glb-preview.webp" alt="The export's preview: the watch assembled on the left, and on the right each of its parts lifted onto its own layer" width="960" />

The preview it returns shows the model assembled, then each part on its own layer: what the Parts tab does when you
set no rows.

**Ask your agent:** "Export `watch.blend` as a web GLB for Model Viewer and list its parts." **Or run it yourself:**

```
node studio-cli.mjs blender glb watch.blend --out watch.web.glb
```

| Option | Default | What it does |
|---|---|---|
| `--out` | beside the input, `.web.glb` | Where to write the GLB |
| `--max-texture` | `2048` | The longest side of any picture, in pixels (`1024` for a lighter file, `0` keeps them) |
| `--no-draco` | off | Leave the geometry uncompressed, for a viewer that cannot decode Draco |
| `--no-webp` | off | Keep the pictures in their own format |
| `--cameras` | off | Keep the named cameras (for explorable 3D scenes, on the roadmap) |
| `--objects "Lid,Base"` | all | Only these objects, with their children |

It warns when the model has more than 150,000 triangles (heavy on a phone), is over 5 MB, or has pictures over 2048 px.

**On the site:** upload the GLB to the Media Library, add a Model Viewer, choose the file, then open the **Parts** tab:
the names in the export's list are the ones you type in its rows.

**For a good exploded view,** keep the pieces as separate objects in Blender (don't join them) and name each for what it
is: `caseback`, `movement`, `dial`, `crystal`. Parts that move together can share a prefix (`gear_a`, `gear_b`) and be
matched together with `gear*`.

## Looping hero video for a Section background

`blender loop` renders the model turning or swaying on a background and encodes a video that loops with no jump, the
kind that plays behind a hero heading.

<img src="/img/animation-engine/blender/hero-loop-section.webp" alt="A dark green hero section: the heading and text on the left, and on the right the watch from the video, swaying slowly" width="1400" />

- **Spin** (the default) turns the model full circle in exactly the length of the video, so the last frame leads into
  the first.
- **Swing** (`--swing 30`) sways it 30 degrees each way and back. The picture is fitted to the sway rather than a full
  turn, so a long object (a watch with its strap, a shoe) fills far more of the frame. The demo above uses it.
- **Its own animation** (`--animation`) plays the animation made in Blender. When it doesn't end where it started,
  `--crossfade 0.5` blends its last half second into its first.
- **Placement:** `--align right` puts the model's middle at 70% of the width (`left`: 30%), leaving room for your
  heading on the other side.
- **Background:** a colour (`--background "#0d181a"`, the default), a picture of yours that fills the frame (your own
  wall or photo), or `transparent` (a WebM with a see-through background; an MP4 cannot have one).

**Ask your agent:** "Make an 8-second looping hero video of `watch.blend`, swaying 30 degrees, on the right, over
`wall.jpg`." **Or run it yourself:**

```
node studio-cli.mjs blender loop watch.blend --swing 30 --align right --elevation 38 --background wall.jpg --out watch-hero.mp4
```

| Option | Default | What it does |
|---|---|---|
| `--seconds` / `--fps` | `8` / `30` | Length and smoothness |
| `--width` / `--height` | `1920` / `1080` | Size in pixels |
| `--swing` | (spin) | Sway this many degrees each way instead of a full turn |
| `--animation`, `--crossfade` | off, `0` | Play the model's own animation; blend its end into its start |
| `--align` | `center` | `left`, `center` or `right` |
| `--elevation` | `12` | The camera's height above the model in degrees (30-40 shows the top of a flat object) |
| `--margin` | `1.15` | Room around the model (1 = touching the edges) |
| `--background` | `#0d181a` | A colour, a picture file, or `transparent` |
| `--crf` | `23` | Quality: lower is sharper and larger |
| `--no-webm` | off | Make the MP4 only |

You get `watch-hero.mp4`, `watch-hero.webm` and `watch-hero-poster.jpg` (its first picture). The 8-second demo came to
under 1 MB and took about 3 minutes to render; try a short, small one first (`--seconds 2 --fps 12 --width 960
--height 540`) and look at the preview. It warns when the video is over 8 MB, which every visitor downloads.

**On the site:** in the Section's **Background > Video**, upload the MP4 and the WebM, and the poster as its poster
image. Add an **Overlay** gradient from the text side so the heading stays readable. The video always plays muted,
inline and looping. Visitors who have asked their device for less motion see the poster instead of the video (Unyson+
shortcodes 1.16.66 and later), so always set one.

**On phones** a wide video is cropped to its middle. If the model then sits behind your words, the Section's Custom CSS
can move it, as the demo does:

```css
@media (max-width: 767px) {
  selector { min-height: 900px !important; justify-content: flex-start !important; }
  selector .fs-background-media { transform: translateY(28%); }
  selector .fs-background-video video { object-position: 72% 50%; }
}
```

## Baked scene for an Explorable Scene

Add `--bake` to `blender glb` for a room or a place that visitors move through on the page, the
[Explorable Scene](/animation-engine/explorable-scene) element:

```
node studio-cli.mjs blender glb cinema.py --bake --no-bake "Screen"
```

- Every light in the scene (lamps, glowing materials, the sky, the light bouncing off the walls) is rendered once by
  Blender's Cycles into **one picture** spread over all the solid objects. The page then draws the room with no lights
  at all, so it runs smoothly on a phone.
- The **cameras are kept** and become the element's stops, and every object keeps its name for the clickable objects.
- `--no-bake` lists objects that keep their own material, such as a screen that will play a video. Glass is left out
  on its own.
- `--bake-size 1024` makes the lighter file for phones; the default picture is 2048 pixels a side.
- The preview shows each camera's view the way the page will draw it.

On a graphics card the bake takes seconds: the demo cinema, 102 objects with 48 named seats, takes about 50 seconds
at full quality and ends up as a 267 KB file. The
[element's page](/animation-engine/explorable-scene#make-the-scene-in-blender) explains how to set up the cameras and names.

## Frame set for Image Sequence

`blender frames` turns the model full circle (or plays its own animation) and zips the pictures for the
[Image Sequence](/animation-engine/image-sequence) element: a 360° product viewer that turns as you drag, a film that
plays as you scroll, or a looping turn. Choose **Frames from: A zip of frames** in the element.

```
node studio-cli.mjs blender frames watch.blend --frames 48 --width 1000 --height 1000 --out watch-frames.zip
```

36 to 72 frames suit a turn. The pictures are see-through, so the element's own background shows behind them.

## Which one to use

- **The visitor should turn, zoom or take it apart:** the web GLB in Model Viewer. It is the lightest of the three and
  stays sharp at any size, but it needs WebGL and shows the model the way a browser lights it.
- **It should look like a render (soft shadows, real reflections) and turn when dragged:** the frame set. Heavier
  (about 1 MB for 60 frames), and only the angles you rendered.
- **It is a place to walk through (a venue, a showroom, a room):** the baked scene in an Explorable Scene.
- **It is the backdrop of a section and nobody has to touch it:** the looping video. It plays on every device and
  costs about as much as a large photo.

## Limits

- The Kinetic Scenes player does not decode Draco: a 3D layer in a Kinetic Scene still comes from
  [`blender model` or `blender import`](/kinetic-scenes/blender).
- Glass made with Blender's transmission shows as faint see-through glass in the video and in Model Viewer, not as
  refracting glass.
- Baked light does not change on the page, and shiny reflections stay where they were baked.
- Rendering uses Eevee: about 0.6 seconds a frame at 1920 x 1080 on a mid-range graphics card.
