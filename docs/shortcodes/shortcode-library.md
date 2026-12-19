---
sidebar_position: 2
title: Shortcode Library
slug: /shortcodes/shortcode-library
description: Browse, install, and update optional shortcodes and design packs from inside wp-admin — including one-click updates when a newer version is available.
---

# Shortcode Library

:::tip[Editing a page?]
To add elements to the builder while you edit, see
[Shortcodes Library in the page builder](/page-builder/shortcodes-library).
:::

The base plugin stays lean by shipping only the core elements. Everything else — optional
shortcodes and design packs — lives in the **Shortcode Library**, where you install just the
ones you want. Each one installs beside the built-in elements and appears in the Page Builder; the
plugin download itself never grows heavier than it needs to be.

## Where it is

In **wp-admin → Unyson+ → Shortcodes → Library** tab. You'll see a searchable grid of
available shortcodes with a thumbnail, description, category, and version for each. Use the
search box and category dropdown to narrow the list.

## Installing

Click **Install** on any card. The library downloads that shortcode's package, verifies it
against a checksum, and extracts it into the plugin's shortcodes folder,
`wp-content/plugins/unysonplus/framework/extensions/shortcodes/shortcodes/<slug>/`, beside the built-in elements. After it
installs, **reload the Page Builder** to use the new element.

An element that belongs to an extension, such as the Animation Engine, says so on its card and can be installed once that
extension is on and new enough. If it is built on another element, that one is installed first.

Click **Delete** to uninstall one. Its folder is erased, it disappears from the builder, and it stops showing on any page
that uses it. You are asked to confirm first.

## Your own shortcodes

