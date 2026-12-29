---
sidebar_position: 12.9997
title: Dot Crowd
slug: /dot-crowd
description: A field of dots, one for each person, that light up as a number grows. Show a rollout reaching 1%, 10%, 50% and everyone, a sign-up goal filling, or a crowd stepping back when something goes wrong.
---

# Dot Crowd

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Dot Crowd in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A field of small dots, one for each person, that light up as a number grows. Ten percent lights a tenth of the crowd,
everyone lights it all. The first people light in small groups, the way a real rollout reaches a team or a region
first, and each lit dot glows softly. A stage can be an **alarm**: the dots and the state turn red, for "stepped back"
or "paused".

It suits software and SaaS pages (a feature going out to 1%, 10%, 50% and everyone), goals and campaigns (sign-ups,
seats sold, a fund filling), and any number that is easier to feel as people than as a bar.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** the [Dot Crowd demo page](https://demos.unysonplus.com/animation-engine/dot-crowd/) shows a rollout
looping through its stages in a frame, an alarm stage, a goal filling on view, a crowd that follows the scroll, and
buttons that set it from a script.

<img src="/img/animation-engine/dot-crowd/examples.webp" alt="Two dark framed panels. Top: a chip checkout-v2 top left, a state chip healthy top right, a wide field of small dots with about half of them lit orange in small clusters, and along the bottom 50% of users and step chips 1%, 10% and 50% lit, 100% not yet. Bottom: the same panel in an alarm stage, the state chip reading stepped back in red, a tenth of the dots lit red, 10% of users, and the chips 1% and 10% lit red." width="1036" />

## Add it

Builder palette → **Animation Engine** → **Dot Crowd**.

1. In **Crowd**, choose **How it moves** and write the stages (or a target).
2. In **Look**, set the height and how big the crowd is (**Dot spacing**: smaller spacing = more people).
3. For the panel in the picture, switch on **Frame** and give it a label and words after the percentage.

It takes the full width it is given, so it works as a wide band or in a column.

## How it moves

| Choice | What happens |
| --- | --- |
| **Loop through the stages** (the default) | Goes from stage to stage, holding each for its seconds, then starts again. It pauses while it is off screen and while the browser tab is hidden. |
| **Light up to the target once, when it comes into view** | Counts up from none to the **Target** in the **Ramp time**, once. |
| **Follow the scroll, up to the target** | Lights up as the page scrolls: none when it comes in at the bottom, the target when it leaves at the top. With **Scroll follows** set to **The tall, pinned band it sits in**, it follows a tall pinned section from its top to its bottom instead, for a scroll story where the crowd stays on screen while the words change. |
| **Wait for another element or a script to set it** | Shows the **Target** and waits to be told what to show (see [Driving it from a script](#driving-it-from-a-script)). |

## Stages

The loop's stages are written one a line: **percent, seconds to hold, the state words**.

```
1, 1.8, healthy
10, 1.9, healthy
10!, 2, stepped back
50, 2.2, healthy
100, 3.2, everyone · healthy
0, 0.9, starting
```

- A `!` after the percent makes it an **alarm stage**: the lit dots, the state chip and the lit step chips turn the
  alarm colour.
- Between stages the crowd counts up or down smoothly; the big percentage follows it.
- The step chips along the bottom are the stages' percents (each one once, lowest first, 0 left out), lit once the crowd reaches them.
- Up to 12 stages.

## The frame

With **Frame** on, the crowd sits in a rounded panel:

- top left, the **Label chip** (a feature's name, a campaign);
- top right, the **State chip**: the stage's words, red in an alarm stage;
- bottom left, the big **Percentage** and the **Words after the percentage** ("of users", "of seats");
- bottom right, the **Step chips**.

Each part can be switched off. The panel is dark by default; **Frame background**, **Frame text**, **Frame border** and
**Corner rounding** change it. With the frame off, only the dots show, on a see-through background (or the
**Background** colour).

## Driving it from a script

Any script, or another element, can set the crowd. Find the element (`.sc-dcr`) and call:

```js
const crowd = document.querySelector('.sc-dcr');
crowd.upwDotCrowd.set(80, false, 'healthy');      // percent, alarm?, state words
crowd.upwDotCrowd.set(10, true, 'stepped back');  // an alarm
```

or send it an event, which needs no reference to the element's code:

```js
crowd.dispatchEvent(new CustomEvent('upw:dotcrowd', {
  detail: { pct: 50, alarm: false, state: 'healthy' }
}));
```

Use **Wait for another element or a script to set it** so the crowd does not also loop on its own. It works with the
other modes too: a `set` call takes over from the loop until the next stage.

## Less motion, no JavaScript and phones

- **Less motion** (the visitor's system setting): the crowd shows the **Still frame** percent at once and stays, with
  the matching state and chips (in the wait mode it shows the **Target**, and a script's `set` still changes it, without the count-up).
- **No JavaScript**: the same still frame, drawn as a plain dot pattern, so the panel never shows empty.
- **Phones**: up to 760 px wide the element uses **Height on phones**; the dots keep their spacing, so a phone shows a
  smaller crowd at the same size.
- **Screen readers**: the dots are hidden from them unless you write a **Description for screen readers** ("A rollout
  reaching everyone in four steps"), which is then read instead.

## Options

### Crowd

| Option | What it does |
| --- | --- |
| **How it moves** | Loop, into view, scroll or wait (above). |
| **Stages** | For the loop: one stage a line (above). |
| **Target** | For into view, scroll and wait: how much lights up, 0 to 100%. |
| **Ramp time** | For into view: seconds from none to the target (0.4 to 8). |
| **Scroll follows** | **This crowd crossing the screen** or **The tall, pinned band it sits in**. |
| **Still frame** | The percent shown with less motion, without JavaScript, and in the page builder (the wait mode uses the **Target** instead). |
| **Clustering** | 0 = people light in a random order; more gathers the first ones into small groups. |
| **Pattern** | Change it for a different order of who lights up first. |
| **Description for screen readers** | Read out instead of the dots. Empty = hidden from screen readers. |

### Look

| Option | What it does |
| --- | --- |
| **Height** / **Height on phones** | In pixels, frame included (phones: up to 760 px wide). |
| **Dot spacing** | Pixels from one dot to the next (6 to 40). |
| **Dot size** | In % of the spacing. |
| **Glow** | The halo round a lit dot; 0 = none. |
| **Dots**, **Lit dots**, **Alarm**, **Background** | Colours. Empty = a faint tint of the text colour, the theme's accent colour, red, and see-through. |

### Frame

| Option | What it does |
| --- | --- |
| **Frame** | The panel round the crowd. Off by default. |
| **Label chip** | Top left. Empty = none. |
| **State chip**, **Percentage**, **Step chips** | Switch each part on or off. |
| **Words after the percentage** | E.g. "of users". |
| **Frame background**, **Frame text**, **Frame border**, **Corner rounding** | The panel's look. |
