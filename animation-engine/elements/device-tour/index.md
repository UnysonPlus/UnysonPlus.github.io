---
sidebar_position: 12.99995
title: Device Tour
slug: /device-tour
description: Real screenshots of your app in a laptop, browser or phone frame. As the page scrolls, the screen scrolls inside the frame and numbered callouts light up one by one, explained in a list beside it. It can also scroll by itself, or let visitors scroll it.
---

# Device Tour

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Device Tour in the **Animation
Engine** group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A tour of your app made from its own screenshots. The screenshots sit in a laptop, a browser window or a phone, and the
screen scrolls inside the frame, from the top of the page to the bottom. Numbered marks on the screenshot point at what
matters, and a numbered list beside the frame explains each one; the mark and the line for the part on screen light up
together. Several screens follow each other, a dashboard and then its settings, say, with tabs to jump between them.

It is made for app and software sites, where the best thing to show is the product itself. The frame is drawn in HTML,
so it stays sharp, and your screenshots stay readable and real.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** [the Device Tour demo page](https://demos.unysonplus.com/animation-engine/device-tour/).

<img src="/img/animation-engine/device-tour/examples.webp" alt="Two Device Tours. On the left, a dark laptop shows a shop dashboard scrolled to its revenue chart, with a blue numbered mark 2 on the chart; above it are two tabs, Overview and Orders, and beside it a list of five numbered callouts with the second, One clear chart, lit up. On the right, a phone shows the same dashboard scrolled to its recent activity, with mark 3, and the line 3 · Activity, Orders as they come in, written under the phone." width="1200" />

## Add it

Builder palette → **Animation Engine** → **Device Tour**.

1. In **Screens**, add one to five screens. For each, upload the **Screenshot** and write its **Callouts**.
2. In **Device**, choose the frame: **Laptop**, **Browser window** or **Phone**.
3. In **Motion**, choose how it moves (below).
4. In **Words**, write a heading if you want one.

## Screenshots

Use a screenshot of the **whole page** of the app, as tall as it is: a page taller than the frame is what gives the
screen something to scroll through. For a laptop or browser frame, 1440 pixels wide works well. For a phone, take it at
390 wide on a 2x screen (780 pixels). The frame is 16:10 for a laptop or browser and a modern phone's shape for a phone.
A screenshot shorter than the frame sits at its top, over the **Screen colour**.

Take the screenshots from a demo account with made-up names and numbers, never from real customers.

## Callouts

Write one callout a line:

```text
14, 30 | Live numbers | Revenue, orders and customers, updated every minute.
40, 50 | One clear chart | This month against the last at a glance.
75, 30 | Recent activity | Every order and sign-up as it happens.
```

- **Where it points:** two numbers, how far **down** the screenshot and then how far **across**, both in % of the
  screenshot. `14, 30` is 14% of the way down and 30% of the way across. With one number the mark sits in the middle.
- **The title**, after the first `|`.
- **A sentence**, after the second `|` (optional).

Callouts are put in order down the screenshot, whatever order you type them, and numbered one after another across all
the screens. Three or four a screen is plenty.

## How it moves

| Motion | What it does |
| --- | --- |
| **With the page** (default) | The tour stays on screen while the page scrolls, and the page's scrolling scrolls the screenshot: each screen goes from its top to its bottom, then the next screen fades in. Clicking a callout in the list, or a screen tab, scrolls the page to it. **Scroll length per screen** sets how far the page scrolls for each screen; **Room for the site header** keeps space free at the top for a fixed header. |
| **By itself** | The screenshot scrolls slowly from top to bottom while the tour is in view, waits, and moves on to the next screen, round and round. It stops while the visitor points at the frame, and for good once they click a callout or a tab. **Seconds per screen** sets the speed. |
| **Visitors scroll it** | A plain frame the visitor scrolls inside. The callout nearest the middle lights up, and clicking one scrolls the frame to it. |

In every motion, the callout nearest the middle of the screen is the one that lights up.

## Options

| Option | What it does |
| --- | --- |
| **Screens** | One to five. Each has a **Screenshot**, **Alt text** (empty = the alt text saved with the image), a **Name** for its tab, an **Address** for the browser bar, and its **Callouts**. |
| **Frame** | **Laptop**, **Browser window** or **Phone**. |
| **Frame finish** | **Dark** or **Silver**. |
| **Address** | Browser frame only: the address in the bar. Each screen can have its own. |
| **Frame width** | The widest the frame gets (860 px by default; a phone is never wider than 360). While the page scrolls it, the frame also shrinks to fit the height of the screen. |
| **How it moves**, **Scroll length per screen**, **Seconds per screen**, **Room for the site header** | See above. |
| **Small line**, **Title**, **Title tag**, **Intro** | A heading above the tour. Empty = none. |
| **Show the callout list** | The numbered list beside the frame (under it on phones). Off = only the numbers on the screen, with the current callout written under the frame. |
| **List side** | Right or left of the frame. |
| **List label** | What screen readers call the list. |
| **Accent colour** | The numbers on the screen and the current callout. |
| **Text colour**, **Second text colour** | Empty = the page's text colour, and the same a little lighter for the sentences. |
| **Screen colour** | Behind a screenshot shorter than the frame. |

## On phones, with less motion, and without the script

- **Phones:** the list moves under the frame. While the page scrolls the tour, the list is hidden and the current
  callout is written under the frame instead, so the frame can stay large.
- **Less motion:** a visitor who asks their device for less motion always gets the plain frame they scroll themselves,
  with nothing moving on its own.
- **Without the script:** the frame is a box the visitor scrolls, every mark shows, and the tabs and list items open
  their screen.
- **Loading:** the first screenshot loads with the page; the other screens load once the tour is near, or just before
  they are shown.
- **Screen readers** get each screenshot's alt text and the callouts as a numbered list.

## Tips

- Use the same width for every screenshot of one tour, so the screens line up when they change.
- Point the marks at something the sentence talks about, and keep each sentence to one line of benefit.
- Put a mark on an edge or a corner of what it points at (a card's top-left corner, say), not on its words: the
  mark grows a little and rings while it is lit, and would cover the first letters of a heading.
- For a small piece of the app that plays inside a feature card, use [App Card](/animation-engine/app-card); for code,
  [Code Tabs](/animation-engine/code-tabs).
