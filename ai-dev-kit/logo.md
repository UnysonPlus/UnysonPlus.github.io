---
title: "Logo: design a logo and favicon for your WordPress site with the AI Dev Kit"
sidebar_label: Logo
sidebar_position: 3.95
slug: /logo
description: Ask your AI agent for a logo and the AI Dev Kit's logo skill draws three SVG concepts from your site's own fonts and colours, tests them at 16 px, in one colour and in your real header, then sets the logo and favicon on your Unyson+ site.
keywords: [logo maker, wordpress logo, ai logo, svg logo, favicon generator, free logo design, logo for website]
---

# Logo

The AI Dev Kit's **`logo` skill** gives a site a real logo instead of its name typed out in the heading font. Your AI
agent reads the site (its name, what the business does, its colours and fonts), draws **three different concepts as
clean SVG**, tests them, shows you the results, and installs the one you pick as the header logo, the logo for dark
headers and the favicon.

It is part of the free [AI Dev Kit](./index.md). The drawing is done by your AI agent (Claude Code, Cursor or another
agent you already use; each has its own plan), with two tools in the kit that keep the result clean and checked.

## How to use it

Ask your agent, in the kit folder or connected to your site:

> Make a logo for my site.

or, while building a site with [Create a site](./create-a-site.md), it runs on its own at the design-system step
whenever the site has no logo. The agent then:

1. **Reads the brief from the site**: name, tagline, pages, palette, heading and body fonts, the current header. It
   asks at most three questions, or states its assumptions.
2. **Draws three concepts with three different ideas**: usually a wordmark made distinctive by one move, a symbol
   beside the name, and a monogram or emblem. The lettering is turned into outlines from your own heading font, so
   the logo never depends on a font being installed.
3. **Tests them on one sheet** (below) and fixes what fails before you see them.
4. **Shows you the sheet and waits for your pick.** Nothing on the site changes until you choose.
5. **Exports and installs** the one you chose: uploads the files to your Media Library, sets the header logo (at a
   fixed width that suits the header), a separate logo for a transparent or sticky header only when its background
   changes, and the favicon, then checks every page's header on desktop and phone, at the top and scrolled.

Every change is saved as a Theme Settings revision, so it can be undone in one step.

## The test sheet

For each concept, the sheet shows:

| Test | What it catches |
|---|---|
| Colour on light and on dark | A logo that only works on one background |
| One colour, and reversed one colour | An idea that depends on its accent colour (think fax, embroidery, a stamp) |
| In a header at real size, 40 px and 32 px tall | A symbol too small beside the name, or a logo that fights the menu |
| The mark at 64, 32 and 16 px, and in a browser tab | A favicon that turns into a blob |

This is the sheet for the restaurant template "Ember & Rye": an ember-orange italic ampersand between condensed
capitals, a rye ear that catches fire, and the mouth of a wood-fired oven.

<img src="/img/ai-dev-kit/logo-sheet-ember-rye.png" alt="Logo test sheet with three concepts for a restaurant, each shown on light and dark, in one colour, in a header and as a favicon" width="778" />

## What you get

| File | Used for |
|---|---|
| `logo.svg` | The header logo on a light header |
| `logo-reverse.svg` | A header over a dark hero, a dark sticky header, a dark footer |
| `mark.svg`, `mark-reverse.svg` | The symbol alone, for light and dark backgrounds |
| `logo@2x.png`, `logo-reverse@2x.png` | Places that do not take SVG (email signatures, social profiles) |
| `site-icon-512.png`, `apple-touch-icon-180.png`, `favicon-32.png` | The favicon and site icon, the home-screen icon |

The SVGs are plain shapes: no live text, no embedded images, no styles or scripts, rounded coordinates. You can open
and edit them in any vector editor.

## For agents and developers

The skill is `skills/logo/SKILL.md` in the kit. Its two tools:

- **`outline-text.py`** turns a line of text into SVG outlines from any Google Font by name (or a local font file),
  with the font's own kerning: `python skills/logo/outline-text.py --family "Big Shoulders" --wght 900 --text "EMBER & RYE"`.
- **`logo-kit.mjs`** has three commands: `lint` (flags live text, raster images, styles, scripts, traced-looking
  paths, heavy files), `sheet` (the test sheet above) and `export` (all the files in the table, with an optional
  rounded tile behind the favicon).

The full reference is the kit's `docs/logo.md`.

## Limits

- The ideas are the agent's. The sheet catches a weak concept, but you are the judge: ask for another round, or a
  change to the one you like ("bigger symbol", "the ampersand in cream").
- It makes a site's logo and favicon, not a full brand identity (guidelines, patterns, animated logos). The separate
  `logo-design` skill for Claude goes further; the kit does not include it, because it carries other companies' logos
  as reference material.
- Lettering comes from fonts. Hand-drawn lettering means drawing every letter as a shape.
- Fonts from Google Fonts may be used in a logo. If you use a font you bought, check that its licence allows logos.
