---
title: Blog — hooks
sidebar_label: Blog
slug: /hooks/blog
description: Actions and filters exposed by the UnysonPlus Blog subsystem.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Blog — hooks

**2 hooks** — 0 actions · 2 filters.

| Hook | Type | Summary |
| --- | --- | --- |
| [`upw_blog_mode`](#h-upw-blog-mode) | filter | Filters the blog-visibility mode (on \| admin \| full_live \| off). |
| [`upw_blog_rename`](#h-upw-blog-rename) | filter | Filters whether "Posts" is relabelled to "Blog Posts". |

---

### `upw_blog_mode` {#h-upw-blog-mode}
*🧪 filter*

Filters the blog-visibility mode (on | admin | full_live | off).

```php
add_filter( 'upw_blog_mode', $callback );
```
<small>Fired in: `framework/extensions/blog/class-fw-extension-blog.php:85`</small>

### `upw_blog_rename` {#h-upw-blog-rename}
*🧪 filter*

Filters whether "Posts" is relabelled to "Blog Posts".

```php
add_filter( 'upw_blog_rename', $callback );
```
<small>Fired in: `framework/extensions/blog/class-fw-extension-blog.php:59`</small>

← Back to [Hooks overview](./index.md)
