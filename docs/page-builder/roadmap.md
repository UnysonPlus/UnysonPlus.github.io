---
title: "Page Builder Roadmap"
slug: /page-builder/roadmap
sidebar_position: 2
sidebar_label: "Roadmap"
description: "Where the Unyson+ Page Builder is heading — one simple layout model built on the Div (Flex, Grid, Block), with columns done as CSS Grid, the familiar fractions kept as presets, and the classic Bootstrap grid still supported."
keywords:
  - unysonplus page builder roadmap
  - css grid page builder
  - flexbox page builder
  - modern wordpress layout builder
  - bootstrap to css grid migration
---

# Page Builder Roadmap

This is a living roadmap for the Page Builder's **layout system**. It's here so you can see what's
coming and why. Backward compatibility is a hard rule — see
[Your existing pages](#your-existing-pages) — so nothing here breaks what you've already built.

:::note[Status legend]
🟢 **Shipped** &nbsp;·&nbsp; 🟡 **In progress** &nbsp;·&nbsp; ⚪ **Planned** &nbsp;·&nbsp; 🔵 **Exploring**
:::

## The direction: one simple layout model

The layout system is moving from the classic **Section → Row → Column** (Bootstrap) grid to **one
primitive — the Div** — a container you set to **Flex**, **Grid**, or **Block**. That's the whole
model. It maps directly to real, modern HTML/CSS, and it means there's *one* way to lay out a page
instead of two.

```
Section    → a full-width band (a <section>)        ← start here
  Grid     → columns inside it                       ← "I want columns"
  Flexbox  → a row or a stack inside it              ← "I want things in a row"
      ↳ your content
```

That structure is exactly how a developer writes it by hand — `<section><div class="grid">…</div></section>` —
so the builder now teaches good structure instead of hiding it behind a grid framework. If you're
new to this, the [Bootstrap columns → CSS Grid &amp; Flexbox](./bootstrap-columns-to-css-grid-flexbox)
guide explains Flex vs Grid vs Block from scratch.

## What you'll see in the palette

The **Layout Elements** tab leads with the modern primitives; the classic Bootstrap containers live
in a **Classic** tab that always sorts **last** (still fully supported):

| Tile | Creates | For |
|---|---|---|
| **Section** | a modern Div, tagged `<section>`, full-width with contained content | the root band of a page — where you start |
| **Flexbox (div)** | a Div set to `display: flex` (a `<div>`) | a one-dimensional row or stack that can wrap |
| **Grid (div)** | a Div set to `display: grid` (a `<div>`) | columns — a card grid, an even split, a hero |
| *Classic tab ▸* | the column-width tiles (`1/1`…`7/12`, fifths `1/5`–`4/5`, Auto Column) · Section · Container · Bleed Section · Masonry Section | existing pages &amp; anyone who prefers the old grid |

A beginner's instinct — *"click Section, it's the main content area"* — now lands on the **modern**
primitive, not the legacy one. No one has to understand "flex" or "grid" to start a page; they
discover Grid the moment they want columns. Everything Bootstrap — the classic containers **and** the
column-width tiles — sits together in the **Classic** tab, so the modern Layout Elements tab stays to
just three tiles.

## Columns without the math (but the fractions stay)

Modern builders dropped the palette of fixed column structures. Instead of picking "1/3 + 1/3 +
1/3" up front, you set a **Grid** and say how many columns — children fill the tracks. But the
fractions you know aren't going anywhere:

- They live on as **Width presets** on a cell — `1/2, 1/3, 1/4, 2/3, 5/6…` are all still one click.
- Under the hood a `1/3` cell becomes `grid-column: span 4`, a `2/3` cell becomes `span 8` — modern
  CSS Grid instead of a Bootstrap `col-*` class.
- An **uneven split** like 1/3 + 2/3 is a Grid with `grid-template-columns: 1fr 2fr`, or two cells
  at span 4 and span 8.
- **Auto** columns fill the remaining space (the grid equivalent of `flex: 1`).

So the *feel* is the same — familiar fractions — while the *output* is clean, responsive CSS Grid.

## What's coming

| Phase | What | Status |
|---|---|---|
| The Div element | The **[Div](./the-div-element.md)** (Flex / Grid / Block) ships as a Page-Builder element, with Direction, Wrap, Justify, Align, Gap, Grid tracks + Auto-fit, and the full item toolkit (Grow, Shrink, Align Self, Order). | 🟢 Shipped |
| Responsive Width control | A per-device **[Width](./the-div-element.md#width)** picker: the twelfths grid (as `fw-span-*`) **plus fifths `1/5–4/5`** and **content-sizing** (Fit / Max / Min), plus a Custom px/%/rem/vw value. | 🟢 Shipped |
| Responsive Collapse | A multi-column Grid / Flex row steps down on its own — 2 columns on tablets, one stacked column on phones — with an opt-out. Emitted as shared `fw-grid-collapse` / `fw-collapse` classes. | 🟢 Shipped |
| Section = full-width band | A `section`-tag Div is always full-width (its Width control is hidden); use **Content Width** to constrain the content. Matches the classic Section. | 🟢 Shipped |
| Insert Grid picker | The palette **Grid** tile opens a grouped picker (Equal / 2- / 3- / 4-column, ~22 layouts incl. fifths); every tile in both the Insert Grid and Insert Section pickers is captioned with its fraction sum (`1/3 + 2/3`). | 🟢 Shipped |
| **[Clean output](./clean-output-plan.md)** | Every preset Width is a shared `frontend-grid.css` class (twelfths `fw-span-*`, fifths `fw-fifth-*`, content-sizing `fw-w-*`); grid rows are a `fw-grid-N` class with bare cells; and the long tail (a hand-typed value, per-device, min-height, gap) collects into **one** consolidated footer `<style>` keyed to `.fx-<id>` — the Elementor/Bricks/Divi model. No per-element `<style>` blocks. | 🟢 Shipped |
| Content Width on the Div | A container option so a full-width `section` Div centres its content to a max-width (no accidental full-bleed). | 🟡 In progress |
| Converter → flex/grid | The **Site Converter** rebuilds a source's content rows as flex/grid **Div** rows instead of Bootstrap columns. | 🟡 In progress |
| Div = default wrapper | Dropping an element on an empty canvas wraps it in a **Div** (tagged `section` at the root, `div` when nested) — not Section → Column. | 🟡 In progress |
| Modern palette | **Section** (modern Div) / **Flexbox** / **Grid** lead the **Layout Elements** tab; the Bootstrap **Section / Container / Bleed Section / Masonry Section** move to a **Classic** tab that always sorts last. | 🟢 Shipped |
| Insert Section → Flexbox | The header **Insert Section** picker now builds modern **Flexbox** layouts (Equal Columns, Offset & Sidebar, Multi-Row, Multi-Column); only its **Masonry** category still inserts a classic `masonry_section`. | 🟢 Shipped |
| One **[Library](./library.md)** window | Layouts, Templates, Effects and Shortcodes are tabs of one window with one search box, opened from a single **Library** link. **Insert Section** stays as the shortcut to Layouts. | 🟢 Shipped |
| Columns as Grid | Drop cells into a Grid Div; fractions become grid spans (`1/3` → `span 4`). | 🟡 In progress |
| Live Editor parity | The modern layout tiles + Div inserts now work in the front-end **Live Page Editor** too, matching the backend builder. | 🟡 In progress |
| Sticky elements | A **Sticky** switch so an element stays in view while the content beside it scrolls. [Plan below](#sticky-elements). | ⚪ Planned |

### Sticky elements {#sticky-elements}

**The need.** A common layout is an image or map beside a long column of text. Today the shorter side either sits
centred, leaving a large gap, or scrolls away while the text carries on. It should start level with the heading and
stay in view until the end of the section. There is no setting for this yet: the Column element's old **Position**
select, which included **Sticky**, is commented out in its `options.php`, so it never shows in the builder. A site
needs Custom CSS to do it.

**This is not Scrollytelling.** Scrollytelling pins a section and moves through scenes. Sticky never holds the page
back: the wheel keeps scrolling normally, and only the element stays in place.

**What to build**

- A **Sticky** switch on the **Layout** tab of every direct child of a Grid or Flexbox Div, and on the Classic Column.
- **Top offset** (default about 120px), so the element clears a fixed header. It should follow the site's header
  height where that is known.
- **Sticky from** a breakpoint (default: desktop). Below it the element behaves normally and stacks with the rest.
- Turning it on also aligns the element to the top of its row (`align-self: start`), because a stretched or centred
  element has no room to travel.

**Things to get right**

- Output a real class on the element in the page HTML, with the rule in the element's stylesheet, so the Asset
  Optimizer's unused-CSS removal keeps it. No JavaScript is needed.
- Warn in the builder when a parent has `overflow: hidden` or a transform, which stop sticky from working.
- Sticky and a scroll effect on the same element conflict: warn, or switch the scroll effect off.
- If the element is taller than the screen, its bottom can never be seen, so turn sticky off or limit its height.
- Check that the mouse wheel still scrolls the page while the pointer is over an embedded map or video.

**Done means:** the switch works in the backend builder and the Live Page Editor, existing pages are unchanged, and
it ships with a demo section, the kit's element docs and full public docs.

## Your existing pages {#your-existing-pages}

This is an evolution, not a rip-out:

- Every existing **Section / Row / Column** page keeps rendering and editing — the Bootstrap
  shortcodes are **not** removed, only demoted to the **Classic** palette group.
- The two models **coexist**. New pages lead with the Div; existing pages stay Classic — **no
  migration is needed and nothing is forced**. Rebuild a page on the Div model whenever you want, or
  simply leave it as it is.

## Principles

- **Straightforward for newcomers** — one obvious way to lay out a page; no dual systems in your face.
- **Nothing breaks** — backward compatibility is non-negotiable.
- **Clean output** — semantic HTML and vanilla CSS (grid spans, not a wall of utility classes).
- **Teaches good structure** — the builder mirrors how a developer hand-writes a modern layout.

:::info[This roadmap will move]
Scope and order can change as the work lands and as feedback comes in.
:::
