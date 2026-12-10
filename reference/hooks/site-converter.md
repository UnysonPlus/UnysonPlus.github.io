---
title: Site Converter — hooks
sidebar_label: Site Converter
slug: /hooks/site-converter
description: Actions and filters exposed by the UnysonPlus Site Converter subsystem.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Site Converter — hooks

**15 hooks** — 1 actions · 14 filters.

| Hook | Type | Summary |
| --- | --- | --- |
| [`fw_sc_ai_structure`](#h-fw-sc-ai-structure) | filter | — |
| [`fw_sc_capture_service_url`](#h-fw-sc-capture-service-url) | filter | — |
| [`fw_sc_converted_site_title`](#h-fw-sc-converted-site-title) | filter | — |
| [`fw_sc_include_inspector`](#h-fw-sc-include-inspector) | filter | — |
| [`fw_sc_landing_mode`](#h-fw-sc-landing-mode) | filter | — |
| [`fw_sc_media_image_sizes`](#h-fw-sc-media-image-sizes) | filter | — |
| [`fw_sc_video_crf`](#h-fw-sc-video-crf) | filter | — |
| [`fw_sc_video_normalize`](#h-fw-sc-video-normalize) | filter | — |
| [`fw_sc_video_safe_codecs`](#h-fw-sc-video-safe-codecs) | filter | — |
| [`fw_site_converter_block_nodes`](#h-fw-site-converter-block-nodes) | filter | CLAIM A BLOCK and supply its builder nodes yourself, bypassing the built-in mapping below. |
| [`fw_site_converter_recognizers`](#h-fw-site-converter-recognizers) | action | Register recognizers here. Firing AFTER the built-ins means a subscriber can inspect, replace or remove one by id, and cannot accidentally suppress the whole set by registering too early. |
| [`fw_site_converter_sandbox_dir`](#h-fw-site-converter-sandbox-dir) | filter | Relocate the sandbox (a multisite that wants one per site, a read-only deployment, a test). |
| [`fw_site_converter_sources`](#h-fw-site-converter-sources) | filter | Filters the Site Converter's source adapters, letting other extensions register support for new site builders/exports. |
| [`fw_site_converter_targets`](#h-fw-site-converter-targets) | filter | — |
| [`fw_site_converter_theme_settings`](#h-fw-site-converter-theme-settings) | filter | The Theme Settings values a conversion is about to write — the last point at which they can be corrected without editing the converter. |

---

### `fw_sc_ai_structure` {#h-fw-sc-ai-structure}
*🧪 filter*

```php
add_filter( 'fw_sc_ai_structure', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-bundle.php:1271`</small>

### `fw_sc_capture_service_url` {#h-fw-sc-capture-service-url}
*🧪 filter*

```php
add_filter( 'fw_sc_capture_service_url', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-landing.php:37`</small>

### `fw_sc_converted_site_title` {#h-fw-sc-converted-site-title}
*🧪 filter*

```php
add_filter( 'fw_sc_converted_site_title', $callback );
```
<small>Fired in: `framework/extensions/site-converter/class-fw-extension-site-converter.php:724`</small>

### `fw_sc_include_inspector` {#h-fw-sc-include-inspector}
*🧪 filter · 3 call sites*

```php
add_filter( 'fw_sc_include_inspector', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-theme-generator.php:1810`</small>

### `fw_sc_landing_mode` {#h-fw-sc-landing-mode}
*🧪 filter*

```php
add_filter( 'fw_sc_landing_mode', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-landing.php:87`</small>

### `fw_sc_media_image_sizes` {#h-fw-sc-media-image-sizes}
*🧪 filter*

```php
add_filter( 'fw_sc_media_image_sizes', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-media.php:89`</small>

### `fw_sc_video_crf` {#h-fw-sc-video-crf}
*🧪 filter · 2 call sites*

```php
add_filter( 'fw_sc_video_crf', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-media.php:198`</small>

### `fw_sc_video_normalize` {#h-fw-sc-video-normalize}
*🧪 filter · 2 call sites*

```php
add_filter( 'fw_sc_video_normalize', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-media.php:182`</small>

### `fw_sc_video_safe_codecs` {#h-fw-sc-video-safe-codecs}
*🧪 filter*

```php
add_filter( 'fw_sc_video_safe_codecs', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-media.php:123`</small>

### `fw_site_converter_block_nodes` {#h-fw-site-converter-block-nodes}
*🧪 filter*

CLAIM A BLOCK and supply its builder nodes yourself, bypassing the built-in mapping below.

```php
add_filter( 'fw_site_converter_block_nodes', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-mapper.php:14952`</small>

### `fw_site_converter_recognizers` {#h-fw-site-converter-recognizers}
*🎬 action*

Register recognizers here. Firing AFTER the built-ins means a subscriber can inspect, replace or remove one by id, and cannot accidentally suppress the whole set by registering too early.

```php
add_action( 'fw_site_converter_recognizers', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-stitch.php:18716`</small>

### `fw_site_converter_sandbox_dir` {#h-fw-site-converter-sandbox-dir}
*🧪 filter*

Relocate the sandbox (a multisite that wants one per site, a read-only deployment, a test).

```php
add_filter( 'fw_site_converter_sandbox_dir', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-sandbox.php:67`</small>

### `fw_site_converter_sources` {#h-fw-site-converter-sources}
*🧪 filter*

Filters the Site Converter's source adapters, letting other extensions register support for new site builders/exports.

```php
add_filter( 'fw_site_converter_sources', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-sources.php:49`</small>

### `fw_site_converter_targets` {#h-fw-site-converter-targets}
*🧪 filter*

```php
add_filter( 'fw_site_converter_targets', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/targets/class-fw-sc-target.php:184`</small>

### `fw_site_converter_theme_settings` {#h-fw-site-converter-theme-settings}
*🧪 filter*

The Theme Settings values a conversion is about to write — the last point at which they can be corrected without editing the converter.

```php
add_filter( 'fw_site_converter_theme_settings', $callback );
```
<small>Fired in: `framework/extensions/site-converter/includes/class-fw-site-converter-theme-settings.php:211`</small>

← Back to [Hooks overview](./index.md)
