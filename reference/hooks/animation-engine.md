---
title: Animation Engine — hooks
sidebar_label: Animation Engine
slug: /hooks/animation-engine
description: Actions and filters exposed by the UnysonPlus Animation Engine subsystem.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Animation Engine — hooks

**19 hooks** — 0 actions · 19 filters.

| Hook | Type | Summary |
| --- | --- | --- |
| [`fw_gallery_3d_choreo_formations`](#h-fw-gallery-3d-choreo-formations) | filter | — |
| [`fw_model_allow_uploads`](#h-fw-model-allow-uploads) | filter | Filters whether 3D model (GLB/GLTF) MIME types are added to WordPress's allowed upload types; default true. |
| [`fw_rive_allow_uploads`](#h-fw-rive-allow-uploads) | filter | — |
| [`fw_shortcode_model_viewer_src`](#h-fw-shortcode-model-viewer-src) | filter | Filters the URL of the vendored &lt;model-viewer&gt; UMD bundle, letting a site swap in a CDN or different version. |
| [`fw_shortcode_rive_src`](#h-fw-shortcode-rive-src) | filter | Filters the URL of the vendored Rive canvas runtime script. |
| [`fw_shortcode_rive_wasm`](#h-fw-shortcode-rive-wasm) | filter | Filters the URL of the vendored Rive WASM binary the runtime loads. |
| [`fw_shortcode_webgl_three_src`](#h-fw-shortcode-webgl-three-src) | filter | Filters the URL of the vendored Three.js library script for the WebGL Object shortcode, letting a site swap in a CDN. |
| [`fw_studio_scene_asset_base`](#h-fw-studio-scene-asset-base) | filter | Filters the folder the player loads its companion files from (scene-3d.js, scene-lottie.js, scene-paint.js; with a trailing slash). |
| [`fw_studio_scene_player_src`](#h-fw-studio-scene-player-src) | filter | Filters the URL of the bundled scene player script. |
| [`fw_studio_scene_studio_url`](#h-fw-studio-scene-studio-url) | filter | Filters Kinetic Scenes address used by "Open in Kinetic Scenes". |
| [`sc_build_wrapper_attr`](#h-sc-build-wrapper-attr) | filter | Filters the assembled HTML attribute array for a shortcode wrapper element before it is rendered. |
| [`upw_anim_engine_module_tabs`](#h-upw-anim-engine-module-tabs) | filter | Filters the per-module tabs added to the Animation Engine Theme Settings section. |
| [`upw_bg_max_layers`](#h-upw-bg-max-layers) | filter | — |
| [`upw_frame_zip_limits`](#h-upw-frame-zip-limits) | filter | — |
| [`upw_gallery_3d_design_assets`](#h-upw-gallery-3d-design-assets) | filter | — |
| [`upw_gallery_3d_design_groups`](#h-upw-gallery-3d-design-groups) | filter | Register a custom Motion Gallery design in the picker from a child theme (the JS half is window.upwGallery3d.registerDesign). Add a group, or a design to an existing group's 'designs': a design value is a label string (tile art derived from the key), OR an array array( 'label' =&gt; '...', 'tile' =&gt; '&lt;image url&gt;' ) to supply the picker tile. A key added here must also be allowed to render — see the 'upw_gallery_3d_render_designs' filter in view.php — and have its JS driver registered. Part of the gap → fallback loop (a child-theme design for a motion the built-in library doesn't cover yet). |
| [`upw_gallery_3d_render_designs`](#h-upw-gallery-3d-render-designs) | filter | Allow a child-theme-registered design key to render instead of falling back to carousel_ring. Pair with 'upw_gallery_3d_design_groups' (picker) + window.upwGallery3d.registerDesign (driver). |
| [`upw_painted_engine_src`](#h-upw-painted-engine-src) | filter | Filters the URL of the paint engine (p5.brush) the Painted effect loads. |
| [`upw_pt_page_has_shared`](#h-upw-pt-page-has-shared) | filter | — |

---

### `fw_gallery_3d_choreo_formations` {#h-fw-gallery-3d-choreo-formations}
*🧪 filter · 2 call sites*

```php
add_filter( 'fw_gallery_3d_choreo_formations', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/gallery-3d/options.php:2408`</small>

### `fw_model_allow_uploads` {#h-fw-model-allow-uploads}
*🧪 filter · 3 call sites*

Filters whether 3D model (GLB/GLTF) MIME types are added to WordPress's allowed upload types; default true.

```php
add_filter( 'fw_model_allow_uploads', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/includes/glb-upload.php:61`</small>

### `fw_rive_allow_uploads` {#h-fw-rive-allow-uploads}
*🧪 filter*

```php
add_filter( 'fw_rive_allow_uploads', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/includes/riv-upload.php:30`</small>

### `fw_shortcode_model_viewer_src` {#h-fw-shortcode-model-viewer-src}
*🧪 filter*

Filters the URL of the vendored &lt;model-viewer&gt; UMD bundle, letting a site swap in a CDN or different version.

```php
add_filter( 'fw_shortcode_model_viewer_src', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/model-viewer/static.php:24`</small>

### `fw_shortcode_rive_src` {#h-fw-shortcode-rive-src}
*🧪 filter*

Filters the URL of the vendored Rive canvas runtime script.

```php
add_filter( 'fw_shortcode_rive_src', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/rive/static.php:20`</small>

### `fw_shortcode_rive_wasm` {#h-fw-shortcode-rive-wasm}
*🧪 filter*

Filters the URL of the vendored Rive WASM binary the runtime loads.

```php
add_filter( 'fw_shortcode_rive_wasm', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/rive/static.php:22`</small>

### `fw_shortcode_webgl_three_src` {#h-fw-shortcode-webgl-three-src}
*🧪 filter · 3 call sites*

Filters the URL of the vendored Three.js library script for the WebGL Object shortcode, letting a site swap in a CDN.

```php
add_filter( 'fw_shortcode_webgl_three_src', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/includes/option-types/gallery-3d-preview/class-fw-option-type-gallery-3d-preview.php:56`</small>

### `fw_studio_scene_asset_base` {#h-fw-studio-scene-asset-base}
*🧪 filter*

Filters the folder the player loads its companion files from (scene-3d.js, scene-lottie.js, scene-paint.js; with a trailing slash).

```php
add_filter( 'fw_studio_scene_asset_base', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/studio-scene/static.php:22`</small>

### `fw_studio_scene_player_src` {#h-fw-studio-scene-player-src}
*🧪 filter*

Filters the URL of the bundled scene player script.

```php
add_filter( 'fw_studio_scene_player_src', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/studio-scene/static.php:16`</small>

### `fw_studio_scene_studio_url` {#h-fw-studio-scene-studio-url}
*🧪 filter*

Filters Kinetic Scenes address used by "Open in Kinetic Scenes".

```php
add_filter( 'fw_studio_scene_studio_url', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/studio-scene/class-fw-shortcode-studio-scene.php:25`</small>

### `sc_build_wrapper_attr` {#h-sc-build-wrapper-attr}
*🧪 filter · 2 call sites*

Filters the assembled HTML attribute array for a shortcode wrapper element before it is rendered.

```php
add_filter( 'sc_build_wrapper_attr', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/parallax-scene/views/view.php:42`</small>

### `upw_anim_engine_module_tabs` {#h-upw-anim-engine-module-tabs}
*🧪 filter*

Filters the per-module tabs added to the Animation Engine Theme Settings section.

```php
add_filter( 'upw_anim_engine_module_tabs', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/includes/theme-settings.php:88`</small>

### `upw_bg_max_layers` {#h-upw-bg-max-layers}
*🧪 filter*

```php
add_filter( 'upw_bg_max_layers', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-settings.php:50`</small>

### `upw_frame_zip_limits` {#h-upw-frame-zip-limits}
*🧪 filter*

```php
add_filter( 'upw_frame_zip_limits', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/includes/frame-zip.php:28`</small>

### `upw_gallery_3d_design_assets` {#h-upw-gallery-3d-design-assets}
*🧪 filter*

```php
add_filter( 'upw_gallery_3d_design_assets', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/gallery-3d/static.php:54`</small>

### `upw_gallery_3d_design_groups` {#h-upw-gallery-3d-design-groups}
*🧪 filter*

Register a custom Motion Gallery design in the picker from a child theme (the JS half is window.upwGallery3d.registerDesign). Add a group, or a design to an existing group's 'designs': a design value is a label string (tile art derived from the key), OR an array array( 'label' =&gt; '...', 'tile' =&gt; '&lt;image url&gt;' ) to supply the picker tile. A key added here must also be allowed to render — see the 'upw_gallery_3d_render_designs' filter in view.php — and have its JS driver registered. Part of the gap → fallback loop (a child-theme design for a motion the built-in library doesn't cover yet).

```php
add_filter( 'upw_gallery_3d_design_groups', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/shortcodes/gallery-3d/options.php:184`</small>

### `upw_gallery_3d_render_designs` {#h-upw-gallery-3d-render-designs}
*🧪 filter · 2 call sites*

Allow a child-theme-registered design key to render instead of falling back to carousel_ring. Pair with 'upw_gallery_3d_design_groups' (picker) + window.upwGallery3d.registerDesign (driver).

```php
add_filter( 'upw_gallery_3d_render_designs', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/includes/ai-abilities.php:62`</small>

### `upw_painted_engine_src` {#h-upw-painted-engine-src}
*🧪 filter*

Filters the URL of the paint engine (p5.brush) the Painted effect loads.

```php
add_filter( 'upw_painted_engine_src', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/modules/painted/includes/painted-render.php:108`</small>

### `upw_pt_page_has_shared` {#h-upw-pt-page-has-shared}
*🧪 filter*

```php
add_filter( 'upw_pt_page_has_shared', $callback );
```
<small>Fired in: `framework/extensions/animation-engine/modules/page-transitions/includes/shared-elements.php:52`</small>

← Back to [Hooks overview](./index.md)
