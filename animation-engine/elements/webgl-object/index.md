---
sidebar_position: 9
title: WebGL Object
slug: /webgl-object
---

# WebGL Object

:::tip[Try it live]
Spin up real WebGL in the **[WebGL Object playground](./playground.mdx)** — switch between the glass
blob, liquid metal, distorted sphere, particle field and the full-screen shaders (gradient mesh,
plasma, aurora, fluid, dots); recolour them and tune the material / shader params, noise, auto-rotate,
pointer-follow and scroll-link. It runs the real Three.js runtime.
:::

A real-time **WebGL** element — a glass blob, liquid metal, a distorted sphere, a particle field, or a full-screen shader — that reacts to the pointer and scroll. Built on **Three.js** (vendored, loaded only when the element is on the page).

## Add it

Builder palette → **Animation Engine** → **WebGL Object**.

## Styles

Pick a **Style** — two families:

**3D Objects**
: Glass Blob · Liquid Metal · Distorted Sphere · Particle Field · Image Particles

**Shaders (full-screen)**
: Gradient Mesh · Plasma · Aurora · Fluid (pointer-reactive) · Dot Matrix / Halftone · Image Distortion · Image Transitions · Pixel Grid Glow · Black Hole · Clouds

**Image effects (your photo or video)**
: Fluid · Ripple · Halftone

**3D Scenes (scroll-driven)**
: Image Tunnel · Gallery Dolly · Product Orbit

