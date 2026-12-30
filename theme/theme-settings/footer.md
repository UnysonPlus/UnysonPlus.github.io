---
title: Footer
sidebar_position: 5
slug: /theme-settings/footer
description: The Unyson+ theme footer — background and colors, footer effects (Reveal, Lift-off, Slide Over), column entrance animations, the watermark text and its effects, the Pre / Main / Post rows and the copyright bar.
---

# Footer

The **Footer** tab builds the footer from a Layout sub-tab plus up to three stacked rows and a
copyright bar.

## Layout

**Footer → Layout** sets the footer's look:

| Setting | What it does |
| --- | --- |
| **Background** (`footer_background`) | A background-pro control (color, gradient, or image). |
| **Text / Link Color** | Default footer text and link colors (blank inherits). |
| **Border** | A top border shorthand (width, style, color) with a choice of which edges and how far it runs (full width, container, or a custom width). |
| **Padding Top / Bottom** | Space above and below the footer, from the spacing scale. |
| **Boxed Body** (`footer_body_box`) | Off by default. On, the footer's content rows (Pre / Main / Post — and, with **Copyright Inside the Panel**, the copyright bar) sit in **one inset panel**: a max width and a side gutter (the panel is `min(Max Width, 100% - 2 × gutter)`), its own vertical / horizontal padding, a background (colour, gradient or image) painted over the footer background, a border on all four edges, a corner radius and a drop shadow. The footer's Padding Top / Bottom becomes the space *around* the panel, and the bars inside drop their container gutter — the panel padding is the gutter. |

### Boxed Body

The "card footer" pattern — a bordered or tinted panel floating on the footer background with the columns and the
bottom bar inside it — is one switch. Turn **Boxed Body** on, give the panel a max width (leave it empty to use the
site Container Width), a gutter, its padding, and whatever skin the design calls for. Set the rows inside it to
**Full Width** in their styling block so they span the panel exactly. If the copyright line belongs inside the panel
(under a divider), turn on **Copyright Inside the Panel** and give the copyright bar a top border in its own styling
block — it becomes the panel's bottom row instead of a flush bar under it.

## Footer Effect

**Footer → Layout → Footer Effect** (`footer_effect`) sets how the footer arrives at the end of the page.

| Choice | What visitors see |
| --- | --- |
| **Normal** (default) | A band below the page. |
| **Overlay on Last Section** | The footer sits on the bottom of the page's last full-height section instead of below it. It only engages when that section is at least 70% of the screen tall. Give the footer a Background scrim and Text colours so it reads over your last scene. |
| **Reveal** | The page scrolls away and uncovers the footer, which waits underneath it. |
| **Lift-off** | Like Reveal, and the page also shrinks a little and rounds its bottom corners as it goes, like a lid lifting off the footer. |
| **Slide Over** | The last section stays where it is and darkens while the footer slides up over it, with rounded top corners and a soft shadow. |

Rules that keep it safe:

- **Reveal and Lift-off need a footer that fits on the screen.** When the footer is taller than the window (often
  on phones), it falls back to Normal on that screen. Slide Over works at any height.
- **Reduced motion:** visitors who ask their device for less motion get a Normal footer.
- They move the page with transforms and sticky positioning only, so they don't cost page speed.
- The page needs a background of its own to cover the footer. Reveal and Lift-off paint the site background
  (Layout → Background colour) behind the page for you.
- They work with a footer made in the page builder (Header-Footer Builder) too, because they move the whole footer.
- Sites that used the older **Overlay on Last Section** switch keep it: the effect reads as Overlay on Last Section
  until you pick another one.

## Entrance Animation

**Footer → Layout → Entrance Animation** (`footer_animation`, `footer_animation_settings`) is the same Entrance card
an element has in the page builder: every effect (fades, slides, zooms, flips, back, bounce and rotate entrances),
with its Trigger, Speed, Delay, Repeat and Easing settings. In the footer it plays on **each column in turn**, as the
footer comes into view. **Sequence** sets the gap between one column and the next (90 ms by default); turn Sequence
off to animate every column together.

- Visitors who ask for reduced motion see the footer without it.
- It applies to the footer built in Theme Settings (the Pre / Main / Post rows and the copyright bar). A footer made
  in the page builder uses each element's own Entrance card instead.
- Animate.css loads only for the effect you picked, and only on pages that show it.

Pair it with a Footer Effect: with **Slide Over**, a short Fade In Up on the columns makes the footer feel like it
arrives as a whole.

## Watermark Text

**Footer → Watermark** shows an oversized wordmark (the site name, other text, or your logo) edge to edge across the
footer, as decoration. It is fitted to the width on every screen and hidden from screen readers.

### Effect

| Effect | What it does | Needs |
| --- | --- | --- |
| **None** | Still. | |
| **Reveal on scroll** | The wordmark rises into place when it scrolls into view. | |
| **Ripple Up** | Each letter rises after the one before it. Set the gap between letters and where it starts (first letter, middle, last letter). | Animation Engine |
| **Split from the Middle** | The name opens outwards from its centre. Set the duration. | Animation Engine |
| **Write On** | Text is written left to right as an outline that then fills in. With an SVG logo as the wordmark, its lines are drawn and then filled. | Animation Engine |
| **Image Fill** | A picture painted inside the letters, with an optional slow pan. | Animation Engine |
| **Marquee** | The wordmark scrolls sideways without end. Set the speed and direction. | Animation Engine |
| **Parallax** | The letters trail the scroll and settle in place as the page reaches its end. | Animation Engine |
| **Sheen** | A soft light follows the cursor across the letters. Set its colour and size. | Animation Engine |

Every effect switches to a still wordmark for visitors who ask for reduced motion, and its files load only on pages
that use it.

### Accent Picture

**Accent Picture** (`footer_wordmark_accent`) puts a picture on the wordmark's top edge: a mascot, an object, a
sticker. It arrives when the wordmark scrolls into view:

- **Peek over the edge:** it rises from behind the top of the letters.
- **Drop in:** it falls into place from above.
- **Spin in:** it turns in from small.

Set the **Picture** (a PNG, WebP or SVG with a see-through background works best), **Position Across** (0 is the
left end of the wordmark, 100 the right end) and **Size** (its height on a wide screen; it scales down with the
wordmark on smaller screens). Reduced motion shows it in place.

## The footer rows

The footer stacks three optional **Footer Columns** rows, each with its own styling block:

- **Pre** (`pre_footer_columns`) — default 1 column.
- **Main** (`main_footer_columns`) — **default 3 columns**, the main widget/link area.
- **Post** (`post_footer_columns`) — default 1 column.

Each row is a column control: pick a **column count**, set the **ratio** between columns (a split
slider that sums to 100%), and fill each column with page-builder elements.

Each row's styling block also has a **Column Alignment** (Top / Middle / Bottom): how the columns line up
vertically when their heights differ. A tall lead heading beside a short row of links usually wants **Bottom**, so
the links sit on the heading's baseline instead of floating at the top of the column.

## Copyright

**Footer → Copyright** (`copyright_settings`) is a toggle (on by default) that reveals a small columns
control. Column one is pre-filled with a copyright line —
`© {{current_year}} <site>. All rights reserved.` — using [Dynamic Content](/dynamic-content) for
the year, so it stays current on its own.

:::tip[Element reference]
For each element type you can place in a bar/column (logo, menu, CTA, text, search, social icons, spacer…), see [Header & Footer Elements](/theme/header-footer-elements) — full detail, generated HTML, and examples.
:::
