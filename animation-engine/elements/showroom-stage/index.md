---
sidebar_position: 12.99988
title: Showroom Stage
slug: /showroom-stage
description: A first screen for a showroom. One room, photographed with a different product in it each time, shown one at a time and picked from a frosted bar that moves on by itself. A clip can play for a pick, the page heading sits over the photo, and the page can open with a count and two glass doors.
---

# Showroom Stage

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Showroom Stage in the **Animation
Engine** group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A first screen for anything that is shown in a room: cars, boats, sofas, bikes, pianos. You photograph the same room
from the same place with a different product in it each time. The stage shows one photo at a time, full width and full
height, and a frosted bar at the bottom names each one. The bar moves on by itself, a thin line filling under the pick
that is showing, until the visitor clicks a pick; then it stays on that one. Because only the product changes from photo
to photo, each change reads as the product being swapped in the room.

The page heading (a small line and a title) sits over the top of the photo, on a soft shade. A pick can also have a
short muted clip filmed from the same place, the product turning on its stand, say, which plays while that pick shows.

<img src="/img/animation-engine/showroom-stage/stage.webp" alt="A full-width photo of a showroom with tall windows and wooden slats. A pearl white coupe stands on a lit turntable. Over the top, the small line The Aurovane house, open daily, and the title Welcome to the house of Aurovane, its second line in italic peach. At the bottom, a frosted bar with four picks: Lumen GT, grand tourer, 680 km, highlighted with its line half filled, then Nocturne, Vela and Strata." width="700" />

*Needs Animation Engine 1.6.24 or later.*

