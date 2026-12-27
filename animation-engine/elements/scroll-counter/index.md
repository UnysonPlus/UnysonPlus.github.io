---
sidebar_position: 12.9
title: Scroll Counter
slug: /scroll-counter
description: A number or a clock that counts as visitors scroll, in step with an Image Sequence, a Scrollytelling story, its section or the page.
---

# Scroll Counter

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Scroll Counter in the **Animation Engine** group.
Sites that already use it keep it. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A number that counts while the visitor scrolls: "12 of 57 facets" while a stone is being cut in an Image Sequence, or a
clock that moves from 05:50 to 22:40 while a story walks through a day. It follows the pictures as they are shown, so the
number and the picture always agree.

*Needs Animation Engine 1.6.20 or later.*

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/scroll-counter/)**.

## Add it

Builder palette → **Animation Engine** → **Scroll Counter**. Put it in the same section as the film or story it follows.

## Set it up

1. **Counts with:** pick what moves it (see below).
2. **It shows:** a number, or a time of day.
3. **Values:** add a row for each point: *at* how far along (in %), and the value it shows there. Two rows (0% and 100%)
   are enough for an even count; add rows for an uneven one.
4. **Between two values:** count evenly from one to the next, or keep the earlier value until the next point.
5. Add the words around it in **Before it** and **After it**, for example *of 57 facets*.

| Counts with | It goes from 0 to 100% while… |
| --- | --- |
| **The Image Sequence in this section** | the film plays, picture by picture, including its smooth glide |
| **The Scrollytelling Stage it is in** | the story moves from its first scene to its last. Put the counter in a scene that stays on screen. |
| **Its section passing through the screen** | the section comes in at the bottom of the screen and leaves at the top |
| **The whole page** | the visitor scrolls from the top of the page to the bottom |

**Example: a facet counter.** Over a pinned film of a stone being cut: count with the Image Sequence, values 0% → 0,
19% → 0, 20% → 1, 29% → 9, 62% → 57, 100% → 57, after it *of 57 facets*, shown from 10% until 66%.

**Example: a clock.** In a Scrollytelling story about one day: count with the Stage, show a time, values 0% → 05:50 and
100% → 22:40, plus a row for each scene's hour.

## Options

| Tab | Option | |
| --- | --- | --- |
| **Count** | **Counts with**, **It shows**, **Values**, **Between two values** | As above. A time is written 05:50 and shown on a 24-hour clock. A number keeps as many decimals as you write (2.5 → one decimal). |
| | **Before it**, **After it** | Text on either side of the number |
| | **Shown from**, **Shown until** | It fades in just before the first point and out just after the second. 0 and 100 = always shown. |
| | **Hide from screen readers** | On by default: use it when the text around it already says the same, so a screen reader does not read a number that keeps changing |
| **Look** | **Tag** | div, p, H2 or H3 |
| | **Size of the number**, **Size on phones** | In px. The size is right at 1440 px wide and grows and shrinks with the window; the phone size is right at 390 px. 0 = the size of the text around it. |
| | **Every digit the same width** | On by default, so a counting number does not shake |
| | **Colour** | |
| **Advanced** | | CSS ID, CSS class, Custom CSS and position. Place it over the pictures with Custom CSS, for example `selector { position: absolute; left: 5vw; top: 13vh; }`. |

## For designers

The counter tells its own Custom CSS how far it is: `--count-progress` goes from 0 to 1, so a line can fill or a colour
change with it:

```css
selector .sc-count__suf { opacity: calc(.4 + .6 * var(--count-progress, 1)); }
```

## Performance & accessibility

- No pictures, no extra downloads: a small script that changes only the digits that change.
- The first value is written in the page, so it is readable before the script runs and by search engines.
- With **Shown from / until** set, it stays hidden without JavaScript rather than show a number that does not match.
- It keeps counting for visitors who asked for less motion: it moves only when they scroll.
