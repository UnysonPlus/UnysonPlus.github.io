---
title: Roadmap — a leaner picker and the Shortcodes Library
sidebar_label: Roadmap
description: Making the page builder feel light by showing a curated set of elements in the picker and keeping the rest one click away in the Shortcodes Library, with each add-on living where it belongs.
---

# Roadmap — a leaner picker and the Shortcodes Library

This page lists **what is planned**, not what has shipped. When a phase ships it leaves this page and its
documentation takes over. Priorities and order may change as the work teaches us more.

The goal: the page builder should **feel** lightweight. It registers 77 elements, and a wall of tiles reads as
bloat however little the code actually weighs. So the picker shows a curated **essentials** set, and the rest
stay one click away in the **Shortcodes Library** — nothing is removed, and nothing a page already uses ever
stops rendering.

The *why* behind the shape of this work is in the Design Decision
[Essentials in the picker, a library for the rest](/decisions/essentials-in-the-picker-library-for-the-rest).

## The two lanes

Every element is one of two kinds, and each has one correct home — chosen automatically, with no "where do you
want to install this?" dropdown:

- **Bespoke / site-specific** — a shortcode a developer wrote, or one generated for a single site — lives in
  the **active theme's** customization tree (`framework-customizations/extensions/shortcodes/shortcodes/`), the
  way custom elements always have. It travels with the site's code and survives plugin updates.
- **Official, reusable** — an add-on everyone can use — is installed through the **Shortcodes Library** from the
  catalog.

## Phases

### Phase 0 — Make the element list consistent *(correctness, first)*

The settings-page element list scans only the plugin's bundled elements and the uploads directory — it does
**not** scan the active-theme tree, even though the runtime loader does. So an element installed through the
Library (which lands in the theme tree) runs on the site but is invisible to the settings screen, can never be
turned off there, and never enters the "known / enabled" set. Phase 0 teaches the settings list and the
install collision-check to scan the theme tree too, so what the settings screen shows matches what actually
loads.

### Phase 1 — Curate the picker

The picker shows a curated **essentials** set; everything else collapses behind an **Open Shortcodes Library**
entry in the picker. Curation happens **at the tile layer**, so hidden elements stay registered and every page
keeps rendering. Each element gains a small `essential` flag (applied in bulk through a filter, so the bundled
elements do not each need editing), and the picker reads it when it builds the tiles. This is the milestone
that delivers the lean-builder feeling, at the lowest risk.

### Phase 2 — Fill and polish the Library

The Library already installs, updates, removes and version-checks catalog items. Phase 2 populates the catalog
with the "available on request" elements (the long tail below), and wires the picker's **Open Shortcodes
Library** entry straight to it.

### Phase 3 — Retire the uploads install path *(careful, late)*

With bespoke elements routed to the theme and official ones to the Library, the uploads install target has no
job left — and it is the one place that keeps executable PHP under `uploads/`, which security scanners and some
hosts flag. Phase 3 removes it **behind a migration**: anything already installed in uploads is first copied
into the theme tree so no page stops rendering, then the uploads scan is retired and a "installed on this site"
listing is added so migrated bespoke elements stay visible and manageable.

### Phase 4 — *(Optional, deferred)* add-on code in the plugin folder

Installing official add-ons into the plugin's own folder would keep them in one place and independent of the
active theme — but a plugin update wipes that folder, so it would need a version-stamped manifest and a
reconciler (restore from a temporary stash during the update, re-download from the catalog otherwise). The
theme tree already survives updates, so this is deferred unless theme-independence turns out to matter.

## Proposed essentials vs library split

> **Proposed — pending review.** This is a starting point for the Phase 1 essentials set, grouped by the
> element's current picker tab. The **Dynamic Content** and **Header / Footer** elements already appear only in
> their own contexts (dynamic templates, the header/footer builder), so they do not clutter the normal page
> picker and stay as they are. The split below therefore trims the four everyday tabs.

### Stay in the picker (essentials)

| Tab | Elements |
|---|---|
| Layout / Structure | Container · Section · Flexbox · Bleed Section |
| Content | Special Heading · Text Block · Divider · Table · Table of Contents · Blockquote · Notification · Code Block · Widget Area |
| Components | Button · Icon Box · Call To Action · Feature List · Pricing Table · Testimonials · Team Member · Social Icons · Posts · Steps / Process |
| Interactive | Accordion · Tabs · Carousel / Slider · Animated Counter · Modal / Popup · Progress Bars |
| Media | Image · Gallery · Video · Icon · Image Box · Image Content · Video Popup · Logo Grid · Map |

### Move to the Library (available on request)

| Tab | Elements |
|---|---|
| Content | Animated Heading · Badge · Highlight Text · Scroll Indicator · Text Expander · Calendar · Tag List |
| Components | Star Rating · Author Box · Avatar · Business Info · Comparison Table · Social Share |
| Interactive | Countdown Timer · Flip Box · Newsletter · Scroll to Top & Progress · Timeline · Tooltip |
| Media | Audio Player · Before / After · Image Hotspots · Lottie Animation · Vector Shape |
| Layout | Masonry Section |

That is roughly 45 elements in the picker and 29 in the Library — a visibly lighter picker, with every element
still a click away.

## See it in action: the demo link

Each element's info panel in the Shortcodes Library (click an element to open it) ends with **See it in action on the
demo site ↗**, which opens that element's page on demos.unysonplus.com in a new tab, so you can see what it does before
adding it. The link shows only for elements that have a demo page. A theme or extension can add or change the links
with the `upw_sc_picker_demo_paths` filter (an array of shortcode tag → path on the demo site, e.g.
`'gallery_3d' => 'motion-gallery'`).
