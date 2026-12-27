---
title: Header
sidebar_position: 4
slug: /theme-settings/header
description: The Unyson+ theme header - the Layout tab in full. The two-state model (Behavior/position + a composable At-top and On-scroll appearance) makes every header setup expressible, including transparent-over-hero that frosts and shrinks on scroll. Plus the Identity logo builder.
---

# Header

The **Header** tab builds the site header across several sub-tabs: **Identity**, **Layout**, **Menu**,
**Top Bar**, **Main Header**, and **Bottom Bar**. This page documents the **Layout** tab in full - it is
where the header's *chrome* (position, background, borders, shadow, glass) lives.

:::tip[Element reference]
For each element you place in a bar/column (logo, menu, CTA, text, search, social icons, spacer...), see
[Header & Footer Elements](/theme/header-footer-elements) - full detail, generated HTML, and examples.
:::

## Identity (logo) - in brief

**Header -> Identity** (`header_logo`) offers two logo builders via a **Logo Type** picker: a **Simple**
uploaded image (with retina/sticky/mobile/transparent variants, a width, and alt text - synced with
WordPress's Custom Logo), or a **Custom** text wordmark (**Site Title** + size/weight/color, an optional
**tagline**, and an optional **logo icon** with a frame and a layout arrangement). The **Favicon / Site
Icon** is always available. A dedicated Identity page follows later.

---

# Layout - the two-state model

A header only ever has **two visual states**: how it looks **at the top** of the page, and how it looks
**once you scroll** (when it "sticks"). The Layout tab models exactly those, plus an orthogonal
**position** control - so any setup is possible, including the tricky ones (transparent over the hero that
frosts *and* shrinks on scroll).

The panel reads: **Mode -> Design -> Structure -> Behavior (position + hide) -> Appearance: At top ->
Appearance: On scroll -> Row alignment -> Mobile.**

## 1. Mode & Design

The **Header Layout Mode** picker (`header_mode`) chooses the overall shape: **Top** (the standard bar),
**Vertical** (a fixed side rail), **Off-canvas only** (hamburger, no bar), or **Overlay** (a fullscreen
menu). In **Top** mode, **Header Design** gives the bar its structure: **Classic**, **Pill** (radius /
inset / shadow), **Card** (radius / shadow), or **Centered** (spacing).

### Overlay (fullscreen menu)

In **Overlay** mode the hamburger opens a menu that fills the screen. Pick an **Overlay Style** —
**Panel** (a plain list), **Radial** (items wrapping a circular disc), or **Concentric** (nested rings
from a corner) — set the **Overlay Background** (color, gradient or image) and a **Color Mode** that
spreads the palette across the labels (Shade, Tint, Aurora, Rainbow, Mono, Duotone, Alternating, Glass).

**Panel** adds three editorial options for the magazine-style fullscreen menu, so you can build it
without custom CSS:

- **Menu Alignment** — **Center** (the classic look), **Left**, or **Right**. Left / Right shift the
  whole list to an edge and indent it from the viewport for an off-center, editorial layout.
- **Numbered Items** — prefixes each **top-level** menu item with a two-digit number (`01`, `02`,
  `03` …). The numbers are generated automatically in sequence; submenu items are not numbered.
- **Aside Content** + **Aside Position** — an optional free-form block in a corner of the overlay.
  Put anything in it (a strapline, contact details, a couple of links, even a shortcode); line breaks
  become paragraphs. **Position** places it in any of the four corners (Bottom Right / Bottom Left /
  Top Right / Top Left) — it keeps that corner whatever the menu alignment, and drops below the menu on
  phones. Leave the content empty to hide the aside.