**See it live:** the [Showroom Stage demo page](https://demos.unysonplus.com/animation-engine/showroom-stage/) opens
with the glass doors over four cars (one with a clip), then shows the plain settle opening, three picks with a lighter
shade and a lower stage, and how it looks on phones.

## Add it

Builder palette → **Animation Engine** → **Showroom Stage**. Put it first on the page, in a section with no top or
bottom spacing.

1. In **Picks**, add two to eight picks. For each, upload the **Photo**, write the **Name** and a short **Note**, and
   the **Alt text**.
2. In **Heading**, write the small line and the **Title**. Put the second line of the title in `<em>…</em>`, e.g.
   `Welcome to the <em>house of Aurovane.</em>`: it starts on its own line, in the second colour.
3. In **Opening**, choose how the page opens.

### Taking the photos

- Same room, same camera, same light, only the product changes. Lock the camera on a stand; with a generated image,
  keep the room and ask for the product to be swapped.
- Wide photos, about 2400 x 1340. The first one is the one the page opens on.
- A clip is filmed from the very same place and loops (a few seconds of the product turning, say). Keep it short and
  small (an MP4 under about 2 MB): it is loaded only when its pick first shows.

## Opening

| Opening | What it does |
| --- | --- |
| **None** | The photo is there from the start. |
| **Settle** (the default) | The photo eases back from a little closer (1.12 times) into place over 2.4 seconds, and the heading and the picks rise in after it. |
| **Doors** | A plain screen in the loading colour, with the **Brand word** and a count to 100% under it, stays only until the first photo is ready to show (since 1.0.1, the doors open the moment it is, with no extra wait). Then two tinted glass doors, with the brand word etched across them (split in half) and a steel handle on each, slide apart, and the photo settles behind them. The glass fades as the doors start to slide, so the page is clear soon after they open (since 1.0.3). |

<img src="/img/animation-engine/showroom-stage/doors.webp" alt="Two dark tinted glass doors halfway open over the showroom photo. The left door carries the etched letters AURO and the right one VANE, each with a thin steel handle bar near the opening. The car on its turntable shows in the gap, and the heading is still faint behind the glass." width="550" />

Use **Doors** once a page, on its first screen. It covers the whole window, the site's header too, so it is the very
first thing a visitor sees. It never stays longer than seven seconds, even on a very slow line.

## On phones

On a phone the whole photo is shown, top to bottom, at about half the height of the screen, and fades into a plain
background above and below, so the product is never cut off at the sides of a tall screen. The heading sits above it and
the picks stand two by two under it. Clips do not play on phones. Since 1.0.1 every photo is offered in all the sizes
WordPress made of it, so a phone or a small screen loads a size that fits rather than the full photo. A **Phone photo**
(about 1200 wide) is still worth uploading for each pick when the photo is very large or a different crop suits a phone;
phones then load that (in its sizes) instead.

<img src="/img/animation-engine/showroom-stage/phone.webp" alt="The same stage on a phone. The heading Welcome to the house of Aurovane on a dark background, the showroom photo across the middle with the white car on its turntable, fading out at its top and bottom, and the four picks two by two under it." width="260" />

## Screen readers, keyboard, less motion and no JavaScript

- The picks are tabs: the arrow keys move from one to the next (and show it), Home and End go to the first and last.
  Choosing one with the keyboard holds it, like a click.
- Each photo has its own alt text, and only the photo that shows is read.
- The bar stops moving on by itself while the stage is off screen and while the browser tab is hidden.
- With **reduce motion** on (and the Animation Engine's "respect reduced motion" setting on), there is no opening, the
  photos change at once, the bar does not move on by itself and no clip plays.
- Without JavaScript the first photo shows, and the picks are plain links that show their photo.
- The first photo is loaded first and at high priority, as it is the largest thing on the screen; the others wait.
  Since 1.0.4 they wait for the script: the page asks for no other photo until the stage has opened (a moment after
  the doors part), or until the visitor points at or tabs to a pick, or until a second before the stage moves on by
  itself. Before, a phone fetched every photo at once, while the doors were still closed, which slowed the first
  screen. Visitors without the script still get every photo: a plain copy of each sits in a `<noscript>` tag, so the
  pick links show them as before.

## Options

### Picks

| Option | What it does |
| --- | --- |
| **Picks** | Two to eight. Each has a **Photo**, a **Phone photo** (optional), **Alt text**, a **Clip** (optional, MP4 or WebM), a **Name**, a **Note** (the small line under the name) and a **Link** (optional: clicking the photo goes there). |
| **Seconds per pick** | 3 to 20 (7 by default). |
| **Move on by itself** | Off = it stays on the first pick until the visitor chooses. |
| **Show the picks** | Turn the frosted bar off to use the stage as a single photo with a heading. |
| **Picks label** | What screen readers call the bar, e.g. "Choose a car for the turntable". |
| **Picture focus (down)** | Where the photo is cut when the screen is a different shape from the photo: 0 keeps the top, 100 the bottom. 62 keeps a product on the floor in view. |

### Heading

| Option | What it does |
| --- | --- |
| **Small line** | Above the title, in small capitals. Empty = none. |
| **Title**, **Title tag** | H1 (the default: this is usually the page's main heading), H2 or a paragraph. `<em>` starts the second line. |
| **Title size** | On a wide screen, 32 to 140 px (88 by default). It gets smaller on narrower screens. |
| **Space above the heading** | Room for a header that sits over the photo, 24 to 260 px. |
| **Text colour**, **Second line colour** | White and a warm peach by default. They hold over a theme's heading, paragraph and link colours (since 1.0.2). |
| **Shade** | How dark the top and bottom of the photo get, so the words and the picks read. 0 = none. |

### Opening

| Option | What it does |
| --- | --- |
| **Opening** | None, Settle or Doors (see above). |
| **Opening speed** | **Normal** or **Quick** (since 1.0.5). Quick finishes the whole opening about a second after the first photo is ready: the doors slide off and the glass fades within 0.8 s, and the heading and picks arrive by about 1 s, instead of about 2.5 s. The first screen settles sooner, which helps the page's speed score (its Speed Index). Visitors who ask for less motion still get no opening. |
| **Brand word** | Doors only: on the loading screen and etched across the doors. |
| **Loading screen colour**, **Loading screen text** | Doors only. A warm beige and near-black by default. |
| **Door tint** | Doors only: the colour of the glass. |

### Size

| Option | What it does |
| --- | --- |
| **Height** | 50 to 100% of the screen. |
| **Smallest height** | 360 to 1000 px (640 by default). |
| **Full width of the screen** | On by default: the stage reaches both edges of the window even in a boxed section. |
| **Phone: photo height** | 30 to 80% of the screen (50 by default). |
| **Phone: background colour** | Around the photo on phones. Pick the darkest colour of the room so the fade is invisible. |

## Good to know

- The photos crossfade, so they must line up: if the camera moved between two photos, the room jumps.
- For one product you can turn in 3D, use the [Model Viewer](/animation-engine/model-viewer); for a product line shown
  one after another on a coloured stage, use [Product Stage](/animation-engine/product-stage).
- To uncover a single product with a click further down the page, use [Cover Reveal](/animation-engine/cover-reveal).
