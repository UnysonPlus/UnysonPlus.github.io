---
slug: instant-navigation-without-a-client-router
title: "Why does Unyson+ make links instant without a JavaScript router?"
authors: [jon]
tags: [performance]
date: 2026-12-12
description: "Sites built on modern JavaScript frameworks open links instantly. Unyson+ copies the parts that are safe on WordPress: fetch the links in view, render the one being pointed at, fade between pages. It does not copy the client-side router."
---

**The question:** "I want my site to open a link instantly, like an Astro or React site. Can we preload every link on screen, and the ones about to come into view?"

<!-- truncate -->

## Context

A look at how Astro, Next.js, React Router, SvelteKit, Nuxt, Gatsby and the page-swapping libraries do it showed the same four things everywhere: the next page is fetched before the click (on hover, or when a link comes into view), the screen never goes blank between pages, going back costs nothing, and the pages are light. None of it is tied to a framework.

Browsers now offer the first two to any site: the Speculation Rules API (fetch or fully render a page in advance) and cross-document view transitions (a fade between two ordinary pages), which every current browser supports.

## Options considered

1. **A client-side router**: a script fetches the next page and swaps the content in place, as the frameworks do. Smoothest result. On WordPress it stops every script that starts on page load (sliders, forms, animations, analytics, chat), re-runs inline scripts, and needs the page head merged by hand. Every third-party plugin would have to be compatible.
2. **The browser's own "eager" setting**. No script. But browsers changed its meaning: on a desktop it waits for a hover and keeps two pages, so it no longer fetches what is in view.
3. **Our own small script that feeds the browser a list**: watch which links are in view and hand their addresses to the Speculation Rules API as a list, which is fetched at once and can hold 50 pages. HTML only. The link being pointed at is rendered in full by the rule WordPress already prints. A CSS rule adds the fade.

## Decision

Option 3, as a choice named **In view** under Instant navigation in the Asset Optimizer, plus a **Page transition** switch. Order of fetching: navigation links, links on screen, links within one screen below, then more on scroll.

## Why

- It gives nearly the result of a router with none of its breakage: every page is still a normal page load, so every plugin keeps working.
- Fetching HTML only keeps the cost low; rendering is kept for the one page the visitor is pointing at, so scripts do not run in pages nobody opens.
- It is skipped on data saver and slow connections, as the frameworks do, and it is recommended only with a page cache in front, because each fetch is a real request.
- The frameworks are moving the same way: one of them says in its own documentation that its router will become unnecessary as browsers add these features.

Safari and Firefox do not act on the fetch rules yet; they get the fade and otherwise navigate as before.
