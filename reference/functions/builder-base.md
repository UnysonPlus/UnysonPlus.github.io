---
title: Builder (base) — functions
sidebar_label: Builder (base)
slug: /functions/builder-base
description: Public PHP helper functions in the UnysonPlus Builder (base) subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Builder (base) — functions

**7 public functions.** 4 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`fw_ext_builder_get_item_width`](#fw_ext_builder_get_item_width) | Returns the builder's item-width definitions for a builder type, or a single width by id. |
| [`fw_ext_builder_get_item_widths_for_js`](#fw_ext_builder_get_item_widths_for_js) | Get builder item widths for using in js (wp_localize_script() or json_encode()) |
| [`fw_ext_builder_string_to_icon_html`](#fw_ext_builder_string_to_icon_html) | Renders an icon string as HTML, detecting an image URL, a font-icon class, or raw HTML. |
| [`fw_nested_builder_decode`](#fw_nested_builder_decode) | Normalize a value (array&#123;json&#125; or raw json string) → items array. |
| [`fw_nested_builder_panes`](#fw_nested_builder_panes) | Split the TOP-LEVEL items into panes for a repeater consumer (Tabs / Accordion). Each returned pane is array( 'title' =&gt; …, 'body' =&gt; &lt;html&gt; ). A top-level Pane contributes its title + its children; any other top-level item is wrapped as a single untitled pane so nothing is lost. |
| [`fw_nested_builder_render`](#fw_nested_builder_render) | Render a whole nested-builder value to HTML (stacked). |
| [`fw_nested_builder_render_items`](#fw_nested_builder_render_items) | Recursively render an items tree (box / text / pane / …) to HTML. |

---

### `fw_ext_builder_get_item_width` {#fw_ext_builder_get_item_width}

```php
fw_ext_builder_get_item_width($builder_type, $width_id = null, $default_value = null)
```

Returns the builder's item-width definitions for a builder type, or a single width by id.

<small>Source: `framework/extensions/builder/helpers.php:19`</small>

### `fw_ext_builder_get_item_widths_for_js` {#fw_ext_builder_get_item_widths_for_js}

```php
fw_ext_builder_get_item_widths_for_js($builder_type)
```

Get builder item widths for using in js (wp_localize_script() or json_encode())

| Parameter | Type | Description |
| --- | --- | --- |
| `$builder_type` | `string` | Builder option type (some builders can have different item widths) |

**Returns** `array`

<small>Source: `framework/extensions/builder/helpers.php:50`</small>

### `fw_ext_builder_string_to_icon_html` {#fw_ext_builder_string_to_icon_html}

```php
fw_ext_builder_string_to_icon_html($icon)
```

Renders an icon string as HTML, detecting an image URL, a font-icon class, or raw HTML.

| Parameter | Type | Description |
| --- | --- | --- |
| `$icon` | `string` | A string that is meant to be an icon (an image, a font icon class, or something else) |

**Returns** `string`

<small>Source: `framework/extensions/builder/helpers.php:68`</small>

### `fw_nested_builder_decode` {#fw_nested_builder_decode}
*🔌 pluggable*

```php
fw_nested_builder_decode( $value )
```

Normalize a value (array&#123;json&#125; or raw json string) → items array.

<small>Source: `framework/extensions/builder/includes/option-types/nested-builder/render.php:70`</small>

### `fw_nested_builder_panes` {#fw_nested_builder_panes}
*🔌 pluggable*

```php
fw_nested_builder_panes( $value )
```

Split the TOP-LEVEL items into panes for a repeater consumer (Tabs / Accordion). Each returned pane is array( 'title' =&gt; …, 'body' =&gt; &lt;html&gt; ). A top-level Pane contributes its title + its children; any other top-level item is wrapped as a single untitled pane so nothing is lost.

**Returns** `array[]` list of &#123; title, body &#125;

<small>Source: `framework/extensions/builder/includes/option-types/nested-builder/render.php:98`</small>

### `fw_nested_builder_render` {#fw_nested_builder_render}
*🔌 pluggable*

```php
fw_nested_builder_render( $value )
```

Render a whole nested-builder value to HTML (stacked).

<small>Source: `framework/extensions/builder/includes/option-types/nested-builder/render.php:84`</small>

### `fw_nested_builder_render_items` {#fw_nested_builder_render_items}
*🔌 pluggable*

```php
fw_nested_builder_render_items( $items )
```

Recursively render an items tree (box / text / pane / …) to HTML.

<small>Source: `framework/extensions/builder/includes/option-types/nested-builder/render.php:15`</small>

← Back to [Functions overview](./index.md)
