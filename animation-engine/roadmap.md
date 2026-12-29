---
sidebar_position: 1.5
title: Roadmap
slug: /roadmap
description: "What is planned next for the Animation Engine: the Seat Map, a 3D seating plan people buy tickets from. Shipped work lives in the docs, not here."
---

# Roadmap

This page lists **only what is still ahead**. When something ships, it leaves this page and its full documentation
takes its place, so everything here is open work. Priorities and order may change as the work teaches us more.

:::tip[Looking for something that already shipped?]
Phases 0 to 6 of the earlier plan have all shipped: smooth scroll and one scroll engine, Scroll Keyframes and the
[Scroll Timeline](/animation-engine/scroll-timeline), the WebGL scenes and [Motion Gallery](/animation-engine/motion-gallery)
designs, [Rive](/animation-engine/rive), [Interactions](/animation-engine/interactions) and
[States](/animation-engine/states), [Layout Animation](/animation-engine/layout-animation), shared-element
[Page Transitions](/animation-engine/page-transitions), and [Page Timelines](/animation-engine/page-timelines) in the Live
Editor's Animate workspace. Phase 9 replaced GSAP with the engine's own [scroll core](/animation-engine/scroll-core), and Phase 11 put every
module on one [motion core](/animation-engine/motion-core).
Each has its own page in these docs. The rules every effect follows are on
[Performance](/animation-engine/performance#guardrails).
:::

## Phase 7: Framer's design tools {#phase-7}

*Added 20 November 2026.* After Phase 6, Unyson+ matches or beats Framer and Webflow on motion. A pass over
[Framer's design features](https://www.framer.com/design/) shows where it is still ahead: the **design** side, meaning
how a page is drawn, typed and shared. Most of these items land in the [Live Editor](/extensions/live-editor) and
Theme Settings rather than in the Animation Engine. They are here so the plan sits in one place.
([The comparison](./3d-motion-roadmap/framer-webflow-analysis.md#framer-design-tools).) Shipped so far:
**7c · smooth corners** ([Smooth Corners](/theme/components/smooth-corners)), **7b · typography controls**
([Text Styles](/theme/components/text-styles#typography-controls)), **7d · wide-gamut colour**
([Color Presets](/theme/components/color-presets#wide-gamut)), **7f · export as an image**
([Save as image](/extensions/live-editor#save-as-image)), **7a · components with variants and properties**
([Components](/extensions/snippets#components)), **7g · vector drawing** ([Vector Shape](/shortcodes/media-elements/vector-shape);
the searchable icon sets were already in the [Icon](/shortcodes/media-elements/icon) picker), **7e · AI for layout**
([AI layout](/extensions/live-editor#ai-layout)), **7h · freeform sections**
([Freeform (Div)](/shortcodes/layout-elements/flexbox/freeform)) and **7i · working together**
([Working together](/extensions/live-editor#working-together)): **Phase 7 is complete** (26 November 2026).

- **Looked into · "flow" effects (2 December 2026): already covered.** Framer's flow effect makes the rest of the page
  glide when one block changes size (an FAQ opening). Layout Animation with **What glides: its own height** does exactly
  this: the height animates the real layout, so every section below follows it smoothly (tested: a section below moved
  through the in-between positions). A separate page-level option was built and tested and made the motion happen twice,
  so it was dropped. See [Layout Animation → flow effect](/animation-engine/layout-animation#flow-effect).

### Build order

All done, including the "flow" effects check above.

### Not planned

- **A desktop app.** The Live Editor runs in the browser, inside the WordPress site people already own.
- **Hosting.** Unyson+ sites run on whatever WordPress hosting the owner chooses.

## Phase 8: Webflow's design tools {#phase-8}

*Added 20 November 2026.* The same pass over Webflow's Designer. Its interactions are nearly all matched already;
what it still does better is the **Style panel** (classes, one full Effects group, variable modes, more breakpoints)
and a few triggers and platform pieces. Items Phase 7 already covers (components, sharing and staging) are not
repeated. ([The comparison](./3d-motion-roadmap/framer-webflow-analysis.md#webflow-design-tools).)

- **8a · One Effects group on every element** — **shipped (Shortcodes 1.16.25).** Every element now has the same
  **Effects** tab: opacity, blend mode, outline, stacked box shadows, 2D and 3D transforms (move, rotate, scale, skew,
  tilt + perspective), filters, all backdrop filters, a transition for hover/state changes, cursor, pointer events and
  custom properties (CSS variables), emitted as scoped inline CSS. Additive and non-destructive — the per-element
  effects a few elements already had keep working, and where a preset owns the look the preset still wins. See
  [Common controls → Effects](/shortcodes/common-controls#effects).
- **8b · Component triggers** and **8c · "Page starts loading" trigger** — **shipped in Animation Engine 1.5.37.**
  Interactions now fire on another component's own events (a **tab** changes, a **slider** changes slide, a dropdown,
  **mega menu** or the **mobile menu** opens or closes), and a **"Page starts loading"** trigger plays the instant the
  page begins to load — before images and fonts — beside today's "On page load". See
  [Interactions → Triggers](/animation-engine/interactions#triggers).
- **8d · Variable modes.** Give the Theme Settings colours (and sizes) more than one set of values (Light, Dark, a
  second brand) and switch a section, a page or the whole site between them; a visitor's dark-mode preference can
  pick the mode.
  **Shipped 27 November 2026** (Shortcodes 1.16.30, theme 2.6.70): [Colour Modes](/theme/components/colour-modes) in
  Theme Settings (palette, surfaces and other variables per mode), switched per site, page or Section / Div / Container,
  and a Dark mode that the visitor's toggle or device setting picks. Preset CSS now follows a mode.
- **8e · More breakpoints.** Larger-than-desktop sizes and **phone landscape** in the Live Editor's device toggle,
  in every responsive option and in **Runs on**. *Plan (27 November 2026):* seven tiers, one shared map in PHP and JS
  (it replaces about ten hard-coded copies): Phone (base), **Phone landscape ≥576** (`sm`), Tablet ≥768 (`md`),
  Desktop ≥992 (`lg`), Large ≥1200 (`xl`, exists today), **Wide ≥1400** (`xxl`) and **Full HD ≥1920** (`xxxl`). The
  widths reuse the grid CSS's existing `sm` / `xxl` tiers so every saved class stays valid. Values stay mobile-first,
  as today: an empty size takes the value of the next smaller one (a desktop value keeps applying on wider screens).
  Stages: (1) the shared map, and the places that ignore the existing `xl` tier today (spacing classes, container
  width, the Live Editor's own width rules); (2) the new tiers in the responsive option and the CSS that reads it;
  (3) the Live Editor device toggle (fixed 667 / 1280 / 1440 / 1920 frames, option tabs following the device) and
  Hide on; (4) Runs on and Interactions (adding Wide).
  **Stage 1 shipped 27 November 2026** (Shortcodes 1.16.28, theme 2.6.68): the shared map
  ([breakpoint map](/options/option-types/responsive#breakpoint-map)), Large desktop kept by the spacing classes, the
  Container's alignment / reverse / gap and the AI checker, and a Large desktop tab in Theme Settings → Container Width.
  **Stage 2 shipped 27 November 2026** (Shortcodes 1.16.29, theme 2.6.69): Phone landscape, Wide and Full HD tabs in
  every per-device option, behind Theme Settings → [More Screen Sizes](/options/option-types/responsive#more-screen-sizes)
  (off by default; values kept when turned off), with their CSS generated only on sites that turn it on.
  **Stage 3 shipped 27 November 2026** (Live Editor 0.3.36): a Screen sizes menu with a frame per size (Full HD 1920,
  Wide 1440, Large 1280, Desktop 1024, Tablet 768, Phone landscape 667, Phone 375) beside Fit / Tablet / Phone, option
  tabs that follow the canvas both ways, and Hide on mapped onto its three existing ranges
  ([Screen sizes](/extensions/live-editor#screen-sizes)).
  **Stage 4 shipped 27 November 2026** (Animation Engine 1.5.43, Live Editor 0.3.37): **Runs on** for Interactions and
  Page Timelines gains **Wide** (1400px+) with More Screen Sizes on, Desktop then meaning 992–1399px; older settings
  keep running on wide screens. **8e is complete.**
- **8f · A class system.** Style through named classes in the Live Editor: give an element a class, and styling the
  class restyles every element that has it. Combo classes (a class that only adds to another), a "where it comes
  from" view (which classes and presets a value is inherited from) and a count of where else the class is used. It
  sits on top of the presets rather than beside them, so a button preset is a class with a name.
  **Shipped 27 November 2026** (Shortcodes 1.16.31, Live Editor 0.3.38): a generic Classes system in Theme
  Settings and on every element's Advanced tab, combo classes, and the Live Editor's Classes panel (live class editing,
  usage counts, the presets an element wears, and where each part of its look comes from).
  **Removed December 2026:** it duplicated the element's **CSS Class** field; the per-preset **class chip** (each
  preset's class shown beside its Name, click-to-copy) now covers finding and reusing a style's class.
- **8g · Page A/B tests.** Two versions of a page (or of a section) shown to a share of visitors each, with the goal
  (a click, a form sent, a sale) measured in Visitor Insights and the winner kept with one click.
  **Shipped 27 November 2026** (Visitor Insights 1.0.18): [A/B tests](/extensions/visitor-insights/ab-tests) now test a
  whole page as well as a section (version B is a draft copy, same address), with a chosen share of visitors for B, and
  **Keep A / Keep B** makes the winner permanent in one click (with Undo).
- **8h · A built-in language switcher.** Locales per site, each page's translation linked to its original
  (translated text, slugs and SEO), a language switcher element, and translated custom post types; built on the
  AI page translation that exists today.
  **Shipped 27 November 2026** (Languages 1.0.0, a new extension): [Languages](/extensions/languages) gives every page,
  post and custom post type a language and linked translations, /fr/-style addresses, html lang and hreflang,
  translated menus, a Language box (copy or link a translation), the Language Switcher element, and AI translations
  that link themselves.
- **8i · A "Get started" checklist.** A short checklist in the Live Editor for a new site (logo, colours, fonts, menu,
  first page, SEO, publish) that ticks itself off as each is done.
  **Shipped 2 December 2026** (Live Editor 0.3.39): the [Get started](/extensions/live-editor#get-started) list, eight
  steps checked against the site itself. **Phase 8 is complete.**

### Build order

1. **8a** Effects group (Shortcodes 1.16.25), **8b** component triggers and **8c** the start-of-load trigger
   (Animation Engine 1.5.37) — all shipped.
2. **8e** more breakpoints, then **8d** variable modes.
3. **8f** the class system, after **7a** components (they overlap: both reuse a look across elements).
4. **8g** page A/B tests and **8h** the language switcher.
5. **8i** the checklist, at any point.

## Phase 10: Motion capture in the Site Converter {#phase-10}

*Added 25 November 2026.* The Site Converter copies a page's layout and styles, but not its motion. This phase brings
a source page's animations across as **native, editable motion** (Page Timelines and Interactions you can open in the
Animate workspace), not as code, and proves the match frame by frame. It builds on the engine's own
[scroll core](/animation-engine/scroll-core) (Phase 9, shipped), so scroll-driven motion has a native home.

**Shipped 27 November 2026** (capture service 1.13.24, Site Converter 1.12.13): see
[Recorded motion](/extensions/site-converter/how-it-works#recorded-motion). Entrances (on load and in view) come across
as native Interactions with the source's exact timing and curve, checked frame by frame; scroll-linked motion and loops
keep their existing routes, and what does not match is filed as a motion gap.

- **10a · Record the source's motion.** During capture, read the page's own animation data where it exists (CSS and
  browser animations give exact durations, delays and easings) and track each moving element frame by frame where it
  does not (position, size, opacity, transform), on a virtual clock so every capture is identical.
- **10b · Turn it into native motion.** Each recorded movement becomes a track in a Page Timeline (load, in view,
  hover, click or scroll trigger) or an Interaction step, with its timing, stagger and the closest named curve or
  spring; what cannot be matched natively is listed, not hand-coded.
- **10c · Check it frame by frame.** Record the converted page the same way and compare the two: timing error per
  element, easing match and mismatch per frame, with side-by-side sheets in the conversion report.
- **10d · Fix and learn.** Gaps go through the converter's usual findings loop, so a motion the engine cannot express yet
  becomes a request for the engine, not a one-off script.

## Phase 12: Reusable effect parts, a curated library and Blender tools {#phase-12}

*Added 9 December 2026.* A study of award-style product sites (a 3D drinks showcase, a fashion rack, and two lists
of "effects AI won't build unless you ask") found about thirty effects that come from only **eight reusable parts**.
So this phase builds the parts, and ships each named effect (vortex, black hole, scroll film, scan dissolve…) as a
tested **preset** of one of them, never as a one-off script.

- **12a · Shared-element handoff, starting with the loader → header logo.** One element flies and resizes into another
  element's place. First use: the page loader's logo lands exactly on the header logo when loading ends, then the real
  header takes over. Handles sticky and transparent headers, the smaller phone logo, light/dark logo versions, and
  reduced motion (a plain fade).
  Second use: the **Motion Gallery handoff**, where galleries placed one after another share a stage and each image moves
  from its place in one design to its place in the next, on scroll or every few seconds. *Both built in Animation
  Engine 1.5.58. In 1.5.91 the flying images turn in 3D between the two designs' angles (and ease between their
  perspectives) instead of flattening on the way. 12a is complete.*
- **12b · Image-sequence player.** Frames on a canvas, played by scroll, hover or time: scroll film, a product turning,
  a garment swinging. Frames come best from Blender (12i). *Built in Animation Engine 1.5.62: the Image Sequence
  element gained **Autoplay loop** and **Drag to turn 360°** beside its two scroll modes; 1.5.63 takes the frames as one zip, which the AI Dev Kit's Blender tool can make from a model.*
- **12c · Physics core.** Springs and simple bodies: click physics, gravity spheres, cursor repel, spring hover.
  *Built in Animation Engine 1.5.64: [Gravity Pile](/animation-engine/physics#gravity-pile) (items fall, float or gather,
  and can be thrown) and [Repel Field](/animation-engine/physics#repel-field). Springs are a
  choice for [hover effects](/animation-engine/hover#springs-and-easing) since 1.5.67 (entrance effects already had
  them). 12c is complete.*
- **12d · Particle engine.** Emitters, shapes and forces, with your own images as particles: vortex, halo, dandelion,
  light filaments, an image storm. *Built in Animation Engine 1.5.78: the new
  [Particle Effects](/animation-engine/particle-effects) element, with those five effects plus embers and words.* In 1.5.92 the
  [Light Path](/animation-engine/particle-effects#light-path-a-stream-of-light-down-the-page) effect added
  **particles that follow a path on scroll**: a stream of light whose head leads the visitor down the page. 12d is
  complete.
- **12e · Shader backgrounds.** New WebGL Background presets: pixel-grid glow, black hole, clouds.
  The same part then works on **any photo or video** as *image shaders*: **fluid** (the pointer stirs the picture),
  **ripple** (rings push its pixels outward) and **halftone** (it is redrawn as dots). *Built in Animation Engine
  1.5.80: all six are new [WebGL Object](/animation-engine/webgl-object#shader-backgrounds-pixel-grid-glow-black-hole-clouds)
  styles; the image effects take a picture and an optional looping video
  ([demo](https://demos.unysonplus.com/animation-engine/shader-effects/)). 12e is complete.*
- **12f · Mask transitions.** One reveal system for clip-path reveals, scan dissolve, cursor reveal and cloud cuts.
  *Built in Animation Engine 1.5.81: [Scroll Reveal](/animation-engine/scroll-reveal) is now that system, with three
  edge reveals (Scan, Cloud Cut, Soft Edge, in any direction), Pointer Reveal, and "Follow the scroll" for the wipes
  and edges ([demo](https://demos.unysonplus.com/animation-engine/scroll-reveal/)). 12f is complete.*
- **12g · Scroll-driven theme.** The section or page colour follows the active slide or chapter.
  *Built in Animation Engine 1.5.84: [Scroll Color Shift](/animation-engine/scroll-color-shift) has a new **Chapters**
  style. One Section holds a list of colour sets (background, text, accent) that follow its Carousel slide, tab,
  Scrollytelling step or scene, Horizontal Scroll panel, or the scroll through it, on the page or on the Section alone;
  the accent re-tints the site's primary colour
  ([demo](https://demos.unysonplus.com/animation-engine/scroll-color-shift/)). 12g is complete.*
- **12h · 3D model parts.** Exploded view (a GLB whose named parts separate on scroll) and a glass material in Model
  Viewer and WebGL Object. *Built for Animation Engine 1.5.85 in [Model Viewer](/animation-engine/model-viewer#parts-exploded-view-and-glass)'s
  new Parts tab: on scroll, with a button or always apart, in layers or spread out, plus glass parts. WebGL Object
  needed nothing: it does not load models, and its Glass Blob already is glass. The demo watch was modelled in
  Sculta, a small free 3D modeller for AI agents.*
- **12i · Blender tools.** From the Kinetic Scenes kit's Blender tools, three exports with a matching WordPress import:
  a compressed GLB with named parts, a frame sequence (WebP, uploaded as a zip) for 12b, and a looping hero video.
  *Built: the frame sequence (`blender frames`), and in Animation Engine 1.5.86 the
  [web GLB and the looping hero video](/animation-engine/blender-tools) (`blender glb`: Draco + WebP, every part's name
  kept for Model Viewer's Parts tab, decoded with a copy shipped in the plugin; `blender loop`: spin, sway or the model's
  own animation, MP4 + WebM + poster for a Section background, which now shows the poster to visitors who ask for less
  motion). Baking lighting into textures moves to 12l, the one feature that needs it. 12i is complete.*
- **12j · The curated effects library.** A short, browsable list in the builder with live previews and a demo page each.
  An effect joins only if it works on a phone, has a reduced-motion version and stays within the
  [performance budget](/animation-engine/performance#guardrails). *Built in Animation Engine 1.5.93: the
  [Effects library](/animation-engine/effects-library) opens from the page builder (since Shortcodes 1.16.75 in the Shortcodes tab of its [Library](/page-builder/library), under the element that makes each effect) with ten effects
  (Light Path, Particle Vortex, Light Filaments, Particle Words, Black Hole, Drifting Clouds, Exploded View, 3D Flip
  Cards, Image Trail, Hover Image List). Each card plays a short recording of its demo on hover, states its phone,
  less-motion and weight checks, and adds its section to the page in one click; themes add more with the
  `upw_effects_library` filter. 12j is complete, and grows as new effects pass the checks. Animation Engine 1.5.94
  added seven more (Painted Highlight, Watercolour Wash, Letter Push, Image Ripple, Liquid Image, Gallery Handoff and
  Product Orbit 3D), for seventeen, with a 3D category.*
- **12k · Pointer pictures.** Two effects that bring pictures to the pointer: an **image trail** (moving the mouse drops a
  trail of photos) and a **hover image preview** (pointing at a name in a list or menu slides in its picture). Both need
  a touch version: the trail follows a finger or plays by itself, and the preview shows its picture beside the name. *Built for Animation
  Engine 1.5.79: the new [Image Trail](/animation-engine/image-trail) and
  [Hover Image List](/animation-engine/hover-image-list) elements.*

- **12l · Explorable 3D scenes.** A room or place modelled in Blender that visitors move through on the page, such as
  a cinema where clicking a seat flies the camera into it and shows the view of the screen from there. A new element
  built on 12i's GLB export: **camera stops** (named Blender cameras; a click or scroll flies between them),
  **clickable parts** (a named object gets hover and click, and a click flies to a stop, opens a link, shows a card or
  sends an event other elements can use), **video on a surface** (a video plays on a named mesh: a cinema screen, a TV,
  a phone) and **baked lighting** (12i bakes the lights into textures and compresses the file, so a rich room runs
  smoothly on a phone). Phones get a lighter version, and reduced motion gets a still picture in place of the flights.
  The scene is one section of a normal page, never the whole site, so the page stays readable to search engines and
  screen readers. Booking (taken seats, payment, tickets) is not part of it; a shop or events feature could use its
  click events later. *Added 12 December 2026.* A second worked example, a **stadium**: the whole venue as a 3D
  model, then a flat seat map with a label on each section as the pointer passes, then a click flies the camera down
  into that section, and picking a seat shows the view of the pitch from it (venue, section, seat, view: three camera
  stops and a seat map the same element draws from the model's named parts). *Built in Animation Engine 1.5.88: the
  new [Explorable Scene](/animation-engine/explorable-scene) element (stops from the model's cameras, by buttons, links
  or the page's scroll; clickable objects that look from here, fly, show a card, open a link or send an event; videos
  on surfaces; a lighter phone file) and the kit's `blender glb --bake`, which bakes every light into one picture in
  seconds ([demo](https://demos.unysonplus.com/animation-engine/explorable-scene/)). The stadium is a recipe on the
  element's page. 12l is complete.*
- **12m · Product builder.** A visitor builds a product by clicking its parts, such as a burger: each ingredient drops
  into an open box and stacks up, sauces squeeze on, sides fill a second compartment, an order list keeps a running
  total, and a last button closes the box. Not 3D: each option is a cut-out picture (with a price and a stacking
  height) layered in place, so it stays light on phones. A new element: option groups (pick one, or add several),
  each option's picture, price and how it arrives (drops in, using the physics of the Physics element, slides,
  pours), a live summary with the total, and a finish step. With WooCommerce the build goes into the cart as one
  product carrying the chosen options; without it, the summary can be sent through a form. It suits food, cakes, gift
  boxes, flowers and made-to-order goods. Reduced motion places each part without the drop. *Added 12 December 2026. Built in Animation Engine 1.5.90: the
  [Product Builder](/animation-engine/product-builder) element (drop with a squash and bounce, float, squeeze, pour,
  slide or fade; prices signed on the server so the cart total cannot be changed in the browser).*

**Not planned:** drag-and-drop into slots (12m covers building by clicking), live cloth simulation (a Blender frame sequence is lighter and looks
better), and any effect with no settings to reuse.

**Build order:** 12a, then 12b with 12i's frame export, 12c, 12d, then 12k (small, and useful on most
sites), 12e–12g, then 12h, then 12l with the GLB part of 12i, and 12m (it can come earlier, since it needs no 3D); 12j grows with each step.

## Phase 13: Scenes that tell the story {#phase-13}

*Added 18 December 2026. 13d and 13e are released: the [Travelling Picture](/animation-engine/travelling-picture) and
[Loose Pieces](/animation-engine/loose-pieces). Every item is built (28 December 2026).* The opening screens people remember use one effect
that belongs to the subject: ink for a calligraphy school, light through water for an iceberg. This phase adds such
effects. Each must have settings worth reusing, keep words as real text, work on phones, and have a calm version for
visitors who ask for less motion.

- **13a · Brush Stroke.** A picture of a brush travels along a path and leaves real ink behind it: a circle, an
  underline, a signature or a shape of your own. A new element. *Settings:* the brush picture and where its tip is, the
  path (ready-made, or drawn in the [Vector Shape](/shortcodes/media-elements/vector-shape) editor), ink colour,
  thickness and dryness, and whether it paints on arrival or with the scroll. It builds on the paint engine behind
  [Painted](/animation-engine/painted), which can already draw an ink circle round an element, but without a brush to follow.
  *Less motion:* the finished stroke. *Suits:* calligraphy, beauty, food, art. *Built: the
  [Brush Stroke](/animation-engine/brush-stroke), a download. It got its own bristle ink in place of the Painted engine,
  which is much heavier to load.*
- **13b · Light on a picture.** Moving water light or sun rays over a photo, only where you want them: below a
  waterline, through a window, across a wall. *Settings:* the kind of light, its colour, strength, direction and speed,
  and the area (a side, a shape or a mask picture). *Less motion:* the light stands still. *Suits:* travel, spas, pools,
  diving, drinks.
  *Built: [Light on a Picture](/animation-engine/picture-light), a download. It draws only the light, over the
  picture, so it works with any image from the Media Library.*
- **13c · Words between the layers of a [Parallax Scene](/animation-engine/parallax-scene).** A headline that stands
  behind a person and in front of the wall, moving at its own depth. An addition to an existing element, whose layers
  can only be pictures today. The words stay real text for search engines and screen readers.
  *Built in Animation Engine 1.6.28: a layer's Kind can be [Words](/animation-engine/parallax-scene#words-between-the-layers).*

- **13f · X-ray hover.** A round or soft-edged window follows the pointer over a picture and shows a second picture
  lined up underneath: the inside of a machine, the frame behind a wall, the sketch under the finished work. *Settings:*
  the two pictures, the size, shape and edge of the window, and how closely it follows. *On phones:* the window follows
  the finger and drifts by itself until touched. *Less motion:* both pictures side by side, or one with a switch.
  *Suits:* engineering, building, medicine, restoration.
  *Built: [X-ray Hover](/animation-engine/xray-hover), a download. It also moves with the arrow keys, and shows its
  window where it waits when JavaScript is off.*
- **13g · Logo in particles.** An addition to [Particle Effects](/animation-engine/particle-effects): the particles
  gather into your own logo or picture, scatter when the pointer passes and come together again. *Less motion:* the
  finished logo, still.
  *Built in Animation Engine 1.6.31: the [Your Logo](/animation-engine/particle-effects#your-logo-a-logo-made-of-particles)
  effect, in the picture's own colours or the theme's.*
- **13h · Elastic text.** Letters that stretch towards the pointer or with the speed of the scroll, then spring back.
  It belongs in [Text Effects](/animation-engine/text-effects). The words stay real text. *Less motion:* plain text.
  *Built in Animation Engine 1.6.32: the [Elastic Letters](/animation-engine/text-effects#elastic-letters) text effect.*
- **13i · Load-up Scene.** A 3D driveway: visitors pick things up, throw them into a trailer and watch the price add up.
  As the page scrolls the trailer fills, drives down a street past the towns you serve, and returns to an empty
  driveway. *Settings:* the things with their prices and models, the sections it follows, the towns, the words painted
  on the ground, colours and the sign on the truck. *Less motion:* no opening and nothing flies. Without 3D: a still
  picture. *Suits:* junk removal, moving, storage, hire. *Built: the [Load-up Scene](/animation-engine/load-up-scene),
  the first element made as a download.*

- **13j · Pixel Wipe.** Small squares sweep across the screen in a ragged wave, then clear to show what comes next. An
  addition to [Scrollytelling](/animation-engine/scrollytelling), as a new change between scenes, and to ordinary
  sections. [Page Transitions](/animation-engine/page-transitions) already has a pixel change, but only between pages.
  *Settings:* the size and colour of the squares, the direction, how ragged the edge is and how long it takes. *Less
  motion:* a plain fade. *Suits:* almost any site. *Built: a [Scroll Reveal](/animation-engine/scroll-reveal#pixel-wipe)
  style and a [Scrollytelling](/animation-engine/scrollytelling#pixel-wipe) change between scenes (Animation Engine 1.6.35).*
- **13k · Particles that change shape.** The particle cloud of the [WebGL Object](/animation-engine/webgl-object) turns
  from one shape into another as the page scrolls: a ball bursts and becomes a spiral galaxy. The element has both
  shapes today, but shows only the one you pick. *Settings:* the shapes in order, where on the page each change happens,
  and how far the particles scatter on the way. *Less motion:* the first shape, still. *Suits:* technology, AI, science. *Built: [Particles that change shape](/animation-engine/webgl-object#particles-change-shape) on the
  Particle Field (Animation Engine 1.6.36).*
- **13l · A gust on click.** An addition to the Dandelion in [Particle Effects](/animation-engine/particle-effects): a
  click or a tap blows the seeds off, away from where you pressed, and they grow back. Today they leave only by
  themselves. *Settings:* on or off, and the strength. *Less motion:* the dandelion stands still. *Built: [A gust on click](/animation-engine/particle-effects#a-gust-on-click) (Animation Engine 1.6.37).*
- **13m · Smear a picture or video.** The pointer drags the picture behind it into a soft motion blur that settles
  again. The Fluid Smear [cursor](/animation-engine/cursor) paints colour over the page; this one moves the picture
  itself. *Settings:* the strength, the width and how fast it settles. *On phones:* it follows the finger. *Less
  motion:* the plain picture or video. *Suits:* sport, fashion, cars. *Built: [Smear](/animation-engine/webgl-object#image-smear), an
  image effect of the WebGL Object (Animation Engine 1.6.39).*
- **13n · Living grass.** A field of 3D grass that bends under the pointer and springs back, behind a headline or round
  a product. *Settings:* the height, colour and thickness of the grass, the wind and the shape of the ground. *On
  phones:* far fewer blades, or a still picture. *Less motion:* a still field. *Suits:* few sites (gardens, farms,
  outdoor brands), and it is heavy to draw, so it comes last and would be a download. *Built: [Living Grass](/animation-engine/living-grass), a download.*

**On phones** there is no mouse, so anything that leans with the pointer follows the scroll or drifts by itself instead.

**Left for later:** ribbed glass and curling paper, which decorate more than they explain.

**Suggested order:** 13i, 13a, 13b, 13c, then 13f, 13g and 13h (added 19 December 2026). 13j to 13n were
added the same day and go in that order among themselves: 13j, 13k, 13l, 13m, and 13n last.

**New one-off elements are downloads** (decided 19 December 2026). An element most sites would use once, or never, is
published in the [Shortcodes Library](/page-builder/shortcodes-library#elements-you-can-download) instead of with the
extension, in the same **Animation Engine** group. Twelve earlier ones moved there in Animation Engine 1.6.24; sites that use
them keep them. 13a Brush Stroke and 13b Light on a Picture are too.

## Phase 14: Living Scene {#phase-14}

*Added 27 December 2026, asked for by the Unyson+ Library team for its template heroes.* A photo that comes alive: a
koi pond whose floor bends under slow waves, with light moving across the stones, fish that swim and dart away from
the pointer, lily pads that bob, and ripples wherever the pointer goes. It is **one engine with many designs**: a scene
is made of layers, each optional, each with its own settings, and a design is a ready-made set of layers that the
person can change. The first design is the koi pond; fifteen more come from the same engine.

**The layers** (a scene uses any of them, in this order from back to front):

1. **Picture:** a photo or a video, with a focal point so it crops well on any screen.
2. **Surface:** water (number of waves, speed, strength, how much the picture bends), wind sway, heat shimmer, or a
   reflection (a mirrored copy that ripples, for a lake).
3. **Light:** moving lines of light under water (caustics), rays from above, a glow along a line, stars.
4. **Creatures:** koi, a shoal of fish that move as one, a ray, a turtle, jellyfish, birds, butterflies, fireflies, or
   a picture of your own that bends as it moves. Each has a number, size, speed, path, depth and shadow.
5. **Falling things:** rain, snow, petals, leaves, bubbles, dust, or golden dots that gather into a picture.
6. **Floating things:** lily pads, leaves and petals that bob on the surface and are pushed by the ripples.
7. **The pointer:** ripples, creatures that flee or follow, a pebble dropped on click, a little depth as it moves.
   A finger on a phone does the same.

**Built to be fast and safe:** the photo is a real image on the page first, so the page's main picture loads at once
and search engines see it; the scene draws over it only when it can. It stops when it is off screen, keeps the
drawing size within limits on sharp screens, and has a quality setting. Visitors who ask for less motion see the still
photo, and so do browsers without WebGL. It is hidden from screen readers, since it is decoration. Each layer is its own
small file, loaded only when the scene uses it, so a page keeps its speed score. Like the other one-off elements it is
a download from the [Shortcodes Library](/page-builder/shortcodes-library#elements-you-can-download).

- **14a · The engine and the koi pond.** The picture, water and light layers, koi drawn in code (a bending body whose tail
  bends most, fins, spots and a soft shadow on the floor), lily pads, ripples and fish that flee. The design "Koi pond". *Built: the [Living Scene](/animation-engine/living-scene), a download (Living Scene 1.0.0).*
- **14b · Weather and seasons.** The falling-things layer, wind sway, reflection and heat shimmer. Designs: rainy neon
  street, snowy cabin, autumn leaves on a pond, cherry-blossom tea house reflected in a lake, green hills with a tree.
  *Built: Living Scene 1.0.2 (rain, snow, petals and leaves that land on water; Reflection, Heat shimmer and Wind sway
  surfaces with a surface line; the designs Rainy neon street, Snowy cabin, Autumn leaves on a pond, Cherry blossom over
  a lake and Green hill with a tree). The koi are now drawn as one bending mesh each.*
- **14c · Under water.** A shoal that moves as one, rays of light from above, bubbles, a turtle, jellyfish and manta
  rays. Designs: underwater shoal, turtle in the shallows, jellyfish, manta rays, night shore with glowing waves.
  *Built: Living Scene 1.0.5 (a shoal that moves as one, sea turtles seen from above, jellyfish, manta rays, rising
  bubbles, rays of light from above, an Under water surface and glowing waves at night; the five designs).*
- **14d · In the air.** Birds in a flock, butterflies and fireflies. Designs: sunset with a flock of birds, meadow with
  butterflies, lily pond seen from above.
  *Built: Living Scene 1.0.6 (a flock of birds that flies as one, butterflies that flutter and settle on the flowers,
  blinking fireflies, a Field surface that waves in the wind and an Evening light; the three designs, the lily pond at
  dusk with its koi and pads).*
- **14e · A picture made of light.** Golden dots that drift and gather into a picture (a face, a logo). Design: a face
  of gold.
  *Built: Living Scene 1.0.7 (golden dots that drift, gather into any picture (read by its light, or by its shape for a
  logo), hold it and let go, or gather once and stay; the pointer parts them; the design A face of gold).*
- **14f · Your own creature.** Any cut-out picture as a creature that bends along its body as it swims or flies.
  *Built: Living Scene 1.0.8 (Your own creature in the Creatures list: any cut-out picture swims and bends like the
  koi, its head found for you; and in the Flying list: a cut-out seen from above flies over the scene, beats its wings
  and glides, banks into its turns and casts a shadow; the design Gulls over a beach). This completes phase 14.*

*Less motion:* the still photo. *On phones:* fewer creatures and a smaller drawing size; the finger does what the
pointer does. *Suits:* spas, gardens, hotels, restaurants, travel, nature brands; any site whose opening picture can move.

## Phase 15: Seat Map {#phase-15}

*Added 28 December 2026, asked for by the Unyson+ Library team for a playhouse template.* A seating plan that people
buy from. The first screen shows the room in 3D: a theatre, a cinema or a hall. Free seats glow, and taken ones are
dark. Pick a seat and the camera drops into it, so the visitor sees the stage from exactly there before paying. Then
**Add to cart** puts that seat, for that performance, in the cart. A seat can be sold only once. Under the 3D view
there is always a plain 2D plan that works on every device, with a keyboard and with a screen reader.

It is built in two halves: the selling (in the Shop) and the showing (the element).

- **15a · Seats in the Shop.** A performance is a Shop product, and each seat is one of its variants, with a stock of
  one. The Shop already holds stock while a customer pays, so two people cannot buy the same seat. Three things are
  added:
  - a **seat generator**: from rows, seats per row, gaps and price bands, it makes the seat variants (A1, A2…) with
    their prices, so nobody types three hundred of them;
  - a **fresh "which seats are taken" read** (seats sold, or held while someone pays), which a cached page can ask
    for;
  - **Copy to another performance**, so a run of eight evenings takes one click.
  *Shipped 28 December 2026 in Shop 1.0.11: see [Seats](/extensions/shop/seats).*
- **15b · The 2D plan (the Seat Map element, first part).** It draws the room's layout from the seats the Shop knows
  (rows, curves, aisles, price bands in colour, the stage at the top). Taken seats come from the fresh read.
  - Picking: hover or focus shows the seat's row, number and price. A click picks it, and several can be picked.
    **Best available** picks the best free seats together for a number of people.
  - A **performance picker** lists the products of one category (a show's dates). Add to cart sends the picked seats.
  - Keyboard: the arrow keys move through the seats, and Enter picks one.
  - This part works without WebGL, and it is the whole element on a slow phone or with less motion.
  *Built 28 December 2026 as Seat Map 1.0.0, a Library download: see [Seat Map](/animation-engine/seat-map). The rows
  are drawn straight, as the plan gives them; curved rows come with the 3D room.*
- **15c · The room in 3D (second part).** The same layout, built in 3D: the stalls rise row by row (rake) and curve
  to face the stage, with a balcony and boxes as options.
  - It has curtains that part, a stage with your own backdrop picture, and seats in their price band's colour, drawn
    as one batch so hundreds cost no more than one.
  - **Fly into the seat:** after a pick, the camera moves to that seat's eye height, so the visitor sees the view from
    there.
  - It loads behind a progress bar, and the shaders are prepared before the room shows. It runs on the engine's own
    three.js (the one WebGL Object uses), only when it is in view.
  *Built 28 December 2026 in Seat Map 1.0.1: see [The room in 3D](/animation-engine/seat-map#the-room-in-3d). It uses
  its own lean three.js r186 bundle (loaded only when the room is near the screen). Boxes and a chandelier come with
  the looks (15d).*
- **15d · Looks.** **Theatre** (velvet, gilt, a chandelier), **Cinema** (a screen and straight rows),
  **Hall** (a flat floor and a platform, for talks and concerts). Each look has light and materials made for it.
  Colours, the seat shape and the backdrop can be changed. Your own room as a 3D model, with its seats named, comes
  later, if people ask for it.
  *Built 29 December 2026 in Seat Map 1.0.2: see [Three looks](/animation-engine/seat-map#three-looks). Velvet seats
  with gold for free ones and a flat, painted light are options; the side boxes are scenery, not seats to sell.*
- **15e · Docs, a demo page, and the playhouse template** switched onto the element.
  *Done 29 December 2026: the [Seat Map docs](/animation-engine/seat-map) cover the plan, the 3D room and the looks;
  the free playhouse template is built on the element (theatre look, velvet seats, real Shop seats, no page script); the
  demo page on demos.unysonplus.com is being made.*

*Less motion:* the 2D plan, and no camera flight. *On phones:* the 2D plan first, with the 3D room on a tap. The
seat view still works, as a still picture from that seat. *Suits:* theatres, cinemas, concert halls, comedy clubs,
lecture halls, dinner shows; any event sold by the seat.

**Build order:** 15a and 15b together, since the plan is no use without seats to sell, then 15c, then 15d, then 15e.
The Shop owner reviews 15a before it ships.

## Phase 16: Elements for apps and software sites {#phase-16}

*Added 29 December 2026.* Software and app sites show what the product does: code a developer would write, and the
small screens of the app itself. These Library downloads draw both as sharp, live HTML in your own colours, so they
can be read without the script.

- **16a · Code Tabs.** A code window with tabs for each language or step. It types the code in, cycles the tabs on
  its own, and has a Copy button. Colours come from a small built-in highlighter.
  *Built 29 December 2026 as Code Tabs 1.0.0: see [Code Tabs](/animation-engine/code-tabs).*
- **16b · App Card.** A feature card whose picture is a little piece of the app that plays when it comes into view:
  an A/B test, a settings panel, a week grid, an activity log.
  *Built 29 December 2026 as App Card 1.0.0: see [App Card](/animation-engine/app-card).*
- **16c · Pinned story and word fill.** Already covered by [Scrollytelling](/animation-engine/scrollytelling) and
  [Scroll Text Highlight](/animation-engine/scroll-text-highlight), so nothing new is built.
- **16d · A health check of every Library download.** Each one was tested on a page at 1440 px, on a phone and with
  less motion, on localhost and on the demo pages.
  *Done 29 December 2026: 22 downloads were fixed. They now load their smaller (minified) files, and they keep their
  own text colours under a theme's paragraph and link colours.*

- **16e · One cart for every selling element.** The seven Library elements that sell (Product Stage, Product Wall,
  Product Arc, Book Shelf, Menu Book, Weigh Scale, Seat Map) each carried their own copy of adding to the cart. The
  Shop now has one, so they all add, count and answer the same way; with an older Shop their button opens the product.
  *Built 29 December 2026 in Shop 1.0.16: see [For developers](/extensions/shop/developers#adding-to-the-cart-from-your-own-element-windowfwshopcart).
  Product Stage 1.0.2 also keeps its garnish off the picks and the words.*

- **16f · Fixes found on the demo pages.** Four modules needed a workaround on their demo pages.
  *Done 29 December 2026: the Backgrounds canvas width, the Model Viewer offset and the Scrollytelling phone backdrop
  were fixed in Animation Engine 1.6.44. Load-up Scene 1.0.6 keeps a followed section's own padding as room at the top,
  so its words no longer slide under the site header. The space Scrollytelling's demo menu keeps on the right is the
  page's choice (it clears the chat button), so it stays.*

- **16g · Chart.** One download for the numbers a product page shows: a line or area, bars side by side or stacked,
  or a donut or ring. You type the data into a small table (labels, and up to three series with a name and a colour)
  and add a prefix or suffix ($, %, k). It draws in when it comes into view (the line traces, the bars grow, the donut
  sweeps) and shows each value on hover or tap. It is sharp SVG in your own colours, can be read without the script,
  gives screen readers the values as a table, and shows the finished chart with less motion.
  *Built 29 December 2026 as Chart 1.0.0: see [Chart](/animation-engine/chart).*

*Added 30 December 2026, in this order:*

- **16h · Device Tour.** A laptop or phone frame holding real screenshots of the app. As the page scrolls, the screen
  scrolls inside the frame, and numbered callouts point at features on the way, each with a short line of words. It can
  switch between screens (a dashboard, then settings). It reads without the script as the frame and its first screen.
  *Built 30 December 2026 as Device Tour 1.0.0: see [Device Tour](/animation-engine/device-tour).*
- **16i · Integrations Hub.** Your logo in the middle and the apps it connects to around it, joined by lines. Small
  pulses run along the lines when it comes into view; hovering or focusing a logo names it and lights its line. Each
  logo can link to its own page.
  *Built 30 December 2026 as Integrations Hub 1.0.0: see [Integrations Hub](/animation-engine/integrations-hub).*
- **16j · Command Palette.** A quick-search window like an app's, which types a query and shows the matching results
  one by one, with their keyboard keys. It cycles through a few queries, each result can be a link, and visitors can
  type into it to filter the list.
  *Built 30 December 2026 as Command Palette 1.0.0: see [Command Palette](/animation-engine/command-palette).*
- **16k · Release Notes Feed.** A short list of recent releases (version, date and a tag such as New, Improved or
  Fixed), with the newest sliding in at the top so the product looks active. Each entry can link to its changelog.
  *Built 30 December 2026 as Release Notes Feed 1.0.0: see [Release Notes Feed](/animation-engine/release-notes).*

**Phase 16 is complete** (30 December 2026, with the Release Notes Feed).

## Order of work

Decided 25 November 2026: **Phase 9 first, then Phase 7, then Phase 8, then Phase 10.** Phase 9 (the scroll core, in
place of GSAP) shipped in Animation Engine 1.5.34: see [the scroll core](/animation-engine/scroll-core). Phase 11 (one
motion core for every module) shipped in Animation Engine 1.5.35 and 1.5.36: see [the motion core](/animation-engine/motion-core).
Phase 12 (added 9 December 2026) started with 12a, the loader-to-header-logo handoff; **Phase 12 is complete** (14 December 2026, with 12j).
[Phase 14](#phase-14), the Living Scene (added 27 December 2026), came before the rest of Phase 13, since a team was waiting for it.
**Phases 13 and 14 are complete** (28 December 2026, with Living Scene 1.0.8). **[Phase 15](#phase-15), the Seat Map, is complete** (29 December 2026, with Seat Map 1.0.2). **[Phase 16](#phase-16), elements for apps and software sites, is complete** (30 December 2026, with Release Notes Feed 1.0.0).

## Open ideas

No open ideas right now. The last one, **Product Orbit with a real 3D model**, is built in Animation Engine 1.5.94:
the [WebGL Object](/animation-engine/webgl-object#product-orbit-with-a-3d-model) Product Orbit scene now takes a GLB
or glTF model (Draco works), lights it like a studio product shot and orbits it as the page scrolls, with or without
the ring of images around it.

Added after Phase 12: the [Shade Picker](/animation-engine/shade-picker) (Animation Engine 1.5.97), which shows one
product photo in every colour the product comes in by recolouring the photo itself. [Strike to Headline](/animation-engine/strike-headline) (1.6.14)
crosses out the words of a sentence as the visitor scrolls, until only the headline is left. [Scroll Line](/animation-engine/scroll-line) (1.6.17)
draws one line down the whole page, through the shapes placed on its way. [Hanging Badge and Passes on a Strap](/animation-engine/hanging-badge) (1.6.17)
hang a two-sided pass, or a row of small cards, from a printed strap that swings. [Photo Prints](/animation-engine/photo-prints) (1.6.20)
scatters photos over the page as paper prints that turn over, and can open the page with the first one. [Image Sequence](/animation-engine/image-sequence#play-on-arrival-then-scroll) (1.6.20) can play by itself on arrival and then follow the scroll, and a product you drag to turn can turn with the scroll too. [Scroll Counter](/animation-engine/scroll-counter) (1.6.20) is a number or a clock that counts with a film, a story or the page. [Travelling Picture](/animation-engine/travelling-picture) (1.6.22) keeps one object on screen down the whole page, and [Loose Pieces](/animation-engine/loose-pieces) (1.6.22) burst open with the page and drift around its content. [Sports Court](/animation-engine/sports-court) (a download) shows a padel, tennis, pickleball or five-a-side court from above, then tilts into it and serves a ball that lands as the heading's full stop. [Dot Crowd](/animation-engine/dot-crowd) (a download) lights up a crowd of dots to a percentage, for a rollout, a goal or seats filling. [Book Shelf](/animation-engine/book-shelf) (a download) shows a bookshop's Shop products on a bookcase, and opens each book to its first line on the way to the cart.

## How a plan gets here

New work arrives from three places: a comparison like the one above, real use (an AI agent that meets a motion the
engine does not cover reports it, see [Extending the engine](./3d-motion-roadmap/extending-the-engine.md)), and
requests. The *why* behind each settled choice goes into the [Design Decisions](/decisions) log.
