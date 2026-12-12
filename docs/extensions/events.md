---
title: "Free WordPress Events Plugin"
sidebar_label: "Events"
description: "Free WordPress events plugin — a dedicated Events post type with categories, tags, start/end date & time ranges and a map location for each event. No pro tier, no code."
keywords:
  - wordpress events plugin
  - free events calendar wordpress
  - wordpress event post type
  - events custom post type
---

# Events

<div class="ext-hero">
  <span class="ext-hero__badge">FREE!</span>
  <p class="ext-hero__title">An events section for your site, free.</p>
  <p class="ext-hero__sub">A dedicated Events post type with categories and tags, where each event carries its own start and end date &amp; time and a map location — the kind of events module others sell, free.</p>
</div>

The **Events** extension adds a proper **Events** post type to WordPress, so upcoming talks, classes,
openings or shows live in their own section instead of being faked with ordinary posts or pages. Each
event stores structured details — when it runs and where — rather than free text, so your theme can
list and sort them reliably.

Enable it under **Unyson+ → Extensions → Events**, then add events under **Events → Add New**.

## What you get

- **An Events post type** with its own admin menu, editor and archive.
- **Two ways to organise them**: an event **category** taxonomy and an event **tag** taxonomy (tags come
  from the bundled *Events Tags* sub-extension).
- **Per-event details**, stored as structured fields on the event:
  - **Date &amp; time** — one or more start/end ranges per event (add several for a multi-day or
    repeating event), or an **All day** toggle when a clock time doesn't apply.
  - **Location** — a map picker, so each event has a real place rather than a line of text. Supply a
    **Maps API key** in the field provided for the map to render.

## Configuration

Open **Unyson+ → Settings → Events** to set the **permalinks**:

- The **event slug** — the URL base for a single event (e.g. `/events/<name>`).
- The **category slug** — the URL base for an event category archive.

Change either and flush permalinks (visit **Settings → Permalinks** once) so the new URLs take effect.

## Showing events on the front end

Events are a normal WordPress post type, so they appear through your theme's event templates and archive,
and you can pull them into any page with the page builder's **Posts** element pointed at the Events post
type (filter by an event category to show just one strand). Build the page in the
[page builder](/page-builder) and place a Posts element, or link an event category archive from your menu.

## Limits & notes

- The date picker spans **1970 to 19 January 2038** (the classic Unix-time range).
- Events is a **download-on-demand** extension: it installs from the **Extensions** manager rather than
  shipping inside the base plugin, so the base stays lean.
- The default settings screen is intentionally empty — the configurable parts are the permalink slugs
  above and the per-event fields; a theme or extension can add more through the
  `fw_ext_events_settings_options` filter.

## See also

- [Post Types &amp; Taxonomies](/data-modeling/post-types) — register your own custom types the same way.
- [The page builder](/page-builder) — lay out an events page and drop in a Posts element.
- [Extensions overview](/extensions/overview)
