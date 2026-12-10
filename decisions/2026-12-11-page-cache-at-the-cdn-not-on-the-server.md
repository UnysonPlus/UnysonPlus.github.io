---
slug: page-cache-at-the-cdn-not-on-the-server
title: Why the Asset Optimizer caches whole pages at the CDN instead of on the server
authors: [jon]
tags: [performance, architecture, extensions]
date: 2026-12-11
description: The slow server response on a WordPress page needs a page cache. Instead of writing one that stores HTML on the server, the Asset Optimizer marks pages as cacheable for the CDN and clears the CDN automatically on every content change. The CDN was already in front of the site, answers from near the visitor, and needs no storage or drop-in on the host.
---

**The question:** after the Asset Optimizer and the Kinetic Scenes player were made lighter, one number
on the PageSpeed report was left: the server took about two seconds to answer. That needs a page cache.
Should the Asset Optimizer get a classic one (store the HTML on the server), or use the CDN that is
already in front of the site?

<!-- truncate -->

## Context

WordPress builds each page on every view. On shared hosting that is one to three seconds before the
first byte. Nothing the optimizer does to CSS, JavaScript or images touches that wait. The site already
runs through a CDN that caches its static files, but not its HTML, and nothing told the CDN when a page
changed, which is why HTML caching had never been switched on there.

## Options considered

- **A server-side page cache** (HTML files plus an `advanced-cache.php` drop-in). Works without a CDN.
  But it is a large, risky piece of code to own (a drop-in that runs before WordPress, file locking,
  cache keys, hosts that already ship their own), the answer still travels from one server to the whole
  world, and it competes with the page caches many hosts force on.
- **A third-party page-cache plugin.** No work, but it is a second optimizer on the site with its own
  minifier and settings fighting ours, and "use one or the other" becomes a support topic.
- **Cache at the CDN, clear it from WordPress.** WordPress only says which pages may be kept and for how
  long (a `Cache-Control` header) and asks the CDN to drop its copies when content changes. Small code,
  nothing stored on the host, answers served from a data centre near the visitor. Needs a CDN, one rule
  on its side, and an API token.

## Decision

Cache at the CDN. A new opt-in **CDN page cache** setting in the Asset Optimizer marks the pages that are
the same for every logged-out visitor and sends one automatic clear whenever something visitors can see
is saved. The clear was built first and the caching rule is added last, so there is never a moment when
pages are kept but cannot be cleared.

## Why

- The hard part of a page cache is not storing pages, it is knowing when they are stale. That part is
  the same in both designs, so the work went there: content, builder meta, menus, terms, settings,
  comments, code changes, with a guard so a view counter cannot clear the cache on every visit.
- The CDN is the better place for the copy: closer to the visitor, and it also absorbs traffic spikes
  the host could not.
- Limits were chosen to fail safe: never cache for a visitor with a login, cart or comment cookie, never
  a query string, eight hours at most (form security codes expire after twelve), and browsers always
  re-check, so a stale page can only ever live at the CDN, where one request removes it.
- A site without a CDN gets nothing from this setting. That is accepted: a free CDN plan is enough, and
  a host-level page cache remains the right tool there.

Guide: [CDN page cache](/extensions/asset-optimizer/cdn-page-cache).
