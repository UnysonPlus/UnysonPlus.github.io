---
slug: llms-txt-and-markdown-pages-move-to-seo
title: "Why do llms.txt and the Markdown pages live in the SEO extension, not the theme?"
authors: [jon]
tags: [seo]
date: 2026-12-14
description: "llms.txt moved from the parent theme into the SEO extension, which also gained a Markdown copy of every page at its own .md address. Why there, and why a separate address."
---

**The question:** aren't the theme's crawl signals (`llms.txt`, the `robots.txt` pointer) and a
"Markdown for agents" feature SEO features? Should they move to the SEO extension, and can the theme's
version go completely?

<!-- truncate -->

## Context

The parent theme wrote `/llms.txt` and added a sitemap line and an `llms.txt` pointer to `robots.txt`.
The SEO extension already owned `robots.txt` (its rule editor) and the XML sitemap, so two places wrote
the same file. The theme's version had no settings. We also wanted a new feature: a text-only Markdown
copy of each page for AI agents, which a CDN sells as a paid option.

The SEO extension is installed and switched on by default on a new site (the theme's first-run list and
the plugin's default list both include it), unless another SEO plugin is already active.

## Options considered

1. **Build the Markdown pages in the theme**, next to `llms.txt`. Works without the SEO extension, but
   keeps two owners of `robots.txt`, gives the feature no settings, and ties it to one theme.
2. **Move both to the SEO extension and keep the theme's code as a fallback.** Nobody loses `llms.txt`,
   but the split stays, and the fallback has to be kept in step for ever.
3. **Move both to the SEO extension and delete the theme's code.** One owner, with switches beside the
   robots and sitemap settings, the same noindex rules as the sitemap, and any theme.

For the Markdown itself: answer the page's own address differently when the request asks for Markdown
(content negotiation), or give each copy its own address.

## Decision

Option 3. `llms.txt` and the Markdown copies are in the SEO extension (2.0.75, **SEO → robots.txt → AI
agents**, both on by default), and the theme's crawl-signals file is removed (theme 2.6.79, released
after the extension). Each Markdown copy has its own address: the page's address with `.md` on the end,
the home page at `/index.md`.

## Why

- **They are SEO features**, and people look for them in the SEO settings. `robots.txt` now has one
  writer.
- **No fallback**: a site that turns the SEO extension off and uses another SEO plugin has made its
  choice, and that plugin has its own version. A fallback would bring the second writer back.
- **A separate address is safe behind a page cache.** A cache keeps one copy per address; with content
  negotiation it could store the Markdown and hand it to a person's browser. It also needs nothing from
  the CDN.
- **Copies cannot compete with pages**: each is sent `noindex` with a canonical link to its page, and
  pages hidden from search get no copy.
- **A search endpoint for agents was not built.** WordPress already has a public search address, a
  dedicated one would run uncached work for every query, and there is no settled standard for agents
  to find it. The map and the copies cover the same need.

The cost accepted: a site running the theme without the SEO extension no longer has an `llms.txt`.
