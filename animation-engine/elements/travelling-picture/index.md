---
sidebar_position: 12.91
title: Travelling Picture
slug: /travelling-picture
description: One see-through picture that stays on screen down the whole page and moves, grows and turns from section to section as visitors scroll, with an optional entrance and steam.
---

# Travelling Picture

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Travelling Picture in the **Animation Engine** group.
Sites that already use it keep it. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

One picture stays on screen from the top of the page to the bottom. As visitors scroll, it moves, grows and turns from
section to section: a coffee cup that is full at the top and empty by the time the address appears.

<img src="/img/animation-engine/travelling-picture/top.webp" alt="A pale blue coffee cup in the middle of the opening screen, in front of the shop's name in large letters" width="1280" />

*Needs Animation Engine 1.6.22 or later. It is in the builder palette under **Animation Engine**.*

It suits a page about one thing people can hold: a cup, a bottle, a shoe, a watch. For a film that plays inside one
section, use the [Image Sequence](/animation-engine/image-sequence) instead.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/travelling-picture/)**.

## Set it up

1. Prepare the pictures (see below) and put them in a zip.
2. Add **Travelling Picture** anywhere on the page. It takes up no room.
3. Under **Pictures**, choose the zip, and a lighter one for phones.
4. Give each section it should react to a **CSS ID** (the section's Advanced tab), such as `menu`.
5. Under **Stops**, say where the picture is, how large it is and which picture shows in each section.

## The pictures

They are the frames of one short film: the object on a see-through background, saved as WebP or PNG and named in order
(`0001.webp`, `0002.webp`, …). A 3D program can make them, and so can a turntable film with its background removed. A zip
holds up to 600. One picture is enough for something that only moves and grows.

| Option | What it does |
| --- | --- |
| **Pictures (zip)** | The film. |
| **Lighter pictures for phones (zip)** | The same film with smaller or fewer pictures. Aim for 2 MB or less. Empty = phones use the film above. |
| **Description** | What it shows, for screen readers. Empty = decoration only. |
| **Entrance (zip)**, **Entrance for phones (zip)** | Optional. Pictures played once when the page opens. Let them end where the film begins. |
| **It arrives from this size** | It grows to its full size as it arrives. 100% with no entrance pictures means it is simply there. |
| **The entrance lasts** | In seconds. |

## Stops

<img src="/img/animation-engine/travelling-picture/middle.webp" alt="Further down the page the cup has moved to the left and turned, and is half empty, beside the words 10:45, The second one" width="1280" />

A stop says where the picture is at one point of the page. Between two stops it glides from one to the next, and the film
runs evenly with the scroll. Keep the stops in page order. Two stops with the same place and size make it wait there
while the film goes on.

| Option | What it does |
| --- | --- |
| **Section** | The CSS ID of the section, or a CSS selector. Empty = the whole page. |
| **When** | 0% = the section's top is at the top of the screen. 100% = its bottom is at the bottom. For a pinned or sideways section, that is the start and the end of the pin. |
| **Earlier or later** | Moves that moment, in screens: -0.5 is half a screen earlier. |
| **Picture** | Its number (the first is 1), or a share of the film such as `25%`. |
| **Across**, **Down** | The middle of the picture, in % of the screen. Below 0 or above 100 is off the side. |
| **Size** | 100% is about as tall as the screen, or as wide on a narrow one. |
| **Across**, **Down**, **Size on phones** | Empty = the same as above. |
| **Used on** | Every screen, computers and tablets only, or phones only. |

After the section of the last stop, the picture scrolls away with the page, so it never covers the footer.

## Motion

| Option | What it does |
| --- | --- |
| **Follow the scroll softly** | It catches up with the scroll instead of jumping with each turn of the wheel. |
| **Float up and down** | A slow float while nobody scrolls. It settles at the last stop. |
| **Steam** | Soft steam above the picture, with its colour, its start and its width. |
| **Steam until picture** | It thins out before this picture. Empty = always. |

## What is in front of it

The page's content lies behind the picture. To put a section or a container in front of it, give it the CSS class
`upw-in-front` and no background colour. A pinned section is one layer: all of it is in front, or all of it behind.

<img src="/img/animation-engine/travelling-picture/end.webp" alt="At the bottom of the page the empty cup is seen from above, with the words Same again? on its base" width="1280" />

Give your words room beside the picture at each stop, and check a tablet too: phone settings apply up to 767 px.

## Good to know

- With reduced motion, one still picture stands at the first stop and scrolls away with the page. The rest of the film is
  not loaded. The same still picture shows without JavaScript.
- Clicks go through the picture to the links below it.
- The pictures around the visitor's place load first. With an entrance, those pictures load before it starts.
- Together with [Loose Pieces](/animation-engine/loose-pieces) on one page, both openings start at the same moment.
- In the Live Editor it follows the scroll, without the entrance and the float.
- **For developers:** while the opening loads, `<html>` has the class `upw-arriving`, then `upw-arrived`. Use them to hold
  back words until it starts, or call `window.upwArrival.go( fn )`.
