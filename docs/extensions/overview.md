---
sidebar_position: 1
title: Overview
slug: /extensions/overview
hide_table_of_contents: true
---

# Extensions

Extensions are modular features you manage from **Unyson+ → Extensions**. Install only
what a project needs.

:::tip[💡 Web dev tip: unused code still costs load time]
Every active extension can enqueue its own CSS and JavaScript, and a browser has to download, parse
and run all of it before the page is fully interactive — whether or not a visitor ever touches that
feature. This is why several extensions here ship **off by default**: a lean site that turns on only
what it uses loads faster than one running every feature "just in case". [web.dev: Reduce JavaScript payloads with code splitting](https://web.dev/articles/reduce-javascript-payloads-with-code-splitting)
:::

## Available extensions

The **In manager?** column shows whether an extension appears on the *Unyson+ → Extensions*
page (where you activate and deactivate it yourself):

- **Yes** — listed on the Extensions page; toggle it on/off there. A few ship *off by
  default* (noted below) so lean sites don't load a runtime they don't use.
- **Auto** — *not* listed; it's foundational and is activated automatically (always on).
- **Dependency** — *not* listed; it's switched on automatically when an extension that
  relies on it is activated.

| Extension | What it does | In manager? |
| --- | --- | --- |
| **Page Builder** | Visual drag &amp; drop page building with shortcodes. → [docs](/page-builder) | Yes |
| **WordPress Shortcodes** | Insert Unyson+ shortcodes in any editor. → [docs](./wp-shortcodes/index.md) | Yes |
| **Live Page Editor** | Edit builder pages on the live front end. → [docs](./live-editor.md) | Yes |
| **Site Converter** | Import an AI-generated / captured website into WordPress. → [docs](./site-converter/index.md) | Yes |
| **Site Migration** | Move a whole site (DB, uploads, themes, plugins) to another install in resumable background slices. → [docs](./site-migration.md) | Yes |
| **[Template Library](./template-library/index.md)** | Ready-made starter pages (with their photos) and sections, installed in one click from the builder. | Yes |
| **Custom Fields** | ACF-style custom fields builder. → [docs](/data-modeling/custom-fields) | Yes |
| **Post Types &amp; Taxonomies** | Register CPTs and taxonomies from the admin. → [docs](/data-modeling/post-types) | Yes |
| **Portfolio** | A fully-featured portfolio module. → [docs](./portfolio/index.md) | Yes |
| **Sidebars** | Add multiple/dynamic sidebars per page. → [docs](./sidebars/index.md) | Yes |
| **Breadcrumbs** | Drop-in breadcrumb navigation. → [docs](./breadcrumbs/index.md) | Yes |
| **SEO** | Dynamic titles &amp; descriptions, sharing cards, structured data, XML sitemaps, Search Console reporting and sharing-card images. Has its own section: → [SEO documentation](/seo) | Yes |
| **Security** | Login throttling, two-factor sign-in, XML-RPC and header hardening, a custom login address, and Site Health checks — each measure off until you switch it on. → [docs](./security.md) | Yes — off by default |
| **Forms** | Drag &amp; drop contact form builder. → [docs](./forms/index.md) | Yes |
| **Short Links** | Branded short links on your own domain (301 / 302 / 307 / 308) with click reports, categories, import / export and an API with signed webhooks. → [docs](./short-links.md) | Yes — off by default |
| **Newsletter / Subscriber CRM** | Stores and manages people who sign up through the `[newsletter]` element — subscribers, lists, tags, segments, CSV import/export. Being renamed and grown into the [CRM](/crm). | Yes |
| **Mega Menu** | Multi-column dropdown mega menus. → [docs](./megamenu/index.md) | Yes |
| **Mailer** *(hidden)* | Global email settings + send service used by Forms / Newsletter. → [docs](./mailer.md) | Dependency |
| **Asset Optimizer** | Combine enqueued assets to cut HTTP requests. → [docs](./asset-optimizer/index.md) | Yes |
| **Snippets** | Save and embed reusable builder content. → [docs](./snippets.md) | Yes |
| **WooCommerce** | Storefront elements + theme integration. → [docs](/shortcodes/woocommerce-elements) | Yes |
| **POS Sync** *(in design)* | Keeps the store in step with sales rung up on a physical till — any POS, any cart. → [docs](./pos-sync/index.md) | Not yet released |
| **Visitor Insights** *(in development)* | Self-hosted, privacy-first visitor analytics — traffic, click / scroll / attention heatmaps, and reach for every builder section. → [docs](./visitor-insights/index.md) · [roadmap](./visitor-insights/roadmap.mdx) | Not yet released |
| **Animation Engine** | WebGL objects, scroll/hover/cursor/text motion and page-transition modules. → [docs](/animation-engine/) | Yes — off by default |
| **Animated Icons** | Adds an "Animated" tab to the icon picker (Lottie, Rive, animated SVG, GIF/APNG/WebP). | Yes — off by default |
| **Chat** | A floating multi-channel contact button (WhatsApp, Messenger, Telegram, SMS, Email…). | Yes — off by default |
| **AI Assistant** *(beta)* | Lets AI build and edit pages through safe, undoable actions; a builder chat panel, MCP setup and a Chat AI channel are on the roadmap. → [docs](./ai-assistant/index.md) | Yes — off by default |
| **Gutenberg Blocks** | Exposes Unyson+ elements as native, server-rendered Gutenberg blocks. → [docs](/blocks/intro) | Yes |
| **Elementor** | 64 Unyson+ elements as native Elementor widgets, edited in Elementor's side panel — including free replacements for Elementor Pro and WooCommerce widgets. → [docs](./elementor.md) | Yes |
| **Events** | A dedicated Events post type with categories, tags, start/end date &amp; time ranges and a map location. → [docs](./events.md) | Yes |
| **Feedback** | Star-rated visitor reviews on your posts (and any post type), built on native comments. → [docs](./feedback.md) | Yes |
| **Sliders** | Build image sliders as reusable items — bxSlider, Nivo Slider and Owl Carousel engines. → [docs](./sliders.md) | Yes |
| **Backups &amp; Demo Content** | Scheduled or on-demand full / content backups, one-click restore, and demo-content packaging (doubles as site migration). → [docs](./backups.md) | Yes |
| **Shortcodes** *(hidden)* | The shortcodes framework that powers the page builder. → [docs](./shortcodes/index.md) | Auto |
| **Blog** *(hidden)* | Relabels Posts as "Blog" across the admin and front end. → [docs](./blog.md) | Auto |
| **Update** *(hidden)* | GitHub-based auto-updates for the plugin, theme and extensions. → [docs](./updates.md) | Auto |
| **Builder** *(hidden)* | The base builder option type to build custom builders on. → [docs](./builder/index.md) | Dependency |

:::note[Theme Builder]
Divi-style global headers, bodies and footers (with conditional assignment) aren't a
separate toggle — they're part of the **Page Builder** + **Snippets** extensions.
→ [Theme Builder docs](./theme-builder/index.md)
:::

## Installing &amp; updating

Each extension lives in its own GitHub repository under the
[Unyson+ org](https://github.com/UnysonPlus) and updates straight from its default branch —
no releases required. When a new version is pushed, the **Updates** page in WordPress offers
it automatically.

## Developer note

Extensions live in `framework/extensions/`. See
[Creating Extensions](/category/creating-extensions) for how to build your own,
[Option types](/options/option-types) for how options and shortcodes are
built, and the per-area `AGENTS.md` files in the plugin source for recipes.
