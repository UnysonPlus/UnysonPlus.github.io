---
slug: downloaded-shortcodes-live-in-uploads
title: "Why do downloaded shortcodes live in the uploads folder, not the theme?"
authors: [jon]
tags: [shortcodes, storage-model, architecture]
date: 2026-12-11
description: Elements downloaded from the Shortcodes Library moved from the active theme to uploads, because a theme update erased them.
---

Where should an element downloaded from the Shortcodes Library be kept?

<!-- truncate -->

**Status: Superseded** (2026-12-13) by [Installed shortcodes live in the plugin, kept by a backup and a check](/decisions/installed-shortcodes-live-in-the-plugin). Moving downloads into uploads went against the plan agreed on 2026-12-02, which was to stop keeping shortcode PHP in uploads.

## The question

Downloaded elements were saved inside the active theme. While adding a Delete button for them, we noticed that nothing
puts them back after a theme update. Should they move?

## Context

WordPress updates a theme by replacing its whole folder. A test confirmed it: after a theme update, a downloaded element
was gone, and any page using it would have shown nothing in its place. Switching themes had the same effect.

## Options considered

- **Keep them in the theme, and back them up around each update.** It needs a hook that always runs, and a manual
  theme upload or FTP copy can bypass it. It also does nothing for switching themes.
- **Keep them in the plugin.** A plugin update replaces that folder too.
- **Move them to `uploads/unysonplus/shortcodes/`.** Nothing replaces it, the framework already loads uploaded
  shortcodes from there, and WordPress backups include it.

## Decision

Downloads go to `uploads/unysonplus/shortcodes/`. Elements already in a theme are copied over once, and the theme's copy
is then ignored. It isn't deleted, because on a network of sites another site may still be using it.

Shortcodes a developer writes for one site stay in the theme, where they always were. A child theme can still override
a single file of a downloaded element.

## Why

The theme is the site's design, and is expected to be replaced. An element someone downloaded is closer to content:
their pages depend on it, so it belongs where their images do.
