---
slug: one-library-window
title: Why the page builder has one Library instead of a button for each library
authors: [jon]
tags: [page-builder, admin-ui, extensions]
date: 2026-12-16
description: Templates, effects and elements each had their own button and their own window in the page builder. They are now tabs of one Library, with column layouts first and Insert Section kept as a shortcut.
---

**The question:** The page builder's toolbar had a button for templates, one for effects, one for elements and one for
inserting a section. Should they all become one link, with a tab for each? And should Insert Section go in there too,
as the first tab, since it is used the most?

<!-- truncate -->

**Context.** Each extension had added its own button and drew its own window. The toolbar grew with every extension, and
the same job (browse, search, add) looked and worked differently in each place.

**Options considered.**

- **Keep separate buttons.** Nothing to learn again, but the toolbar keeps growing and the windows keep drifting apart.
- **One Library, with Insert Section only inside it.** The shortest toolbar, but the most common action takes one click
  more, every time.
- **One Library, with Insert Section also kept as a link.** One window to learn, and the common action stays one click.

**Decision.** The third. The toolbar is **Library · Insert Section · Sort Sections**. The Library's tabs are Layouts,
Templates, Effects and Shortcodes. Insert Section always opens Layouts. Library opens on the tab used last, and on
Layouts the first time.

**Why.**

- **The most used comes first.** Every page starts with a section, so Layouts is the first tab and keeps its shortcut.
  For the same reason the Motion Gallery is first among the Animation Engine's elements and active from the start: it
  has the most designs. An element can now ask to be first in its tab, so the order no longer depends on spelling.
- **Extensions stay independent.** The page builder owns only the window. Each extension draws its own tab, and a tab
  shows only while its extension is active. An extension that meets an older page builder keeps its own button, so sites
  can update in any order.
- **The window closes when the next step is on the page.** Inserting a layout or a template closes it, because the next
  step is to fill it in. Adding an effect leaves it open, because people try several.

**Update, 19 December 2026.** The Effects tab has since been merged into Shortcodes: see
[why the Library has no Effects tab any more](/decisions/effects-inside-shortcodes).

See [the Library](/page-builder/library).
