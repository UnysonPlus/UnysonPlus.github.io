---
sidebar_position: 12.99998
title: Integrations Hub
slug: /integrations-hub
description: Your logo in the middle and the apps it connects to around it, joined by lines. Pulses run along the lines when it comes into view, and hovering a logo names it and lights its line.
---

# Integrations Hub

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Integrations Hub in the **Animation
Engine** group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

The "works with everything you already use" picture that app and SaaS sites put on their home and integrations
pages. Your logo sits in the middle and the apps it connects to sit around it, each joined to it by a line. When the
hub comes into view the logos pop in one by one, the lines draw out from the middle, and small pulses start running
along the lines towards your logo. Hovering a logo (or moving to it with the keyboard) shows its name and lights its
line. Each logo can link to its own page, such as the help article for that integration.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** [the Integrations Hub demo page](https://demos.unysonplus.com/animation-engine/integrations-hub/).

<img src="/img/animation-engine/integrations-hub/examples.webp" alt="Three Integrations Hubs. Left: six square app tiles in a ring round a larger tile in the middle; the top tile is hovered, so its name, Payments, shows under it and its line to the middle is blue. Middle: twelve round tiles in two rings, each with its name under it, joined to the middle by straight lines, with green pulses on some of them. Right: the two-sides layout, four app names on the left and four on the right, curving into the tile in the middle, with short blue pulses running along the lines." width="1200" />

## Add it

Builder palette → **Animation Engine** → **Integrations Hub**. Put it in any column of a Flexbox or classic section.
It is centred in its column and grows to the **Width** you set, shrinking to fit narrower columns and phones.

## Apps

| Option | What it does |
| --- | --- |
| **Your logo** | The mark in the middle. A square or round logo works best: an SVG or a PNG with a see-through background. |
| **Your name** | Read out by screen readers for the middle logo, and shown as its first letters when there is no logo. |
| **Connected apps** | The apps around it, two to sixteen. Each has a **Logo** (empty shows the first letters of the name), a **Name** (shown on hover and read out), an optional **Link** and **Open in a new tab**. Up to eight sit in one ring; nine or more make two rings, the inner one with fewer apps. |

## Layout

| Option | What it does |
| --- | --- |
| **Layout** | **Around**: the apps in a ring round your logo. **Two sides**: half the apps in a column on the left, half on the right, with curved lines into your logo between them. On a narrow column or a phone (under about 560 px), Two sides turns into the ring, because two columns of logos do not fit there. |
| **Width (px)** | The widest it grows to, 280 to 1200 (640 by default). Everything inside, tiles and letters included, scales with it. |
| **Lines** | **Curved** (a gentle bow) or **Straight**. |
| **Logo tiles** | **Card**: a rounded square with a soft shadow. **Circle**: a round badge. **Plain**: the logo alone, no tile; the lines then stop at the logo's edge, so they never show through an outline icon. |
| **Names** | **On hover and focus**: a small dark label under the logo. **Always, under each logo**: the names stay visible, which helps when the logos alone are not well known. |

## Motion and colours

| Option | What it does |
| --- | --- |
| **Pulses** | Small lights that run along the lines from each app to your logo. **Keep running** (the default), **Once, when it comes into view**, or **None**. The pulses start at different moments, so they never run in step. |
| **Entrance** | The logos pop in one by one and the lines draw out from the middle when the hub first comes into view. Off, it is all there from the start. |
| **Accent** | The pulses, the lit line and the glow round your logo. |
| **Lines** | The colour of the lines at rest. |
| **Tile background** / **Middle tile background** | The tiles' colour; the middle one follows the others unless you set it. |
| **Names and initials** | The text colour. Empty follows the page's text colour. |

## Behaviour and limits

- **It works without the script.** The logos and lines are plain HTML and SVG, and the apps are a real list of links,
  so search engines, screen readers and visitors without JavaScript get the whole picture, only without the motion.
- **Keyboard.** Each linked logo can be reached with Tab; focusing one shows its name and lights its line, as hovering
  does. Logos without a link are not focusable and are read as part of the list.
- **Off screen** the pulses pause, and they carry on when the hub comes back into view.
- **Reduced motion.** When the visitor's system asks for less motion (and the Animation Engine's setting respects it),
  there is no entrance and no pulses; the lines and logos are simply there, and hovering still lights a line.
- **Sixteen apps** at most. Past twelve, the tiles get small in a narrow column: use a wider **Width**, or show the
  names always.

## Tips

- Use the same kind of logo for every app (all single-colour, or all full-colour) so the ring reads as one set.
- On a dark section, set **Tile background** to a dark colour, **Lines** a little lighter than the section, and a bright
  **Accent**.
- For an integrations page with many apps, put the hub at the top and link each logo to that app's own section or page
  below.