For the toggle itself, a text label like **Menu** / **Close** is set separately under **Mobile &
Tablet** (the toggle's **Label**, and **Close Button → Text**), rather than the default icons.

The menu's font and link colors come from **Header → Menu** (Menu Font, Menu Link Color), so an
Overlay built this way is entirely native — no child-theme CSS.

## 2. Structure & dimensions

**Container** (Fixed / Full width) + **Container Width**, **Main Header Height** (`min_height`), **Mobile
Header Height**, and **Collapse to Mobile Menu At** (`mobile_breakpoint`, `lg` <992px / `md` <768px).

## 3. Behavior - position + motion

**Header Position** (`header_position`) is *just* how the header is positioned - shrink, hide, and a
different look on scroll are separate options, so they compose freely:

| Position | At the top | On scroll |
| --- | --- | --- |
| **Static** | In flow; scrolls away with the page. | - |
| **Sticky** | Pinned to the top. | Stays pinned (its look is set by the appearance sections below). |
| **Transparent overlay** | Sits **over** the first section (clear). | Pins to the top (its scrolled look is set below). |

Plus one motion toggle:

- **Hide on scroll down** (`header_hide_on_scroll`) - slides the header up out of view on scroll-down,
  reveals it on scroll-up. Works with Sticky or Overlay. (Respects reduced-motion; never hides while a
  menu is open or the header has keyboard focus.)

## 4. Appearance - At top

The resting look. These also apply *on scroll* unless you turn on **Change appearance on scroll** (next
section).

| Option | Effect |
| --- | --- |
| **Main Header Background** (`bg_color`) | The header fill -> `--header-bg`. **Empty = transparent.** Also tints Glass. |
| **Translucent / Glass** (`header_glass`) | A frosted, blurred background (`72%` of the background + `blur`). |
| **Header Border** | A hairline rule under the header. |
| **Header Shadow** | A soft drop shadow. |
| **Uppercase Navigation** | Uppercases the primary menu links. |

## 5. Appearance - On scroll

Turn on **Change appearance on scroll** (`header_scroll_change`) to give the header a **different** look
once it sticks. Leave it off and the scrolled header simply keeps the At-top look. Every field composes
independently:

| Option | Effect while stuck |
| --- | --- |
| **Scrolled Background** (`scroll_bg_color`) | The fill once stuck -> `--header-scroll-bg`. Empty = keep the At-top background. |
| **Glass on scroll** (`scroll_glass`) | Frost once stuck - e.g. a **clear header over the hero that frosts on scroll**. |
| **Border on scroll** / **Shadow on scroll** | Add the rule / drop shadow once stuck. |
| **Shrink logo on scroll** (`scroll_shrink`) + **Shrunk Logo Height** | Tighten the padding and shrink the logo once stuck. |
| **Scrolled Header Height** (`scroll_height`) | The height of the main header row once stuck. Empty = keep the At-top height. |
| **Scrolled Link Color** (`scroll_link_color`) | The colour of the header links once stuck -> `--header-scroll-link`. Buttons keep their own colours. Empty = keep the At-top link colour. Set it when light links over a hero land on a light scrolled bar. |
| **Scrolled Menu Button Color** (`scroll_toggle_color`) | The colour of the phone menu button (its bars, custom icon and label) once stuck -> `--header-scroll-toggle`. Empty = keep its **Toggle Colour** (Header -> Mobile & Tablet). Set it with Scrolled Link Color, so the button on phones changes with the links on desktop. |

:::tip[This is what makes every setup possible]
Because position and the two appearance states are separate, combinations that used to be impossible now
just work: **transparent overlay + shrink on scroll**, **clear at top then frosted glass on scroll**,
**solid bar that shrinks**, and so on. Glass is no longer forced to be constant - it can be an at-top
look, an on-scroll look, or both.
:::

## How the two states combine

- **At top** = the Appearance -> At top options.
- **On scroll** = if **Change appearance on scroll** is **off**, the header keeps its At-top look; if
  **on**, the On-scroll options take over while stuck (and any On-scroll option you leave off falls back
  to a neutral default, not the At-top value).

**Common setups:**

| Goal | Position | At top | Change on scroll -> On scroll |
| --- | --- | --- | --- |
| Static solid bar | Static | a background color | off |
| Sticky bar, constant glass | Sticky | Glass on | off (inherits) |
| Clear over hero -> solid on scroll | Overlay | transparent | on -> Scrolled Background = a color |
| **Clear over hero -> frosted glass on scroll** | Overlay | transparent, Glass **off** | on -> **Glass on scroll** (+ a dark Scrolled Background for a dark frost) |
| **Transparent + shrink on scroll** | Overlay | transparent | on -> **Shrink on scroll** (+ optional bg/glass) |
| Solid bar that shrinks | Sticky | a background color | on -> Shrink on scroll |

:::info[Reproducing the OBSIDIAN-style header]
Overlay position, **At top:** transparent with Glass off; **On scroll:** Change-on-scroll on, Glass on
scroll on, Shrink on scroll on, Scrolled Background a dark colour. Result: clear over the hero, then a
dark frosted bar that shrinks as you scroll.
:::

## 6. Row alignment & Mobile

**Vertical Alignment** (`header_valign`) and **Element Gap** (`header_element_gap`) control how elements
sit within each row. **Mobile Menu Side**, **Scroll Spy** (`nav_scrollspy`, one-page highlight +
smooth-scroll), and **Hide Top / Bottom Bar on Mobile** round out the tab.

## 7. Menu item styling

The **Menu** sub-tab sets how top-level navigation items react on hover and for the current page. It
splits into a single **Menu Item Style** (the primary treatment) plus optional **Style Modifiers** that
stack on top of it - so a look like *Underline + Bold + Glow* is a style plus two checkboxes, not a
one-off tile.

**Menu Item Style** (`menu_item_style`) - pick one primary treatment, grouped by family:

- **None** - colour only, no hover treatment.
- **Underline** / **Underline (static)** - a 2px rule that grows in from the centre, or simply fades in.
- **Gradient Underline** - the rule drawn as a two-tone gradient.
- **Pill** / **Box** - a fully-rounded or soft-rounded filled background.
- **Slide Fill** - the filled background wipes in from the left.
- **Marker** - an angled, semi-transparent felt-tip swipe behind the text.
- **Outline** - a bordered box in the accent colour.
- **Bottom Bar** / **Top Bar** - a thick accent bar flush to one edge.
- **Dot** - a small dot centred beneath the item.
- **Sliding** - a single pill that glides between items on hover and rests under the current page (the
  premium "magic" indicator, driven by `assets/js/navigation.js`, with a static current-item fill as a
  no-JS fallback).

The choice adds `body.menu-style-<slug>`, which `style.css` keys the treatment off. Fills use the **Item
Hover / Active Background**; underlines, bars, dot and Marker use the **Hover / Active Color**.

**Style Modifiers** (`menu_item_modifiers`) - check any; each combines with the style above:

- **Bold** - the label goes bold on hover / current.
- **Letter-spacing** - tracking widens slightly.
- **Uppercase** - labels render in uppercase.
- **Glow** - a soft accent glow blooms behind the text (best on dark headers).
- **Fade the inactive items** - non-active items rest dimmed, full strength on hover / current.

Each checked modifier adds an independent `body.menu-mod-<slug>` class, so any combination works. Two
legacy values migrate automatically: the old *Highlight* fill is now **Marker**, and the old standalone
*Fade* becomes primary **None** plus the **Fade the inactive items** modifier. A live gallery of every
style and modifier lives on the demos site under **Theme -> Menu Item Styles**.

---

The remaining sub-tabs - **Top Bar**, **Main Header**, **Bottom Bar** - configure the rows and
navigation inside the chosen layout, and are documented separately.
