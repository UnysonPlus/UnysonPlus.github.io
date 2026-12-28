---
sidebar_position: 12.999
title: Light Sweep
slug: /light-sweep
description: A full-screen before-and-after hero. A tilted bar of light sweeps across the picture as the page loads, and scrolling carries it the rest of the way, leaving the after picture behind it.
---

# Light Sweep

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Light Sweep in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A hero that fills the screen with a "before" picture. As the page loads, a tilted bar of light sweeps in, and where it
has passed the "after" picture shows. Scrolling carries the light on across: the hero stays on screen while it crosses,
the pictures settle from a slight zoom, and the page moves on once the light has left the frame. Your heading, a line
of words and two buttons sit over it, with **After** and **Before** labels in the top corners and an optional readout
that counts up with the light ("64% Swirls removed").

It suits detailing and valeting, cleaning, restoration, renovation, retouching, skin care, and any business whose work
is best shown as a before and after.

*Needs Animation Engine 1.6.24 or later. With a [page preloader](/animation-engine/preloader), the sweep waits for the
preloader to end from Animation Engine 1.6.43 (earlier versions are recognised too).*

<img src="/img/animation-engine/light-sweep/hero.webp" alt="A dark car bonnet under hexagon studio lights. A thin bar of white light crosses it at a slight tilt: left of the bar the paint is a deep mirror reflecting the lights, right of it the reflections are dull and swirled. Over it, the heading Bring the gloss back with gloss in cyan, a line of words, two buttons, and 54% Swirls removed in the bottom right." width="620" />

**See it live:** the [Light Sweep demo page](https://demos.unysonplus.com/animation-engine/light-sweep/) shows
[the default settings](https://demos.unysonplus.com/animation-engine/light-sweep/#lsw-default),
[corner labels and the readout](https://demos.unysonplus.com/animation-engine/light-sweep/#lsw-labels),
[a steeper, longer sweep in two colours](https://demos.unysonplus.com/animation-engine/light-sweep/#lsw-steep),
[a sweep that starts at 0 with the theme's heading size](https://demos.unysonplus.com/animation-engine/light-sweep/#lsw-scroll)
and [how it looks on phones](https://demos.unysonplus.com/animation-engine/light-sweep/#lsw-phones).

*Use Light Sweep 1.0.1 or later on a theme that colours headings and paragraphs inside the page content: in 1.0.0 the
theme's colours could win over **Text colour** and **Accent**.*

## Add it

Builder palette → **Animation Engine** → **Light Sweep**.

1. Put it at the top of the page, in a **full-width** section (or flexbox) with **no padding**, so it fills the screen.
2. In **Pictures**, choose the **After picture** and the **Before picture**. Use the same view, size and framing for
   both, so they line up; only the finish should differ.
3. In **Words**, write the heading, the words under it and the buttons.

## Pictures

| Option | What it does |
| --- | --- |
| **After picture** | The finished result, left behind by the light. It is an ordinary picture loaded first (high priority, never lazy), so it can be the page's largest paint. |
| **Before picture** | The same view before. Same size and framing as the after picture. |
| **Alt text** | Describes the after picture. Empty = its alt text from the Media Library. The before picture is decoration (empty alt). |
| **Focal point** | Which part of the pictures stays in view when the screen crops them, across then down, e.g. `62% 60%`. Empty = the middle. |
| **Focal point on phones** | The same for screens up to 860 px wide, where a wide picture is cropped hard. Empty = the same. |
| **Settle as it sweeps** | The pictures start 8% zoomed in and settle to full size as the light crosses. |

## Words

| Option | What it does |
| --- | --- |
| **Small line above** | Optional small capitals over the heading, in the accent colour. |
| **Heading** | Put a word in `<em>…</em>` to show it in the accent colour: `Bring the <em>gloss</em> back.` |
| **Heading level** | **H1** (the default: the hero holds the page's main heading), **H2**, or **Not a heading**. |
| **Heading size** | **Large, for a hero** (about 42 px on a phone up to 96 px), or **The theme's own size**. The font is the theme's. |
| **Words under it** | Optional. |
| **Button 1 / 2** | Words (empty = no button), link (an address, or `#id` for a part of the page), style and size from **Theme Settings → General → Buttons**. Button 2 starts on the first outline style. |

The words come up one after another when the light starts.

## Light

| Option | What it does |
| --- | --- |
| **Sweep in on load to** | In % across the picture (30). 0 = no sweep on load: the light comes only with scrolling. |
| **Scroll length** | In % of the screen height (250). The hero holds on screen while this much is scrolled, and the light crosses over it. 100 = no hold: the light crosses as the hero scrolls away. |
| **Tilt** | In degrees (9). The after picture's soft edge follows the same tilt. |
| **Light width** | In % of the screen width, kept between 90 and 180 px. |
| **Leading colour** | The faint fringe on the side the light has not reached yet (orange). |
| **Trailing colour** | The fringe on the side it leaves behind (cyan). |

## Extras

| Option | What it does |
| --- | --- |
| **Text colour** | The heading, words and labels (near white). |
| **Accent colour** | Words in `<em>` in the heading, the small line above and the After label. |
| **Shade** | Darkens the top and the bottom of the pictures, so the words and labels read on any picture. |
| **Room for the header** | In px. When the site's header sits over the hero, the labels start below it. |
| **Corner labels** | **After** top left and **Before** top right; each hides when the light comes near it. Their words can be changed. |
| **Readout** | A big number in the bottom right that counts up with the light, with words under it (empty = "Revealed"). Hidden on phones, and hidden from screen readers (the picture's alt text tells the story). |

## Good to know

- **Speed:** the after picture loads first with high priority, so it can be the page's largest paint, and the element
  adds about 3 KB of script and 4 KB of CSS. The light is a CSS gradient and a CSS mask: nothing is drawn on a canvas,
  and nothing runs while the page is not scrolling.
- **On phones** it fills the screen the same way; use **Focal point on phones** to keep the subject in view.
- **Less motion:** when someone has asked for less motion the hero is one screen high and shows the after picture whole,
  with no light, no Before label and the readout at 100%.
- **Without JavaScript, in the page builder and in the Live Editor** the after picture shows whole.
- **Lower down a page** the sweep on load waits until the hero comes into view.
- The parts have their own classes for restyling: `.sc-lsw__stage`, `.sc-lsw__bar` (the light), `.sc-lsw__shade`,
  `.sc-lsw__tag--after` / `--before`, `.sc-lsw__title`, `.sc-lsw__lead`, `.sc-lsw__buttons`, `.sc-lsw__readout`.
