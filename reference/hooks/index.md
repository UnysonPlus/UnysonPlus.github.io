---
title: Hooks (Actions & Filters)
sidebar_label: Overview
slug: /hooks
description: Every action and filter the UnysonPlus framework exposes for extension and theme authors — 882 hooks, grouped by subsystem.
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Hooks — Actions & Filters

Every **action** (🎬) and **filter** (🧪) the framework exposes for extension and theme authors —
the real extensibility surface. **882 hooks** in total, grouped by subsystem.

- 🎬 **action** — `add_action( 'name', $cb )`; fires at a point in the flow (do something).
- 🧪 **filter** — `add_filter( 'name', $cb )`; passes a value through for you to modify (return it).

> Generated from the framework's `do_action` / `apply_filters` calls (framework-owned hooks only —
> WordPress-core hooks are excluded). See also the [Functions reference](../functions/index.md).

## Hooks by subsystem

| Subsystem | Hooks | Actions | Filters |
| --- | --- | --- | --- |
| [Other Extensions](./other-extensions.md) | 449 | 171 | 278 |
| [Shortcodes](./shortcodes.md) | 70 | 8 | 62 |
| [Core](./core.md) | 54 | 25 | 29 |
| [Forms](./forms.md) | 53 | 17 | 36 |
| [Core Includes](./core-includes.md) | 50 | 2 | 48 |
| [Core Helpers](./core-helpers.md) | 28 | 12 | 16 |
| [Asset Optimizer](./asset-optimizer.md) | 27 | 0 | 27 |
| [Page Builder](./page-builder.md) | 23 | 1 | 22 |
| [Animation Engine](./animation-engine.md) | 19 | 0 | 19 |
| [Option Types](./option-types.md) | 18 | 1 | 17 |
| [Site Converter](./site-converter.md) | 15 | 1 | 14 |
| [Breadcrumbs](./breadcrumbs.md) | 12 | 0 | 12 |
| [Portfolio](./portfolio.md) | 11 | 2 | 9 |
| [Mega Menu](./mega-menu.md) | 10 | 0 | 10 |
| [Post Types](./post-types.md) | 10 | 3 | 7 |
| [Builder (base)](./builder-base.md) | 7 | 5 | 2 |
| [Update](./update.md) | 5 | 0 | 5 |
| [Framework](./framework.md) | 4 | 2 | 2 |
| [Mailer](./mailer.md) | 4 | 0 | 4 |
| [Sidebars](./sidebars.md) | 4 | 0 | 4 |
| [Snippets](./snippets.md) | 3 | 0 | 3 |
| [Theme Settings (Components)](./theme-settings-components.md) | 3 | 1 | 2 |
| [Blog](./blog.md) | 2 | 0 | 2 |
| [Custom Fields](./custom-fields.md) | 1 | 0 | 1 |
