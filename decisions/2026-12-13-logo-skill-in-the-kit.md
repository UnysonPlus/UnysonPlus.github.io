---
slug: logo-skill-in-the-kit
title: "Why does the AI Dev Kit have its own small logo skill instead of bundling a full logo-design skill?"
authors: [jon]
tags: [design, documentation]
date: 2026-12-13
description: Logos come before the template library, as a kit skill of our own (outline the site's fonts, three SVG concepts, a test sheet, install), recommending the bigger third-party logo-design skill rather than shipping it.
---

The first free Library template, the restaurant "Ember & Rye", shows its name typed in the heading font where a logo
should be. Should we build a logo tool first, and should it go in the AI Dev Kit as a Markdown skill?

<!-- truncate -->

## The question

Every template in the free and paid library, and every site built with the kit, needs a logo. Generated sites almost
always ship the theme's fallback, the site title as text, which reads as unfinished. Should a logo tool come before
more templates, and where should it live?

## Context

- A third-party `logo-design` skill is installed in this workspace. It is thorough (mark types, optical refinement,
  identity systems, presentation boards) but weighs 14 MB, almost all of it a reference library of about 1,400 real
  companies' logos as SVG files.
- The kit's Site Creator recipe already said "make a logo, don't skip it", and pointed at that skill, which kit users
  do not have.
- What a Unyson+ site needs is narrower: a logo from the site's own fonts and colours, checked at favicon size and in
  reverse, then set in Theme Settings (header logo, dark-header logo, favicon) from the site's own Media Library.
- The same choice came up for the three.js skills pack (2026-11-23): recommend it, don't bundle it.

## Options considered

1. **Bundle `logo-design` in the kit.** Most capable, but ships other companies' trademarks to every kit user, and
   leaves us maintaining a third-party copy.
2. **A WordPress admin "logo maker" screen.** Usable without an agent, but a large build, and the drawing would still
   need an AI or a template system behind it.
3. **A small kit skill of our own, recommending the big one.** A `SKILL.md` with two tools: one that turns text into
   SVG outlines from any Google Font (with kerning), and one that lints, renders a test sheet and exports the files.

## Decision

Option 3. `skills/logo/` in the AI Dev Kit: `SKILL.md`, `outline-text.py` and `logo-kit.mjs`, documented at
`/ai-dev-kit/logo` and in the kit's `docs/logo.md`. The `create-site` skill and the Site Creator logo recipe now point
to it. `logo-design` stays a recommendation for full identity work. It is built before the next templates, and Ember &
Rye is its first use.

## Why

- **It fits what a site needs, and nothing a kit user cannot use.** The site's own fonts and palette drive the
  result, so the logo belongs to the design system; the install step uses the Theme Settings options and the site's
  own Media Library, which a general logo skill knows nothing about.
- **The test sheet is the real value.** The first pass at Ember & Rye drew two symbols too small for their wordmarks;
  the sheet showed it at once. Checks you can see beat rules you have to remember.
- **No trademarks in the kit.** A reference library of real brands is fine on one designer's machine, not in a
  download we hand to everyone.
- **Logos first** because every template and every generated site needs one; building it once raises all of them.
