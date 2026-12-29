---
sidebar_position: 12.9999
title: Chart
slug: /chart
description: A line, area, bar or donut chart for the numbers a product page shows. Type the data into a small table; it draws in when it comes into view, shows each value on hover or tap, stays sharp at any size and is read to screen readers as a table.
---

# Chart

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Chart in the **Animation Engine**
group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A chart for the numbers a page wants to show: growth by month, plans sold, where visitors come from. You type the data
into a small table in the element, and it draws the chart when it comes into view: the line traces from left to right,
the bars grow from the floor one after another, the donut sweeps round. Point at it (or tap it on a phone) and it shows
the values there.

It comes in five kinds: **line**, **area**, **bars side by side**, **bars stacked** and **donut** (or a pie). It is drawn
with shapes and text, not a picture, so it stays sharp at any size, takes your colours and can be read without the
script.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** [the Chart demo page](https://demos.unysonplus.com/animation-engine/chart/).

<img src="/img/animation-engine/chart/examples.webp" alt="Three charts side by side. Sign-ups by month: two smooth lines from January to June, a red one for last year rising from 18 to 41 and a grey-blue one for this year rising from 24 to 73, with a scale from 0 to 80 and a key. Plans sold: stacked bars from January to October in blue, grey and amber for Free, Pro and Team, growing from about 170 to 510. Where visitors come from: a donut with 8,540 visits in the middle, split into Search, Direct, Social, Email and Other." width="1200" />

## Add it

Builder palette → **Animation Engine** → **Chart**.

1. In **Data**, choose the **Chart**, name the series and type the **Table**.
2. In **Words**, write the title, and a note such as the source of the numbers.
3. In **Look**, set the height and the colours.

The chart fills the width of its column.

## The table

Write one row a line: a label, then `|` and a number for each series.

```text
Jan | 18 | 24
Feb | 22 | 31
Mar | 31 | 42
```

**Series names** names the columns, separated by commas (`Last year, This year`). There can be up to three series and
24 rows. A number can have decimals (the chart shows as many as you write) and thousands separators (`4,200`). Numbers
below 0 count as 0. A donut uses the first number of each row, one slice a row.

| Option | What it does |
| --- | --- |
| **Chart** | Line, area (a line with the space under it filled), bars side by side, bars stacked, or a donut. |
| **Series names** | Up to three, separated by commas. They name the table's columns and the key. |
| **Table** | One row a line, as above. |
| **Before each number**, **After each number** | E.g. `$` and `k`: `$27.4k`. They show on the scale, in the tips and in the table for screen readers. |
| **Summary for screen readers** | Read before the table of values, e.g. "Sign-ups grew from 24 to 73 between January and June." Empty = the title. |

The scale on the left starts at 0 and ends at the next round number above the highest value (or the highest stack),
in up to five steps.

## Words

| Option | What it does |
| --- | --- |
| **Title**, **Title tag** | Above the chart. Empty = none. |
| **Note under the chart** | A source or a remark, in small type. |
| **Donut: the number in the middle** | Empty = the total of the slices. Type a dash (`-`) for nothing. Shown when the hole is at least 40%. |
| **Donut: the words under it** | `in total` by default. |

## Look

| Option | What it does |
| --- | --- |
| **Height** | Of the drawing, 160 to 600 px (300 by default). A donut is as wide as it is high (and never wider than its column). |
| **First series**, **Second series**, **Third series** | The site's accent colour, a soft grey-blue and a warm amber by default. |
| **Fourth colour**, **Fifth colour** | Donut only: the fourth and fifth slices, a soft violet and a muted rose by default (since 1.0.1). A donut gives its slices the five colours in turn, each round a little lighter. |
| **Text colour** | The labels, numbers, key, title and note. Empty = the text colour around it. |
| **Smooth lines** | Line and area: curves through the points (they never swing past a point or below 0), or straight lines. |
| **Dots on the line** | A dot on each point. |
| **Grid lines and scale** | Line and bars: the faint lines and the numbers on the left. |
| **Key** | The series names with their colours, or the slices of a donut. Shown when there is more than one. |
| **Numbers on the bars** | Bars side by side: the value above each bar. They hide by themselves when the bars get too thin for them (on a phone, say); the tips still show them. |
| **Bar rounding** | The top corners of the bars, 0 to 16 px. |
| **Donut hole** | In % of the width: 0 = a pie, 85 = a thin ring. |
| **Draw again each time it comes into view** | Off: it draws once. |

## Values under the pointer

Point at a line chart and a thin guide marks the nearest label, its dots grow and a tip shows that label's values, one
line a series. On bars, the tip is for the group under the pointer and the other groups fade a little; stacked bars
also show the total. On a donut, the tip shows the slice's value and its share. On a touch screen, tap to show a tip
and tap elsewhere to hide it.

## Good to know

- **Screen readers** hear the summary and then a table of every value (with a Total column for stacked bars and the
  share for a donut). The drawing itself is hidden from them, so nothing is read twice.
- **Without the script**, in the page builder and in the Live Editor, the finished chart shows.
- **Less motion:** when the visitor asks for less motion (and the Animation Engine respects it), the finished chart shows
  at once. The tips still work.
- **Many labels:** a line or area chart measures its labels and shows only as many as fit side by side: every second, every third and so on, so long labels such as "Q1 2025" never run into each other (since 1.0.1). On bar charts, with more than eight rows every second label is hidden on phones, and a label too long for its bar is cut with "…".
- **Colours on any theme:** set a **Text colour** and it holds over the theme's heading colours too.
- For a single number that counts up as you scroll, use [Scroll Counter](/animation-engine/scroll-counter); for a crowd of
  dots lighting up to a percentage, [Dot Crowd](/animation-engine/dot-crowd).
