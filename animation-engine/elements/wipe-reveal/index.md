---
sidebar_position: 12.97
title: Wipe to Reveal
slug: /wipe-reveal
description: Dirt over a picture that visitors wipe away with the pointer or a finger - dust, grease, steam or your own picture. Past a set amount the rest clears by itself.
---

# Wipe to Reveal

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Wipe to Reveal in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A picture under a layer of dirt. Visitors wipe it clean: a mouse cleans just by passing over it, a finger or a pen while
pressed. Once enough is clean, the rest clears by itself (pulled down like a squeegee, faded, or at once) and a light
sweeps across the clean glass.

It suits cleaners, window and car valeting, restoration, detailing, and any "before and after" you want people to do
with their own hand.

*Needs Animation Engine 1.6.24 or later.*

<img src="/img/animation-engine/wipe-reveal/examples.webp" alt="Above, a living room photo under dusty glass with rain marks; a wide band across the middle has been wiped clean, a small blue cloth follows the pointer, and under the picture it says 33% clean next to a Clean it for me button. Below, three cards: a kitchen under grease, a bathroom under steam with one stroke wiped through, and a bedroom under light dust, each with a small Wipe label." width="930" />

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/wipe-reveal/)**.

## Add it

Builder palette → **Animation Engine** → **Wipe to Reveal**.

1. Choose the **Picture**: the clean view.
2. In **Dirt**, choose what covers it.
3. In **Finish**, choose how clean it must be before the rest clears, and whether to show the meter and the button.

## Picture

| Option | What it does |
| --- | --- |
| **Picture** | The clean picture under the dirt. It is an ordinary picture, so it can be the first thing the page shows. |
| **Picture for phones** | Optional: shown on screens up to 767 px wide. |
| **Alt text** | What the picture shows. Empty = the alt text from the Media Library. |
| **Shape** | The picture's own, 16:9, 3:2, 4:3, square, 4:5, 3:4, or **Fill the height of its column** (at least 320 px). The picture is cropped to fill it. |
| **Shape on phones** | **The same**, or any of the shapes above. A wide picture on a computer often reads better square on a phone. |
| **Rounded corners** | In px. |

## Dirt

| Option | What it does |
| --- | --- |
| **Dirt** | **Dust, rain marks and water spots** (a window), **Light dust**, **Grease and fingerprints** (a kitchen), **Steam** (a bathroom mirror), or **Your own picture**. The dirt is laid over the picture the same way the picture fills its box, so it stays in place at every size. |
| **Your dirt picture** | A see-through picture (PNG or WebP with transparency): mud, frost, paint, a sticker. Used when Dirt is "Your own picture". |
| **Cloth size** | In % of the picture's shorter side, so it suits the picture on every screen. |
| **Soft edge** | In %. 0 = a sharp edge; higher = each stroke fades out at its edge. |
| **Pointer** | What follows the mouse over the picture: **A cloth**, **The normal pointer**, or **Your own picture** (a small see-through picture, about 64 px wide, centred on the pointer). Touch screens show nothing. |
| **Label on the picture** | Optional, e.g. "Wipe": a small label in the top-left corner that fades once it is clean. |

## Finish

| Option | What it does |
| --- | --- |
| **Clean enough at** | In % of the picture wiped. Then the rest clears by itself. |
| **How the rest clears** | **Pulled down, like a squeegee**, **Fades away**, or **At once**. |
| **A glint when clean** | A light sweeps across the clean picture once. |
| **Show how clean it is** | A number under the picture, e.g. "73% clean". It counts up to the "clean enough" mark and shows 100% when done. Screen readers hear it change. |
| **Words after the number** | Empty = "clean". |
| **A button that cleans it** | "Clean it for me" under the picture: it clears the picture at once. This is the way in for keyboards and screen readers, and for anyone who would rather not wipe. |
| **Button words** | Empty = "Clean it for me". |
| **Show how: one wipe by itself** | The cloth makes one stroke on its own after a moment, unless the visitor has already wiped, so people see what to do. |
| **After** | Seconds after the picture comes into view. |

## Build around it

When the picture is clean the element gets the class **`is-wipe-done`** and sends the event **`upw:wipe-done`**, so the
rest of the page can answer: a line that appears, a button that lights up.

```css
/* a line under the picture that shows once it is clean */
.my-after { opacity: 0; transition: opacity .5s; }
.sc-wipe.is-wipe-done + .my-after { opacity: 1; }
```

The parts have their own classes, so they can be moved or restyled: `.sc-wipe__pane` (the picture), `.sc-wipe__bar`
(the row under it), `.sc-wipe__meter` with `.sc-wipe__number` and `.sc-wipe__words`, `.sc-wipe__button` and
`.sc-wipe__hint` (the label).

## Good to know

- **On phones** a sideways wipe cleans and an up-and-down swipe still scrolls the page.
- **Resizing** keeps the wiped parts clean: the strokes are kept as parts of the picture, not as pixels.
- **Less motion:** when someone has asked for less motion the dirt stays (wiping is their own movement), but there is no
  stroke by itself and no glint, and the rest clears at once.
- **Without JavaScript, in the page builder and in the Live Editor** the clean picture shows, without the meter or the
  button.
- **Speed:** the picture loads like any picture; the dirt (about 0.2 to 0.4 MB) loads after it, when the element is
  near the screen. Nothing runs while nobody is wiping.
