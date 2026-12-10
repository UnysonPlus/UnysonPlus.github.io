---
title: Custom Fields — hooks
sidebar_label: Custom Fields
slug: /hooks/custom-fields
description: Actions and filters exposed by the UnysonPlus Custom Fields subsystem.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Custom Fields — hooks

**1 hook** — 0 actions · 1 filters.

| Hook | Type | Summary |
| --- | --- | --- |
| [`fw_ext_custom_fields_rest_values`](#h-fw-ext-custom-fields-rest-values) | filter | Filters the `unysonplus_fields` values of a post as the REST API returns them (field name =&gt; stored value). The Headless extension uses it to turn image values into ready-to-use objects. |

---

### `fw_ext_custom_fields_rest_values` {#h-fw-ext-custom-fields-rest-values}
*🧪 filter*

Filters the `unysonplus_fields` values of a post as the REST API returns them (field name =&gt; stored value). The Headless extension uses it to turn image values into ready-to-use objects.

```php
add_filter( 'fw_ext_custom_fields_rest_values', $callback );
```
<small>Fired in: `framework/extensions/custom-fields/class-fw-extension-custom-fields.php:266`</small>

← Back to [Hooks overview](./index.md)
