---
slug: classic-layout-moves-to-the-library
title: Why the Classic Layout columns moved into the Shortcodes Library, and why sites that use them keep the tab
authors: [jon]
tags: [page-builder, shortcodes, back-compat]
date: 2026-12-11
description: The Bootstrap-style columns are no longer how new pages should be built, but existing sites depend on them. The tab is hidden by default, kept automatically on any site that uses it, and returned with one click anywhere else.
---

**The question:** "Do you think we should move the Classic layout in the Library as well? Bootstrap is no longer
recommended for future web developments. But for existing sites still using the classic layout shortcodes, they should
automatically be activated."

<!-- truncate -->

## Context

The page builder has two ways to lay out a page: the older Bootstrap-style grid (Section, Container and 17 column
widths) in **Classic Layout**, and the modern Section, Flexbox and Grid in **Layout Elements**. The Shortcodes Library
already keeps rarely used elements out of the element list until someone activates them.

## Options considered

- **Leave the tab where it is, last in the row.** Nothing to build, but it still offers new users the method we no
  longer recommend, and the largest set of tiles in the builder.
- **Remove the classic elements.** Cleanest, but it breaks existing pages.
- **List each classic tile in the Library.** Consistent with other elements, but 19 cards for pieces that are useless
  apart: a column needs a section.
- **One "Classic Layout" card that brings back the whole tab.**

## Decision

One **Classic Layout** card in the Library, off by default. Any site with a classic section, container or column on a
page, draft or template keeps the tab automatically, and there it cannot be turned off. Only the tiles are hidden: the
elements stay registered, so existing pages render and edit as before.

## Why

Hiding the tab steers new work to the modern layout at no cost to anyone else. Detecting use from the saved pages,
rather than from when the site was created, means an updated site needs no setting or migration.

The existing check for "used" elements could not see the classic ones, because pages save them as layout types rather
than as shortcodes. Without extending it, the change would have hidden the tab on exactly the sites that need it.
