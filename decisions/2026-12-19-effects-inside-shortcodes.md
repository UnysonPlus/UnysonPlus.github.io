---
slug: effects-inside-shortcodes
title: Why the Library has no Effects tab any more
authors: [jon]
tags: [page-builder, admin-ui, extensions]
date: 2026-12-19
description: Every ready-made effect is a setting of some element, so the Effects tab repeated the Shortcodes tab. Effects are now listed as ready-made versions of the element that makes them.
---

**The question:** The Library had an Effects tab and a Shortcodes tab. Every effect is made by a shortcode, so is the
Effects tab redundant? Could the Shortcodes tab show moving previews instead?

<!-- truncate -->

**Context.** The Effects tab held 18 ready-made effects with moving previews. Eight elements make all of them: the WebGL
Object alone makes five, from Black Hole to Liquid Image. Someone who found the element did not see what it could do,
and someone who found the effect did not learn which element made it.

**Options considered.**

- **Keep both tabs.** Nothing changes, but the same things stay in two places under two names.
- **One tab, with a moving preview on every card.** Lively, but the cards become large, fewer fit on the screen, and an
  element is harder to find by its icon. We built this and went back.
- **One tab, with icons on the cards and the preview in the panel beside them.** The list stays compact, and the chosen
  element shows what it does.

**Decision.** The third. The Library's tabs are **Layouts, Templates and Shortcodes**. Choosing an element shows its
moving preview and its **ready-made versions**, each with its own **Add to page**. Searching for an effect by name
("black hole") opens the element on that version.

**Why.**

- **One thing, one place.** An effect is an element with its settings filled in, so it belongs with that element.
- **Cards are for finding, the panel is for looking.** A small icon and a name are quicker to scan than a wall of films.
- **The plugin stays small.** The preview of an element that is not downloaded yet is fetched from online, and only when
  someone opens that element.

This replaces the Effects tab described in [one Library window](/decisions/one-library-window).
