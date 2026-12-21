---
sidebar_position: 1
title: "Static Publish: Publish Your WordPress Site as a Static Site on GitHub"
sidebar_label: "Static Publish"
description: "Static Publish (planned) turns a Unyson+ WordPress site into plain HTML files and publishes them to GitHub, and later to Cloudflare Pages, Netlify, Vercel or any host, every time a page is saved."
---

# Static Publish

:::info[Status: planned]
Static Publish is not built yet. This page describes what it will do; the [roadmap](./roadmap.mdx) shows
the order of the work and its progress, checked against the extension's code.
:::

**Static Publish** turns a Unyson+ WordPress site into a static site, plain HTML files with their pictures,
stylesheets and scripts, and publishes it to a GitHub repository. When a page is saved, the changed files
follow a minute later. The addresses stay exactly as they are on WordPress, so links and search rankings
carry over.

WordPress itself can then stay private: on your own computer, on a staging server or behind a login.
Visitors only ever get the files.

## Who it is for

- **Agencies and web developers** who build on WordPress but want their clients' sites to be fast, cheap
  to host and hard to break into.
- **Site owners who are not developers**, from Phase 3: a "Connect with GitHub" button, a short code to
  type on github.com, and the extension creates the repository and turns on hosting itself.

## Why publish a static copy

- **Nothing to attack.** The public site has no admin, no plugins and no database.
- **Free or cheap hosting.** GitHub Pages, Cloudflare Pages, Netlify and Vercel all host static sites,
  most of them free for small sites.
- **Fast everywhere.** Files are served from the host's network, with no PHP to run per visit.
- **It does not go down under traffic**, because there is no server to overload.

## How it will work

1. **Connect** a GitHub repository (Phase 2 with a token, Phase 3 with a button).
2. **Check.** Static Publish lists anything on your pages that a static copy cannot do, page by page,
   before it publishes.
3. **Publish.** Every public page is rendered as a visitor sees it and saved as a file; pictures,
   stylesheets, scripts, fonts and scenes go with it; addresses are rewritten to your public domain.
   Only the changed files are sent, together, as one commit.
4. **Keep it current.** Saving, publishing or deleting a page, or changing a menu, queues the pages it
   affects. A background job publishes the queue a minute later, so many quick edits make one commit.

## What a static copy cannot do

A static site has no server, so anything that needs one to answer stops working unless it is handled
separately. The check before publishing lists these:

| Feature | On the static copy |
| --- | --- |
| Forms | Phase 4: keep posting to WordPress when it can be reached from the internet. A site that lives only on your computer needs a form service instead. |
| Search | Phase 4: works from an index written at publish time. |
| Comments | Shown as at the last publish; new comments cannot be taken. |
| Shop, Membership, Bookings, logins | Need a live server. Keep those sites on normal hosting. |

## Where it can publish

- **GitHub** first (Phase 2). Cloudflare Pages, Netlify and Vercel can all build from a GitHub repository,
  so a GitHub publish already reaches them.
- **Directly** to Cloudflare Pages, Netlify, Vercel and any FTP or SFTP host later (Phase 5).
- **A ZIP download** for any other host (Phase 1).

:::caution[GitHub Pages is not for business sites]
GitHub's own rules say GitHub Pages is not meant for running an online business, a shop or a commercial
service. It suits personal sites, portfolios, documentation and showcases. For a business site, publish
to GitHub and let Cloudflare Pages, Netlify or Vercel serve it, or use their direct publishing in Phase 5.
:::

## Where WordPress runs

Anywhere it already runs: normal hosting, a staging server, or your own computer with a local WordPress
app. Static Publish only needs the site to be able to reach the host it publishes to. A site that is not
online itself cannot receive form submissions, which the check before publishing points out.
