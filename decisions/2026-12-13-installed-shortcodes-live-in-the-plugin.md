---
slug: installed-shortcodes-live-in-the-plugin
title: "Why do installed shortcodes live in the plugin folder, when an update replaces it?"
authors: [jon]
tags: [shortcodes, storage-model, architecture]
date: 2026-12-13
description: Library downloads and uploaded shortcodes install beside the built-in ones, and a record, a zip backup and a check on every load put them back after any update.
---

Where should a shortcode installed from the Shortcodes Library, or uploaded on the Shortcodes page, be kept, so that it
survives plugin, extension and theme updates without keeping PHP in uploads?

<!-- truncate -->

## The question

Library downloads were kept in the active theme, which a theme update erased. On 2026-12-11 they were moved to
`uploads/unysonplus/shortcodes/`, where uploaded shortcodes already were. That went against the plan agreed on
2026-12-02: keep shortcode PHP out of uploads, and keep every shortcode in the plugin's own shortcodes folder, with a
record of the extra ones and a check that restores them after an update. Which is it?

## Context

- WordPress replaces the whole plugin folder on a plugin update, and the Extensions manager replaces the Shortcodes
  extension's folder when that extension updates. Its plugin-update backup only brings back extensions the new package
  does not ship, so it does not protect shortcodes inside a shipped extension.
- A theme update replaces the theme folder.
- Uploads survives all of these, but it is the one folder security scanners and some hosts watch for PHP, because a
  PHP file there that the server runs is the classic way into a site.
- A plugin can also be replaced by FTP or a deploy, with no WordPress hook running at all.

## Options considered

- **Uploads.** Survives every update with no extra code. But it keeps executable PHP in uploads, which is what the
  2026-12-02 plan set out to stop.
- **The theme.** Survives plugin updates, but not theme updates or a theme switch. That is what broke downloads.
- **The plugin folder, with a stash during the update.** Covers updates through WordPress only; an FTP copy or a deploy
  runs no hook, so nothing would be stashed.
- **The plugin folder, with a record, a zip backup and a check on every load.** Covers every way the folder can be
  replaced. The backup is a zip, which the server never runs, in a folder that refuses web access.

## Decision

Installed shortcodes go into `framework/extensions/shortcodes/shortcodes/<name>/`, beside the built-in ones. Each is
marked (`.upw-version` from the Library, `.fw-source` when uploaded), recorded in the `upw_sc_addons` option and backed
up as a zip in `uploads/unysonplus/shortcode-backups/`. Just before the shortcodes load, `FW_Shortcodes_Addons::reconcile()`
puts back any recorded one that is missing, from its backup, and downloads a Library one again when there is no backup.
A built-in of the same name always wins. Ones already in uploads or a theme are moved in once.

## Why

- **One place for every shortcode**, and no shortcode PHP left in uploads or in a theme.
- **It survives everything**, because the check doesn't depend on how the folder was replaced: the next request after
  an update through WordPress, an FTP copy or a deploy finds the shortcode missing and puts it back before the page is
  built.
- **It costs almost nothing** when nothing is missing: one stored option and one file check per installed shortcode.
- **A built-in always wins**, so a shortcode that later ships with Unyson+ simply takes over.
- **The limit is honest:** on a host where the plugin folder can't be written to, a shortcode can't be put back. Then
  wp-admin names it and pages show the raw shortcode until it is fixed.

## Update: design packs follow (Shortcodes 1.16.65)

Design packs were the other PHP kept in uploads (`uploads/unysonplus/designs/<shortcode>/<key>/`). The same reasoning
applies, so they moved too: they install in `framework/extensions/shortcodes/design-packs/<shortcode>/<key>/`, are
recorded in `upw_sc_design_packs`, backed up beside the shortcode backups and put back by
`FW_Shortcodes_Design_Packs::reconcile()`. They are kept apart from `shortcodes/` because that folder is scanned for
elements. The **JSON design presets** stay in uploads: they are saved option values with no code, which is exactly
what uploads is for.
