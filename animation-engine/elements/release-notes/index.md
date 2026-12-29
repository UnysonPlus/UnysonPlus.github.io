---
sidebar_position: 12.999995
title: Release Notes Feed
slug: /release-notes
description: A short list of your latest releases, each with its version, date and a tag such as New, Improved or Fixed. The newest slides in at the top when the list comes into view, so the product looks active.
---

# Release Notes Feed

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Release Notes Feed in the **Animation
Engine** group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A short list of your product's latest releases. Each shows its version, its date, a coloured tag (New, Improved, Fixed
or Security), a title and a sentence or two. When the list comes into view, the newest release slides in at the top and
the older ones move down to make room, and a dot pulses beside it: a quiet sign that the product is alive and getting
better. Each release can link to its changelog or blog post, and a link under the list can lead to the full history.
Use it on a home page next to the features, on a pricing page, or in a "What's new" corner of a docs site.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** [the Release Notes Feed demo page](https://demos.unysonplus.com/animation-engine/release-notes/).

<img src="/img/animation-engine/release-notes/examples.webp" alt="Three Release Notes Feeds. Left, the Timeline style: a heading What's new, then four releases on a thin vertical line with a dot each; the newest dot is blue with a soft ring, and each release has a tag (New, Improved, Fixed, New), a version, a date, a bold title and a sentence, with an All releases link at the bottom. Middle, the Cards style: a green heading Changelog over three white cards, the newest with a green outline and a small pulsing dot by its version. Right, the Compact style: four one-line rows with the tag, version, date and title, separated by thin lines." width="1200" />

## Add it

Builder palette → **Animation Engine** → **Release Notes Feed**. Put it in any column of a Flexbox or classic section.
It is centred in its column and grows to the **Width** you set.

## Releases

| Option | What it does |
| --- | --- |
| **Heading** | A small heading above the list ("What's new"). Empty for none. |
| **Releases** | Newest first. Each has a **Version** and a **Date** (both shown exactly as you write them, so "v2.4.0" or "2 days ago" work too), a **Tag** (New, Improved, Fixed, Security or None), a **Title**, an optional **Text** of one or two sentences, an optional **Link** and **Open in a new tab**. A release with a link is a link as a whole: hovering it shows an arrow after its title. |
| **Releases shown** | How many of the newest to show, 2 to 10. The rest are left out of the page, so you can keep a longer history in the list and show only the latest. |
| **Link under the list** | The text of a link under the list, such as "All releases". Empty for no link. |
| **Its address** | Where that link goes: your full changelog. |

## Look & motion

| Option | What it does |
| --- | --- |
| **Style** | **Timeline**: dots on a thin line, the newest dot in the accent colour. **Cards**: each release in its own white card, the newest outlined in the accent colour. **Compact**: one line each (tag, version, date, title), with the text left out, for a sidebar or a footer. |
| **Width (px)** | The widest it grows to, 280 to 900. It shrinks to fit a narrower column. |
| **Newest slides in** | When the list comes into view, the older releases start in the newest one's place and slide down, and the newest fades in above them. It plays once. |
| **Pulsing dot on the newest** | A small dot that pulses beside the newest release's version (in Timeline, its own dot on the line pulses). |
| **Accent** | The New tag, the newest dot, the newest card's outline, the heading and the links. Improved, Fixed and Security tags keep their own purple, green and orange. |
| **Card background** | The cards' colour (Cards style only); in Timeline it is also the inside of the older dots. |
| **Text** | The text colour. Empty to use the page's own, so it works on light and dark sections alike. When you set it (light text on a dark band, say), the tag colours lean toward it so they stay readable. |

## Behaviour and limits

- **It works without the script.** Every release is plain HTML in an ordered list, so search engines, screen readers
  and visitors without JavaScript get the full list, already in place.
- **The page never jumps.** The arrival moves the releases with transforms only: the list keeps its full height from
  the start, so nothing below it shifts.
- **Reduced motion.** When the visitor's system asks for less motion (and the Animation Engine's setting respects it),
  the list is shown in place with no slide and no pulse.
- **You keep it up to date.** The releases are typed into the element; it does not read them from GitHub or a feed.
  Add the new release at the top of **Releases** when you ship.
- **Phones.** Long titles and texts wrap; in Compact the title moves under the tag and version when the line is too
  narrow.

## Tips

- Keep each text to one sentence about what the visitor gains ("Large exports now finish in seconds"), not how it was
  built.
- Show three or four releases on a home page: enough to show a steady pace, short enough to read at a glance.
- Use **Compact** in a narrow column beside a feature list, and **Cards** on a section of its own.
- Write dates the way your audience reads them; "2 days ago" looks lively but goes stale unless you update it.
