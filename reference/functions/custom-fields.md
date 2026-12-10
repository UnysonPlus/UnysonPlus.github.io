---
title: Custom Fields — functions
sidebar_label: Custom Fields
slug: /functions/custom-fields
description: Public PHP helper functions in the UnysonPlus Custom Fields subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Custom Fields — functions

**8 public functions.** 2 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`fw_ext_custom_fields_ai_field`](#fw_ext_custom_fields_ai_field) | A field row in the stored shape from a friendly definition. |
| [`fw_ext_custom_fields_ai_groups_option`](#fw_ext_custom_fields_ai_groups_option) | — |
| [`fw_ext_custom_fields_ai_option`](#fw_ext_custom_fields_ai_option) | — |
| [`fw_ext_custom_fields_ai_private`](#fw_ext_custom_fields_ai_private) | Call one of the extension's private helpers (the editor's own definitions). |
| [`fw_ext_custom_fields_ai_register`](#fw_ext_custom_fields_ai_register) | — |
| [`fw_ext_custom_fields_ai_save_group`](#fw_ext_custom_fields_ai_save_group) | — |
| [`fw_ext_custom_fields_ai_set_values`](#fw_ext_custom_fields_ai_set_values) | — |
| [`fw_get_field`](#fw_get_field) | Read a custom field value saved by the Custom Fields extension. |

---

### `fw_ext_custom_fields_ai_field` {#fw_ext_custom_fields_ai_field}

```php
fw_ext_custom_fields_ai_field( array $f, array &$errors, $i )
```

A field row in the stored shape from a friendly definition.

| Parameter | Type | Description |
| --- | --- | --- |
| `$f` | `array` | &#123; label, name, type, choices?, settings?, description? &#125; |
| `$errors` | `array` | — |
| `$i` | `int` | — |

**Returns** `array`

<small>Source: `framework/extensions/custom-fields/includes/ai-abilities.php:54`</small>

### `fw_ext_custom_fields_ai_groups_option` {#fw_ext_custom_fields_ai_groups_option}

```php
fw_ext_custom_fields_ai_groups_option()
```

**Returns** `array` The Field Groups option (addable-popup) from the editor's schema.

<small>Source: `framework/extensions/custom-fields/includes/ai-abilities.php:41`</small>

### `fw_ext_custom_fields_ai_option` {#fw_ext_custom_fields_ai_option}

```php
fw_ext_custom_fields_ai_option()
```

**Returns** `string` The option backing this extension's settings.

<small>Source: `framework/extensions/custom-fields/includes/ai-abilities.php:21`</small>

### `fw_ext_custom_fields_ai_private` {#fw_ext_custom_fields_ai_private}

```php
fw_ext_custom_fields_ai_private( $method )
```

Call one of the extension's private helpers (the editor's own definitions).

| Parameter | Type | Description |
| --- | --- | --- |
| `$method` | `string` | — |

**Returns** `mixed`

<small>Source: `framework/extensions/custom-fields/includes/ai-abilities.php:31`</small>

### `fw_ext_custom_fields_ai_register` {#fw_ext_custom_fields_ai_register}
*🔌 pluggable*

```php
fw_ext_custom_fields_ai_register()
```

<small>Source: `framework/extensions/custom-fields/includes/ai-abilities.php:91`</small>

### `fw_ext_custom_fields_ai_save_group` {#fw_ext_custom_fields_ai_save_group}

```php
fw_ext_custom_fields_ai_save_group( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/custom-fields/includes/ai-abilities.php:163`</small>

### `fw_ext_custom_fields_ai_set_values` {#fw_ext_custom_fields_ai_set_values}

```php
fw_ext_custom_fields_ai_set_values( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/custom-fields/includes/ai-abilities.php:248`</small>

### `fw_get_field` {#fw_get_field}
*🔌 pluggable*

```php
fw_get_field( $name, $post_id = null, $default = null )
```

Read a custom field value saved by the Custom Fields extension.

Thin wrapper over fw_get_db_post_option(): the field's "name" is the post
meta / option id, so this resolves to whatever the field stored (string,
array, upload array, etc.).

| Parameter | Type | Description |
| --- | --- | --- |
| `$name` | `string` | The field name (its key). |
| `$post_id` | `int\|null` | Post id; defaults to the current post in the loop. |
| `$default` | `mixed` | Returned when nothing is stored. |

**Returns** `mixed`

<small>Source: `framework/extensions/custom-fields/helpers.php:19`</small>

← Back to [Functions overview](./index.md)
