---
title: Post Types — functions
sidebar_label: Post Types
slug: /functions/post-types
description: Public PHP helper functions in the UnysonPlus Post Types subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Post Types — functions

**4 public functions.** 1 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`fw_ext_post_types_ai_default`](#fw_ext_post_types_ai_default) | A default definition row from the blueprints' private builders (so it matches the admin exactly). |
| [`fw_ext_post_types_ai_option`](#fw_ext_post_types_ai_option) | — |
| [`fw_ext_post_types_ai_register`](#fw_ext_post_types_ai_register) | — |
| [`fw_ext_post_types_ai_slug`](#fw_ext_post_types_ai_slug) | — |

---

### `fw_ext_post_types_ai_default` {#fw_ext_post_types_ai_default}

```php
fw_ext_post_types_ai_default( $kind, array $args )
```

A default definition row from the blueprints' private builders (so it matches the admin exactly).

| Parameter | Type | Description |
| --- | --- | --- |
| `$kind` | `string` | pt \| tax |
| `$args` | `array` | — |

**Returns** `array`

<small>Source: `framework/extensions/post-types/includes/ai-abilities.php:33`</small>

### `fw_ext_post_types_ai_option` {#fw_ext_post_types_ai_option}

```php
fw_ext_post_types_ai_option()
```

**Returns** `string` The option backing this extension's settings (snapshotted for undo).

<small>Source: `framework/extensions/post-types/includes/ai-abilities.php:22`</small>

### `fw_ext_post_types_ai_register` {#fw_ext_post_types_ai_register}
*🔌 pluggable*

```php
fw_ext_post_types_ai_register()
```

<small>Source: `framework/extensions/post-types/includes/ai-abilities.php:56`</small>

### `fw_ext_post_types_ai_slug` {#fw_ext_post_types_ai_slug}

```php
fw_ext_post_types_ai_slug( $slug, $max )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$slug` | `string` | — |
| `$max` | `int` | — |

**Returns** `string\|WP_Error`

<small>Source: `framework/extensions/post-types/includes/ai-abilities.php:48`</small>

← Back to [Functions overview](./index.md)
