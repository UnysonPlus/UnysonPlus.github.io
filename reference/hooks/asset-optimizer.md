---
title: Asset Optimizer — hooks
sidebar_label: Asset Optimizer
slug: /hooks/asset-optimizer
description: Actions and filters exposed by the UnysonPlus Asset Optimizer subsystem.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Asset Optimizer — hooks

**27 hooks** — 0 actions · 27 filters.

| Hook | Type | Summary |
| --- | --- | --- |
| [`fw_ao_critical_css_elements`](#h-fw-ao-critical-css-elements) | filter | How many elements of &lt;body&gt; count as "the first screen". |
| [`fw_ao_editor_query_vars`](#h-fw-ao-editor-query-vars) | filter | Query vars that mark a front-end editing context. Any extension that renders an editor through the theme should add its own here. |
| [`fw_ao_hoist_styles_skip`](#h-fw-ao-hoist-styles-skip) | filter | Ids that must stay where they were printed. |
| [`fw_ao_inline_small_css_budget`](#h-fw-ao-inline-small-css-budget) | filter | Total bytes this pass may move into one page. |
| [`fw_ao_inline_small_css_max_bytes`](#h-fw-ao-inline-small-css-max-bytes) | filter | Largest single stylesheet to inline, in bytes. |
| [`fw_ao_skip_request`](#h-fw-ao-skip-request) | filter | Skip ALL asset optimization (combining and purging) for this request. |
| [`fw_ao_static_cache_extensions`](#h-fw-ao-static-cache-extensions) | filter | File extensions given a long cache lifetime. |
| [`fw_ao_static_cache_max_age`](#h-fw-ao-static-cache-max-age) | filter | Cache lifetime in seconds for the rule above (default one year). |
| [`fw_ao_subsizes_per_request`](#h-fw-ao-subsizes-per-request) | filter | How many attachments may be repaired in one request. |
| [`fw:ext:asset-optimizer:avif_budget_seconds`](#h-fw-ext-asset-optimizer-avif-budget-seconds) | filter | Filters how many seconds one AVIF background run may spend encoding. |
| [`fw:ext:asset-optimizer:avif_quality`](#h-fw-ext-asset-optimizer-avif-quality) | filter | Filters the AVIF encoder quality (1-100). |
| [`fw:ext:asset-optimizer:css_exclude_handles`](#h-fw-ext-asset-optimizer-css-exclude-handles) | filter | Filters the list of CSS handles force-excluded from combining, a developer escape hatch given the known handle map. |
| [`fw:ext:asset-optimizer:css_inline_max_bytes`](#h-fw-ext-asset-optimizer-css-inline-max-bytes) | filter | — |
| [`fw:ext:asset-optimizer:js_exclude_handles`](#h-fw-ext-asset-optimizer-js-exclude-handles) | filter | Filters the list of JS handles that must never be folded into the combined bundle. |
| [`fw:ext:asset-optimizer:js_no_defer_handles`](#h-fw-ext-asset-optimizer-js-no-defer-handles) | filter | Filters the handles that must never be marked `defer`. |
| [`fw:ext:asset-optimizer:preset_css_handles`](#h-fw-ext-asset-optimizer-preset-css-handles) | filter | Filters the handles treated as UnysonPlus design-preset stylesheets in the cascade (default the presets handle). |
| [`fw:ext:asset-optimizer:protected_classes`](#h-fw-ext-asset-optimizer-protected-classes) | filter | Class names (or prefixes) whose rules must never be purged - the ergonomic form of the safelist, for code that KNOWS what it generates. |
| [`fw:ext:asset-optimizer:prune_keyframes`](#h-fw-ext-asset-optimizer-prune-keyframes) | filter | Filters whether unused `@keyframes` blocks are dropped during a purge. |
| [`fw:ext:asset-optimizer:purge_safelist`](#h-fw-ext-asset-optimizer-purge-safelist) | filter | Filter the purge safelist. |
| [`fw:ext:asset-optimizer:purgeable_inline_style_ids`](#h-fw-ext-asset-optimizer-purgeable-inline-style-ids) | filter | — |
| [`fw:ext:asset-optimizer:settings-options:after`](#h-fw-ext-asset-optimizer-settings-options-after) | filter | Filters options appended after the asset-optimizer settings tabs so extensions can add their own settings fields. |
| [`fw:ext:asset-optimizer:settings-options:before`](#h-fw-ext-asset-optimizer-settings-options-before) | filter | Filters options inserted before the asset-optimizer settings tabs so extensions can prepend their own settings fields. |
| [`fw:ext:asset-optimizer:speculation_sensitive_paths`](#h-fw-ext-asset-optimizer-speculation-sensitive-paths) | filter | Filters the paths this extension excludes from speculative loading. |
| [`fw:ext:asset-optimizer:warm_images_concurrency`](#h-fw-ext-asset-optimizer-warm-images-concurrency) | filter | How many images to warm at once. |
| [`fw:ext:asset-optimizer:warm_images_delay`](#h-fw-ext-asset-optimizer-warm-images-delay) | filter | How long to wait before warming when the page's `load` event is slow to arrive. |
| [`fw:ext:asset-optimizer:warm_images_max`](#h-fw-ext-asset-optimizer-warm-images-max) | filter | How many below-the-fold images to warm, at most. |
| [`fw:ext:asset-optimizer:webp_quality`](#h-fw-ext-asset-optimizer-webp-quality) | filter | Filters the WebP encoder quality (1-100). |

---

### `fw_ao_critical_css_elements` {#h-fw-ao-critical-css-elements}
*🧪 filter*

How many elements of &lt;body&gt; count as "the first screen".

```php
add_filter( 'fw_ao_critical_css_elements', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:1341`</small>

### `fw_ao_editor_query_vars` {#h-fw-ao-editor-query-vars}
*🧪 filter*

Query vars that mark a front-end editing context. Any extension that renders an editor through the theme should add its own here.

```php
add_filter( 'fw_ao_editor_query_vars', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:2818`</small>

### `fw_ao_hoist_styles_skip` {#h-fw-ao-hoist-styles-skip}
*🧪 filter*

Ids that must stay where they were printed.

```php
add_filter( 'fw_ao_hoist_styles_skip', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:1469`</small>

### `fw_ao_inline_small_css_budget` {#h-fw-ao-inline-small-css-budget}
*🧪 filter*

Total bytes this pass may move into one page.

```php
add_filter( 'fw_ao_inline_small_css_budget', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:1176`</small>

### `fw_ao_inline_small_css_max_bytes` {#h-fw-ao-inline-small-css-max-bytes}
*🧪 filter*

Largest single stylesheet to inline, in bytes.

```php
add_filter( 'fw_ao_inline_small_css_max_bytes', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:1174`</small>

### `fw_ao_skip_request` {#h-fw-ao-skip-request}
*🧪 filter*

Skip ALL asset optimization (combining and purging) for this request.

```php
add_filter( 'fw_ao_skip_request', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:2834`</small>

### `fw_ao_static_cache_extensions` {#h-fw-ao-static-cache-extensions}
*🧪 filter*

File extensions given a long cache lifetime.

```php
add_filter( 'fw_ao_static_cache_extensions', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:1869`</small>

### `fw_ao_static_cache_max_age` {#h-fw-ao-static-cache-max-age}
*🧪 filter*

Cache lifetime in seconds for the rule above (default one year).

```php
add_filter( 'fw_ao_static_cache_max_age', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:1881`</small>

### `fw_ao_subsizes_per_request` {#h-fw-ao-subsizes-per-request}
*🧪 filter*

How many attachments may be repaired in one request.

```php
add_filter( 'fw_ao_subsizes_per_request', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/includes/class-fw-ao-subsizes.php:78`</small>

### `fw:ext:asset-optimizer:avif_budget_seconds` {#h-fw-ext-asset-optimizer-avif-budget-seconds}
*🧪 filter*

Filters how many seconds one AVIF background run may spend encoding.

```php
add_filter( 'fw:ext:asset-optimizer:avif_budget_seconds', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/includes/class-fw-ao-avif.php:329`</small>

### `fw:ext:asset-optimizer:avif_quality` {#h-fw-ext-asset-optimizer-avif-quality}
*🧪 filter*

Filters the AVIF encoder quality (1-100).

```php
add_filter( 'fw:ext:asset-optimizer:avif_quality', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/includes/class-fw-ao-avif.php:232`</small>

### `fw:ext:asset-optimizer:css_exclude_handles` {#h-fw-ext-asset-optimizer-css-exclude-handles}
*🧪 filter*

Filters the list of CSS handles force-excluded from combining, a developer escape hatch given the known handle map.

```php
add_filter( 'fw:ext:asset-optimizer:css_exclude_handles', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:3560`</small>

### `fw:ext:asset-optimizer:css_inline_max_bytes` {#h-fw-ext-asset-optimizer-css-inline-max-bytes}
*🧪 filter · 2 call sites*

```php
add_filter( 'fw:ext:asset-optimizer:css_inline_max_bytes', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:1664`</small>

### `fw:ext:asset-optimizer:js_exclude_handles` {#h-fw-ext-asset-optimizer-js-exclude-handles}
*🧪 filter*

Filters the list of JS handles that must never be folded into the combined bundle.

```php
add_filter( 'fw:ext:asset-optimizer:js_exclude_handles', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:3816`</small>

### `fw:ext:asset-optimizer:js_no_defer_handles` {#h-fw-ext-asset-optimizer-js-no-defer-handles}
*🧪 filter*

Filters the handles that must never be marked `defer`.

```php
add_filter( 'fw:ext:asset-optimizer:js_no_defer_handles', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:3952`</small>

### `fw:ext:asset-optimizer:preset_css_handles` {#h-fw-ext-asset-optimizer-preset-css-handles}
*🧪 filter*

Filters the handles treated as UnysonPlus design-preset stylesheets in the cascade (default the presets handle).

```php
add_filter( 'fw:ext:asset-optimizer:preset_css_handles', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:3201`</small>

### `fw:ext:asset-optimizer:protected_classes` {#h-fw-ext-asset-optimizer-protected-classes}
*🧪 filter*

Class names (or prefixes) whose rules must never be purged - the ergonomic form of the safelist, for code that KNOWS what it generates.

```php
add_filter( 'fw:ext:asset-optimizer:protected_classes', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:923`</small>

### `fw:ext:asset-optimizer:prune_keyframes` {#h-fw-ext-asset-optimizer-prune-keyframes}
*🧪 filter*

Filters whether unused `@keyframes` blocks are dropped during a purge.

```php
add_filter( 'fw:ext:asset-optimizer:prune_keyframes', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/includes/class-fw-ao-purger.php:268`</small>

### `fw:ext:asset-optimizer:purge_safelist` {#h-fw-ext-asset-optimizer-purge-safelist}
*🧪 filter*

Filter the purge safelist.

```php
add_filter( 'fw:ext:asset-optimizer:purge_safelist', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:939`</small>

### `fw:ext:asset-optimizer:purgeable_inline_style_ids` {#h-fw-ext-asset-optimizer-purgeable-inline-style-ids}
*🧪 filter*

```php
add_filter( 'fw:ext:asset-optimizer:purgeable_inline_style_ids', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:1926`</small>

### `fw:ext:asset-optimizer:settings-options:after` {#h-fw-ext-asset-optimizer-settings-options-after}
*🧪 filter*

Filters options appended after the asset-optimizer settings tabs so extensions can add their own settings fields.

```php
add_filter( 'fw:ext:asset-optimizer:settings-options:after', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/settings-options.php:505`</small>

### `fw:ext:asset-optimizer:settings-options:before` {#h-fw-ext-asset-optimizer-settings-options-before}
*🧪 filter*

Filters options inserted before the asset-optimizer settings tabs so extensions can prepend their own settings fields.

```php
add_filter( 'fw:ext:asset-optimizer:settings-options:before', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/settings-options.php:207`</small>

### `fw:ext:asset-optimizer:speculation_sensitive_paths` {#h-fw-ext-asset-optimizer-speculation-sensitive-paths}
*🧪 filter*

Filters the paths this extension excludes from speculative loading.

```php
add_filter( 'fw:ext:asset-optimizer:speculation_sensitive_paths', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/includes/class-fw-ao-speculation.php:186`</small>

### `fw:ext:asset-optimizer:warm_images_concurrency` {#h-fw-ext-asset-optimizer-warm-images-concurrency}
*🧪 filter*

How many images to warm at once.

```php
add_filter( 'fw:ext:asset-optimizer:warm_images_concurrency', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:2722`</small>

### `fw:ext:asset-optimizer:warm_images_delay` {#h-fw-ext-asset-optimizer-warm-images-delay}
*🧪 filter*

How long to wait before warming when the page's `load` event is slow to arrive.

```php
add_filter( 'fw:ext:asset-optimizer:warm_images_delay', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:2709`</small>

### `fw:ext:asset-optimizer:warm_images_max` {#h-fw-ext-asset-optimizer-warm-images-max}
*🧪 filter*

How many below-the-fold images to warm, at most.

```php
add_filter( 'fw:ext:asset-optimizer:warm_images_max', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/class-fw-extension-asset-optimizer.php:2655`</small>

### `fw:ext:asset-optimizer:webp_quality` {#h-fw-ext-asset-optimizer-webp-quality}
*🧪 filter*

Filters the WebP encoder quality (1-100).

```php
add_filter( 'fw:ext:asset-optimizer:webp_quality', $callback );
```
<small>Fired in: `framework/extensions/asset-optimizer/includes/class-fw-ao-webp.php:133`</small>

← Back to [Hooks overview](./index.md)
