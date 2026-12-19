---
slug: one-off-elements-are-downloads
title: "Why are one-off animation elements downloads, and how does a site that uses one keep it?"
authors: [jon]
tags: [animation-engine, shortcodes, extensions, back-compat]
date: 2026-12-19
description: Elements most sites use once or never moved from the Animation Engine to the Shortcodes Library. The update carries a packed copy of each, so sites that use one never lose it.
---

The Animation Engine had grown a long list of elements made for one special moment on one page. Should they all ship with
the extension?

<!-- truncate -->

## The question

"We've created a lot of animation engine shortcodes. Most of them are usually just one time use for a website. We need to
move them as downloadable but we can still keep them inside the Animation Engine group. We can mix the downloadables for
each group."

## Context

- A burning photo, a burger builder or a 3D driveway is the centre of one site and useless on the next. The next one, the
  Load-up Scene, weighs 5 MB by itself.
- The Shortcodes Library could already install, back up and restore an element after updates.
- Sites and published templates already use these elements. An update removes the old files, and a page whose element is
  missing shows its raw shortcode.

## Options considered

- **Keep shipping everything.** Simple, but every site downloads, and every builder lists, elements almost nobody uses.
- **Move them, and download the used ones again after the update.** Small, but a host that blocks outgoing requests, or a
  slow moment, leaves a gap on a live page.
- **Move them, and carry a packed copy in the extension.** The packs weigh under 500 KB together. Nothing is downloaded,
  so nothing can fail on the way.
- **A separate extension for the one-offs.** One more thing to find and switch on, and still all or nothing.

## Decision

Twelve elements moved to the Library in Animation Engine 1.6.24, and new one-off elements are published there only.

- **In the Library they sit in their own group**, beside the built-in ones, with a download sign. There is no separate
  "Download more" group.
- **The extension keeps a pack of each moved element.** On the first request after the update, before any element loads, it
  looks for their names in the site's content and settings and unpacks the ones it finds. From then on they are ordinary
  downloads.
- **An element can say what it needs**: an extension and its lowest version, or another element.
- **Importing a Starter Site downloads what its pages use.** The pages are read, so older packages work as well.

## Why

- **No page may lose a section because of an update.** That ruled out anything that depends on a connection.
- **Too many is safer than too few.** The check looks for the bare name anywhere, so it may keep an element a site no
  longer uses, and never drops one it does.
- **People look for an element by what it does**, not by how it is delivered. That is why the groups are mixed.
