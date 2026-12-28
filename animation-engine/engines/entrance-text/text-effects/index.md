---
sidebar_position: 7
title: Text Effects
slug: /text-effects
---

# Text Effects

:::tip[Try it live]
Every effect below is interactive in the **[Text Effects playground](./playground.mdx)** —
pick an effect, tweak its options, and copy the generated sample.
:::

Kinetic typography for any element's text — split-character reveals, scramble/decode, typewriter, gradient shimmer, glitch, count-up, rotating words, and dozens more. Self-contained vanilla JS, **no GSAP**.

## Live demo

**→ [See it in the Animation Engine demos](https://demos.unysonplus.com/animation-engine/text-effects/)** — an interactive showcase you can explore.

## Where to find it

Open any element with text → **Animations** tab → **Add Animation** → **Entrance** → **Text Effect**. It's a **popover of animated tiles** in five tabs, with a search box; remove it with the card's **×** (or pick **None**).

## The effects

**39 effects**, in the picker's five tabs:

- **Reveal:** Blur Reveal · Mask Reveal · Split Reveal · Slide · Skew Reveal · Fill Sweep · Image Mask · Outline → Fill · Strike / Box · Marker Highlight
- **Motion:** Bounce In · Float · Wave · Jitter · Letter Jump · Scale Pop · Breathing · Kinetic Scroll · Magnetic Letters · Elastic Letters
- **Decode & Type:** Scramble · Random Order · Matrix Decode · Typewriter · Split-Flap · Count Up · Rotating Words
- **Color & Glow:** Chromatic · Color Wave · Gradient Flow · Neon Flicker · Rainbow · Shimmer · Spotlight · Glitch
- **Type & 3D:** Expand Spacing · Weight Sweep · Width Sweep · Flip 3D

### Common reveal options

The reveal family (Split Reveal, Blur, Mask, Flip 3D, Scale Pop, Slide, Bounce In, Random Order, Skew) shares a set:

| Option | Notes |
| --- | --- |
| **Split by** | Characters · Words · Lines |
| **Stagger (s)** | Delay between each piece: 0.005–0.12, default 0.03 |
| **Duration (s)** | Length of each piece's animation: 0.2–1.6, default 0.6 |
| **Sequence** | When the element has several paragraphs or lines: **All together**, or **One after another** (the stagger cascades from the first word to the last) |
| **Trigger** | Pick **one or more**: **Scroll into view**, **Page load**, **Click**, **Hover**. *Scroll into view* and *Page load* reveal the text once; *Click* and *Hover* replay it on each event |
| **From / Rise from** | Where pieces rise or slide from: Below, Above, Left or Right (effect-dependent) |

Formatting inside the text stays: italic and bold words, links and line breaks keep their look while they reveal (this
also goes for Matrix Decode and Split-Flap). Split by **Lines** follows the lines as they wrap on screen, so an italic
phrase that runs onto the next line is revealed line by line with its styling.

The same multi-choice **Trigger** is on Scramble, Typewriter, Count Up, Split-Flap and Matrix Decode. A few effects take a single trigger instead: **Marker Highlight**, **Strike / Box**, **Outline → Fill**, **Fill Sweep**, **Color Wave** and **Width Sweep** play on **Scroll into view** *or* **Hover**, and **Glitch** plays on **Hover** or **Always**.

Other effects have their own controls — e.g. **Typewriter** (speed, caret, loop), **Scramble** (duration), **Rotating Words** (word list + interval), **Count Up** (duration), **Gradient Flow** (three colors + speed), **Glitch** (trigger + intensity), **Image Mask** (an image the text becomes a window onto), **Spotlight** (a light that follows the pointer across the letters: base colour, **Radius** 60–400 px, **Softness** 0–100 %).

### Elastic Letters

*Needs Animation Engine 1.6.32 or later.*

Each letter is a little spring. **Towards the pointer:** the letters near the pointer stretch towards it, then spring
back with a wobble when it moves on. **With the scroll speed:** a quick scroll stretches the letters up and down, one
after another like a wave, and they bounce back when the scroll stops. The words stay real text.

<img src="/img/animation-engine/text-effects/elastic-letters.webp" alt="Two headings: 'Stretch me' with the letters near the pointer stretched towards it, and 'Scroll makes it bounce' with the first letters stretched tall by a quick scroll and the later ones still catching up." width="660" />

| Option | Default | What it does |
| --- | --- | --- |
| **They stretch** | Towards the pointer | Or **With the scroll speed**. Phones and tablets have no pointer, so there the letters always stretch with the scroll. |
| **Stretch** | 0.5 | 0.1–1. How far the letters stretch. |
| **Bounce** | 0.5 | 0–1. How much they wobble as they spring back. 0 settles calmly. |

It works best on a short, large heading. It runs only while the text is on screen and moving, and with reduced
motion the text stays still.

## Performance & accessibility

- **Loads only when used** — enqueued only on pages with a text effect.
- **Reduced motion** is honoured — text shows normally.
- **Trigger-aware:** most effects fire *when scrolled into view* rather than off-screen.
- **Phones:** honours the engine-wide **Disable heavy effects on mobile** setting (Theme Settings → Site-wide UX → Animation Engine).

:::tip[Bold, large text reads best]
Character-split and mask effects (Image Mask, Split Reveal, Fill Sweep) look best on short, bold headings.
:::
