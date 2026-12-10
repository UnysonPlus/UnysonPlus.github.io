---
title: Page Builder — functions
sidebar_label: Page Builder
slug: /functions/page-builder
description: Public PHP helper functions in the UnysonPlus Page Builder subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Page Builder — functions

**6 public functions.** 2 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`fw_ext_page_builder_always_on_post_types`](#fw_ext_page_builder_always_on_post_types) | Post types the page builder is ALWAYS active for, regardless of the "Activate for" setting — because another extension force-adds builder support for them and they have no meaning without the builder (Snippets, and the theme-builder Header/Footer/Body presets). The settings screen shows these checkboxes pre-checked and disabled so the UI stops implying they are optional. Extensions that force support declare themselves through the `fw_ext_page_builder_always_on_post_types` filter. |
| [`fw_ext_page_builder_get_post_content`](#fw_ext_page_builder_get_post_content) | Returns the shortcodes generated from a post's page-builder JSON builder value. |
| [`fw_ext_page_builder_get_supported_post_types`](#fw_ext_page_builder_get_supported_post_types) | Returns all post types that can be integrated with the page builder |
| [`fw_ext_page_builder_is_builder_post`](#fw_ext_page_builder_is_builder_post) | Returns whether the given post was built with the page builder. |
| [`fw_pb_localize_blank_unique_ids`](#fw_pb_localize_blank_unique_ids) | For fw_pb_localize_cached(): blank every random id the `unique` option type made for this request (32 hex characters: any `unique_id`, and any such value inside `default_values`) and record its path. |
| [`fw_pb_localize_cached`](#fw_pb_localize_cached) | wp_localize_script() for large builder data, served as a cacheable file. |

---

### `fw_ext_page_builder_always_on_post_types` {#fw_ext_page_builder_always_on_post_types}

```php
fw_ext_page_builder_always_on_post_types()
```

Post types the page builder is ALWAYS active for, regardless of the "Activate for" setting — because another extension force-adds builder support for them and they have no meaning without the builder (Snippets, and the theme-builder Header/Footer/Body presets). The settings screen shows these checkboxes pre-checked and disabled so the UI stops implying they are optional. Extensions that force support declare themselves through the `fw_ext_page_builder_always_on_post_types` filter.

**Returns** `string[]` Post-type slugs.

<small>Source: `framework/extensions/shortcodes/extensions/page-builder/helpers.php:23`</small>

### `fw_ext_page_builder_get_post_content` {#fw_ext_page_builder_get_post_content}
*since 1.5.1*

```php
fw_ext_page_builder_get_post_content($post)
```

Returns the shortcodes generated from a post's page-builder JSON builder value.

| Parameter | Type | Description |
| --- | --- | --- |
| `$post` | `int\|WP_Post` | — |

**Returns** `string` Shortcodes generated from post meta json builder value

<small>Source: `framework/extensions/shortcodes/extensions/page-builder/helpers.php:64`</small>

### `fw_ext_page_builder_get_supported_post_types` {#fw_ext_page_builder_get_supported_post_types}

```php
fw_ext_page_builder_get_supported_post_types()
```

Returns all post types that can be integrated with the page builder

<small>Source: `framework/extensions/shortcodes/extensions/page-builder/helpers.php:33`</small>

### `fw_ext_page_builder_is_builder_post` {#fw_ext_page_builder_is_builder_post}

```php
fw_ext_page_builder_is_builder_post($post_id = '')
```

Returns whether the given post was built with the page builder.

<small>Source: `framework/extensions/shortcodes/extensions/page-builder/helpers.php:9`</small>

### `fw_pb_localize_blank_unique_ids` {#fw_pb_localize_blank_unique_ids}
*🔌 pluggable*

```php
fw_pb_localize_blank_unique_ids( $node, $path, &$paths )
```

For fw_pb_localize_cached(): blank every random id the `unique` option type made for this request (32 hex characters: any `unique_id`, and any such value inside `default_values`) and record its path.

<small>Source: `framework/extensions/shortcodes/extensions/page-builder/helpers.php:81`</small>

### `fw_pb_localize_cached` {#fw_pb_localize_cached}
*🔌 pluggable*

```php
fw_pb_localize_cached( $handle, $name, $data )
```

wp_localize_script() for large builder data, served as a cacheable file.

The page builder's item data (every element's option definitions, several
MB) used to be printed inline into every edit screen, so it was downloaded
again on each page open. This writes `var &lt;name&gt; = &lt;json&gt;;` once to
uploads/unysonplus/builder-data/&lt;name&gt;-&lt;hash&gt;.js and enqueues it as a
dependency of $handle: the browser and any CDN cache it, and the hash in
the name changes whenever the data does. The variable exists before the
handle's script runs, exactly as with wp_localize_script(), so readers are
unchanged. Falls back to wp_localize_script() if the file cannot be written.

| Parameter | Type | Description |
| --- | --- | --- |
| `$handle` | `string` | Registered script that reads the variable. |
| `$name` | `string` | Global JS variable name. |
| `$data` | `mixed` | — |

<small>Source: `framework/extensions/shortcodes/extensions/page-builder/helpers.php:118`</small>

← Back to [Functions overview](./index.md)