Each style reveals its own parameters (e.g. Glass → *Refraction* & *Iridescence*, Liquid Metal → *Metalness* & *Roughness*, Particle Field → *Particle count*, *size* & a *Formation* (sphere / galaxy / ring / wave grid / cloud / helix), which can [change into other shapes as the page scrolls](#particles-change-shape), **Image Particles** → an *Image* sampled into a grid of coloured particles, with *Grid density* (30–220 across), *Point size*, *Cursor scatter* and *Scatter radius* (how far and how widely the particles push away from the pointer), *Idle drift*, *Jitter* and *Blend speed*, Plasma → *Scale/Flow/Contrast*, Image Distortion → an *Image* + *Strength*, **Image Transitions** → a list of *Images* + a *Transition* (fade / ripple / liquid dissolve / displace / wave), *Time per image*, *Transition length* and *Effect strength* — a looping slideshow that melts one image into the next on the GPU).

### Image Tunnel (scroll-driven camera)

A real 3D scene: your **images line a tunnel** and the **camera flies forward through them as the section
scrolls** — the first scroll-scrubbed camera scene in the engine. Drop it in as a Section background (or a
tall inline element), add a set of images, and scrolling past the section dollies the camera down the
corridor; distant images fade into depth fog. Parameters:

- **Images** — the set that lines the tunnel (they repeat to fill the depth).
- **Arrangement** — *Corridor* (images on alternating walls, angled toward you), *Spiral* (wrapped around
  the flight path), or *Straight ahead* (fly through a stack).
- **Image count** — how many planes fill the depth · **Depth spacing** — the gap between them (longer =
  a longer flight) · **Spread** — how far they sit from the centre line · **Image size** · **Depth fog** —
  how quickly far images melt into the background.

It reuses the element's Three.js renderer, the per-page WebGL budget, the mobile/low-power throttle and the
poster/CSS fallback, so it degrades gracefully where WebGL isn't available and respects reduced motion.

### Gallery Dolly (scroll-driven camera)

Images hang on a **gently curved wall** and the **camera glides sideways past them** as you scroll — a walk
down a gallery. Parameters: **Images**, **Image count**, **Rows** (one or two), **Spacing**, **Wall
distance**, **Curve** (bends the wall into a concave arc that hugs the path; 0 = flat), **Image size** and
**Depth fog**.

### Product Orbit (scroll-driven camera)

Your images face outward on a **ring** and the **camera orbits the centre** as you scroll — a turntable
reveal, one image swinging to the front after the next. Parameters: **Images**, **Ring radius**, **Camera
distance** (how far outside the ring the camera sits), **Orbit sweep** (how far around it travels over the
scroll), **Camera tilt**, **Image size** and **Depth fog**. It can also circle a 3D model (below).

### Product Orbit with a 3D model {#product-orbit-with-a-3d-model}

Product Orbit can circle a **real 3D model** instead of, or as well as, the ring of images. Pick a `.glb` or `.gltf`
file in **3D model** and it stands in the middle of the turntable, lit like a studio product shot: a soft room light
that metal, glass and gloss reflect, a key light, and a rim light in your secondary colour. As the page scrolls, the
camera circles it by the **Orbit sweep**, so the visitor sees the front, the side and the back in turn.

<img src="/img/animation-engine/webgl-object/product-orbit-model.webp" alt="Product Orbit with a 3D model: a mint and gold alarm clock in studio light on a dark background, seen from three points around the orbit" width="825" />

- **3D model** (optional): the file. Draco-compressed files work, so the web GLB the [Blender tools](/animation-engine/blender-tools)
  make (`blender glb`) can go straight in. When a model is set, **Images** become optional: add some to ring them
  around the model, or leave them out for the model alone.
- **Model size**: the model's longest side, in the same units as the ring radius (default 1.8). Every model is
  centred and scaled to this, whatever units it was made in.
- **Model spin**: turns the model slowly on its own, on top of the scroll orbit (0 = still, the default).
- **Ring radius**, **Camera distance**, **Orbit sweep**, **Camera tilt**, **Image size** and **Depth fog** work as
  above. With a model alone, the camera sits at the ring radius plus the camera distance, so lower the distance to
  come closer. A **Depth fog** of 0 keeps the model crisp.

The model loader (about 50 KB) is fetched only when a Product Orbit has a model, and it uses the same copy of
three.js as every other WebGL Object preset. For visitors who ask for less motion the element draws one still view
of the model; set a **Poster** to show a picture instead. Phones get the lower resolution and the off-screen pause
of every WebGL scene. To turn a model by dragging rather than by scrolling, or to take it apart into its parts, use
[Model Viewer](/animation-engine/model-viewer).

All three scenes share the same foundation — the element's Three.js renderer, the per-page WebGL budget, the
mobile/low-power throttle and the poster/CSS fallback — so they degrade gracefully and respect reduced motion.

## Particles that change shape {#particles-change-shape}

The **Particle Field** can turn from one shape into another as the page scrolls: a ball bursts and
settles into a spiral galaxy, a helix opens into a ring. Turn on **Change shape on scroll** under the
Particle Field settings.

**See it live:** the [3D Scenes demo](https://demos.unysonplus.com/3d-scenes/) (the "From a ball to a galaxy" sections near the end).

<img src="/img/animation-engine/webgl-object/particles-change-shape.webp" alt="Three stages of the change: a ball of particles, the particles scattered between shapes, and a spiral galaxy" width="870" />

| Option | What it does |
|---|---|
| **Formation** | The first shape (sphere, galaxy, ring, wave grid, cloud or helix). |
| **Then it becomes** | The second shape. |
| **And then** | An optional third shape. *None* stops at the second. |
| **Changes start at (%)** | How far the element has travelled up the screen when the first change begins: 0 = just coming in at the bottom, 50 = in the middle. Default 25. |
| **Changes end at (%)** | When the last change is complete. With three shapes the two changes share this distance equally. Default 75. |
| **Scatter on the way** | How far the particles fly apart between two shapes (0 to 2). 0 = they glide straight to their new places. Default 0.6. |

- The change follows the scroll in both directions and eases a little, so a fast flick still looks smooth.
- Every particle keeps its own place in each shape, so the change is drawn on the graphics card and
  costs no more than the plain Particle Field.
- **Reduced motion:** the first shape, still.
- **Phones:** it works the same, since it follows the scroll and not the pointer.

## Shader backgrounds: Pixel Grid Glow, Black Hole, Clouds

Three full-screen shaders added in Animation Engine 1.5.80. Like the other shaders, each one fills the
element (or the whole section when **Placement** is *Section background*) and takes its colours from
**Appearance → Primary / Secondary colour** (Colour A and Colour B below).

<img src="/img/animation-engine/webgl-object/pixel-grid-glow.webp" alt="Pixel Grid Glow: a dark grid of square pixels with patches lit in violet" width="616" />

**Pixel Grid Glow** is a grid of square pixels on a dark background. Soft patches of light drift across
it and the pixels under them light up, so it reads like an LED wall.

- **Pixel size (px)**: 8 to 60, default 22. The size of one cell on screen.
- **Glow**: how brightly the pixels light up. Colour A is the dark grid, Colour B the glow.
- **Speed**: how fast the light drifts.

<img src="/img/animation-engine/webgl-object/black-hole.webp" alt="Black Hole: a black sphere ringed by a glowing orange disc of gas on a starfield" width="616" />

**Black Hole** draws a black hole with a spinning, glowing disc of gas and a light ring bent over the
top, on a field of stars. It works best as a dark section background with the heading placed above the
hole (see the demo).

- **Size**: 0.06 to 0.3, default 0.16. The size of the black centre, as a share of the element.
- **Spin speed**: how fast the disc turns.
- **Disc glow**: how bright the ring of gas is. Colour A is its hot inner edge, Colour B its outer edge.

<img src="/img/animation-engine/webgl-object/clouds.webp" alt="Clouds: soft white clouds drifting across a blue sky" width="616" />

**Clouds** is a blue sky with soft clouds drifting across it, a calm backdrop for a light section.

- **Cloud cover**: from a few wisps to an overcast sky. Colour A is the sky, Colour B tints the cloud
  shadows.
- **Drift speed**: how fast the clouds move.
- **Softness**: from crisp cloud edges to a hazy blur.

## Image effects: Fluid, Smear, Ripple, Halftone

Also added in 1.5.80 (Smear in 1.6.39). These four work on **your own photo or video** instead of drawing their own
picture. Each has the same two media fields:

- **Picture**: the photo the effect works on (JPG, PNG, WebP or GIF). The picture fills the element
  like a cover image: it is cropped, never stretched.
- **Video (optional)**: an MP4 or WebM that plays muted and looping in place of the picture. The
  picture shows until the video starts, and for visitors who turn motion off, so set both. Keep the
  video short and small (under about 8 MB): a 10 to 20 second loop at 1280 px wide is plenty.

The picture's **alt text** from the Media Library is read out to screen readers for the element, so
fill it in. When no **Fallback image** is set, the picture is used as the fallback too.

<img src="/img/animation-engine/webgl-object/image-fluid.webp" alt="Fluid image effect: a photo of a narrow street by the sea, gently smeared where the pointer passed" width="616" />

**Fluid** lets the pointer stir the picture like paint in water: moving across it drags the picture
along, and the swirls slowly settle back.

- **Strength**: how far the picture is pushed.
- **Brush size**: how wide a stroke the pointer makes.
- **Linger**: how long the swirls take to settle.
- **Stir by itself**: on by default. When nobody is pointing (and on phones, where there is no
  pointer), a slow stroke keeps the picture moving. Turn it off for a still picture until someone
  points at it.

<a id="image-smear"></a>

<img src="/img/animation-engine/webgl-object/image-smear.webp" alt="Smear image effect: a dark hero picture with a white screenshot panel, its right half dragged into a soft horizontal motion blur where the pointer swept across" width="616" />

**Smear** drags the picture behind the pointer into a soft motion blur, as if the photo were shot on
the move, and lets it settle sharp again. Fluid stirs the picture into swirls; Smear only streaks it
along the way the pointer went, so it suits sport, fashion, cars and anything about speed.

- **Strength**: how far the picture is dragged behind the pointer.
- **Width**: how wide a band of the picture the pointer catches.
- **Settle speed**: how fast the blur fades and the picture comes back sharp.
- **Smear by itself**: off by default, so the picture stays sharp until someone moves over it. Turn
  it on and a slow stroke drags the picture now and then when nobody is pointing.

On a phone a finger drags the picture: a sideways swipe across the element smears it, and an up-down
swipe still scrolls the page.

**See it live:** the [Smear demo](https://demos.unysonplus.com/animation-engine/smear/): [the default](https://demos.unysonplus.com/animation-engine/smear/#sm-default), [a strong smear](https://demos.unysonplus.com/animation-engine/smear/#sm-strong), [Smear by itself](https://demos.unysonplus.com/animation-engine/smear/#sm-auto) and [on a video](https://demos.unysonplus.com/animation-engine/smear/#sm-video).

<img src="/img/animation-engine/webgl-object/image-ripple.webp" alt="Ripple image effect: the same street photo with faint rings spreading across the sky and sea" width="616" />

**Ripple** sends rings across the picture, like drops falling on water. The pointer leaves a trail of
small drops as it moves, and a click or tap drops a bigger one.

- **Strength**: how far each ring pushes the picture.
- **Ring size**: how wide the rings spread.
- **Speed**: how fast they travel outward.
- **Drops by themselves**: *When nobody is pointing* (default), *Always*, or *Never (pointer and taps
  only)*.

<img src="/img/animation-engine/webgl-object/image-halftone.webp" alt="Halftone image effect: the street photo redrawn as round dots in its own colours on black" width="616" />

**Halftone** redraws the picture as a grid of dots, bigger where the picture is bright, like a printed
newspaper photo. Under the pointer a round lens shows the real photo.

- **Dot size (px)**: 4 to 40, default 10. The spacing of the dot grid.
- **Dots**: *In the picture's own colours, on black* (default), or *Ink: Colour A dots on Colour B
  paper* for a two-colour print look (below).
- **Photo lens (px)**: default 140. How wide the circle that shows the real photo is. 0 turns the lens
  off.
- **Dot pulse**: a slow wave that makes the dots breathe. 0 keeps them still.

<img src="/img/animation-engine/webgl-object/image-halftone-ink.webp" alt="Halftone in ink mode: the street photo as dark ink dots on cream paper" width="616" />

### Tips and limits

- **Phones**: a sideways finger swipe across Fluid or Smear works the effect (an up-down one scrolls
  the page). Fluid stirs by itself and Ripple drops by itself when nobody is pointing, so both still
  move on a phone. A tap on Ripple drops a ring. On a phone the Halftone lens appears where a finger
  touches and follows it while it moves.
- **Reduced motion**: visitors who ask their device for less motion see a still frame of the effect
  (the swirl, rings and pulse stop, and a video shows as its picture), not the Fallback image.
- **Video size**: the video is decoded on the visitor's device every frame. A short, light loop keeps
  the page fast; a long or 4K file will not look better and costs data.
- **The page budget**: like every WebGL Object, these count toward the limit of 8 live WebGL elements on
  one page. Any beyond that show their fallback picture.

:::tip[See them live]
All six, with the picture, the video and the ink look, are on the
**[Shader Backgrounds & Image Effects demo](https://demos.unysonplus.com/animation-engine/shader-effects/)**.
:::

## Options by tab

| Tab | What you configure |
| --- | --- |
| **Object** | Style + its params · Object size · Placement (inline element with a Height, or as a Section background) |
| **Appearance** | Primary / Secondary color · Background (transparent / solid / gradient) |
| **Motion** | Auto-rotate speed · Wobble amount & speed · React to scroll |
| **Interaction** | Follow pointer · Pointer strength · Parallax |
| **Performance** | Quality (Auto / High / Low) · Pixel-ratio cap (1× / 1.5× / 2×) · **Fallback image** |

## Performance & accessibility

- **Loads only when used** — `three.min.js` is enqueued only on pages with a WebGL Object.
- **Quality: Auto** lowers detail (and drops glass transmission) on weak or mobile GPUs.
- **Reduced motion / no WebGL:** the **Fallback image** is shown instead. The image effects (Fluid,
  Ripple, Halftone) are the exception under reduced motion: they show one still frame of your picture.
- **At most 8 live WebGL elements per page**: any more show their Fallback image.
- Colors accept theme palette presets (resolved to a hex, since WebGL can't read CSS variables).
