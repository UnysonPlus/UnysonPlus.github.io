---
title: Snippets — functions
sidebar_label: Snippets
slug: /functions/snippets
description: Public PHP helper functions in the UnysonPlus Snippets subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Snippets — functions

**11 public functions.** 9 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`fw_ext_component_choices`](#fw_ext_component_choices) | Snippets offered by the Component element: id =&gt; title, components (with properties or variants) first. |
| [`fw_ext_component_context`](#fw_ext_component_context) | The values of the copy being rendered (a stack, so a component inside a component reads its own). |
| [`fw_ext_component_css`](#fw_ext_component_css) | The component's variant and switch CSS, once per page. A variant also applies while it is the copy's State. |
| [`fw_ext_component_def`](#fw_ext_component_def) | A snippet's component definition: array( 'props' =&gt; [ slug =&gt; &#123; name, label, type, default, default_image &#125; ], 'variants' =&gt; [ slug =&gt; &#123; name, css &#125; ] ). Empty lists when the snippet is not a component. |
| [`fw_ext_component_render`](#fw_ext_component_render) | — |
| [`fw_ext_component_slug`](#fw_ext_component_slug) | A property / variant name as a safe slug (letters, digits, dashes, underscores). |
| [`fw_ext_component_values`](#fw_ext_component_values) | One copy's property values, each falling back to the component's default. Returns slug =&gt; array( 'type', 'value' (string), 'image' (attachment array for images) ). |
| [`fw_ext_snippets_ai_register`](#fw_ext_snippets_ai_register) | — |
| [`fw_ext_snippets_editor_note`](#fw_ext_snippets_editor_note) | Explain an empty snippet render — in an editor only. |
| [`fw_ext_snippets_render`](#fw_ext_snippets_render) | Render a snippet's page-builder content by ID. |
| [`fw_ext_snippets_unwrap_auto_sections`](#fw_ext_snippets_unwrap_auto_sections) | Strip the [section auto_generated="true"]…[/section] wrappers that the page-builder's items-corrector inserts around root-level rows/columns/simple items when the snippet author didn't explicitly drop a Section item. |

---

### `fw_ext_component_choices` {#fw_ext_component_choices}
*🔌 pluggable*

```php
fw_ext_component_choices()
```

Snippets offered by the Component element: id =&gt; title, components (with properties or variants) first.

<small>Source: `framework/extensions/snippets/includes/components.php:310`</small>

### `fw_ext_component_context` {#fw_ext_component_context}
*🔌 pluggable*

```php
fw_ext_component_context( $push = null, $pop = false )
```

The values of the copy being rendered (a stack, so a component inside a component reads its own).

<small>Source: `framework/extensions/snippets/includes/components.php:109`</small>

### `fw_ext_component_css` {#fw_ext_component_css}
*🔌 pluggable*

```php
fw_ext_component_css( $snippet_id, $def )
```

The component's variant and switch CSS, once per page. A variant also applies while it is the copy's State.

<small>Source: `framework/extensions/snippets/includes/components.php:216`</small>

### `fw_ext_component_def` {#fw_ext_component_def}
*🔌 pluggable*

```php
fw_ext_component_def( $snippet_id )
```

A snippet's component definition: array( 'props' =&gt; [ slug =&gt; &#123; name, label, type, default, default_image &#125; ], 'variants' =&gt; [ slug =&gt; &#123; name, css &#125; ] ). Empty lists when the snippet is not a component.

<small>Source: `framework/extensions/snippets/includes/components.php:30`</small>

### `fw_ext_component_render` {#fw_ext_component_render}
*🔌 pluggable*

```php
fw_ext_component_render( $snippet_id, $variant, $input )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$snippet_id` | `int` | The component (snippet). |
| `$variant` | `string` | A variant slug, or ''. |
| `$input` | `array` | The copy's raw option values ( p_&lt;slug&gt; =&gt; value ). |

**Returns** `string` HTML

<small>Source: `framework/extensions/snippets/includes/components.php:150`</small>

### `fw_ext_component_slug` {#fw_ext_component_slug}
*🔌 pluggable*

```php
fw_ext_component_slug( $name )
```

A property / variant name as a safe slug (letters, digits, dashes, underscores).

<small>Source: `framework/extensions/snippets/includes/components.php:19`</small>

### `fw_ext_component_values` {#fw_ext_component_values}
*🔌 pluggable*

```php
fw_ext_component_values( $def, $input )
```

One copy's property values, each falling back to the component's default. Returns slug =&gt; array( 'type', 'value' (string), 'image' (attachment array for images) ).

<small>Source: `framework/extensions/snippets/includes/components.php:74`</small>

### `fw_ext_snippets_ai_register` {#fw_ext_snippets_ai_register}
*🔌 pluggable*

```php
fw_ext_snippets_ai_register()
```

<small>Source: `framework/extensions/snippets/includes/ai-abilities.php:23`</small>

### `fw_ext_snippets_editor_note` {#fw_ext_snippets_editor_note}
*🔌 pluggable*

```php
fw_ext_snippets_editor_note( $snippet_id )
```

Explain an empty snippet render — in an editor only.

fw_ext_snippets_render() returns '' for four different reasons: no snippet
chosen, the recursion guard, a post that no longer exists, and one that is
not published. On the front end that silence is right. In a Gutenberg block
every one of them becomes the same "Block rendered as empty", which reads as
a bug rather than as a thing to go and fix.

The unpublished case is the one worth naming: a snippet moved back to draft
disappears from every page that places it, with nothing anywhere saying why.

| Parameter | Type | Description |
| --- | --- | --- |
| `$snippet_id` | `int` | The chosen snippet, 0 when none is chosen. |

**Returns** `string` HTML, or '' outside an editor.

<small>Source: `framework/extensions/snippets/helpers.php:129`</small>

### `fw_ext_snippets_render` {#fw_ext_snippets_render}

```php
fw_ext_snippets_render( $snippet_id )
```

Render a snippet's page-builder content by ID.

Returns '' for invalid IDs, missing/non-published snippets, or re-entrant calls
(a snippet referencing itself directly or through a cycle).

| Parameter | Type | Description |
| --- | --- | --- |
| `$snippet_id` | `int` | — |

**Returns** `string`

<small>Source: `framework/extensions/snippets/helpers.php:14`</small>

### `fw_ext_snippets_unwrap_auto_sections` {#fw_ext_snippets_unwrap_auto_sections}

```php
fw_ext_snippets_unwrap_auto_sections( $shortcodes )
```

Strip the [section auto_generated="true"]…[/section] wrappers that the page-builder's items-corrector inserts around root-level rows/columns/simple items when the snippet author didn't explicitly drop a Section item.

Without this, embedding a snippet inside a page that already has its own
Section produces invalid nested &lt;section&gt;&lt;div class="container"&gt; markup.
Sections authored explicitly by the user have no auto_generated attribute
and are preserved.

| Parameter | Type | Description |
| --- | --- | --- |
| `$shortcodes` | `string` | — |

**Returns** `string`

<small>Source: `framework/extensions/snippets/helpers.php:92`</small>

← Back to [Functions overview](./index.md)
