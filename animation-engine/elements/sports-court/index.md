---
sidebar_position: 12.95
title: Sports Court
slug: /sports-court
description: A padel, tennis, pickleball or five-a-side court seen from above. The camera tilts down into it, a ball is served, bounces, and lands at the end of your heading as its full stop.
---

# Sports Court

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Sports Court in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A court drawn to its real size fills the back of a section, seen from straight above. Then the camera tilts and turns
until you look at the court from the side. A ball is served, bounces in the far service box, comes off the back
glass, flies out of the court and lands at the end of the section's heading, where it stays as the heading's full stop.

It suits clubs, courts for hire, leagues, coaching and sports shops. Choose from padel, tennis, pickleball and
five-a-side football.

*Needs Animation Engine 1.6.24 or later.*

<img src="/img/animation-engine/sports-court/examples.webp" alt="Six frames: a padel court seen from straight above behind the heading; the camera tilted with the ball in flight; the finished view with the ball as the heading's full stop; a tennis court on a green surround; a five-a-side pitch with boards; and the padel court on a phone, standing end-on." width="1212" />

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/sports-court/)**.

## Add it

Builder palette → **Animation Engine** → **Sports Court**.

1. Put it in the section it belongs to, next to the heading (a Flexbox section or a classic one).
2. Choose the **Court**. Add a **Word on the floor**, such as your club's name, if you want one.
3. Leave **It lands** at *the end of the section's heading*. The ball finds the section's first H1 (or its first H2)
   and becomes its full stop.

The court moves itself behind the section's content, so your words stay on top and can be clicked.

## Court

| Option | What it does |
| --- | --- |
| **Court** | Padel (10 x 20 m, glass ends), tennis (10.97 x 23.77 m), pickleball (6.1 x 13.41 m) or five-a-side football (18 x 36 m, boards). Lines, nets and walls are to scale. |
| **Place** | *Behind the section it is in* fills the section, or *On its own, as a block* gives it its own height. |
| **Height on its own** | The block's height, 240-1200 px. |
| **Walls** | Padel: glass ends and side mesh. Five-a-side: low boards and goals. Tennis and pickleball have none. |
| **Word on the floor** | Painted faintly down the middle of the court. Empty = none. |
| **Size from above** | How much of the screen the court fills when seen from straight above, 40-100%. |
| **Court colour, Colour around it, Lines, Walls, Ball** | Theme colours stay linked to Theme Settings. Empty = blue for padel and tennis, teal for pickleball, green for five-a-side, white lines, optic yellow ball (white for five-a-side). |

## Camera

| Option | What it does |
| --- | --- |
| **It starts** | When the court comes into view, or as soon as the page opens (for a hero). |
| **Speed** | 100% = the camera takes about 2 seconds and the ball lands after about 3. |
| **Wide screens: tilt, turn, size, move right, move down** | Where the camera ends on a computer. The court starts lying across the screen (turn 90) and ends tilted 60 degrees, turned 68, at 60% size, moved right so it sits beside the words. |
| **Tall screens: the same five** | Where it ends on a phone. The court starts standing end-on (turn 0) and ends tilted, at 80% size, moved down below the words. |

A wide section uses the wide settings, and a section taller than it is wide uses the tall ones, so one court works on
every screen.

## Ball

| Option | What it does |
| --- | --- |
| **Ball** | Turn the ball off for just the camera. |
| **It lands** | At the end of the section's heading as its full stop, on an element you choose, or back on the court. |
| **Element** | For *On an element I choose*: a class or ID, such as `.ball-spot`. An empty span works well, and the ball takes its size. |
| **Trail** | A short fading trail behind the ball. |
| **Served from, Bounces at, Leaves from** | The ball's path in metres: across (from the left side line), along (from the far end), height. Empty = a path that suits the court. |

## For words and buttons that come in after it

The section gets two classes you can use with [Text Effects](/animation-engine/text-effects) or your own CSS:

- `is-court-camera` when the camera starts to move;
- `is-court-landed` when the ball has landed.

## Good to know

- The court is drawn with HTML and CSS 3D, not WebGL, so it is light and sharp at any size. Its finished view is in the
  stylesheet: with JavaScript off you still see it.
- With reduced motion on (and in the page builder and the Live Editor) the court shows its finished view at once, with
  the ball already in place.
- After landing, the ball is part of the heading, so it stays in place when the window is resized or the heading wraps.
  It is kept on the same line as the heading's last word, so it never sits on a line of its own.
- The court is decoration: screen readers skip it, and the full stop is hidden from them too.
