---
sidebar_position: 12.99987
title: App Card
slug: /app-card
description: A feature card with a small working picture of a product, played when it comes into view. An A/B test whose bars grow, a settings list where a switch flips on, a week grid where one slot lights up, or an activity log whose lines arrive one by one.
---

# App Card

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on App Card in the **Animation Engine**
group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A feature card for app and software pages. Instead of an icon, each card carries a small working picture of the
product doing the thing the card talks about, and it plays once when the card comes into view:

- **A/B test:** grey and coloured bars grow side by side, and the result counts up (+12.4% sign-ups, B over A).
- **Settings:** a short list of settings with switches; one switch flips on and a line appears under it ("Approved by
  Maya · 2 min ago").
- **Week grid:** a grid of days and hours with busy slots, dashed quiet hours, and one slot that lights up.
- **Activity log:** dated lines arrive one by one at the bottom and the oldest leave at the top, for as long as the
  card is on screen.

Put three or four in a row for a feature grid. The pictures are made of text and shapes, not images, so they stay
sharp, take your colours, and can be read without the script.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** the [App Card demo page](https://demos.unysonplus.com/animation-engine/app-card/) shows four light
cards two by two, a dark row three across in your own accent colour, the plain look beside a text block, and cards
that play again each time they come into view.

<img src="/img/animation-engine/app-card/examples.webp" alt="Four white feature cards. A/B test: grey and red bars in pairs, the red ones taller, and +12.4% sign-ups, B over A, with a key for A current and B new, above the title Test before you ship. Settings: three rows, Require approval for production and Tell the team in chat switched on, Allow releases at weekends off, and the line Approved by Maya, 2 min ago, above Approvals that fit your team. Week grid: rows Mon to Fri of grey busy slots, the last five Friday slots dashed, one Tuesday slot lit red, and a key busy, quiet hours, goes out, above Quiet hours. Activity log: four dated lines from 09:41 Maya turned on new-checkout for 10% to 10:31 Jon approved the release, the last one outlined, above Every change, written down." width="1100" />

## Add it

Builder palette → **Animation Engine** → **App Card**.

1. In **Card**, choose the **Picture** and write the **Title** and **Text**.
2. In **Picture**, fill in the settings for the picture you chose (the other pictures' settings are ignored).
3. In **Look**, choose a light or dark card, or no card at all.

The card fills the column it is in and stretches to the column's height, so cards side by side line up.

## The pictures

### A/B test

| Setting | What it does |
| --- | --- |
| **Bars** | Heights in %, in pairs: A, B, A, B… (up to 24 bars). A is grey, B is the accent colour. |
| **A label**, **B label** | The key under the number. |
| **Result** | The number that counts up from 0, e.g. `12.4` (it keeps the decimals you write). Empty = no number. |
| **Before the number**, **After the number** | E.g. `+` and `%`. |
| **Under the number** | E.g. "sign-ups, B over A". |

### Settings

| Setting | What it does |
| --- | --- |
| **Rows** | One a line (up to 6): the words, then `\| on` or `\| off`. Write `\| flip` on the row whose switch turns on as the card plays. |
| **Line under the rows** | Appears once the switch is on. Empty = none. |

```
Require approval for production | flip
Tell the team in chat | on
Allow releases at weekends | off
```

### Week grid

| Setting | What it does |
| --- | --- |
| **Row names** | Separated by commas, 2 to 7 (days, team names, regions). |
| **Slots a row** | 4 to 24 (hours, for example). |
| **Busy slots** | A range of slot numbers, e.g. `4-9`: the busy middle of each row, drawn in a loose pattern. |
| **Quiet slots** | Drawn dashed: `row:from-to`, separated by commas. `5:8-12` = the fifth row from slot 8 to 12. |
| **Slot that lights up** | `row:slot`, e.g. `2:2`. It lights in the accent colour as the card plays. |
| **Key** | Three words for busy, quiet and the lit slot, separated by commas. Empty = no key. |

### Activity log

| Setting | What it does |
| --- | --- |
| **Lines** | One a line: a time, then `\|` and the words. They arrive in this order, and start again after the last one. |
| **Lines shown** | 2 to 8. The newest line is outlined in the accent colour. |
| **Seconds between lines** | 0.6 to 6. |

With no more lines than **Lines shown**, the log fills up once and stops.

## When it plays

Each picture starts from its beginning (short bars and 0, the switch off, the slot dark) and plays once when a third of
the card is on screen. With **Play again each time it comes into view** on, it goes back to the start when it leaves the
screen and plays again when it returns. The activity log runs while the card is on screen and pauses when it is not. The
card never changes size while it plays.

## Screen readers, less motion and no JavaScript

- The picture is hidden from screen readers unless you write a **Description for screen readers** (e.g. "Version B gets
  12.4% more sign-ups than A."); then it is read as one image with that description. The title and text always read.
- With **reduce motion** on (and the Animation Engine's "respect reduced motion" setting on), every picture shows its
  finished state at once, and the log holds still.
- Without JavaScript, and in the page builder and the Live Editor, every picture shows its finished state.

## Options

### Card

| Option | What it does |
| --- | --- |
| **Picture** | A/B test, Settings, Week grid or Activity log. |
| **Title**, **Title tag** | The card's heading (H2, H3, H4 or a paragraph). |
| **Text** | Under the title. Empty = none. |
| **Picture place** | Above or below the words. |
| **Description for screen readers** | See above. |
| **Play again each time it comes into view** | Off by default: it plays once. |

### Look

| Option | What it does |
| --- | --- |
| **Card** | **Light** (white with a hairline border), **Dark** (near-black), or **No card**: no card around it, but the picture keeps its own soft panel, with the words under it. |
| **Picture height** | 110 to 320 px. The Settings picture is always exactly this tall: its rows shrink to fit (Settings 1.0.1 or later). The others are at least this tall and grow when their content needs more: the week grid needs about 150 px and the log about 180 px. |
| **Corner rounding** | 0 to 32 px (the picture panel is 6 px less). |
| **Accent** | Bars B, the switches, the lit slot, the newest log line. Empty = the site's accent colour. |
| **Card background**, **Text colour** | Empty = the card's own. |

## Good to know

- Keep the rows and log lines short: one line each, as they would be in the product. Long words are cut with "…" on
  narrow cards.
- Use the same **Picture height** for every card in a row, so the titles line up. With a week grid or a log in the row,
  use 180 px or more, so none of them grows taller than the rest.
- The A/B number takes its size from the card, so it fits on narrow cards (four across) too.
- For a moving picture of code, use [Code Tabs](/animation-engine/code-tabs); for a crowd of users lighting up, use
  [Dot Crowd](/animation-engine/dot-crowd).
- Two more effects app pages often use need no new element: a pinned story told step by step as you scroll (a release
  going from test to live, say) is [Scrollytelling](/animation-engine/scrollytelling), and a big closing line whose
  words fill in as you scroll is [Scroll Text Highlight](/animation-engine/scroll-text-highlight) in its fill or sweep
  mode.
