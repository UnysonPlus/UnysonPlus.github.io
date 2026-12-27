---
sidebar_position: 12.96
title: X-ray Hover
slug: /xray-hover
description: A window that follows the pointer over a picture and shows a second picture lined up underneath it - the plan under the building, the inside of a machine, the sketch under the finished work.
---

# X-ray Hover

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on X-ray Hover in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A round or square window follows the pointer over a picture and shows a second picture underneath it, lined up with
the first: the plan under a building, the frame behind a wall, the inside of a machine, a sketch under the finished
painting, a room before and after.

It suits engineering, building and architecture, medicine, restoration, and any before-and-after.

*Needs Animation Engine 1.6.24 or later.*

<img src="/img/animation-engine/xray-hover/examples.webp" alt="The same photo of a white villa twice. On the left a round window with a thin white ring shows the building's blueprint underneath; on the right a square window with no ring does the same." width="930" />

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/xray-hover/)**.

## Add it

Builder palette → **Animation Engine** → **X-ray Hover**.

1. Choose the **Picture** and the **Picture underneath**. They must be the same size and line up, or the window shows
   something that does not match. Make both from one photo (a photo and its plan, a before and an after taken from the
   same spot).
2. In **Window**, choose its shape (Round or Square) and size.

## Pictures

| Option | What it does |
| --- | --- |
| **Picture** | The picture people see first. |
| **Its alt text** | What it shows. Empty = the alt text from the Media Library. |
| **Picture underneath** | The picture the window shows. Same size and framing as the first. |
| **Its alt text** (underneath) | What the picture underneath shows. Screen readers hear it when the two are side by side; otherwise the picture underneath is hidden from them. |
| **Shape** | The first picture's own, 16:9, 3:2, 4:3, square or 4:5. Both pictures are cropped the same way. |
| **Rounded corners** | In px. |

## Window

| Option | What it does |
| --- | --- |
| **Window** | **Round** or **Square**. |
| **Size** | In % of the picture's width, so it keeps its size on every screen. |
| **Soft edge** | In %. 0 = a sharp edge; higher = the picture underneath fades in towards the middle. |
| **Ring** | A thin ring round the window. |
| **Ring colour** | A theme colour or any other. Empty = white. |
| **How closely it follows** | In %. 100 = right under the pointer; lower = it glides after it. |
| **Where it waits: across / down** | In %. The window sits there before the pointer arrives and goes back there when it leaves. |
| **On phones, drift by itself** | On touch screens the window drifts slowly by itself until someone touches the picture, so people see there is something to find. Then it follows the finger. |

## Less motion

| Option | What it does |
| --- | --- |
| **With less motion** | When someone has asked for less motion: **One picture, with a button to switch** (a button under the picture shows the picture underneath in full, and back), or **The two pictures side by side** (one above the other on phones). |
| **Button words** | The button's words. Empty = "Show what is underneath". |

## Good to know

- **Keyboard:** the picture can be focused with Tab, and the arrow keys move the window (Shift moves it further, Home
  brings it back).
- **On phones** a sideways drag moves the window and an up-and-down drag still scrolls the page.
- **Without JavaScript** the window still shows, standing where it waits.
- It runs only while the picture is on screen.
- Both are ordinary images from the Media Library, with their sizes for every screen.
