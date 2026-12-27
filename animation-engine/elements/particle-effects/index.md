---
sidebar_position: 11.3
title: Particle Effects
slug: /particle-effects
description: Nine particle effects for WordPress — a vortex, a halo, a dandelion in the wind, light filaments, a storm of your own pictures, embers, your words or your logo drawn in dots, or a path of light that leads visitors down the page as they scroll.
---

# Particle Effects

**Particle Effects** fills an area with hundreds of moving particles that react to the visitor: they step aside for the pointer and spring back, spin up as the page scrolls, or scatter as they leave the screen. There are nine effects, and any of them can stand **on its own** or sit **behind a Section's** text and buttons.

See them all on the **[live demo page](https://demos.unysonplus.com/animation-engine/particle-effects/)**.

## Where to find it

Builder palette → **Animation Engine** → **Particle Effects**. It needs the Animation Engine extension, version 1.5.78 or later.

## The nine effects

| Effect | What it looks like | Its own options |
| --- | --- | --- |
| **Vortex** | A spiral drawn into its middle. | **Arms** (1–8), **Pull to the middle** (0 only spins), **Tilt** (0–85°). |
| **Halo** | A glowing ring of particles. | **Thickness**, **Tilt** (0 is a full circle; higher leans it back). |
| **Dandelion** | A seed head whose seeds blow away and grow back. | **Wind**: how many seeds are taken. 0 keeps them all. **A gust on click**, **Gust strength**: see [A gust on click](#a-gust-on-click). |
| **Light Filaments** | Threads of light that gather in the middle and fan out at the sides, with beads running along them. | **Strands** (10–120), **Spread**. |
| **Image Storm** | Your own pictures circling in depth. | **Pictures**, **Picture size**, **Rounded corners**. |
| **Embers** | Glowing specks drifting across. | **They drift**: up, down, left or right. |
| **Words** | Your words drawn in particles that fly in from every side. | **Words** (Enter for a new line), **Weight**. Uses the font of your headings. |
| **Your Logo** | Your logo or any picture drawn in particles: they fly in, step aside for the pointer and come together again. | **Logo or picture**, **Its alt text**, **Size (%)**, **Colours**. See [Your Logo](#your-logo-a-logo-made-of-particles). |
| **Light Path** | A stream of light flowing along a path down the section; its bright head follows the scroll. | **Path**, **Bends**, **Swing**, **Your own path**, **Behind the head**, **Stream width**, **Show the way ahead**. See [Light Path](#light-path-a-stream-of-light-down-the-page). |

<img src="/img/animation-engine/particle-effects/effect.png" alt="The Effect tab of the Particle Effects element" width="825" />

Every effect also has:

| Option | Default | What it does |
| --- | --- | --- |
| **Amount (%)** | 100 | 20–200. How many particles. |
| **Particle size** | 1 | 0.4–3. |
| **Speed** | 1 | 0–3. 0 stands still (the pointer still moves it). |

## A gust on click

On the **Dandelion**, a click or a tap blows the seeds near it away from where you pressed: press on the left and they
fly off to the right, rising and turning upright like little parachutes, then they grow back on the head. It works
with a finger on a phone too, which gives the effect something to do where there is no pointer to follow.

<img src="/img/animation-engine/particle-effects/dandelion-gust.webp" alt="Four moments on a phone: the full seed head, a tap beside it, the seeds flying off away from the tap, and the head grown back" width="800" />

| Option | Default | What it does |
| --- | --- | --- |
| **A gust on click** | Yes | Turn it off to keep the seeds for the wind alone. |
| **Gust strength** | 0.6 | 0.2–1. How far the gust reaches and how many seeds it takes. |

- A click on a link, a button or a form field in the same section does nothing to the seeds.
- **Less motion:** visitors who ask for less motion see the still dandelion, and a click does nothing.

## Your Logo: a logo made of particles

*Needs Animation Engine 1.6.31 or later.*

The particles fly in from every side and settle into your logo. When the pointer passes they step aside (or come
closer, or swirl: the **Reactions** tab), and once it has gone they come together again.

<img src="/img/animation-engine/particle-effects/your-logo.webp" alt="Two frames of a three-ring logo drawn in green, teal and yellow particles: the finished logo, and the same logo with the pointer pushing part of one ring aside." width="740" />

| Option | Default | What it does |
| --- | --- | --- |
| **Logo or picture** | | A logo on a see-through background (PNG or SVG) works best. On a plain background, such as a JPG on white, the colour of its corners is left out and only the rest is drawn. |
| **Its alt text** | | Read by screen readers. Empty = the alt text from the Media Library. |
| **Size (%)** | 70 | 30–95. How much of the area it fills. |
| **Colours** | The picture's own colours | Or **Colors 1 to 3** from the Style tab, blended from left to right. |

- Use a picture from **your own Media Library**. A picture from another site cannot be read by the browser, so the
  element shows the picture as it is instead.
- A white logo needs a dark background, and a dark logo a light one with **Glow** off (Style tab).
- Without JavaScript, and until the particles are drawn, the logo shows as an ordinary picture.

## Light Path: a stream of light down the page

**Light Path** (Animation Engine 1.5.92 or later) draws a path down the element and sends a stream of glowing
particles along it. Its bright head **follows the scroll**: it always sits on the furthest point of the path that has
reached the middle of the screen, so as the visitor scrolls, the light runs ahead of them down the page, from one
heading to the next. Scrolling back up draws it back.

Use it behind a tall Section (**Style › Placement › Behind the section**), with your content on top: a story told in
steps, a timeline, a long landing page.

<img src="/img/animation-engine/particle-effects/light-path-grow.webp" alt="A wave-shaped light path: the lit stream above, its bright head at the middle of the screen, a faint line where it has not been yet" width="825" />

| Option | Default | What it does |
| --- | --- | --- |
| **Path** | Wave | **Wave** (smooth bends from side to side), **Zigzag** (sharp turns), **Loops** (it curls into a loop at each bend), **Straight down**, or **Your own path**. |
| **Bends** | 3 | 1–8. How many times it swings from side to side on the way down. |
| **Swing (% of the width)** | 30 | 5–45. How far it swings from the middle. |
| **Your own path** | empty | Only for **Your own path**: the `d` of an SVG path, drawn from the top down, in numbers from 0 to 100 across and down. It is stretched to fit the element. Example: `M50 0 C90 25 10 50 50 75 S90 100 50 100`. Only path characters are kept. |
| **Behind the head** | The whole way lights up | **The whole way lights up** keeps the path lit from the top to the head. **A tail, like a comet** lights only a short tail behind it. |
| **Stream width (px)** | 18 | 2–80. How wide the stream of particles is near the head. Phones use 70% of it. |
| **Show the way ahead** | Yes | A faint line where the light has not been yet. |

<img src="/img/animation-engine/particle-effects/light-path-comet.webp" alt="The comet version: only a short tail of light behind the head" width="825" />

The head glides to its place, so it never jumps with the scroll wheel. **Amount**, **Particle size**, **Speed**, the
colors, **Glow** and the **Pointer** reaction work as for the other effects. The Scroll reaction **It scatters as it
leaves the top** fades the path as the section leaves. **Reduced motion:** the whole path is drawn lit, standing still.
Draw your own path from the top down: the head follows the path in the order it was drawn.

## Reactions tab

| Option | Default | What it does |
| --- | --- | --- |
| **Pointer** | Move away | **Nothing**, **Move away**, **Come closer** or **Swirl round it**. The particles spring back when the pointer leaves. Devices without a mouse skip it. |
| **Reach (px)** | 150 | 40–400. How far from the pointer the particles feel it. |
| **Scroll** | Nothing | **Scrolling speeds it up**, or **It scatters as it leaves the top**. |

<img src="/img/animation-engine/particle-effects/reactions.png" alt="The Reactions tab of the Particle Effects element" width="825" />

## Style tab

| Option | Default | What it does |
| --- | --- | --- |
| **Placement** | On its own | **On its own** has a **Height** and **Rounded corners**. **Behind the section** fills the Section the element is in, under its content, which stays clickable. |
| **Color 1–3** | Mint, green, teal | The particles' colors, blended from the first to the third. Theme colors are available. |
| **Glow** | Yes | Particles light each other up. Made for a dark background: turn it off on a light one. |
| **Background** | A color, `#07130f` | A color, or **None** to see the section through it. |

<img src="/img/animation-engine/particle-effects/style.png" alt="The Style tab of the Particle Effects element" width="825" />

The usual **Animations** and **Advanced** tabs are there too.

## Examples

- **A hero background:** put the element in the hero Section, choose **Light Filaments**, and set Placement to **Behind the section**. Your heading and buttons sit on top.
- **A portfolio opener:** **Image Storm** with ten pictures of your work, Pointer **Move away**, Reach 200.
- **A closing line:** **Words** with two short words, Scroll **It scatters as it leaves the top**.
- **A brand opener:** **Your Logo** with your logo on a see-through background, Pointer **Move away**.

## Phones, speed and accessibility

- **Phones** get about half as many particles, and a shorter area. A device that can't keep up gets fewer still.
- It **stops drawing while it is off screen**, and uses no outside library.
- **Reduced motion:** visitors who ask for less motion see one still frame (**Your Logo**: the finished logo).
- The canvas is hidden from screen readers. **Words** keeps its text on the page for them and for search engines, and **Your Logo** keeps its picture with its alt text.
- Image Storm loads the **medium** size of each picture, not the original.

## Good to know

- One or two on a page is plenty: each draws on its own canvas.
- A thin font or a long sentence is hard to read as particles. Use one to three words.
- For a 3D particle sphere, or one picture rebuilt out of dots in 3D, use [WebGL Object](/animation-engine/webgl-object).
