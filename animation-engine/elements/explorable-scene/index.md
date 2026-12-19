---
sidebar_position: 11.33
title: Explorable Scene
slug: /explorable-scene
description: An explorable 3D scene for WordPress. A room or place made in Blender that visitors move through. The camera flies between named cameras, a click on a seat shows its view, and a video can play on a screen in the room. Baked lighting keeps it smooth on phones.
---

# Explorable Scene

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Explorable Scene in the **Animation Engine** group.
Sites that already use it keep it. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

**Explorable Scene** puts a room or a place on the page that visitors move through. You make it in Blender, with one camera for each place worth a stop. On the page, buttons, links or the page's own scroll **fly the camera** from stop to stop. Objects you name light up under the pointer and **do something when clicked**: the camera sits in the clicked seat and looks at the screen, or a card opens, or a link, or a message goes out to other elements. A **video can play on a surface** in the room, such as a cinema screen or a TV.

The scene's lighting is **baked in Blender**: lamps, wall lights, the glow of the screen and the light bouncing off the walls are painted into one picture. The page then draws the room without any lights, so a detailed room runs smoothly on a phone.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/explorable-scene/)**: a 48-seat cinema. Click a seat to see the screen from it.

<img src="/img/animation-engine/explorable-scene/hover-a-seat.webp" alt="A 3D cinema on a page: a seat under the pointer is tinted and labelled Seat-E6, with stop buttons along the bottom" width="1152" />

## Where to find it

Builder palette → **Animation Engine** → **Explorable Scene**. It needs the Animation Engine extension, version 1.5.88 or later.

## What it is for

- **Venues**: a cinema, theatre or stadium where people want to see the view from a seat before they choose one.
- **Spaces for rent or sale**: a showroom, an office, a hotel room or an event hall, with a stop for each corner.
- **Exhibitions and museums**: a gallery room where clicking a piece opens its card.
- **Products in their setting**: a kitchen, a shop fit-out or a stand, with the screens in it playing your own video.

The scene is **one section of a normal page**, never the whole site, so the rest of the page stays readable for search engines and screen readers. The element also writes the description and each stop's caption into the page as plain text.

## Make the scene in Blender

The AI Dev Kit's Blender tool turns a Blender scene into the file this element reads, in one step:

```
studio-cli blender glb cinema.py --bake --no-bake "Screen"
```

