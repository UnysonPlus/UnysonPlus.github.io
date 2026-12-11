---
sidebar_position: 11.3
title: Particle Effects
slug: /particle-effects
description: Seven particle effects for WordPress — a vortex, a halo, a dandelion in the wind, light filaments, a storm of your own pictures, embers, or your words drawn in dots. They react to the pointer and the scroll.
---

# Particle Effects

**Particle Effects** fills an area with hundreds of moving particles that react to the visitor: they step aside for the pointer and spring back, spin up as the page scrolls, or scatter as they leave the screen. There are seven effects, and any of them can stand **on its own** or sit **behind a Section's** text and buttons.

See all seven on the **[live demo page](https://demos.unysonplus.com/animation-engine/particle-effects/)**.

## Where to find it

Builder palette → **Animation Engine** → **Particle Effects**. It needs the Animation Engine extension, with a version newer than 1.5.70.

## The seven effects

| Effect | What it looks like | Its own options |
| --- | --- | --- |
| **Vortex** | A spiral drawn into its middle. | **Arms** (1–8), **Pull to the middle** (0 only spins), **Tilt** (0–85°). |
| **Halo** | A glowing ring of particles. | **Thickness**, **Tilt** (0 is a full circle; higher leans it back). |
| **Dandelion** | A seed head whose seeds blow away and grow back. | **Wind**: how many seeds are taken. 0 keeps them all. |
| **Light Filaments** | Threads of light that gather in the middle and fan out at the sides, with beads running along them. | **Strands** (10–120), **Spread**. |
| **Image Storm** | Your own pictures circling in depth. | **Pictures**, **Picture size**, **Rounded corners**. |
| **Embers** | Glowing specks drifting across. | **They drift**: up, down, left or right. |
| **Words** | Your words drawn in particles that fly in from every side. | **Words** (Enter for a new line), **Weight**. Uses the font of your headings. |

<img src="/img/animation-engine/particle-effects/effect.png" alt="The Effect tab of the Particle Effects element" width="825" />

Every effect also has:

| Option | Default | What it does |
| --- | --- | --- |
| **Amount (%)** | 100 | 20–200. How many particles. |
| **Particle size** | 1 | 0.4–3. |
| **Speed** | 1 | 0–3. 0 stands still (the pointer still moves it). |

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

## Phones, speed and accessibility

- **Phones** get about half as many particles, and a shorter area. A device that can't keep up gets fewer still.
- It **stops drawing while it is off screen**, and uses no outside library.
- **Reduced motion:** visitors who ask for less motion see one still frame.
- The canvas is hidden from screen readers. **Words** keeps its text on the page for them and for search engines.
- Image Storm loads the **medium** size of each picture, not the original.

## Good to know

- One or two on a page is plenty: each draws on its own canvas.
- A thin font or a long sentence is hard to read as particles. Use one to three words.
- For a 3D particle sphere, or one picture rebuilt out of dots, use [WebGL Object](/animation-engine/webgl-object).
