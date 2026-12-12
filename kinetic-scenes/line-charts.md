---
sidebar_position: 2.48
title: Line charts that draw themselves
description: Paste your numbers and Kinetic Scenes adds a line chart that draws itself, with a dot riding the tip, each value popping up as the line reaches it, and the view following the line when there are more points than fit.
keywords: [animated line chart, line chart animation, animated graph video, data animation, chart for reels, growth chart animation, kinetic scenes]
---

# Line charts that draw themselves

**Line chart from numbers** turns a list of numbers into an animated chart. The line grows from point to point at a
steady pace, and a dot in the line's colour rides its tip. Each value pops up the moment the line reaches it, with its
label fading in underneath, and the last value is larger and in the line's colour. When there are more points than fit
across, the chart pans as the line draws, so the tip stays about two thirds of the way across. Older points fade out
before they reach the edge of the stage.

<img src="/img/kinetic-scenes/line-chart.jpg" alt="Four moments of a monthly sales chart drawing itself: the line grows from January, the view pans to follow it, and it ends on a large green $63k for December" width="720" />

It works for growth stories in reels and explainers: sales by month, sign-ups by quarter, users by year.

## Add a chart

1. Move the playhead to where the chart should start.
2. Open **Tools › Line chart from numbers…**.
3. Paste your numbers, one per line: a label, then the value, for example `Jan 12`. Two columns copied from a
   spreadsheet work too. The box shows how many points it has read.
4. Fill in the options below if you need them, then click **Add the chart**.

<img src="/img/kinetic-scenes/line-chart-dialog.png" alt="The Line chart from numbers window: a box of numbers, title, line colour, text before and after each value, drawing time, points across, and Start the values at zero" width="280" />

The chart is added on top of your other layers as one group named "Line chart". If the chart runs past the end of the
scene, the scene is made longer to fit it.

## Options

| Option | What it does | Default |
|---|---|---|
| **Numbers** | One point per line: a label, then the value. `k`, `M` and `%` after a number, currency signs and thousands commas are all read (`1.5k` is 1,500). | 12 sample months |
| **Title** | A heading above the chart. Leave it empty for none. | None |
| **Line colour** | The line, the tip dot and the last value. | Bright green |
| **Before each value** / **After each value** | Text around every value, such as `$` before or `k` or `%` after. | None |
| **Drawing time** | How long the line takes to draw. By default it suits the number of points: about 0.55 s a point, at least 3 s, so each value stays on screen long enough to read before the view moves on. | Suits the points |
| **Points across** | How many points fit across at once. With more points, the view follows the tip. Set it to the number of points to show the whole chart without panning. | 6 |
| **Start the values at zero** | Starts the value axis at zero. Without it, the axis starts just below the smallest value, so changes are easier to see. | Off |

The chart's size suits the stage's shape: it is taller in a 16:9 scene than in a 9:16 reel. Montserrat (the values and
labels) and Josefin Sans (the title) are added to the scene's fonts, so the chart looks the same on any computer.

## Change it afterwards

Everything in the chart is an ordinary layer with ordinary clips, so you can select any part and change it in the
Inspector:

| Part | What it is |
|---|---|
| The line | A path layer with a **Draw** clip. |
| The tip dot | A circle with a **Follow path** clip on the line, and a **Pulse** when the line finishes. |
| Values and labels | Text layers with **Pop** (values) and **Fade** (labels) clips, timed to when the line reaches each point. |
| The view following the tip | A **Keyframes** clip on the group named "Chart" that moves it sideways. |

The values pop up exactly as the line reaches them because Draw and Follow path both move along the line at a steady
pace. If you change the Draw clip's length or easing, change the Follow path clip the same way, and move the value
clips to match. To change the numbers themselves, it is usually quicker to press Undo and add the chart again.

**Undo** removes the whole chart in one step.

## Checking it

**Check scene** sees where the panning moves each value, so the points that sit past the edge of the stage before the
view reaches them are not reported as cut off. It still reports a value that is on screen too briefly to read, which
happens when the drawing time is too short for the number of points. Lengthen the drawing time, or lower the number of
points across.

Check scene may also note that many layers enter with the same Pop or Fade clip. In a chart that is on purpose, so you
can leave it.

## From an AI agent

Agents use the `scene_line_chart` tool of the [AI Dev Kit](./ai-agents.md). It takes `points` (`[{label, value}]`) or
`data` (the same text as the window), plus `title`, `prefix`, `suffix`, `color`, `at`, `seconds`, `window`, `fromZero`,
and the chart's position and size (`x`, `y`, `w`, `h` in % of the stage). It saves the scene and replies with the moment
the line reaches each point, so a voice-over or a sound can be timed to them. From the command line:

```
node studio-cli.mjs line-chart scene.json --data "Q1 1.2k; Q2 1.9k; Q3 1.6k; Q4 2.8k" --title "Sign-ups"
```

## Limits

- 2 to 60 points.
- One line per chart. For two lines, add two charts and place them yourself.
- The values are shown as they are; the chart does not count up to each value.
