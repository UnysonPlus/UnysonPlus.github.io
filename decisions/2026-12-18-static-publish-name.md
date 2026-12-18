---
slug: static-publish-name
title: Why the extension that publishes a site to GitHub is called Static Publish
authors: [jon]
tags: [naming, extensions]
date: 2026-12-18
description: A new extension turns a WordPress site into static files and pushes them to GitHub on every save. It is named for what it does, not for GitHub, because GitHub is only the first place it publishes to.
---

**The question:** The templates site is a static copy of WordPress pages, hosted free on GitHub, with the same
addresses as on WordPress. Should an extension do that for any site, updating the GitHub repository whenever a page
changes? And what should it be called?

<!-- truncate -->

**Context.** A static copy has no admin, plugins or database to attack, is fast, and is free or cheap to host. Agencies
and site owners who are not developers could both use it. GitHub is the easiest place to start, but Cloudflare Pages,
Netlify and Vercel host static sites too, and all three can build straight from a GitHub repository.

**Options considered.**

- **A GitHub name** ("GitHub Publish", "GitHub Sync"). The clearest for the first version, but wrong as soon as a
  second host is added, and it puts another company's name on our extension.
- **Static Export.** Accurate for a ZIP download, but says nothing about keeping a live site up to date.
- **Static Deploy / Git Publish.** Developer words that the non-developers it is also meant for would not use.
- **Static Publish.** Says what happens in plain words: the site is published, as a static site, wherever the user
  chooses.

**Decision.** **Static Publish**, folder `static-publish`, repository `UnysonPlus-Static-Publish-Extension`. Its plan is
on the [Static Publish roadmap](/extensions/static-publish/roadmap).

**Why.**

- **The host is a setting, not the product.** GitHub comes first, and a GitHub publish already reaches the other hosts.
  Direct publishing to them comes later without a rename.
- **Plain words for the people it is meant for.** "Publish" is what a site owner wants to do; "deploy" and "git" are
  how a developer describes it.
- **The limits are stated where the plan is.** A static copy cannot run a shop, memberships, bookings or new comments,
  and GitHub's own rules keep business sites off GitHub Pages. The extension checks pages before publishing, and
  suggests another host for business sites.