- **`--bake`** bakes every light in the scene into one picture spread over all the solid objects. It keeps the **cameras** and every object's **name**, compresses the geometry (Draco) and saves the picture as WebP. On a graphics card it takes seconds: the demo cinema, 102 objects, bakes in about 50 seconds at full quality.
- **`--no-bake "Screen"`** leaves an object with its own material: a screen that will play a video, or a TV. Glass and other see-through objects are left out on their own.
- **`--bake-size 1024`** makes a lighter file for phones (the element's **Lighter file for phones** option). The default is 2048.
- **`--bake-samples`** sets how smooth the light is (default 256), and **`--bake-exposure`** how bright it is (by default, as it is lit in Blender, with a scene that is far too dark lifted a little).

The preview shows each camera's view as the page will draw it. An AI agent connected to the kit does the same with the `blender_glb` tool (`bake: true`). The [Blender tools](/animation-engine/blender-tools) page covers the kit's other web exports.

**In Blender**, before you export:

- **One camera per stop**, named for the place: *Overview*, *Front row*, *Back row*. The element finds them by name.
- **Every object you want to click is its own object**, named for what it is. Name a set so that one wildcard covers it: *Seat-A1*, *Seat-A2* … are all `Seat-*`.
- **A video surface needs UVs** that run left to right and bottom to top across it.
- **Keep the lights in the scene.** The bake uses them, then removes them.

A GLB baked with another tool works too: set **Lighting** to *All baked in the model*.

## Model tab

| Option | Default | What it does |
| --- | --- | --- |
| **Scene file (.glb)** | — | A link to the GLB, or **pick it from Media**. |
| **Lighter file for phones (.glb)** | — | Optional. Used on screens under 768px wide. Keep the same camera and object names. |
| **Description** | — | What the scene shows. Screen readers read it, and it is written into the page for search engines. |
| **Poster image** | — | Shown while the scene loads, and in its place where 3D can't run. A still from the first stop works best. |
| **Height (px)** | 620 | 280–1200, when the scene moves by buttons. In scroll mode it fills the screen. |
| **Height on phones (px)** | 480 | 240–900. |

## Stops tab

| Option | Default | What it does |
| --- | --- | --- |
| **Camera stops** | — | The places the camera can go, in order. Each has a **Camera name** (as named in Blender), the **Button text** (blank uses the camera name) and an optional **Caption** shown while the camera is there. The first stop is where the scene starts. Without any, it opens on an overview. |
| **Moves by** | Buttons and clicks | **Buttons and clicks**: the scene has its own height and visitors choose where to go. **Scrolling the page**: the scene fills the screen and stays there while the page's scroll flies it from stop to stop; the buttons then scroll the page to their stop. |
| **Scroll per stop (screens)** | 1 | 0.5–3. In scroll mode, how far the page scrolls from one stop to the next. The camera holds still at each stop for a moment, then travels. |
| **Flight time (seconds)** | 1.6 | 0–4. For a flight across the whole scene; short hops are quicker. The camera rises a little on the way, like a drone. 0 cuts straight there. |
| **Stop buttons** | Along the bottom | Along the bottom, along the top, or hidden (links and clicks only). |
| **Drag to look around (°)** | 20 | 0–60. How far visitors can turn the view at a stop by dragging. It eases back at the next flight. 0 turns it off. |

**A camera made for a wide screen still fits a phone.** On a narrower screen the element widens the view, up to 100°, so the sides of the stop stay in the picture.

## Clickable tab

**Clickable objects** is a list. Each entry names an object in the model (**Object name**; end it with `*` to cover many, such as `Seat-*`) and says what a click does:

| A click | What happens | Its settings |
| --- | --- | --- |
| **Looks from here** | The camera flies to the clicked object, stands at eye height on it, and faces another object: sit in a seat and look at the screen. | **Look at**: the object to face (`Screen`, `Pitch`); blank faces the middle of the scene. **Eye height**: above the bottom of the clicked object, 1.15 m for a seated person. |
| **Flies to a stop** | Like pressing that stop's button. | **Camera name**. |
| **Shows a card** | A card opens over the scene, with a title, text and a picture. Escape or × closes it. | **Card title**, **Card text**, **Card picture**. |
| **Opens a link** | Goes to the address. | **Link URL**, **Open in a new tab**. |
| **Sends an event** | Sends a message other elements and scripts can react to (below). | **Event name**. |
| **Nothing** | Only the label shows. | — |

Every entry also has a **Label under the pointer**, such as `Seat {name}` or `Section 104`. `{name}` becomes the clicked object's name, in labels and in card text. The object is tinted in the **Highlight colour** while the pointer is on it.

When an object and its parts both match (a seat and its arm rests), the whole seat is the one clicked.

**List clickable objects for keyboards** (on by default) adds a button for each object named in full (not the `*` ones). The buttons are hidden until someone tabs to them, so keyboard and screen-reader users can reach the same things.

<img src="/img/animation-engine/explorable-scene/view-from-the-seat.webp" alt="The view from seat E6: the cinema screen playing a video, with the backs of the seats in front at the bottom" width="1152" />

## Video tab

**Videos on surfaces** plays a video on a named object: a cinema screen, a TV, a phone in the scene. Each entry has the **Object name**, the **Video** (a link or from Media; MP4 or WebM), **Loop**, and **Click to pause and play**.

Videos play **muted**, and only while the scene is on screen. The object needs UVs that run left to right and bottom to top across it; the demo cinema's script shows how to set them.

## Look tab

| Option | Default | What it does |
| --- | --- | --- |
| **Lighting** | Automatic | **Automatic**: the objects baked by the kit are drawn as baked, and anything else (a screen, glass) in studio light. **All baked in the model**: for a GLB baked with another tool. **Studio light for everything**: for a model that was not baked. |
| **Studio light strength** | 1 | 0–3. |
| **Studio exposure** | 1 | 0.3–2.5. |
| **Background** | Near black | Behind the model where it does not fill the view. |
| **Caption and button text** | White | The text colour of the captions and stop buttons. |
| **Rounded corners (px)** | 12 | 0–40. |
| **List the model's names** | No | Writes the cameras and objects to the browser console, so you can copy their names. Turn it off when done. |

<img src="/img/animation-engine/explorable-scene/card.webp" alt="A card titled The screen open in the top right corner of the cinema scene" width="1152" />

## Move the scene from elsewhere on the page

A link or a button anywhere on the page can send the camera to a stop:

- A link to **`#scene-stop:Back row`** (the stop's camera name or button text).
- Any element with **`data-scene-stop="Back row"`**. Add `data-scene="<the scene's CSS id>"` when the page has more than one scene.
- From a script: `window.upwExploreScene.go('Back row')`.

## Events for other elements

Every stop and click sends **`upw:explore-scene`** on `window`. Its `detail` holds `scene` (the element's id), `type` (`stop`, `click` or `event`), `name` (the stop, or the entry's event name) and `part` (the clicked object). A booking form, a counter or an analytics script can listen for it:

```js
window.addEventListener('upw:explore-scene', (e) => {
	if (e.detail.type === 'click') {
		console.log('Picked', e.detail.part); // e.g. "Seat-E6"
	}
});
```

The element itself takes no bookings: it has no taken seats, payments or tickets. A shop or events feature can use these events for that.

## Phones, reduced motion and older browsers

<img src="/img/animation-engine/explorable-scene/phone.webp" alt="The cinema scene on a phone, seen from the back row, with the stop buttons wrapping onto two lines" width="342" />

- **Phones**: the lighter file when one is set, a lower drawing resolution, and the wider view described above. Touch: tap to click, drag to look around; the page still scrolls with a vertical swipe.
- **Reduced motion**: the camera cuts to each stop instead of flying, scroll mode becomes buttons, and videos show their first frame until clicked.
- **No 3D** (a very old browser or a blocked graphics card): the poster stays, with the description and the stops' captions written under it.
- **Loading**: three.js, the 3D library (about 200 KB compressed), is fetched only when a scene comes near the screen. A page without a scene, or with one far down that is never reached, does not load it. Compressed models are decoded with a copy shipped in the plugin, never from another site.

## Two worked examples

**A cinema** (the demo): stops *The room*, *Front row*, *Back row* and *From the stage*. A `Seat-*` entry **Looks from here** at `Screen` with the label `{name}`. The screen plays a looping film, and the screen frame opens a card.

**A stadium**: model the venue with each seating section as its own object (`Section-101`, `Section-102` …) holding its seats (`S101-R1-1` …), and four cameras: *Stadium*, *Seat map* (straight down from above), *Pitch* and *Concourse*.
- The **Seat map** stop shows the sections from above.
- A `Section-*` entry with the label `Section {name}` names each one as the pointer passes. Its click **Flies to a stop**, or **Looks from here** at `Pitch` with an eye height of 1.2 for an overall view from that section.
- A seat entry (`S*`) then shows the exact view of the pitch from that seat.
- Send an **event** from each so the page's booking form can show what was picked.

## Limits

- One scene file per element (plus its phone version). Animations in the file do not play.
- A linked copy in Blender (Alt+D) gets its own baked lighting, so a room with hundreds of copies makes a larger file. Join the ones that never need to be clicked.
- Light is baked once: it does not change on the page, and shiny reflections stay where they were baked. Objects that are not baked are lit by the studio light.
- Videos play muted.
- The scene is not a booking system: it sends events, and a booking feature has to listen for them.
