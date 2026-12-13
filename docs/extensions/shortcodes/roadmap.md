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

- **Bespoke / site-specific** — a shortcode a developer wrote by hand for one site — lives in the **active
  theme's** customization tree (`framework-customizations/extensions/shortcodes/shortcodes/`), the way custom
  elements always have. It travels with the site's code.
- **Installed** — an add-on from the **Shortcodes Library**, or a shortcode uploaded as a .zip or from GitHub on
  the Shortcodes page — goes into the plugin's own shortcodes folder, beside the built-in ones, and is backed up
  and put back after every update. See
  [Shortcode Library › Kept through updates](/shortcodes/shortcode-library#kept-through-updates).

## Phases

### Phase 0 — Make the element list consistent *(shipped)*

Done in Shortcodes 1.16.33: the settings list and the install name check also see the theme's shortcodes, so
what the settings screen shows matches what loads.

### Phase 1 — Curate the picker *(shipped)*

Done, along with activating several elements at once, inserting from the Library, and moving Classic Layout into it.
See [Shortcodes Library in the page builder](/page-builder/shortcodes-library).

### Phase 2 — Fill and polish the Library

The Library already installs, updates, removes and version-checks catalog items. Phase 2 populates the catalog
with the "available on request" elements (the long tail below), and wires the picker's **Open Shortcodes
Library** entry straight to it.

### Phase 3 and 4 — Installed shortcodes in the plugin folder *(shipped)*

Done in Shortcodes 1.16.64. Library downloads and uploaded shortcodes now install into the plugin's shortcodes
folder, so no shortcode PHP is kept in `uploads/` or in a theme. Each is recorded (option `upw_sc_addons`) and
backed up as a zip, and a check that runs before the elements load puts back any that a plugin or extension update,
an FTP copy or a deploy removed. Ones already in uploads or in a theme are moved in once. Since Shortcodes 1.16.65
design packs are kept the same way, in the plugin's `design-packs/` folder; only the JSON design presets (values, no
code) stay in uploads. See
[Shortcode Library › Kept through updates](/shortcodes/shortcode-library#kept-through-updates).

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
