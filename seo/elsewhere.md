---
sidebar_position: 12
title: "What lives elsewhere, and where settings are stored"
sidebar_label: "Elsewhere & storage"
description: "SEO-adjacent features that live in other parts of Unyson+, and exactly where the SEO extension stores its settings and per-page values."
---
# What lives elsewhere

A few things people expect from an SEO plugin are produced by other parts of UnysonPlus. They
work today; they simply live somewhere else.

| Feature | Where it lives |
| --- | --- |
| `llms.txt` — a plain-text entry point for AI agents | UnysonPlus theme |
| A visible breadcrumb trail | [Breadcrumbs extension](/extensions/breadcrumbs) (the `BreadcrumbList` structured data for single pages comes from this extension's [graph](./structured-data.md#breadcrumbs)) |
| The FAQ questions themselves | [Accordion element](/shortcodes/interactive-elements/accordion) (with the SEO extension, they join the page's [graph](./structured-data.md#faq-data)) |

The theme also ships a metadata fallback — description, canonical, share cards and a basic
schema graph — for sites running no SEO plugin at all. Activating this extension stands each
of those down individually as it takes them over, so a page never carries two of anything.

## llms.txt

The theme answers `/llms.txt` with a short plain-text guide for AI tools: the site's name, a one-line
summary, and lists of its pages and recent posts. With this extension active it uses what you set
here:

- The summary line is the [site identity's description](./structured-data.md#site-identity), or the
  site's tagline when there is none.
- Each page and post is followed by its **hand-written** SEO description (or its excerpt). Automatic
  descriptions are left out: on a built page they are often button labels and dates.
- Pages search engines are told not to index (a page's own *No index*, or its content type's), pages
  behind a password, and WooCommerce's cart, checkout and account pages are left out, so the list
  never points AI tools at pages the site hides from search.

The list is rebuilt when content changes, and at most every 12 hours. Developers can change it with
the `unysonplus_llms_txt` filter (the whole text) and `unysonplus_llms_txt_skip` (return true to
leave a page out).

See the [roadmap](./roadmap.md) for what is planned.

---

# Where your settings are stored

Per-page SEO values are stored as individual post and term meta keys (`_fw_seo_title`,
`_fw_seo_description`, and so on) rather than inside a single blob. That means they can be
queried — which is what makes the [list columns](./list-editing.md), their filters and
sitemap filtering possible.

Clearing a field removes the stored value entirely rather than saving an empty one, so the
page falls cleanly back to its template.
