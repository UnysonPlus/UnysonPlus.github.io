---
title: Asset Optimizer — functions
sidebar_label: Asset Optimizer
slug: /functions/asset-optimizer
description: Public PHP helper functions in the UnysonPlus Asset Optimizer subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Asset Optimizer — functions

**1 public function.** 1 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`fw_ao_asset_group`](#fw_ao_asset_group) | Which group a handle belongs to, as array( key, label ). |

---

### `fw_ao_asset_group` {#fw_ao_asset_group}
*🔌 pluggable*

```php
fw_ao_asset_group( $handle, $src )
```

Which group a handle belongs to, as array( key, label ).

A site can easily register 250+ stylesheets, and a flat list that long is
unusable - you cannot find a handle in it, and you cannot tell the framework's
own CSS from a third-party plugin's. Grouping is derived from the asset's PATH
(which is what actually identifies its owner), never from the handle name,
which plugins choose freely.

The group ORDER below is deliberate: it mirrors the combined file's cascade,
the same order prioritize_css_handles() puts the handles in - WordPress core,
then the framework, then shortcodes, then extensions, then the themes, with
the child theme last. Sorting the list alphabetically would read more tidily
and would destroy that signal, so we group without re-sorting, and handles
keep their cascade order inside each group.

| Parameter | Type | Description |
| --- | --- | --- |
| `$handle` | `string` | — |
| `$src` | `string` | — |

**Returns** `array` array( group_key, group_label )

<small>Source: `framework/extensions/asset-optimizer/settings-options.php:61`</small>

← Back to [Functions overview](./index.md)