The **Shortcodes** tab of the same page has an **Add a shortcode or design pack** box: **Upload a .zip** or paste a
public GitHub repository under **From GitHub**. A shortcode (a folder with `config.php` and `views/view.php`) installs
into the same plugin folder as the Library's, and its card shows **ZIP** or **GITHUB** with a **Delete** button. A
design pack (`manifest.json` and `view.php`) adds a design to an element instead. It is PHP too, so it also lives in
the plugin, in `framework/extensions/shortcodes/design-packs/<shortcode>/<design_key>/`, and is kept through updates
the same way (see [Design packs](#design-packs) below). See [Create a design pack](/developers/create-a-design-pack).

A shortcode can't take the name of one that already exists: delete the old one first to install a new version of your
own.

## Kept through updates

Updating Unyson+ or the Shortcodes extension replaces the plugin's shortcodes folder, and that would erase the extra
elements in it. So Unyson+ keeps track of them:

- **Each extra element is marked.** A Library element carries a hidden `.upw-version` file (its version) and one you
  uploaded carries `.fw-source` (`zip` or `github`). A folder without either is a built-in element, which is never
  backed up or deleted.
- **Each one is recorded and backed up.** On install, its name and version go into the `upw_sc_addons` option, and a
  zip of its folder goes into `wp-content/uploads/unysonplus/shortcode-backups/`. The zip is never run by the web
  server, and the folder refuses web access (on servers that read `.htaccess`; the file names also can't be guessed).
- **Missing ones are put back.** Every time the site loads its elements, it checks that each recorded element is still
  there, and puts back any that are missing from its backup, before the page is built. So after an update through
  WordPress, a file copy by FTP or a deploy, the elements are back on the very next visit, and pages keep showing them.
  The update request itself runs the same check.
- **A Library element with no backup is downloaded again** from the Library the next time someone opens wp-admin.
- **A built-in element of the same name wins.** If an update adds a built-in element with the name of one you
  installed, the built-in one is used and your copy's record and backup are removed.

If an element can't be put back (usually because the plugin folder can't be written to), wp-admin shows a notice
naming it, and pages that use it show the raw shortcode until it is back. Make the plugin folder writable, or install
it again: your pages keep their settings.

Deleting an element (with **Delete** in the Library or on its card) also deletes its record and its backup.

### Moving from older versions

Before Shortcodes 1.16.64, extra elements were kept elsewhere: Library downloads in the active theme (where a theme
update erased them) and, for a short time, in `wp-content/uploads/unysonplus/shortcodes/`, along with the ones you
uploaded. The first time someone opens wp-admin after the update, they are moved into the plugin's shortcodes folder,
recorded and backed up. Until then they keep loading from where they were. A copy left in a theme is no longer used.

### Elements that moved out of the Animation Engine

Until Animation Engine 1.6.23 these came with the extension. From 1.6.24 they are downloads, because most sites use one or
two of them, or none: Burn Reveal, Explorable Scene, Hanging Badge, Passes on a Strap, Line Stop, Loose Pieces, Photo
Prints, Product Builder, Scroll Counter, Shade Picker, Strike to Headline and Travelling Picture.

**If your site uses one, it stays.** The first visit after the update finds the ones used on your pages, templates, menus
and settings, and turns them into ordinary downloads before that page is shown. They come from inside the update itself,
so it works without a connection, and however you updated. Your pages and their settings don't change. The ones you don't
use leave your element list, and wait in the Library.

### When a Starter Site needs them

Importing a [Starter Site](/extensions/template-library/starter-sites) downloads the elements its pages use. See
[If it needs an element](/extensions/template-library/starter-sites#if-it-needs-an-element).

### Design packs

Design packs get the same protection. Each installed pack is recorded in the `upw_sc_design_packs` option and backed
up as a zip in the same `shortcode-backups/` folder (named `design-<shortcode>--<design_key>-….zip`). The check that
runs before the elements load puts back any pack an update removed, and wp-admin names any that could not be put back.
Until it is back, an element set to that design falls back to its default design. Deleting a pack (**Delete** in the
**Design packs** tab) removes its record and backup too.

Before Shortcodes 1.16.65, packs were kept in `wp-content/uploads/unysonplus/designs/<shortcode>/<design_key>/`. They
are moved into the plugin the first time someone opens wp-admin after the update, and work from the old folder until
then. That folder still holds the **JSON design presets** (saved option values, no code), which stay in uploads.

### Changing how an element looks

To change one file of an element, put your own version of just that file in your child theme, at
`framework-customizations/extensions/shortcodes/shortcodes/<slug>/`, such as `views/view.php`. A theme folder that holds
a whole element of its own (with a `config.php`) is not used to override an extra element.

## Updating

The library tracks **which version of each installed shortcode you have** and compares it to
the catalog, so when a newer version is published it tells you — no more removing and
reinstalling to get the latest.

<img src="/img/shortcodes/shortcode-library-update.png" alt="A shortcode card showing an amber Update available badge, a version line reading v2.0.1 to v2.0.2, and an Update button, with a 1 Update count and Update all button in the toolbar" width="1142" />

When an update is available you'll see:

- An amber **Update available** badge on the card (and an amber outline).
- A version line reading **vYOUR‑VERSION → vNEW‑VERSION**, so you know exactly what changes.
- An **Update** button — one click reinstalls the newer version in place (the **Delete**
  button stays below it).
- A count in the toolbar (e.g. **2 Updates**) and an **Update all** button that updates every
  outdated shortcode in one go.

Updating never touches pages you've already built — it only replaces the element's code with
the newer version. Reload the Page Builder afterwards to pick it up.

### How it knows

On install or update, the library writes the installed version into a hidden `.upw-version`
file inside the shortcode's folder, then compares that against the catalog on each visit.
Shortcodes that were installed before update detection existed (or while the catalog was
offline) **adopt the current catalog version as their baseline** the first time the online
catalog is reached — so only a *future* release flags them, and you never get a one-off
"everything needs updating" burst.

## When the catalog can't be reached

The library caches the online catalog and falls back to a small built-in list if the catalog
server is briefly unreachable, showing a notice that it's using the built-in list. Use
**Refresh catalog** in the toolbar to re-check immediately.
