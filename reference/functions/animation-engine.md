---
title: Animation Engine — functions
sidebar_label: Animation Engine
slug: /functions/animation-engine
description: Public PHP helper functions in the UnysonPlus Animation Engine subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Animation Engine — functions

**227 public functions.** 194 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`fw_ext_animation_engine_ai_apply`](#fw_ext_animation_engine_ai_apply) | — |
| [`fw_ext_animation_engine_ai_bake`](#fw_ext_animation_engine_ai_bake) | A keyframe's curve key → its CSS, so the runtime plays the curve (the editor does the same). |
| [`fw_ext_animation_engine_ai_choices`](#fw_ext_animation_engine_ai_choices) | — |
| [`fw_ext_animation_engine_ai_fields`](#fw_ext_animation_engine_ai_fields) | — |
| [`fw_ext_animation_engine_ai_gallery_designs`](#fw_ext_animation_engine_ai_gallery_designs) | Motion Gallery (gallery_3d) designs flattened to &#123; key, label, group, coming_soon, custom &#125;. Sourced from the shortcode's OWN options, so a child-theme design registered via the 'upw_gallery_3d_design_groups' filter appears here too. soon_* keys are placeholder families (render as a fallback, not their own design) and are flagged coming_soon. |
| [`fw_ext_animation_engine_ai_modules`](#fw_ext_animation_engine_ai_modules) | Site-wide module option ids (Theme Settings → Site-wide UX) with a short description. |
| [`fw_ext_animation_engine_ai_register`](#fw_ext_animation_engine_ai_register) | — |
| [`fw_ext_animation_engine_ai_settings`](#fw_ext_animation_engine_ai_settings) | — |
| [`fw_ext_animation_engine_ai_timelines_save`](#fw_ext_animation_engine_ai_timelines_save) | — |
| [`fw_ir_admin_menu`](#fw_ir_admin_menu) | — |
| [`fw_ir_admin_page`](#fw_ir_admin_page) | — |
| [`fw_ir_delete_pack`](#fw_ir_delete_pack) | Permanently remove an installed pack (path-contained). |
| [`fw_ir_get_pack`](#fw_ir_get_pack) | Read one pack by slug. Returns null if missing/invalid, else: array( slug, name, type, dir, url, poster (url\|''), layers[], frames[] ). |
| [`fw_ir_install_zip`](#fw_ir_install_zip) | Install a Reveal Pack from a ZIP file into uploads/unysonplus/reveal/&lt;slug&gt;/. The ZIP must contain images and (optionally) a pack.json; if none is present one is generated (layers = files sorted, radial auto-spread). Path-contained: any entry escaping the target dir aborts the install. Admin-only by design — callers must gate on current_user_can('manage_options') + a nonce. |
| [`fw_ir_list_packs`](#fw_ir_list_packs) | All installed packs, keyed by slug. Each value is the fw_ir_get_pack() shape. |
| [`fw_ir_pack_choices`](#fw_ir_pack_choices) | slug =&gt; name choices for a Reveal-Pack picker (empty '' first = "Choose a pack"). |
| [`fw_ir_pack_slug`](#fw_ir_pack_slug) | Sanitize an arbitrary name into a safe folder slug. |
| [`fw_ir_reveal_dir`](#fw_ir_reveal_dir) | The reveal-pack store: array( 'path' =&gt; …, 'url' =&gt; … ), no trailing slash. |
| [`fw_ir_seed_demo_pack`](#fw_ir_seed_demo_pack) | One-time: copy the bundled demo layer SVGs into the store as a ready-to-use pack so the picker is never empty and the feature is demonstrable out of the box. Hooked on admin_init, guarded by an option. |
| [`fw_model_allowed_mimes`](#fw_model_allowed_mimes) | Returns the allowed glTF model MIME map (glb, gltf) for the model-upload bypass. |
| [`fw_scroll_choreo_enqueue_base`](#fw_scroll_choreo_enqueue_base) | Shared enqueue for the Scroll Choreography pose engine + base CSS. Both the Image and Text Scroll Choreography elements call this from their own static.php; the shared handles mean the engine + base load exactly once even when both elements appear on a page. |
| [`sc_get`](#sc_get) | Returns a value from the shortcode atts array by path via fw_akg, falling back to a default. |
| [`sc_get_gsap_fields`](#sc_get_gsap_fields) | — |
| [`sc_get_hscroll_fields`](#sc_get_hscroll_fields) | Builds the horizontal-scroll module option fields, including per-style preview tiles and shared controls. |
| [`sc_get_motion_sequence_fields`](#sc_get_motion_sequence_fields) | The Motion Sequence control (Section only). An INLINE multi-picker keyed `motion_sequence`, picker id `mode` (Off / On) — one row until switched on, matching the engine's other controls. |
| [`sc_get_scroll_loop_fields`](#sc_get_scroll_loop_fields) | The Scroll Loop control appended to the Animations tab. |
| [`sc_get_scrollytelling_fields`](#sc_get_scrollytelling_fields) | Animation Engine — Scrollytelling module: options declaration. |
| [`sc_get_sticky_stack_fields`](#sc_get_sticky_stack_fields) | The Sticky Card Stack control (Section only). A popover image-picker multi-picker keyed `sticky_stack`, picker id `mode`, so it stays compact like the other engine controls. |
| [`sc_gsap_flag`](#sc_gsap_flag) | Per-request flag: "at least one GSAP-animated shortcode has rendered". Gates the wp_footer enqueue so zero GSAP bytes ship on un-animated pages. |
| [`sc_gsap_shared_ease_choices`](#sc_gsap_shared_ease_choices) | The shared easing set's Motion design and Spring curves (shortcodes/includes/easing-defs.php) as optgroups for the Easing select, so Scroll Motion offers the same springs as Interactions and Scroll Keyframes. Keys are the shared easing keys; scroll-motion-render.php turns them into CSS for upw-gsap.js. |
| [`sc_gsap_used`](#sc_gsap_used) | Records which GSAP effects rendered on this request, so wp_footer can load the heavier per-effect plugins (e.g. SplitText) ONLY when they're used. |
| [`sc_ir_get`](#sc_ir_get) | — |
| [`sc_ir_img_url`](#sc_ir_img_url) | Resolve an `upload` option value (array with attachment_id / url) to a URL. |
| [`sc_model_viewer_render`](#sc_model_viewer_render) | Renders the model-viewer shortcode, resolving the 3D model source from a media pick or pasted URL. |
| [`sc_scroll_loop_flag`](#sc_scroll_loop_flag) | Per-request flag: "at least one loop section rendered". Gates the wp_footer enqueue so zero loop bytes ship on pages without a loop group. |
| [`sc_scroll_loop_snap_used`](#sc_scroll_loop_snap_used) | Per-request flag: "at least one loop section requested snapping". Gates loading the separate Lenis Snap build. |
| [`sc_seq_frames`](#sc_seq_frames) | Resolve the ordered list of frame URLs from either source. |
| [`sc_svg_draw_color`](#sc_svg_draw_color) | Returns a color option field (compact styling-tab picker or a plain color-picker fallback) for the SVG Draw options. |
| [`sc_svg_draw_preset`](#sc_svg_draw_preset) | Built-in stroke presets — single-colour outline art that draws cleanly. |
| [`sc_svg_draw_render`](#sc_svg_draw_render) | Renders the SVG Draw shortcode from its atts, loading the SVG from preset, code, or a path-validated upload. |
| [`sc_svg_draw_sanitize`](#sc_svg_draw_sanitize) | Sanitise user-supplied SVG markup before it is echoed inline. |
| [`sc_svg_morph_color`](#sc_svg_morph_color) | Returns a color option field (compact styling-tab picker or a plain color-picker fallback) for the SVG Morph options. |
| [`sc_svg_morph_extract_path`](#sc_svg_morph_extract_path) | Extract the PRIMARY morphable path `d` from SVG markup: the longest `&lt;path&gt;` (a heuristic for the main outline), or a basic shape (circle / rect / polygon / polyline) converted to a path. Only a validated numeric `d` is ever returned — never the raw markup — so this is safe to echo. Complex multi-part art collapses to its largest single outline (morphing needs one shape). |
| [`sc_svg_morph_points_to_path`](#sc_svg_morph_points_to_path) | Curated morph SETS — an ordered sequence of shape keys the element cycles through. Chosen because each pair reads well as a morph. `loopback` closes the cycle (…→ last → first) for a seamless loop. |
| [`sc_svg_morph_render`](#sc_svg_morph_render) | Renders the SVG Morph shortcode from its atts, collecting and sanitizing each shape's path and timing. |
| [`sc_svg_morph_shapes`](#sc_svg_morph_shapes) | Built-in morph shapes — single closed paths in a 0–100 box. The runtime samples each into N points, so any of these can morph into any other. Keep each a SINGLE subpath (one M … Z): the sampler walks a continuous outline, so a multi-subpath shape would tear. |
| [`sc_webgl_object_render`](#sc_webgl_object_render) | Renders the WebGL Object shortcode, resolving the style preset, image URL, and HEX colors for the Three.js config. |
| [`upw_ae_group_tiles`](#upw_ae_group_tiles) | Group a FLAT image-picker choices map into categories for the searchable "tabs" layout used by every module effect picker. The flat list stays the source of truth (a module just adds a new tile to it); categorisation is a thin map over it. |
| [`upw_anim_asset_ver`](#upw_anim_asset_ver) | Version + filemtime cache-buster for a file that exists (else the bare version). |
| [`upw_anim_diagnose_post`](#upw_anim_diagnose_post) | Walks a post's page-builder tree and reports which animation-engine fields are active on each element. |
| [`upw_anim_diagnostics_render_page`](#upw_anim_diagnostics_render_page) | Renders the animation diagnostics admin page, handling the per-post reset action. |
| [`upw_anim_engine_setting`](#upw_anim_engine_setting) | Read a global Animation Engine setting (theme-scoped). Modules use this to honour the engine's global policy (e.g. reduced motion, disable-on-mobile). |
| [`upw_anim_engine_settings_section`](#upw_anim_engine_settings_section) | The "Animations" nav section: a box → group of global engine options, plus a per-module area. Returns the section keyed `animation_engine_container`. |
| [`upw_anim_field_defs`](#upw_anim_field_defs) | picker id + off value per animation field, from the live field definitions. Cached per request. |
| [`upw_anim_guide_enqueue`](#upw_anim_guide_enqueue) | Shared enqueue for the Animation Engine authoring-guide HUD (window.upwAnimGuide + its CSS). Used by the Scroll Choreography engine and the Model Viewer so both guides look and behave identically and co-stack. The shared handles mean it loads exactly once per page however many guided elements appear. Cache-busted on file mtime so an edit is picked up on a normal reload. |
| [`upw_anim_pb_key`](#upw_anim_pb_key) | The page-builder option key (for fw_get_db_post_option / fw_set_db_post_option). |
| [`upw_anim_raf_handle`](#upw_anim_raf_handle) | Register + enqueue the shared frame scheduler (static/js/upw-raf.js) once per request and return its handle, so modules whose JS uses window.upwAnimRaf can depend on it. One rAF loop drives every subscribed animation and pauses while the tab is hidden. |
| [`upw_anim_register_assets`](#upw_anim_register_assets) | Declare a module's on-demand asset layout (call once, at module load). |
| [`upw_anim_reset_post`](#upw_anim_reset_post) | Reset EVERY element's animation values to their off/none default. Returns count of atts reset. |
| [`upw_anim_scroll_handle`](#upw_anim_scroll_handle) | Register + enqueue the engine's own scroll core (static/js/upw-scroll.js: scroll triggers, pinning, tweens on the browser's Web Animations, timelines; window.upwScroll) once per request and return its handle. With $split, also the text splitter (static/js/upw-split.js, window.upwSplit) and return its handle instead (it depends on nothing, the caller depends on both). Roadmap Phase 9: the engine's scroll motion no longer needs GSAP. |
| [`upw_anim_slider`](#upw_anim_slider) | A `slider` option field: value + min/max/step, plus an optional description. |
| [`upw_anim_use_asset`](#upw_anim_use_asset) | Record that $module used $style on this request → its partial(s) get enqueued. |
| [`upw_anim_used_styles`](#upw_anim_used_styles) | The distinct styles a module emitted this request (for tests / conditionals). |
| [`upw_bg_color_field`](#upw_bg_color_field) | Builds a background-effect color-picker field, delegating to the shared color helper when available. |
| [`upw_bg_containers`](#upw_bg_containers) | Shortcode tags that get the Background Effect option. |
| [`upw_bg_css_color`](#upw_bg_css_color) | Resolve a preset/custom color to a CSS string (var() for presets, live-linked). |
| [`upw_bg_effect_config`](#upw_bg_effect_config) | Resolve ONE background effect + its options into a render config: the data-attrs the JS engine reads + any CSS-var `style` string. Shared by the wrapper filter (single effect on the wrapper) and the layer stack (multiple effects → one child layer each). Returns array( 'attrs' =&gt; [ 'data-bg-*' =&gt; v ], 'style' =&gt; '' ). |
| [`upw_bg_effects`](#upw_bg_effects) | Returns the list of available background effect ids. |
| [`upw_bg_enabled`](#upw_bg_enabled) | Animation Engine — Animated Backgrounds module: helpers. |
| [`upw_bg_field`](#upw_bg_field) | Build the shared "Background Effect" multi-picker (37 effect tiles + per-effect params). Reused by BOTH the Animations-tab card (below) AND the theme's PAGE-level page-wide background option, so the picker is defined once. Carries `anim_meta` (inert outside the animation-stack container). |
| [`upw_bg_hex`](#upw_bg_hex) | Resolve a preset/custom color to a real hex (canvas can't use var()). |
| [`upw_bg_page_host`](#upw_bg_page_host) | Build a PAGE-WIDE background host — a full-viewport element (fixed by default, so content scrolls over a still ambient scene; or absolute for a page-height parallax) carrying the same `data-bg` / `data-bg-layers` the JS engine reads. Used by the theme's Page Settings → Animations tab. $slots = an ordered list of multi-picker values (`[ 'effect'=&gt;'snow', 'snow'=&gt;[…] ]`). Records each used style so its partial ships. Returns '' when nothing renders (module off / no valid effect). Escaping is done here (manual attributes), so it is NOT passed through fw_attr_to_html — a single esc_attr on the JSON is correct. |
| [`upw_bg_prune_from_stack`](#upw_bg_prune_from_stack) | — |
| [`upw_color_field`](#upw_color_field) | Build a color option using the shortcodes Styling-tab preset selector (predefined-colors-color-picker-compact) instead of a raw color-picker, so element colors stay tied to the theme palette. Falls back to a plain color-picker if the helper isn't available (engine without shortcodes). |
| [`upw_color_shift_enabled`](#upw_color_shift_enabled) | Global master switch — the single choke point (defaults to enabled, like every other module). |
| [`upw_color_shift_flag`](#upw_color_shift_flag) | Tracks (and optionally sets) whether the Scroll Color Shift feature was used on the current request. |
| [`upw_confetti_enabled`](#upw_confetti_enabled) | Animation Engine — Confetti module. |
| [`upw_confetti_palettes`](#upw_confetti_palettes) | Valid palette keys (shared by the select + the wrapper-filter validation). |
| [`upw_confetti_style_groups`](#upw_confetti_style_groups) | Group label =&gt; ordered style keys — organises the picker into tabs. |
| [`upw_confetti_styles`](#upw_confetti_styles) | Flat key =&gt; label of EVERY style — the source of truth for validation + the one runtime. |
| [`upw_cs_resolve_color`](#upw_cs_resolve_color) | Animation Engine — Scroll Color Shift module (Section-level). |
| [`upw_cursor_font_props`](#upw_cursor_font_props) | A typography-v2 value → JS style props, and enqueue its Google font if one is chosen. Shared by the Word Trail and Contextual Label styles. |
| [`upw_cursor_setting`](#upw_cursor_setting) | Read a Cursor setting from the theme-scoped `animation_cursor` bucket. |
| [`upw_cursor_styles`](#upw_cursor_styles) | style-id =&gt; label. Single source of truth for the picker + validation. |
| [`upw_effects_recursive_unset`](#upw_effects_recursive_unset) | Recursively removes every occurrence of a given key from a nested array, by reference. |
| [`upw_flip_card_enabled`](#upw_flip_card_enabled) | Returns whether the Flip Card module is enabled in Theme Settings (defaults to enabled). |
| [`upw_flip_card_flag`](#upw_flip_card_flag) | Static used-flag for Flip Card; sets it when passed true and returns whether the module was used on the page. |
| [`upw_flip_card_options`](#upw_flip_card_options) | The shared settings group revealed under every flip style. |
| [`upw_flip_card_styles`](#upw_flip_card_styles) | Animation Engine — 3D Flip Card module: helpers. |
| [`upw_flip_resolve_color`](#upw_flip_resolve_color) | Resolve a color value (compact-color array or legacy string) to a CSS color. |
| [`upw_frame_zip_clear`](#upw_frame_zip_clear) | Removes one zip's unpacked frames (only the files this code writes). |
| [`upw_frame_zip_dir`](#upw_frame_zip_dir) | array( path, url ) of one zip's unpacked frames. |
| [`upw_frame_zip_frames`](#upw_frame_zip_frames) | The ordered frame URLs of a zip attachment, unpacking it the first time. |
| [`upw_frame_zip_limits`](#upw_frame_zip_limits) | Filterable caps: frames per zip, MB per frame, MB in all (unpacked). |
| [`upw_frame_zip_unpack`](#upw_frame_zip_unpack) | Unpacks a zip's pictures as 0001.webp, 0002.webp… in natural order of their names in the zip. |
| [`upw_fwm_fx_ids`](#upw_fwm_fx_ids) | The effect ids this extension owns. |
| [`upw_fwm_fx_runtime_conf`](#upw_fwm_fx_runtime_conf) | Map an effect's saved settings to the compact runtime config the JS/CSS consume. |
| [`upw_get_color_shift_fields`](#upw_get_color_shift_fields) | The Scroll Color Shift control (a compact popover multi-picker). |
| [`upw_gsap_critical_css`](#upw_gsap_critical_css) | Prints the tiny in-head critical CSS that hides `.upw-g-pending` GSAP entrance elements to prevent FOUC. |
| [`upw_gsap_effects`](#upw_gsap_effects) | Canonical Scroll-Motion effect list — the SINGLE source of truth for the effect KEYS + labels. The picker tiles (settings.php) and the render-time allow-list (render.php) both derive from this, so those two can never drift again (the drift is what shipped the data-upw-g-each stagger bug). The tile SVG slug is the key with `_` -&gt; `-`. NOTE: the JS BUILDERS map (upw-gsap.js) implements each key and must carry the SAME keys (it can't share a PHP literal) — keep it in step. `custom` (the code snippet) is handled separately (own tile + gated runtime), so it is NOT listed here. |
| [`upw_gsap_snippets_gate`](#upw_gsap_snippets_gate) | Emits the window.upwSnippetsOK flag in the footer only when the singular's author and last editor both have unfiltered_html. |
| [`upw_hover_apply_instances`](#upw_hover_apply_instances) | Applies hover effect instances onto a wrapper's attr array, adding classes, data-hover-* attrs, CSS vars, and asset records. |
| [`upw_hover_collection_item_attr`](#upw_hover_collection_item_attr) | Builds the hover-effect attr array for a single collection item, or empty if hover is disabled or has no instances. |
| [`upw_hover_color`](#upw_hover_color) | Resolve a preset-or-custom color value (from upw_color_field) to a CSS color string: a preset → var(--color-&#123;slug&#125;) (live-linked to Theme Settings); a custom color → its hex; a legacy plain string → passed through. |
| [`upw_hover_effects`](#upw_hover_effects) | The valid hover-effect ids — single source of truth for emit + wrapper checks. |
| [`upw_hover_enabled`](#upw_hover_enabled) | Global master switch (Theme Settings → Animations → Interactions). |
| [`upw_hover_instances`](#upw_hover_instances) | Collect every hover instance saved on an element — the base `interaction` plus any `interaction__N` slots (multi-instance). Returns a list of [ 'effect' =&gt; key, 'settings' =&gt; array ] for the active ones only, so a user can combine several hover effects (Lift + Ripple, …) on one element. |
| [`upw_hover_scope`](#upw_hover_scope) | Hover target scope for an element: 'each' (per-item, only the hovered card reacts) or 'whole'. Defaults to 'each' so collections light up per card. Meaningful only on collection elements. |
| [`upw_hscroll_enabled`](#upw_hscroll_enabled) | Returns whether the Horizontal Scroll module is enabled in Theme Settings (defaults to enabled). |
| [`upw_hscroll_styles`](#upw_hscroll_styles) | The valid horizontal-scroll style keys (shared by the wrapper filter + needs-wrapper). |
| [`upw_interactions_action_compile`](#upw_interactions_action_compile) | The compact keys of a Set / Lottie / Rive step (roadmap 6b, 6c), or [] when it has nothing usable. set → sk (show\|hide\|class_add\|class_remove\|class_toggle\|z_index\|pointer_off\|pointer_on), sv lottie → lo (play\|reverse\|pause\|stop\|frame\|segment), lf, lt (frames) rive → ro (play\|pause\|trigger\|input), rn (name), rv (number or boolean) burst → bk (mix\|ring\|sparks\|lines\|confetti), bn (count), br (radius px), bc (colour) |
| [`upw_interactions_colour`](#upw_interactions_colour) | A CSS colour from a colour picker, or '' (hex, rgb[a], hsl[a], transparent, or a var(--…) preset). |
| [`upw_interactions_compile`](#upw_interactions_compile) | Turn one saved Interactions value into the compact runtime config, or null when it is off / empty. |
| [`upw_interactions_ease_css`](#upw_interactions_ease_css) | A saved easing value as a CSS timing function. The older short keys keep their exact curves; every other value goes through the shared easing set (springs, the Motion design curves, a custom cubic-bezier). Unknown or "Default" = Smooth stop. |
| [`upw_interactions_ease_field`](#upw_interactions_ease_field) | The shared easing picker (springs, Motion design curves, a custom cubic-bezier), or the old select without it. |
| [`upw_interactions_eases`](#upw_interactions_eases) | Easing choices: key =&gt; CSS timing function. |
| [`upw_interactions_modes`](#upw_interactions_modes) | The triggers, in inserter order. |
| [`upw_interactions_more_compile`](#upw_interactions_more_compile) | The compact keys of a "More properties" value (only those that change something), or []. |
| [`upw_interactions_more_field`](#upw_interactions_more_field) | Interactions + States — "More properties" (roadmap 6a): size, corner radius, skew, 3D tilt, colours, filters and a clip reveal, on top of Move / Scale / Rotate / Opacity / Blur. |
| [`upw_interactions_num`](#upw_interactions_num) | — |
| [`upw_interactions_of`](#upw_interactions_of) | Every Interactions instance on an element (the card is multi: `upw_interactions`, `__2`). |
| [`upw_interactions_selector`](#upw_interactions_selector) | Keep a user CSS selector to characters a selector can hold (no markup, no braces). |
| [`upw_interactions_step_options`](#upw_interactions_step_options) | The options of one step. $d = this step's defaults (each trigger starts with a useful first step). |
| [`upw_interactions_steps_field`](#upw_interactions_steps_field) | Steps 1–3 as tabs (the Live Editor adds a “Pick on the page” button beside each selector). $first = defaults for step 1; later steps start "Not used". |
| [`upw_ix_preset_choices`](#upw_ix_preset_choices) | — |
| [`upw_ix_preset_clean`](#upw_ix_preset_clean) | A value fit to be a preset: an Interactions value that compiles to something, and not itself a reference to a saved one. Returns the value, or null. |
| [`upw_ix_preset_get`](#upw_ix_preset_get) | A preset's saved Interaction value, or null. |
| [`upw_ix_preset_save`](#upw_ix_preset_save) | Save (or replace) a preset by name. Returns its id, or '' when the value is not a usable Interaction. |
| [`upw_ix_presets`](#upw_ix_presets) | Saved Interactions (roadmap 6g): a library of named Interactions, used by any element (Interactions card → "A saved Interaction"), live-linked: saving a preset again under the same name changes it everywhere it is used. |
| [`upw_ix_presets_import`](#upw_ix_presets_import) | Merge presets from an export (the JSON file, or the CSV's rows decoded). Same id = replaced. |
| [`upw_ix_sitewide_collect`](#upw_ix_sitewide_collect) | Re-read one post's builder content and store (or drop) its site-wide interactions. |
| [`upw_ix_sitewide_for_request`](#upw_ix_sitewide_for_request) | The site-wide interactions this front-end page should wire (published sources, not this page's own). |
| [`upw_kinetic_preset_enabled`](#upw_kinetic_preset_enabled) | — |
| [`upw_kp_presets`](#upw_kp_presets) | Animation Engine — Kinetic Scenes preset module: the presets a page element can use, by group. |
| [`upw_kp_value`](#upw_kp_value) | The element's preset settings, cleaned, or null when none is set. |
| [`upw_layout_compile`](#upw_layout_compile) | The runtime config of a Layout Animation value, or null when it is off. |
| [`upw_marquee_enabled`](#upw_marquee_enabled) | Animation Engine — Marquee module: helpers. |
| [`upw_marquee_flag`](#upw_marquee_flag) | Static used-flag for Marquee; sets it when passed true and returns whether the module was used on the page. |
| [`upw_model_content_ok`](#upw_model_content_ok) | Cheap content sanity-check before we override WordPress's finfo veto — so the bypass only ever applies to a file that really is a glTF model, not anything that merely ends in .glb/.gltf. - .glb → binary glTF; the first 4 bytes are the magic "glTF" (0x676C5446). - .gltf → a JSON document; the first non-whitespace byte must be "&#123;". |
| [`upw_motion_path_all_modes`](#upw_motion_path_all_modes) | Returns all motion-path mode keys — the shape preset keys plus 'custom'. |
| [`upw_motion_path_enabled`](#upw_motion_path_enabled) | Animation Engine — Motion Path module: helpers. |
| [`upw_motion_path_presets`](#upw_motion_path_presets) | The built-in path shapes. Each `d` lives in a normalized 0..100 × 0..100 box; the runtime scales it to the element's chosen Path size (px) and moves the element RELATIVE to its first point, so it starts at its natural layout position and travels the shape from there. |
| [`upw_motion_path_shape_keys`](#upw_motion_path_shape_keys) | Returns the keys of the built-in motion-path shape presets. |
| [`upw_motion_sequence_enabled`](#upw_motion_sequence_enabled) | Returns whether the Motion Sequence module is enabled in Theme Settings (defaults to enabled). |
| [`upw_mq_slider`](#upw_mq_slider) | Builds a marquee slider option field by delegating to the shared upw_anim_slider builder. |
| [`upw_page_timelines_class`](#upw_page_timelines_class) | A class target (".card"): every element with that class (Animation Creator A3). |
| [`upw_page_timelines_clean`](#upw_page_timelines_clean) | Checks and trims a list of timelines (from Kinetic Scenes, an import or a file): keeps only known fields, in range. |
| [`upw_page_timelines_css_ease`](#upw_page_timelines_css_ease) | A CSS timing function the runtime understands (linear(), cubic-bezier(), a keyword), or ''. |
| [`upw_page_timelines_first_css`](#upw_page_timelines_first_css) | Each track's first moment as CSS, in &lt;head&gt;, so an element that rises or fades in is never seen at rest first (the runtime loads in the footer). It applies only once a head script has marked the page (not on the Live Editor's Edit canvas, which holds motion still), only on the devices the timeline runs on, not for visitors who ask for reduced motion (unless the engine's setting says otherwise), and the mark is taken off again if the runtime has not started after 4 seconds, so a blocked script can never leave an element hidden. |
| [`upw_page_timelines_get`](#upw_page_timelines_get) | The timelines saved on a page. |
| [`upw_page_timelines_here`](#upw_page_timelines_here) | The timelines of the page being viewed (null until known). |
| [`upw_page_timelines_key`](#upw_page_timelines_key) | A builder item key or timeline id: letters, digits, - and _. |
| [`upw_page_timelines_num`](#upw_page_timelines_num) | A number clamped to [min, max], or null when it is not a number. |
| [`upw_page_timelines_save`](#upw_page_timelines_save) | Saves a page's timelines (replacing what was there); an empty list removes them. Stored as a JSON string so WordPress's slashing and serialising never touch the curves. |
| [`upw_page_timelines_target`](#upw_page_timelines_target) | What a track or trigger may point at: an element's builder key, or a class. |
| [`upw_page_timelines_targets`](#upw_page_timelines_targets) | Is this item key one the page's timelines use? |
| [`upw_painted_enabled`](#upw_painted_enabled) | Animation Engine — Painted module: helpers (the enable switch and the style list). |
| [`upw_painted_hex`](#upw_painted_hex) | A colour option's value as a real hex (the brushes cannot use a CSS variable). |
| [`upw_painted_styles`](#upw_painted_styles) | The styles and their defaults. `role` says what the main colour paints: the fill (a wash, a highlight, hatching) or the line (a frame, an underline, a circle). |
| [`upw_painted_value`](#upw_painted_value) | The element's painting as the runtime's config, or null when it has none. |
| [`upw_parallax_enabled`](#upw_parallax_enabled) | Animation Engine — Parallax module: helpers. |
| [`upw_parallax_flag`](#upw_parallax_flag) | Static used-flag for Parallax; sets it when passed true and returns whether the module was used on the page. |
| [`upw_perf_note`](#upw_perf_note) | Shared "only loads when used" reassurance, surfaced on the animation pickers so users see — at the point of choice — that the engine won't bloat their pages. Kept HONEST: the runtime is enqueued per-PAGE (not per-effect — one file carries a category's effects, and shared libraries like GSAP load for any effect), so the accurate promise is "loads only on pages that use it", not "only the selected one". |
| [`upw_phys_slider`](#upw_phys_slider) | Builds a physics slider option field by delegating to the shared upw_anim_slider builder. |
| [`upw_phys_trigger`](#upw_phys_trigger) | Returns a select option field for the physics trigger (hover or click/tap), with the given default. |
| [`upw_physics_effects`](#upw_physics_effects) | Valid physics-effect ids — single source of truth for emit + wrapper checks. |
| [`upw_physics_enabled`](#upw_physics_enabled) | Animation Engine — Physics module: helpers. |
| [`upw_preloader_enabled`](#upw_preloader_enabled) | Returns whether the site preloader is enabled in its settings. |
| [`upw_preloader_inner`](#upw_preloader_inner) | The animator markup for a preloader style (built into the overlay). |
| [`upw_preloader_settings`](#upw_preloader_settings) | Resolve + cache the preloader settings for this request. |
| [`upw_preloader_style_opt`](#upw_preloader_style_opt) | Read a per-style option for the CURRENT style from the `preloader_style` multi-picker reveal. Future preloader styles that ship their own options (declared in the style's `choices` reveal group) read them through this — e.g. upw_preloader_style_opt( 'count', 5 ). |
| [`upw_preloader_styles`](#upw_preloader_styles) | Animation Engine — Preloader module: helpers. |
| [`upw_prlx_slider`](#upw_prlx_slider) | Builds a parallax slider option field by delegating to the shared upw_anim_slider builder. |
| [`upw_prlx_switch`](#upw_prlx_switch) | Returns a parallax on/off switch option field with the given label, description, and default. |
| [`upw_pt_enabled`](#upw_pt_enabled) | Returns whether page transitions are enabled and not in the admin. |
| [`upw_pt_page_has_shared`](#upw_pt_page_has_shared) | Does the page being shown carry a Shared Element card (its builder content), or does a filter say so? |
| [`upw_pt_resolve`](#upw_pt_resolve) | Read the transition multi-picker into a normalized [ type, dir, count, total ]. |
| [`upw_pt_setting`](#upw_pt_setting) | Animation Engine — Page Transitions module: helpers. |
| [`upw_pt_shared_name`](#upw_pt_shared_name) | A Shared Element name as a CSS-safe view-transition-name (`&#123;post&#125;` → the current post's ID), or ''. |
| [`upw_pt_shared_posts`](#upw_pt_shared_posts) | "Featured images and titles flow into their post" (independent of the overlay's own Enable switch). |
| [`upw_pt_types`](#upw_pt_types) | Returns the list of valid page-transition type keys. |
| [`upw_riv_content_ok`](#upw_riv_content_ok) | A Rive .riv binary begins with the ASCII fingerprint "RIVE"; older builds may differ, so we accept the fingerprint OR any non-text binary head (not starting with '&lt;' — i.e. not HTML/SVG). |
| [`upw_scroll_enabled`](#upw_scroll_enabled) | Returns whether the Scroll Motion module is enabled in Theme Settings (defaults to enabled). |
| [`upw_scroll_loop_enabled`](#upw_scroll_loop_enabled) | Returns whether the Infinite Scroll Loop module is enabled in Theme Settings (defaults to enabled). |
| [`upw_scroll_reveal_enabled`](#upw_scroll_reveal_enabled) | Animation Engine — Scroll Reveal module: helpers. |
| [`upw_scroll_text_highlight_enabled`](#upw_scroll_text_highlight_enabled) | Animation Engine — Scroll Text Highlight module. |
| [`upw_scroll_var_enabled`](#upw_scroll_var_enabled) | Returns whether the Scroll Variable module is enabled in Theme Settings (defaults to enabled). |
| [`upw_scroll_var_options`](#upw_scroll_var_options) | The revealed options behind the tile (shared by the single `on` mode). |
| [`upw_scroll_var_sanitize_name`](#upw_scroll_var_sanitize_name) | Sanitize a user string into a valid CSS custom-property name, forcing a leading `--`. |
| [`upw_scrollprog_enabled`](#upw_scrollprog_enabled) | Animation Engine — Scroll Progress module. |
| [`upw_scrollytelling_directional`](#upw_scrollytelling_directional) | Styles that expose a Direction sub-option (up / down / left / right). |
| [`upw_scrollytelling_enabled`](#upw_scrollytelling_enabled) | Animation Engine — Scrollytelling module: helpers. |
| [`upw_scrollytelling_style_keys`](#upw_scrollytelling_style_keys) | Returns the keys of the available scrollytelling styles. |
| [`upw_scrollytelling_styles`](#upw_scrollytelling_styles) | The valid style keys (label registry) — shared by the picker + the wrapper filter. |
| [`upw_site_timelines_clean`](#upw_site_timelines_clean) | Site-wide timelines: played on every page. Only class targets mean the same thing on every page, so a site timeline keeps only its class tracks (and a class, or nothing, as the element that starts it). |
| [`upw_site_timelines_get`](#upw_site_timelines_get) | — |
| [`upw_site_timelines_save`](#upw_site_timelines_save) | — |
| [`upw_skf_enabled`](#upw_skf_enabled) | Global master switch (defaults to enabled, like every other module). |
| [`upw_skf_flag`](#upw_skf_flag) | Static used-flag for Scroll Keyframes; sets it when passed true and returns whether the module was used on the page. |
| [`upw_smoothscroll_enabled`](#upw_smoothscroll_enabled) | Returns whether smooth scrolling is enabled in Theme Settings (defaults to off). |
| [`upw_sp_color`](#upw_sp_color) | Returns a compact color option field for the scroll-progress bar, defaulting to the given hex. |
| [`upw_states_compile`](#upw_states_compile) | The element's named states (States card, I3) as runtime config, or [] when off. |
| [`upw_states_name`](#upw_states_name) | A state name as a CSS-class-safe slug ("Open menu" → "open-menu"). |
| [`upw_sth_resolve_color`](#upw_sth_resolve_color) | Resolve a compact-color value (array or legacy string) to a CSS color. |
| [`upw_sth_styles`](#upw_sth_styles) | Returns the map of scroll-text-highlight style keys to their translated labels. |
| [`upw_sticky_stack_enabled`](#upw_sticky_stack_enabled) | Returns whether the Sticky Card Stack module is enabled in Theme Settings (defaults to enabled). |
| [`upw_sticky_stack_styles`](#upw_sticky_stack_styles) | The valid style keys (shared by the wrapper filter + needs-wrapper). |
| [`upw_studio_scene_link`](#upw_studio_scene_link) | A layer's link, if it is one the player follows (web, same-site, anchor, mailto: and tel: addresses; never script or data ones). Mirrors SAFE_HREF in the player's types.ts. |
| [`upw_studio_scene_parse`](#upw_studio_scene_parse) | Reads the `scene` att: a scene file, or the Studio's embed code (the scene sits in its &lt;script type="application/json"&gt;). Returns the decoded scene array, or null if it isn't one. |
| [`upw_studio_scene_shape`](#upw_studio_scene_shape) | Gives a decoded scene array back the object / list shape of the original JSON, so encoding it again keeps `&#123;&#125;` as `&#123;&#125;` (PHP's arrays cannot tell an empty object from an empty list). Keys the view added (no original) encode as usual. |
| [`upw_studio_scene_studio_url`](#upw_studio_scene_studio_url) | Kinetic Scenes' address (filterable, e.g. to a local copy while developing the Studio). |
| [`upw_studio_scene_tools_html`](#upw_studio_scene_tools_html) | The builder buttons + live summary under the Scene field (rendered by an `html` option). |
| [`upw_studio_scene_transcript_html`](#upw_studio_scene_transcript_html) | The transcript as a visually hidden block (the player keeps it and hides the animated copy from screen readers). Empty for a decorative scene or one without text. |
| [`upw_studio_scene_transcript_items`](#upw_studio_scene_transcript_items) | The scene's words as plain text for search engines and screen readers, in reading order: the headline as a heading, each act's headline one level below, the rest as paragraphs. A port of the player's sceneTranscript() (packages/player/src/transcript.ts in the Studio); keep the two in step. |
| [`upw_text_color`](#upw_text_color) | Resolve a preset-or-custom color to a CSS string (reuses the hover resolver). |
| [`upw_text_color_field`](#upw_text_color_field) | A palette-preset color field, reusing the hover module's helper when present. |
| [`upw_text_effects`](#upw_text_effects) | The valid text-effect ids — single source of truth for emit + wrapper checks. |
| [`upw_text_enabled`](#upw_text_enabled) | Global master switch (Theme Settings → Animations → Text). |
| [`upw_text_trigger_list`](#upw_text_trigger_list) | Normalise a multi-select trigger value (array of view/load/click/hover, or a legacy scalar, or empty) into a space-separated list for data-text-trigger. Shared by every one-shot effect whose trigger is the multi image-picker (reveal family, scramble, typewriter, countup, splitflap, matrix). Defaults to 'view'. |
| [`upw_timeline_presets_clean`](#upw_timeline_presets_clean) | Motion presets: a named set of keyframes (and, for a class, a stagger and order) to start a track from. &#123; id, name, frames: [ … ], stagger?, order? &#125;, at most 100. |
| [`upw_timeline_presets_get`](#upw_timeline_presets_get) | — |
| [`upw_timeline_presets_save`](#upw_timeline_presets_save) | — |
| [`upw_timing_get_overrides`](#upw_timing_get_overrides) | Read the sanitized overrides map for a post: [ key =&gt; [ 'start'=&gt;..., 'end'=&gt;... ] ]. |
| [`upw_timing_sanitize_kf`](#upw_timing_sanitize_kf) | Clamp a Scroll Keyframes beat-positions override to a monotonic list of 2–8 floats in [0,1]. Accepts an array or a comma-separated string ("0,0.35,1"). Returns [] if it isn't a usable list. |
| [`upw_timing_sanitize_kfs`](#upw_timing_sanitize_kfs) | Clamp a Scroll Keyframes per-beat STATE override to a list (≤8) of `&#123; v:&#123;prop:val&#125;, ease &#125; \| null`. Accepts an array (from stored meta) or a JSON string (from the save POST). Each `v` prop is clamped to a sane range; `ease` must be one of the known curves. Returns [] if nothing usable remains. |
| [`upw_timing_sanitize_pos`](#upw_timing_sanitize_pos) | Clamp a start/end value to a GSAP-safe ScrollTrigger position string, e.g. `top 73.4%`, `bottom 40%`, `+=600`, `center center`. Returns '' for anything outside that shape. |
| [`upw_viewport_units_enabled`](#upw_viewport_units_enabled) | Animation Engine — Viewport Units module. |

---

### `fw_ext_animation_engine_ai_apply` {#fw_ext_animation_engine_ai_apply}

```php
fw_ext_animation_engine_ai_apply( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/animation-engine/includes/ai-abilities.php:335`</small>

### `fw_ext_animation_engine_ai_bake` {#fw_ext_animation_engine_ai_bake}

```php
fw_ext_animation_engine_ai_bake( $list )
```

A keyframe's curve key → its CSS, so the runtime plays the curve (the editor does the same).

<small>Source: `framework/extensions/animation-engine/includes/ai-abilities.php:265`</small>

### `fw_ext_animation_engine_ai_choices` {#fw_ext_animation_engine_ai_choices}

```php
fw_ext_animation_engine_ai_choices( array $field )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$field` | `array` | One entry from fw_ext_animation_engine_ai_fields(). |

**Returns** `array` effect =&gt; label

<small>Source: `framework/extensions/animation-engine/includes/ai-abilities.php:97`</small>

### `fw_ext_animation_engine_ai_fields` {#fw_ext_animation_engine_ai_fields}

```php
fw_ext_animation_engine_ai_fields( $tag )
```

<small>Source: `framework/extensions/animation-engine/includes/ai-abilities.php:81`</small>

### `fw_ext_animation_engine_ai_gallery_designs` {#fw_ext_animation_engine_ai_gallery_designs}

```php
fw_ext_animation_engine_ai_gallery_designs()
```

Motion Gallery (gallery_3d) designs flattened to &#123; key, label, group, coming_soon, custom &#125;. Sourced from the shortcode's OWN options, so a child-theme design registered via the 'upw_gallery_3d_design_groups' filter appears here too. soon_* keys are placeholder families (render as a fallback, not their own design) and are flagged coming_soon.

**Returns** `array` list of &#123; key, label, group, coming_soon, custom &#125;

<small>Source: `framework/extensions/animation-engine/includes/ai-abilities.php:52`</small>

### `fw_ext_animation_engine_ai_modules` {#fw_ext_animation_engine_ai_modules}

```php
fw_ext_animation_engine_ai_modules()
```

Site-wide module option ids (Theme Settings → Site-wide UX) with a short description.

<small>Source: `framework/extensions/animation-engine/includes/ai-abilities.php:27`</small>

### `fw_ext_animation_engine_ai_register` {#fw_ext_animation_engine_ai_register}
*🔌 pluggable*

```php
fw_ext_animation_engine_ai_register()
```

<small>Source: `framework/extensions/animation-engine/includes/ai-abilities.php:118`</small>

### `fw_ext_animation_engine_ai_settings` {#fw_ext_animation_engine_ai_settings}

```php
fw_ext_animation_engine_ai_settings( array $field, $effect )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$field` | `array` | — |
| `$effect` | `string` | — |

**Returns** `array` setting id =&gt; option

<small>Source: `framework/extensions/animation-engine/includes/ai-abilities.php:107`</small>

### `fw_ext_animation_engine_ai_timelines_save` {#fw_ext_animation_engine_ai_timelines_save}

```php
fw_ext_animation_engine_ai_timelines_save( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/animation-engine/includes/ai-abilities.php:288`</small>

### `fw_ir_admin_menu` {#fw_ir_admin_menu}
*🔌 pluggable*

```php
fw_ir_admin_menu()
```

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:272`</small>

### `fw_ir_admin_page` {#fw_ir_admin_page}
*🔌 pluggable*

```php
fw_ir_admin_page()
```

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:285`</small>

### `fw_ir_delete_pack` {#fw_ir_delete_pack}
*🔌 pluggable*

```php
fw_ir_delete_pack( $slug )
```

Permanently remove an installed pack (path-contained).

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:216`</small>

### `fw_ir_get_pack` {#fw_ir_get_pack}
*🔌 pluggable*

```php
fw_ir_get_pack( $slug )
```

Read one pack by slug. Returns null if missing/invalid, else: array( slug, name, type, dir, url, poster (url|''), layers[], frames[] ).

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:46`</small>

### `fw_ir_install_zip` {#fw_ir_install_zip}
*🔌 pluggable*

```php
fw_ir_install_zip( $zip_path, $name = '' )
```

Install a Reveal Pack from a ZIP file into uploads/unysonplus/reveal/&lt;slug&gt;/. The ZIP must contain images and (optionally) a pack.json; if none is present one is generated (layers = files sorted, radial auto-spread). Path-contained: any entry escaping the target dir aborts the install. Admin-only by design — callers must gate on current_user_can('manage_options') + a nonce.

**Returns** `string\|WP_Error` the installed slug, or an error.

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:133`</small>

### `fw_ir_list_packs` {#fw_ir_list_packs}
*🔌 pluggable*

```php
fw_ir_list_packs()
```

All installed packs, keyed by slug. Each value is the fw_ir_get_pack() shape.

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:99`</small>

### `fw_ir_pack_choices` {#fw_ir_pack_choices}
*🔌 pluggable*

```php
fw_ir_pack_choices( $type = '' )
```

slug =&gt; name choices for a Reveal-Pack picker (empty '' first = "Choose a pack").

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:113`</small>

### `fw_ir_pack_slug` {#fw_ir_pack_slug}
*🔌 pluggable*

```php
fw_ir_pack_slug( $name )
```

Sanitize an arbitrary name into a safe folder slug.

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:34`</small>

### `fw_ir_reveal_dir` {#fw_ir_reveal_dir}
*🔌 pluggable*

```php
fw_ir_reveal_dir()
```

The reveal-pack store: array( 'path' =&gt; …, 'url' =&gt; … ), no trailing slash.

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:20`</small>

### `fw_ir_seed_demo_pack` {#fw_ir_seed_demo_pack}
*🔌 pluggable*

```php
fw_ir_seed_demo_pack()
```

One-time: copy the bundled demo layer SVGs into the store as a ready-to-use pack so the picker is never empty and the feature is demonstrable out of the box. Hooked on admin_init, guarded by an option.

<small>Source: `framework/extensions/animation-engine/includes/reveal-packs.php:234`</small>

### `fw_model_allowed_mimes` {#fw_model_allowed_mimes}
*🔌 pluggable*

```php
fw_model_allowed_mimes()
```

Returns the allowed glTF model MIME map (glb, gltf) for the model-upload bypass.

<small>Source: `framework/extensions/animation-engine/includes/glb-upload.php:23`</small>

### `fw_scroll_choreo_enqueue_base` {#fw_scroll_choreo_enqueue_base}
*🔌 pluggable*

```php
fw_scroll_choreo_enqueue_base()
```

Shared enqueue for the Scroll Choreography pose engine + base CSS. Both the Image and Text Scroll Choreography elements call this from their own static.php; the shared handles mean the engine + base load exactly once even when both elements appear on a page.

<small>Source: `framework/extensions/animation-engine/includes/scroll-choreo/scroll-choreo-assets.php:11`</small>

### `sc_get` {#sc_get}
*🔌 pluggable*

```php
sc_get( $path, $atts, $default = '' )
```

Returns a value from the shortcode atts array by path via fw_akg, falling back to a default.

<small>Source: `framework/extensions/animation-engine/shortcodes/gallery-3d/views/view.php:18`</small>

### `sc_get_gsap_fields` {#sc_get_gsap_fields}
*🔌 pluggable*

```php
sc_get_gsap_fields()
```

<small>Source: `framework/extensions/animation-engine/modules/scroll-motion/includes/scroll-motion-settings.php:52`</small>

### `sc_get_hscroll_fields` {#sc_get_hscroll_fields}
*🔌 pluggable*

```php
sc_get_hscroll_fields()
```

Builds the horizontal-scroll module option fields, including per-style preview tiles and shared controls.

<small>Source: `framework/extensions/animation-engine/modules/horizontal-scroll/horizontal-scroll.php:41`</small>

### `sc_get_motion_sequence_fields` {#sc_get_motion_sequence_fields}
*🔌 pluggable*

```php
sc_get_motion_sequence_fields()
```

The Motion Sequence control (Section only). An INLINE multi-picker keyed `motion_sequence`, picker id `mode` (Off / On) — one row until switched on, matching the engine's other controls.

<small>Source: `framework/extensions/animation-engine/modules/motion-sequence/motion-sequence.php:38`</small>

### `sc_get_scroll_loop_fields` {#sc_get_scroll_loop_fields}
*🔌 pluggable*

```php
sc_get_scroll_loop_fields()
```

The Scroll Loop control appended to the Animations tab.

A popover image-picker multi-picker (keyed `scroll_loop`, picker id `mode`) so it
stays compact in the tab like the other engine controls (Scroll Motion, Page
Transitions, Hover) rather than laying its fields out inline.

Saved value shape:

    [ 'mode' =&gt; 'off'|'loop',
      'loop' =&gt; [ 'snap' =&gt; 'yes'|'no', 'snap_duration' =&gt; 0.8, 'run_on_mobile' =&gt; 'yes'|'no' ] ]

<small>Source: `framework/extensions/animation-engine/modules/scroll-loop/includes/scroll-loop-helpers.php:26`</small>

### `sc_get_scrollytelling_fields` {#sc_get_scrollytelling_fields}
*🔌 pluggable*

```php
sc_get_scrollytelling_fields()
```

Animation Engine — Scrollytelling module: options declaration.

Builds the Section-only "Scrollytelling" multi-picker (a popover image-picker keyed
`scrollytelling`, picker id `mode`), mirroring the Sticky Card Stack control. One shared options
group is revealed under every style; a single `intensity` knob drives whatever that style does.
Injected into the Section's Animations tab by scrollytelling-render.php.

<small>Source: `framework/extensions/animation-engine/modules/scrollytelling/includes/scrollytelling-settings.php:15`</small>

### `sc_get_sticky_stack_fields` {#sc_get_sticky_stack_fields}
*🔌 pluggable*

```php
sc_get_sticky_stack_fields()
```

The Sticky Card Stack control (Section only). A popover image-picker multi-picker keyed `sticky_stack`, picker id `mode`, so it stays compact like the other engine controls.

<small>Source: `framework/extensions/animation-engine/modules/sticky-stack/sticky-stack.php:38`</small>

### `sc_gsap_flag` {#sc_gsap_flag}
*🔌 pluggable*

```php
sc_gsap_flag( $set = false )
```

Per-request flag: "at least one GSAP-animated shortcode has rendered". Gates the wp_footer enqueue so zero GSAP bytes ship on un-animated pages.

<small>Source: `framework/extensions/animation-engine/modules/scroll-motion/includes/scroll-motion-helpers.php:20`</small>

### `sc_gsap_shared_ease_choices` {#sc_gsap_shared_ease_choices}
*🔌 pluggable*

```php
sc_gsap_shared_ease_choices()
```

The shared easing set's Motion design and Spring curves (shortcodes/includes/easing-defs.php) as optgroups for the Easing select, so Scroll Motion offers the same springs as Interactions and Scroll Keyframes. Keys are the shared easing keys; scroll-motion-render.php turns them into CSS for upw-gsap.js.

<small>Source: `framework/extensions/animation-engine/modules/scroll-motion/includes/scroll-motion-settings.php:30`</small>

### `sc_gsap_used` {#sc_gsap_used}
*🔌 pluggable*

```php
sc_gsap_used( $effect = null )
```

Records which GSAP effects rendered on this request, so wp_footer can load the heavier per-effect plugins (e.g. SplitText) ONLY when they're used.

<small>Source: `framework/extensions/animation-engine/modules/scroll-motion/includes/scroll-motion-helpers.php:33`</small>

### `sc_ir_get` {#sc_ir_get}
*🔌 pluggable*

```php
sc_ir_get( $path, $atts, $default = '' )
```

<small>Source: `framework/extensions/animation-engine/shortcodes/interactive-reveal/views/view.php:8`</small>

### `sc_ir_img_url` {#sc_ir_img_url}
*🔌 pluggable*

```php
sc_ir_img_url( $img )
```

Resolve an `upload` option value (array with attachment_id / url) to a URL.

<small>Source: `framework/extensions/animation-engine/shortcodes/interactive-reveal/views/view.php:19`</small>

### `sc_model_viewer_render` {#sc_model_viewer_render}
*🔌 pluggable*

```php
sc_model_viewer_render( $atts )
```

Renders the model-viewer shortcode, resolving the 3D model source from a media pick or pasted URL.

<small>Source: `framework/extensions/animation-engine/shortcodes/model-viewer/views/view.php:21`</small>

### `sc_scroll_loop_flag` {#sc_scroll_loop_flag}
*🔌 pluggable*

```php
sc_scroll_loop_flag( $set = false )
```

Per-request flag: "at least one loop section rendered". Gates the wp_footer enqueue so zero loop bytes ship on pages without a loop group.

<small>Source: `framework/extensions/animation-engine/modules/scroll-loop/includes/scroll-loop-helpers.php:111`</small>

### `sc_scroll_loop_snap_used` {#sc_scroll_loop_snap_used}
*🔌 pluggable*

```php
sc_scroll_loop_snap_used( $set = false )
```

Per-request flag: "at least one loop section requested snapping". Gates loading the separate Lenis Snap build.

<small>Source: `framework/extensions/animation-engine/modules/scroll-loop/includes/scroll-loop-helpers.php:125`</small>

### `sc_seq_frames` {#sc_seq_frames}
*🔌 pluggable*

```php
sc_seq_frames( $atts )
```

Resolve the ordered list of frame URLs from either source.

<small>Source: `framework/extensions/animation-engine/shortcodes/image-sequence/views/view.php:19`</small>

### `sc_svg_draw_color` {#sc_svg_draw_color}
*🔌 pluggable*

```php
sc_svg_draw_color( $label, $kind, $default_hex, $desc = '' )
```

Returns a color option field (compact styling-tab picker or a plain color-picker fallback) for the SVG Draw options.

<small>Source: `framework/extensions/animation-engine/shortcodes/svg-draw/options.php:8`</small>

### `sc_svg_draw_preset` {#sc_svg_draw_preset}
*🔌 pluggable*

```php
sc_svg_draw_preset( $id )
```

Built-in stroke presets — single-colour outline art that draws cleanly.

<small>Source: `framework/extensions/animation-engine/shortcodes/svg-draw/views/view.php:58`</small>

### `sc_svg_draw_render` {#sc_svg_draw_render}
*🔌 pluggable*

```php
sc_svg_draw_render( $atts )
```

Renders the SVG Draw shortcode from its atts, loading the SVG from preset, code, or a path-validated upload.

<small>Source: `framework/extensions/animation-engine/shortcodes/svg-draw/views/view.php:75`</small>

### `sc_svg_draw_sanitize` {#sc_svg_draw_sanitize}
*🔌 pluggable*

```php
sc_svg_draw_sanitize( $svg )
```

Sanitise user-supplied SVG markup before it is echoed inline.

Two-tier: authors who can post raw HTML (`unfiltered_html`) keep full control — they can already
inject arbitrary markup site-wide, so gating them adds nothing. Everyone else (Author /
Contributor) is run through a hardened allow-strip that removes every script-capable / remote-ref
element AND all `on*` event handlers — crucially catching the `&lt;svg/onload=…&gt;` slash-separator
form that a naïve `\son…` strip misses, plus scripted/data: URLs on any remaining ref attribute.

<small>Source: `framework/extensions/animation-engine/shortcodes/svg-draw/views/view.php:27`</small>

### `sc_svg_morph_color` {#sc_svg_morph_color}
*🔌 pluggable*

```php
sc_svg_morph_color( $label, $kind, $default_hex, $desc = '' )
```

Returns a color option field (compact styling-tab picker or a plain color-picker fallback) for the SVG Morph options.

<small>Source: `framework/extensions/animation-engine/shortcodes/svg-morph/options.php:8`</small>

### `sc_svg_morph_extract_path` {#sc_svg_morph_extract_path}
*🔌 pluggable*

```php
sc_svg_morph_extract_path( $svg )
```

Extract the PRIMARY morphable path `d` from SVG markup: the longest `&lt;path&gt;` (a heuristic for the main outline), or a basic shape (circle / rect / polygon / polyline) converted to a path. Only a validated numeric `d` is ever returned — never the raw markup — so this is safe to echo. Complex multi-part art collapses to its largest single outline (morphing needs one shape).

<small>Source: `framework/extensions/animation-engine/shortcodes/svg-morph/views/view.php:63`</small>

### `sc_svg_morph_points_to_path` {#sc_svg_morph_points_to_path}
*🔌 pluggable*

```php
sc_svg_morph_points_to_path( $pts, $close )
```

Curated morph SETS — an ordered sequence of shape keys the element cycles through. Chosen because each pair reads well as a morph. `loopback` closes the cycle (…→ last → first) for a seamless loop.

<small>Source: `framework/extensions/animation-engine/shortcodes/svg-morph/views/view.php:46`</small>

### `sc_svg_morph_render` {#sc_svg_morph_render}
*🔌 pluggable*

```php
sc_svg_morph_render( $atts )
```

Renders the SVG Morph shortcode from its atts, collecting and sanitizing each shape's path and timing.

<small>Source: `framework/extensions/animation-engine/shortcodes/svg-morph/views/view.php:100`</small>

### `sc_svg_morph_shapes` {#sc_svg_morph_shapes}
*🔌 pluggable*

```php
sc_svg_morph_shapes()
```

Built-in morph shapes — single closed paths in a 0–100 box. The runtime samples each into N points, so any of these can morph into any other. Keep each a SINGLE subpath (one M … Z): the sampler walks a continuous outline, so a multi-subpath shape would tear.

<small>Source: `framework/extensions/animation-engine/shortcodes/svg-morph/views/view.php:23`</small>

### `sc_webgl_object_render` {#sc_webgl_object_render}
*🔌 pluggable*

```php
sc_webgl_object_render( $atts )
```

Renders the WebGL Object shortcode, resolving the style preset, image URL, and HEX colors for the Three.js config.

<small>Source: `framework/extensions/animation-engine/shortcodes/webgl-object/views/view.php:21`</small>

### `upw_ae_group_tiles` {#upw_ae_group_tiles}
*🔌 pluggable*

```php
upw_ae_group_tiles( $flat, $cats, $drop = array() )
```

Group a FLAT image-picker choices map into categories for the searchable "tabs" layout used by every module effect picker. The flat list stays the source of truth (a module just adds a new tile to it); categorisation is a thin map over it.

Any id not named in $cats (and not dropped) is appended to a final "More" group,
              so a newly-added effect is surfaced rather than silently lost.

| Parameter | Type | Description |
| --- | --- | --- |
| `$flat` | `array` | Ordered map of id =&gt; tile (as built by a module's tile helper). |
| `$cats` | `array` | Ordered map of group_key =&gt; array( 'label' =&gt; .., 'ids' =&gt; array( id, .. ) ). |
| `$drop` | `array` | Choice ids to omit entirely (e.g. a redundant 'none' tile). |

**Returns** `array` Grouped choices ( group_key =&gt; array( 'label' =&gt; .., 'choices' =&gt; array( id =&gt; tile ) ) ).

<small>Source: `framework/extensions/animation-engine/includes/theme-settings.php:50`</small>

### `upw_anim_asset_ver` {#upw_anim_asset_ver}
*🔌 pluggable*

```php
upw_anim_asset_ver( $ver, $abs )
```

Version + filemtime cache-buster for a file that exists (else the bare version).

<small>Source: `framework/extensions/animation-engine/includes/asset-loader.php:152`</small>

### `upw_anim_diagnose_post` {#upw_anim_diagnose_post}
*🔌 pluggable*

```php
upw_anim_diagnose_post( $post_id )
```

Walks a post's page-builder tree and reports which animation-engine fields are active on each element.

**Returns** `array` &#123; key: string\|null, elements: [ &#123; type, active: [ 'fid'=&gt;value, … ], count &#125; ], total_active, all_on_signature: bool &#125;

<small>Source: `framework/extensions/animation-engine/includes/animation-diagnostics.php:60`</small>

### `upw_anim_diagnostics_render_page` {#upw_anim_diagnostics_render_page}
*🔌 pluggable*

```php
upw_anim_diagnostics_render_page()
```

Renders the animation diagnostics admin page, handling the per-post reset action.

<small>Source: `framework/extensions/animation-engine/includes/animation-diagnostics.php:145`</small>

### `upw_anim_engine_setting` {#upw_anim_engine_setting}
*🔌 pluggable*

```php
upw_anim_engine_setting( $key, $default = '' )
```

Read a global Animation Engine setting (theme-scoped). Modules use this to honour the engine's global policy (e.g. reduced motion, disable-on-mobile).

| Parameter | Type | Description |
| --- | --- | --- |
| `$key` | `string` | Leaf id inside the `animation_engine` multi (e.g. 'respect_reduced_motion'). |
| `$default` | `mixed` | Returned when unset. |

**Returns** `mixed`

<small>Source: `framework/extensions/animation-engine/includes/theme-settings.php:208`</small>

### `upw_anim_engine_settings_section` {#upw_anim_engine_settings_section}
*🔌 pluggable*

```php
upw_anim_engine_settings_section()
```

The "Animations" nav section: a box → group of global engine options, plus a per-module area. Returns the section keyed `animation_engine_container`.

<small>Source: `framework/extensions/animation-engine/includes/theme-settings.php:86`</small>

### `upw_anim_field_defs` {#upw_anim_field_defs}
*🔌 pluggable*

```php
upw_anim_field_defs()
```

picker id + off value per animation field, from the live field definitions. Cached per request.

<small>Source: `framework/extensions/animation-engine/includes/animation-diagnostics.php:20`</small>

### `upw_anim_guide_enqueue` {#upw_anim_guide_enqueue}
*🔌 pluggable*

```php
upw_anim_guide_enqueue()
```

Shared enqueue for the Animation Engine authoring-guide HUD (window.upwAnimGuide + its CSS). Used by the Scroll Choreography engine and the Model Viewer so both guides look and behave identically and co-stack. The shared handles mean it loads exactly once per page however many guided elements appear. Cache-busted on file mtime so an edit is picked up on a normal reload.

<small>Source: `framework/extensions/animation-engine/includes/anim-guide/anim-guide-assets.php:12`</small>

### `upw_anim_pb_key` {#upw_anim_pb_key}
*🔌 pluggable*

```php
upw_anim_pb_key()
```

The page-builder option key (for fw_get_db_post_option / fw_set_db_post_option).

<small>Source: `framework/extensions/animation-engine/includes/animation-diagnostics.php:43`</small>

### `upw_anim_raf_handle` {#upw_anim_raf_handle}
*🔌 pluggable*

```php
upw_anim_raf_handle()
```

Register + enqueue the shared frame scheduler (static/js/upw-raf.js) once per request and return its handle, so modules whose JS uses window.upwAnimRaf can depend on it. One rAF loop drives every subscribed animation and pauses while the tab is hidden.

<small>Source: `framework/extensions/animation-engine/includes/asset-loader.php:83`</small>

### `upw_anim_register_assets` {#upw_anim_register_assets}
*🔌 pluggable*

```php
upw_anim_register_assets( $module, $args )
```

Declare a module's on-demand asset layout (call once, at module load).

<small>Source: `framework/extensions/animation-engine/includes/asset-loader.php:48`</small>

### `upw_anim_reset_post` {#upw_anim_reset_post}
*🔌 pluggable*

```php
upw_anim_reset_post( $post_id )
```

Reset EVERY element's animation values to their off/none default. Returns count of atts reset.

<small>Source: `framework/extensions/animation-engine/includes/animation-diagnostics.php:98`</small>

### `upw_anim_scroll_handle` {#upw_anim_scroll_handle}
*🔌 pluggable*

```php
upw_anim_scroll_handle( $split = false )
```

Register + enqueue the engine's own scroll core (static/js/upw-scroll.js: scroll triggers, pinning, tweens on the browser's Web Animations, timelines; window.upwScroll) once per request and return its handle. With $split, also the text splitter (static/js/upw-split.js, window.upwSplit) and return its handle instead (it depends on nothing, the caller depends on both). Roadmap Phase 9: the engine's scroll motion no longer needs GSAP.

<small>Source: `framework/extensions/animation-engine/includes/asset-loader.php:106`</small>

### `upw_anim_slider` {#upw_anim_slider}
*🔌 pluggable*

```php
upw_anim_slider( $label, $val, $min, $max, $step, $desc = '' )
```

A `slider` option field: value + min/max/step, plus an optional description.

**Returns** `array` Unyson option definition.

<small>Source: `framework/extensions/animation-engine/includes/module-helpers.php:20`</small>

### `upw_anim_use_asset` {#upw_anim_use_asset}
*🔌 pluggable*

```php
upw_anim_use_asset( $module, $style )
```

Record that $module used $style on this request → its partial(s) get enqueued.

<small>Source: `framework/extensions/animation-engine/includes/asset-loader.php:133`</small>

### `upw_anim_used_styles` {#upw_anim_used_styles}
*🔌 pluggable*

```php
upw_anim_used_styles( $module )
```

The distinct styles a module emitted this request (for tests / conditionals).

<small>Source: `framework/extensions/animation-engine/includes/asset-loader.php:144`</small>

### `upw_bg_color_field` {#upw_bg_color_field}
*🔌 pluggable*

```php
upw_bg_color_field( $label, $kind, $default_hex, $desc = '' )
```

Builds a background-effect color-picker field, delegating to the shared color helper when available.

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-helpers.php:48`</small>

### `upw_bg_containers` {#upw_bg_containers}
*🔌 pluggable*

```php
upw_bg_containers()
```

Shortcode tags that get the Background Effect option.

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-helpers.php:41`</small>

### `upw_bg_css_color` {#upw_bg_css_color}
*🔌 pluggable*

```php
upw_bg_css_color( $val, $fallback )
```

Resolve a preset/custom color to a CSS string (var() for presets, live-linked).

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-helpers.php:60`</small>

### `upw_bg_effect_config` {#upw_bg_effect_config}
*🔌 pluggable*

```php
upw_bg_effect_config( $effect, $o )
```

Resolve ONE background effect + its options into a render config: the data-attrs the JS engine reads + any CSS-var `style` string. Shared by the wrapper filter (single effect on the wrapper) and the layer stack (multiple effects → one child layer each). Returns array( 'attrs' =&gt; [ 'data-bg-*' =&gt; v ], 'style' =&gt; '' ).

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-render.php:26`</small>

### `upw_bg_effects` {#upw_bg_effects}
*🔌 pluggable*

```php
upw_bg_effects()
```

Returns the list of available background effect ids.

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-helpers.php:26`</small>

### `upw_bg_enabled` {#upw_bg_enabled}
*🔌 pluggable*

```php
upw_bg_enabled()
```

Animation Engine — Animated Backgrounds module: helpers.

Setting reader, the enable flag / used flag, the effect + container registries, and the
color field / color-resolver helpers. Loaded first by backgrounds.php (the settings + render
parts depend on these). All wrapped in function_exists guards.

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-helpers.php:14`</small>

### `upw_bg_field` {#upw_bg_field}
*🔌 pluggable*

```php
upw_bg_field()
```

Build the shared "Background Effect" multi-picker (37 effect tiles + per-effect params). Reused by BOTH the Animations-tab card (below) AND the theme's PAGE-level page-wide background option, so the picker is defined once. Carries `anim_meta` (inert outside the animation-stack container).

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-settings.php:24`</small>

### `upw_bg_hex` {#upw_bg_hex}
*🔌 pluggable*

```php
upw_bg_hex( $val, $fallback )
```

Resolve a preset/custom color to a real hex (canvas can't use var()).

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-helpers.php:71`</small>

### `upw_bg_page_host` {#upw_bg_page_host}
*🔌 pluggable*

```php
upw_bg_page_host( $slots, $fixed = true )
```

Build a PAGE-WIDE background host — a full-viewport element (fixed by default, so content scrolls over a still ambient scene; or absolute for a page-height parallax) carrying the same `data-bg` / `data-bg-layers` the JS engine reads. Used by the theme's Page Settings → Animations tab. $slots = an ordered list of multi-picker values (`[ 'effect'=&gt;'snow', 'snow'=&gt;[…] ]`). Records each used style so its partial ships. Returns '' when nothing renders (module off / no valid effect). Escaping is done here (manual attributes), so it is NOT passed through fw_attr_to_html — a single esc_attr on the JSON is correct.

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-render.php:246`</small>

### `upw_bg_prune_from_stack` {#upw_bg_prune_from_stack}
*🔌 pluggable*

```php
upw_bg_prune_from_stack( &$options )
```

<small>Source: `framework/extensions/animation-engine/modules/backgrounds/includes/backgrounds-settings.php:311`</small>

### `upw_color_field` {#upw_color_field}
*🔌 pluggable*

```php
upw_color_field( $label, $kind = 'bg', $default_hex = '', $desc = '' )
```

Build a color option using the shortcodes Styling-tab preset selector (predefined-colors-color-picker-compact) instead of a raw color-picker, so element colors stay tied to the theme palette. Falls back to a plain color-picker if the helper isn't available (engine without shortcodes).

<small>Source: `framework/extensions/animation-engine/modules/hover/includes/hover-helpers.php:47`</small>

### `upw_color_shift_enabled` {#upw_color_shift_enabled}
*🔌 pluggable*

```php
upw_color_shift_enabled()
```

Global master switch — the single choke point (defaults to enabled, like every other module).

<small>Source: `framework/extensions/animation-engine/modules/scroll-color-shift/scroll-color-shift.php:35`</small>

### `upw_color_shift_flag` {#upw_color_shift_flag}
*🔌 pluggable*

```php
upw_color_shift_flag( $set = false )
```

Tracks (and optionally sets) whether the Scroll Color Shift feature was used on the current request.

<small>Source: `framework/extensions/animation-engine/modules/scroll-color-shift/scroll-color-shift.php:47`</small>

### `upw_confetti_enabled` {#upw_confetti_enabled}
*🔌 pluggable*

```php
upw_confetti_enabled()
```

Animation Engine — Confetti module.

Fires a celebratory particle burst from an element on a trigger (scroll-into-view, click, page
load or hover) — confetti, stars, fireworks, streamers, hearts or snow. Per-element (attaches from
the Animations tab). One shared full-viewport &lt;canvas&gt; renders every burst; pure Canvas 2D, no
library. Honours "reduce motion" (no burst) and loads only on pages that use it.

Saved value shape (multi-picker, picker id `style`):
  [ 'style' =&gt; 'none'|'&lt;style&gt;', '&lt;style&gt;' =&gt; [ trigger, count, spread, power, duration, palette, replay ] ]

<small>Source: `framework/extensions/animation-engine/modules/confetti/confetti.php:18`</small>

### `upw_confetti_palettes` {#upw_confetti_palettes}
*🔌 pluggable*

```php
upw_confetti_palettes()
```

Valid palette keys (shared by the select + the wrapper-filter validation).

<small>Source: `framework/extensions/animation-engine/modules/confetti/confetti.php:87`</small>

### `upw_confetti_style_groups` {#upw_confetti_style_groups}
*🔌 pluggable*

```php
upw_confetti_style_groups()
```

Group label =&gt; ordered style keys — organises the picker into tabs.

<small>Source: `framework/extensions/animation-engine/modules/confetti/confetti.php:74`</small>

### `upw_confetti_styles` {#upw_confetti_styles}
*🔌 pluggable*

```php
upw_confetti_styles()
```

Flat key =&gt; label of EVERY style — the source of truth for validation + the one runtime.

<small>Source: `framework/extensions/animation-engine/modules/confetti/confetti.php:30`</small>

### `upw_cs_resolve_color` {#upw_cs_resolve_color}
*🔌 pluggable*

```php
upw_cs_resolve_color( $val )
```

Animation Engine — Scroll Color Shift module (Section-level).

Give each Section a target background (and optional text) colour; as the visitor scrolls, the
PAGE background smoothly morphs from one section's colour to the next — the agency-site
"scroll colour shift". Section-only (injected into the Section's Animations tab, like Scroll Loop
/ Sticky Stack). One passive, rAF-throttled scroll check picks the section crossing the viewport
middle and transitions `body` colours. No library. Loads only on pages that use it.

Saved value shape (multi-picker, picker id `mode`):
  [ 'mode' =&gt; 'off'|'shift', 'shift' =&gt; [ bg_color, text_color, duration ] ]

Best on full-bleed, transparent sections (so the morphing page colour shows through).

<small>Source: `framework/extensions/animation-engine/modules/scroll-color-shift/scroll-color-shift.php:21`</small>

### `upw_cursor_font_props` {#upw_cursor_font_props}
*🔌 pluggable*

```php
upw_cursor_font_props( $wf )
```

A typography-v2 value → JS style props, and enqueue its Google font if one is chosen. Shared by the Word Trail and Contextual Label styles.

<small>Source: `framework/extensions/animation-engine/modules/cursor/includes/cursor-helpers.php:83`</small>

### `upw_cursor_setting` {#upw_cursor_setting}
*🔌 pluggable*

```php
upw_cursor_setting( $key, $default = '' )
```

Read a Cursor setting from the theme-scoped `animation_cursor` bucket.

<small>Source: `framework/extensions/animation-engine/modules/cursor/includes/cursor-helpers.php:15`</small>

### `upw_cursor_styles` {#upw_cursor_styles}
*🔌 pluggable*

```php
upw_cursor_styles()
```

style-id =&gt; label. Single source of truth for the picker + validation.

<small>Source: `framework/extensions/animation-engine/modules/cursor/includes/cursor-helpers.php:29`</small>

### `upw_effects_recursive_unset` {#upw_effects_recursive_unset}
*🔌 pluggable*

```php
upw_effects_recursive_unset( &$arr, $key )
```

Recursively removes every occurrence of a given key from a nested array, by reference.

<small>Source: `framework/extensions/animation-engine/includes/effects-control.php:51`</small>

### `upw_flip_card_enabled` {#upw_flip_card_enabled}
*🔌 pluggable*

```php
upw_flip_card_enabled()
```

Returns whether the Flip Card module is enabled in Theme Settings (defaults to enabled).

<small>Source: `framework/extensions/animation-engine/modules/flip-card/includes/flip-card-helpers.php:30`</small>

### `upw_flip_card_flag` {#upw_flip_card_flag}
*🔌 pluggable*

```php
upw_flip_card_flag( $set = false )
```

Static used-flag for Flip Card; sets it when passed true and returns whether the module was used on the page.

<small>Source: `framework/extensions/animation-engine/modules/flip-card/includes/flip-card-helpers.php:42`</small>

### `upw_flip_card_options` {#upw_flip_card_options}
*🔌 pluggable*

```php
upw_flip_card_options()
```

The shared settings group revealed under every flip style.

<small>Source: `framework/extensions/animation-engine/modules/flip-card/includes/flip-card-helpers.php:67`</small>

### `upw_flip_card_styles` {#upw_flip_card_styles}
*🔌 pluggable*

```php
upw_flip_card_styles()
```

Animation Engine — 3D Flip Card module: helpers.

The setting reader (upw_flip_card_enabled), the used-on-this-page flag (upw_flip_card_flag),
the flip-style registry (upw_flip_card_styles), the color resolver (upw_flip_resolve_color),
and the shared back-face options group (upw_flip_card_options). Loaded first — the settings +
render parts depend on it.

<small>Source: `framework/extensions/animation-engine/modules/flip-card/includes/flip-card-helpers.php:15`</small>

### `upw_flip_resolve_color` {#upw_flip_resolve_color}
*🔌 pluggable*

```php
upw_flip_resolve_color( $val )
```

Resolve a color value (compact-color array or legacy string) to a CSS color.

<small>Source: `framework/extensions/animation-engine/modules/flip-card/includes/flip-card-helpers.php:53`</small>

### `upw_frame_zip_clear` {#upw_frame_zip_clear}
*🔌 pluggable*

```php
upw_frame_zip_clear( $dir )
```

Removes one zip's unpacked frames (only the files this code writes).

<small>Source: `framework/extensions/animation-engine/includes/frame-zip.php:157`</small>

### `upw_frame_zip_dir` {#upw_frame_zip_dir}
*🔌 pluggable*

```php
upw_frame_zip_dir( $attachment_id )
```

array( path, url ) of one zip's unpacked frames.

<small>Source: `framework/extensions/animation-engine/includes/frame-zip.php:19`</small>

### `upw_frame_zip_frames` {#upw_frame_zip_frames}
*🔌 pluggable*

```php
upw_frame_zip_frames( $attachment_id )
```

The ordered frame URLs of a zip attachment, unpacking it the first time.

**Returns** `string[]\|WP_Error`

<small>Source: `framework/extensions/animation-engine/includes/frame-zip.php:38`</small>

### `upw_frame_zip_limits` {#upw_frame_zip_limits}
*🔌 pluggable*

```php
upw_frame_zip_limits()
```

Filterable caps: frames per zip, MB per frame, MB in all (unpacked).

<small>Source: `framework/extensions/animation-engine/includes/frame-zip.php:27`</small>

### `upw_frame_zip_unpack` {#upw_frame_zip_unpack}
*🔌 pluggable*

```php
upw_frame_zip_unpack( $zip_path, $dest )
```

Unpacks a zip's pictures as 0001.webp, 0002.webp… in natural order of their names in the zip.

**Returns** `string[]\|WP_Error` the written file names, in order.

<small>Source: `framework/extensions/animation-engine/includes/frame-zip.php:91`</small>

### `upw_fwm_fx_ids` {#upw_fwm_fx_ids}
*🔌 pluggable*

```php
upw_fwm_fx_ids()
```

The effect ids this extension owns.

<small>Source: `framework/extensions/animation-engine/includes/footer-wordmark-effects.php:25`</small>

### `upw_fwm_fx_runtime_conf` {#upw_fwm_fx_runtime_conf}

```php
upw_fwm_fx_runtime_conf( $fx, $s )
```

Map an effect's saved settings to the compact runtime config the JS/CSS consume.

<small>Source: `framework/extensions/animation-engine/includes/footer-wordmark-effects.php:121`</small>

### `upw_get_color_shift_fields` {#upw_get_color_shift_fields}
*🔌 pluggable*

```php
upw_get_color_shift_fields()
```

The Scroll Color Shift control (a compact popover multi-picker).

<small>Source: `framework/extensions/animation-engine/modules/scroll-color-shift/scroll-color-shift.php:58`</small>

### `upw_gsap_critical_css` {#upw_gsap_critical_css}
*🔌 pluggable*

```php
upw_gsap_critical_css()
```

Prints the tiny in-head critical CSS that hides `.upw-g-pending` GSAP entrance elements to prevent FOUC.

<small>Source: `framework/extensions/animation-engine/modules/scroll-motion/includes/scroll-motion-render.php:58`</small>

### `upw_gsap_effects` {#upw_gsap_effects}
*🔌 pluggable*

```php
upw_gsap_effects()
```

Canonical Scroll-Motion effect list — the SINGLE source of truth for the effect KEYS + labels. The picker tiles (settings.php) and the render-time allow-list (render.php) both derive from this, so those two can never drift again (the drift is what shipped the data-upw-g-each stagger bug). The tile SVG slug is the key with `_` -&gt; `-`. NOTE: the JS BUILDERS map (upw-gsap.js) implements each key and must carry the SAME keys (it can't share a PHP literal) — keep it in step. `custom` (the code snippet) is handled separately (own tile + gated runtime), so it is NOT listed here.

**Returns** `array&lt;string,string&gt;` key =&gt; translated label, in tile order.

<small>Source: `framework/extensions/animation-engine/modules/scroll-motion/includes/scroll-motion-helpers.php:51`</small>

### `upw_gsap_snippets_gate` {#upw_gsap_snippets_gate}
*🔌 pluggable*

```php
upw_gsap_snippets_gate()
```

Emits the window.upwSnippetsOK flag in the footer only when the singular's author and last editor both have unfiltered_html.

<small>Source: `framework/extensions/animation-engine/modules/scroll-motion/includes/scroll-motion-render.php:29`</small>

### `upw_hover_apply_instances` {#upw_hover_apply_instances}
*🔌 pluggable*

```php
upw_hover_apply_instances( $attr, $instances )
```

Applies hover effect instances onto a wrapper's attr array, adding classes, data-hover-* attrs, CSS vars, and asset records.

<small>Source: `framework/extensions/animation-engine/modules/hover/includes/hover-render.php:25`</small>

### `upw_hover_collection_item_attr` {#upw_hover_collection_item_attr}
*🔌 pluggable*

```php
upw_hover_collection_item_attr( $atts )
```

Builds the hover-effect attr array for a single collection item, or empty if hover is disabled or has no instances.

<small>Source: `framework/extensions/animation-engine/modules/hover/includes/hover-render.php:365`</small>

### `upw_hover_color` {#upw_hover_color}
*🔌 pluggable*

```php
upw_hover_color( $val )
```

Resolve a preset-or-custom color value (from upw_color_field) to a CSS color string: a preset → var(--color-&#123;slug&#125;) (live-linked to Theme Settings); a custom color → its hex; a legacy plain string → passed through.

<small>Source: `framework/extensions/animation-engine/modules/hover/includes/hover-helpers.php:70`</small>

### `upw_hover_effects` {#upw_hover_effects}
*🔌 pluggable*

```php
upw_hover_effects()
```

The valid hover-effect ids — single source of truth for emit + wrapper checks.

<small>Source: `framework/extensions/animation-engine/modules/hover/includes/hover-helpers.php:28`</small>

### `upw_hover_enabled` {#upw_hover_enabled}
*🔌 pluggable*

```php
upw_hover_enabled()
```

Global master switch (Theme Settings → Animations → Interactions).

<small>Source: `framework/extensions/animation-engine/modules/hover/includes/hover-helpers.php:16`</small>

### `upw_hover_instances` {#upw_hover_instances}
*🔌 pluggable*

```php
upw_hover_instances( $atts )
```

Collect every hover instance saved on an element — the base `interaction` plus any `interaction__N` slots (multi-instance). Returns a list of [ 'effect' =&gt; key, 'settings' =&gt; array ] for the active ones only, so a user can combine several hover effects (Lift + Ripple, …) on one element.

<small>Source: `framework/extensions/animation-engine/modules/hover/includes/hover-helpers.php:98`</small>

### `upw_hover_scope` {#upw_hover_scope}
*🔌 pluggable*

```php
upw_hover_scope( $atts )
```

Hover target scope for an element: 'each' (per-item, only the hovered card reacts) or 'whole'. Defaults to 'each' so collections light up per card. Meaningful only on collection elements.

| Parameter | Type | Description |
| --- | --- | --- |
| `$atts` | `array` | — |

**Returns** `string` 'each'\|'whole'

<small>Source: `framework/extensions/animation-engine/modules/hover/includes/hover-render.php:354`</small>

### `upw_hscroll_enabled` {#upw_hscroll_enabled}
*🔌 pluggable*

```php
upw_hscroll_enabled()
```

Returns whether the Horizontal Scroll module is enabled in Theme Settings (defaults to enabled).

<small>Source: `framework/extensions/animation-engine/modules/horizontal-scroll/horizontal-scroll.php:22`</small>

### `upw_hscroll_styles` {#upw_hscroll_styles}
*🔌 pluggable*

```php
upw_hscroll_styles()
```

The valid horizontal-scroll style keys (shared by the wrapper filter + needs-wrapper).

<small>Source: `framework/extensions/animation-engine/modules/horizontal-scroll/horizontal-scroll.php:34`</small>

### `upw_interactions_action_compile` {#upw_interactions_action_compile}
*🔌 pluggable*

```php
upw_interactions_action_compile( $action, $st )
```

The compact keys of a Set / Lottie / Rive step (roadmap 6b, 6c), or [] when it has nothing usable. set → sk (show|hide|class_add|class_remove|class_toggle|z_index|pointer_off|pointer_on), sv lottie → lo (play|reverse|pause|stop|frame|segment), lf, lt (frames) rive → ro (play|pause|trigger|input), rn (name), rv (number or boolean) burst → bk (mix|ring|sparks|lines|confetti), bn (count), br (radius px), bc (colour)

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-more.php:205`</small>

### `upw_interactions_colour` {#upw_interactions_colour}
*🔌 pluggable*

```php
upw_interactions_colour( $c )
```

A CSS colour from a colour picker, or '' (hex, rgb[a], hsl[a], transparent, or a var(--…) preset).

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-more.php:85`</small>

### `upw_interactions_compile` {#upw_interactions_compile}
*🔌 pluggable*

```php
upw_interactions_compile( $value )
```

Turn one saved Interactions value into the compact runtime config, or null when it is off / empty.

**Returns** `array\|null` [ 't' =&gt; trigger, 'again'\|'leave'\|'offset' =&gt; …, 's' =&gt; [ step, … ] ]

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-helpers.php:47`</small>

### `upw_interactions_ease_css` {#upw_interactions_ease_css}
*🔌 pluggable*

```php
upw_interactions_ease_css( $key )
```

A saved easing value as a CSS timing function. The older short keys keep their exact curves; every other value goes through the shared easing set (springs, the Motion design curves, a custom cubic-bezier). Unknown or "Default" = Smooth stop.

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-more.php:158`</small>

### `upw_interactions_ease_field` {#upw_interactions_ease_field}
*🔌 pluggable*

```php
upw_interactions_ease_field( $value, $label = null )
```

The shared easing picker (springs, Motion design curves, a custom cubic-bezier), or the old select without it.

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-more.php:171`</small>

### `upw_interactions_eases` {#upw_interactions_eases}
*🔌 pluggable*

```php
upw_interactions_eases()
```

Easing choices: key =&gt; CSS timing function.

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-helpers.php:14`</small>

### `upw_interactions_modes` {#upw_interactions_modes}
*🔌 pluggable*

```php
upw_interactions_modes()
```

The triggers, in inserter order.

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-helpers.php:7`</small>

### `upw_interactions_more_compile` {#upw_interactions_more_compile}
*🔌 pluggable*

```php
upw_interactions_more_compile( $more )
```

The compact keys of a "More properties" value (only those that change something), or [].

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-more.php:99`</small>

### `upw_interactions_more_field` {#upw_interactions_more_field}
*🔌 pluggable*

```php
upw_interactions_more_field()
```

Interactions + States — "More properties" (roadmap 6a): size, corner radius, skew, 3D tilt, colours, filters and a clip reveal, on top of Move / Scale / Rotate / Opacity / Blur.

An inline multi-picker (None / On) under each step and each state, so the fields stay on the form
(and keep their values) while hidden, and switching back to None turns them off without losing them.

Saved value: [ 'mode' =&gt; 'off'|'on', 'on' =&gt; [ width, height, radius, skew_x, skew_y, rotate_x, rotate_y,
  background, color, border_color, brightness, contrast, saturate, grayscale, clip, clip_amount ] ]
Compiled (merged into the step / state, only what differs from "leave it as it is"):
  w, h, rad (px) · skx, sky, rx, ry (deg) · bg, fg, bc (CSS colours) · br, ct, sa (%, 100 = as is),
  gs (%) · cs (l|r|t|b|c) + ca (% hidden).

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-more.php:20`</small>

### `upw_interactions_num` {#upw_interactions_num}
*🔌 pluggable*

```php
upw_interactions_num( $arr, $key, $def, $min, $max )
```

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-helpers.php:26`</small>

### `upw_interactions_of` {#upw_interactions_of}
*🔌 pluggable*

```php
upw_interactions_of( $atts )
```

Every Interactions instance on an element (the card is multi: `upw_interactions`, `__2`).

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-helpers.php:246`</small>

### `upw_interactions_selector` {#upw_interactions_selector}
*🔌 pluggable*

```php
upw_interactions_selector( $s )
```

Keep a user CSS selector to characters a selector can hold (no markup, no braces).

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-helpers.php:34`</small>

### `upw_interactions_step_options` {#upw_interactions_step_options}
*🔌 pluggable*

```php
upw_interactions_step_options( $d, $first )
```

The options of one step. $d = this step's defaults (each trigger starts with a useful first step).

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-settings.php:9`</small>

### `upw_interactions_steps_field` {#upw_interactions_steps_field}
*🔌 pluggable*

```php
upw_interactions_steps_field( $first )
```

Steps 1–3 as tabs (the Live Editor adds a “Pick on the page” button beside each selector). $first = defaults for step 1; later steps start "Not used".

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-settings.php:162`</small>

### `upw_ix_preset_choices` {#upw_ix_preset_choices}
*🔌 pluggable*

```php
upw_ix_preset_choices()
```

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-presets.php:32`</small>

### `upw_ix_preset_clean` {#upw_ix_preset_clean}
*🔌 pluggable*

```php
upw_ix_preset_clean( $value )
```

A value fit to be a preset: an Interactions value that compiles to something, and not itself a reference to a saved one. Returns the value, or null.

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-presets.php:46`</small>

### `upw_ix_preset_get` {#upw_ix_preset_get}
*🔌 pluggable*

```php
upw_ix_preset_get( $id )
```

A preset's saved Interaction value, or null.

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-presets.php:25`</small>

### `upw_ix_preset_save` {#upw_ix_preset_save}
*🔌 pluggable*

```php
upw_ix_preset_save( $name, $value )
```

Save (or replace) a preset by name. Returns its id, or '' when the value is not a usable Interaction.

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-presets.php:58`</small>

### `upw_ix_presets` {#upw_ix_presets}
*🔌 pluggable*

```php
upw_ix_presets()
```

Saved Interactions (roadmap 6g): a library of named Interactions, used by any element (Interactions card → "A saved Interaction"), live-linked: saving a preset again under the same name changes it everywhere it is used.

Saved from the Live Editor (Interaction timeline → Save as preset), listed in Theme Settings → Site-wide UX →
Interactions, with Import / Export: a JSON file (every preset, every setting) and a CSV (one row per preset,
its full value as JSON in a column), both of which import back unchanged.

Option `upw_ix_presets`: [ id =&gt; [ 'name' =&gt; …, 'value' =&gt; &lt;a saved upw_interactions value&gt;, 'updated' =&gt; time ] ].

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-presets.php:17`</small>

### `upw_ix_presets_import` {#upw_ix_presets_import}
*🔌 pluggable*

```php
upw_ix_presets_import( $rows )
```

Merge presets from an export (the JSON file, or the CSV's rows decoded). Same id = replaced.

**Returns** `int` how many were imported

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-presets.php:77`</small>

### `upw_ix_sitewide_collect` {#upw_ix_sitewide_collect}
*🔌 pluggable*

```php
upw_ix_sitewide_collect( $post_id )
```

Re-read one post's builder content and store (or drop) its site-wide interactions.

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-sitewide.php:22`</small>

### `upw_ix_sitewide_for_request` {#upw_ix_sitewide_for_request}
*🔌 pluggable*

```php
upw_ix_sitewide_for_request()
```

The site-wide interactions this front-end page should wire (published sources, not this page's own).

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-sitewide.php:81`</small>

### `upw_kinetic_preset_enabled` {#upw_kinetic_preset_enabled}
*🔌 pluggable*

```php
upw_kinetic_preset_enabled()
```

<small>Source: `framework/extensions/animation-engine/modules/kinetic-preset/kinetic-preset.php:26`</small>

### `upw_kp_presets` {#upw_kp_presets}
*🔌 pluggable*

```php
upw_kp_presets()
```

Animation Engine — Kinetic Scenes preset module: the presets a page element can use, by group.

GENERATED from the Kinetic Scenes player's preset catalogue (packages/player/src/presets/catalog.ts): each entry is
id =&gt; array( label, default length in seconds, has an in/out direction ). Presets that need a scene (another
layer, sound, a picture's pixels, keyframes) are left out. Regenerate when the catalogue changes.

<small>Source: `framework/extensions/animation-engine/modules/kinetic-preset/includes/kinetic-preset-presets.php:14`</small>

### `upw_kp_value` {#upw_kp_value}
*🔌 pluggable*

```php
upw_kp_value( $atts )
```

The element's preset settings, cleaned, or null when none is set.

<small>Source: `framework/extensions/animation-engine/modules/kinetic-preset/includes/kinetic-preset-render.php:17`</small>

### `upw_layout_compile` {#upw_layout_compile}
*🔌 pluggable*

```php
upw_layout_compile( $value )
```

The runtime config of a Layout Animation value, or null when it is off.

<small>Source: `framework/extensions/animation-engine/modules/layout-animation/layout-animation.php:94`</small>

### `upw_marquee_enabled` {#upw_marquee_enabled}
*🔌 pluggable*

```php
upw_marquee_enabled()
```

Animation Engine — Marquee module: helpers.

The enabled-state reader, the per-page "used" flag, and the slider field factory. Loaded first
by marquee.php (the settings + render parts depend on these). All wrapped in function_exists
guards for partial-upgrade double-load safety.

<small>Source: `framework/extensions/animation-engine/modules/marquee/includes/marquee-helpers.php:14`</small>

### `upw_marquee_flag` {#upw_marquee_flag}
*🔌 pluggable*

```php
upw_marquee_flag( $set = false )
```

Static used-flag for Marquee; sets it when passed true and returns whether the module was used on the page.

<small>Source: `framework/extensions/animation-engine/modules/marquee/includes/marquee-helpers.php:26`</small>

### `upw_model_content_ok` {#upw_model_content_ok}
*🔌 pluggable*

```php
upw_model_content_ok( $ext, $file )
```

Cheap content sanity-check before we override WordPress's finfo veto — so the bypass only ever applies to a file that really is a glTF model, not anything that merely ends in .glb/.gltf. - .glb → binary glTF; the first 4 bytes are the magic "glTF" (0x676C5446). - .gltf → a JSON document; the first non-whitespace byte must be "&#123;".

<small>Source: `framework/extensions/animation-engine/includes/glb-upload.php:38`</small>

### `upw_motion_path_all_modes` {#upw_motion_path_all_modes}
*🔌 pluggable*

```php
upw_motion_path_all_modes()
```

Returns all motion-path mode keys — the shape preset keys plus 'custom'.

<small>Source: `framework/extensions/animation-engine/modules/motion-path/includes/motion-path-helpers.php:97`</small>

### `upw_motion_path_enabled` {#upw_motion_path_enabled}
*🔌 pluggable*

```php
upw_motion_path_enabled()
```

Animation Engine — Motion Path module: helpers.

The global master-switch reader, the per-request used-flag path, and the preset path library
(each entry is a normalized SVG `d` in a 0..100 box + a viewBox). Loaded first by
motion-path.php — the settings + render parts depend on these. All function_exists-guarded.

<small>Source: `framework/extensions/animation-engine/modules/motion-path/includes/motion-path-helpers.php:14`</small>

### `upw_motion_path_presets` {#upw_motion_path_presets}
*🔌 pluggable*

```php
upw_motion_path_presets()
```

The built-in path shapes. Each `d` lives in a normalized 0..100 × 0..100 box; the runtime scales it to the element's chosen Path size (px) and moves the element RELATIVE to its first point, so it starts at its natural layout position and travels the shape from there.

**Returns** `array&lt;string,array&#123;label:string,d:string&#125;&gt;`

<small>Source: `framework/extensions/animation-engine/modules/motion-path/includes/motion-path-helpers.php:32`</small>

### `upw_motion_path_shape_keys` {#upw_motion_path_shape_keys}
*🔌 pluggable*

```php
upw_motion_path_shape_keys()
```

Returns the keys of the built-in motion-path shape presets.

<small>Source: `framework/extensions/animation-engine/modules/motion-path/includes/motion-path-helpers.php:90`</small>

### `upw_motion_sequence_enabled` {#upw_motion_sequence_enabled}
*🔌 pluggable*

```php
upw_motion_sequence_enabled()
```

Returns whether the Motion Sequence module is enabled in Theme Settings (defaults to enabled).

<small>Source: `framework/extensions/animation-engine/modules/motion-sequence/motion-sequence.php:23`</small>

### `upw_mq_slider` {#upw_mq_slider}
*🔌 pluggable*

```php
upw_mq_slider( $label, $val, $min, $max, $step, $desc = '' )
```

Builds a marquee slider option field by delegating to the shared upw_anim_slider builder.

<small>Source: `framework/extensions/animation-engine/modules/marquee/includes/marquee-helpers.php:37`</small>

### `upw_page_timelines_class` {#upw_page_timelines_class}

```php
upw_page_timelines_class( $v )
```

A class target (".card"): every element with that class (Animation Creator A3).

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:36`</small>

### `upw_page_timelines_clean` {#upw_page_timelines_clean}

```php
upw_page_timelines_clean( $list )
```

Checks and trims a list of timelines (from Kinetic Scenes, an import or a file): keeps only known fields, in range.

| Parameter | Type | Description |
| --- | --- | --- |
| `$list` | `mixed` | — |

**Returns** `array`

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:80`</small>

### `upw_page_timelines_css_ease` {#upw_page_timelines_css_ease}

```php
upw_page_timelines_css_ease( $v )
```

A CSS timing function the runtime understands (linear(), cubic-bezier(), a keyword), or ''.

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:60`</small>

### `upw_page_timelines_first_css` {#upw_page_timelines_first_css}

```php
upw_page_timelines_first_css( $list, $reduce )
```

Each track's first moment as CSS, in &lt;head&gt;, so an element that rises or fades in is never seen at rest first (the runtime loads in the footer). It applies only once a head script has marked the page (not on the Live Editor's Edit canvas, which holds motion still), only on the devices the timeline runs on, not for visitors who ask for reduced motion (unless the engine's setting says otherwise), and the mark is taken off again if the runtime has not started after 4 seconds, so a blocked script can never leave an element hidden.

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:467`</small>

### `upw_page_timelines_get` {#upw_page_timelines_get}

```php
upw_page_timelines_get( $post_id )
```

The timelines saved on a page.

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:226`</small>

### `upw_page_timelines_here` {#upw_page_timelines_here}

```php
upw_page_timelines_here( $set = null )
```

The timelines of the page being viewed (null until known).

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:395`</small>

### `upw_page_timelines_key` {#upw_page_timelines_key}

```php
upw_page_timelines_key( $v, $max = 64 )
```

A builder item key or timeline id: letters, digits, - and _.

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:30`</small>

### `upw_page_timelines_num` {#upw_page_timelines_num}

```php
upw_page_timelines_num( $v, $min, $max )
```

A number clamped to [min, max], or null when it is not a number.

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:48`</small>

### `upw_page_timelines_save` {#upw_page_timelines_save}

```php
upw_page_timelines_save( $post_id, $list )
```

Saves a page's timelines (replacing what was there); an empty list removes them. Stored as a JSON string so WordPress's slashing and serialising never touch the curves.

**Returns** `array\|WP_Error` the list as saved

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:240`</small>

### `upw_page_timelines_target` {#upw_page_timelines_target}

```php
upw_page_timelines_target( $v )
```

What a track or trigger may point at: an element's builder key, or a class.

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:42`</small>

### `upw_page_timelines_targets` {#upw_page_timelines_targets}

```php
upw_page_timelines_targets( $uid )
```

Is this item key one the page's timelines use?

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:425`</small>

### `upw_painted_enabled` {#upw_painted_enabled}
*🔌 pluggable*

```php
upw_painted_enabled()
```

Animation Engine — Painted module: helpers (the enable switch and the style list).

<small>Source: `framework/extensions/animation-engine/modules/painted/includes/painted-helpers.php:10`</small>

### `upw_painted_hex` {#upw_painted_hex}
*🔌 pluggable*

```php
upw_painted_hex( $val, $fallback )
```

A colour option's value as a real hex (the brushes cannot use a CSS variable).

<small>Source: `framework/extensions/animation-engine/modules/painted/includes/painted-helpers.php:39`</small>

### `upw_painted_styles` {#upw_painted_styles}
*🔌 pluggable*

```php
upw_painted_styles()
```

The styles and their defaults. `role` says what the main colour paints: the fill (a wash, a highlight, hatching) or the line (a frame, an underline, a circle).

<small>Source: `framework/extensions/animation-engine/modules/painted/includes/painted-helpers.php:25`</small>

### `upw_painted_value` {#upw_painted_value}
*🔌 pluggable*

```php
upw_painted_value( $atts )
```

The element's painting as the runtime's config, or null when it has none.

<small>Source: `framework/extensions/animation-engine/modules/painted/includes/painted-render.php:19`</small>

### `upw_parallax_enabled` {#upw_parallax_enabled}
*🔌 pluggable*

```php
upw_parallax_enabled()
```

Animation Engine — Parallax module: helpers.

The enable reader, the per-page usage flag, and the slider / switch field builders shared by
the settings and render parts. Loaded first by parallax.php (the settings + render parts depend
on these). All wrapped in function_exists guards.

<small>Source: `framework/extensions/animation-engine/modules/parallax/includes/parallax-helpers.php:14`</small>

### `upw_parallax_flag` {#upw_parallax_flag}
*🔌 pluggable*

```php
upw_parallax_flag( $set = false )
```

Static used-flag for Parallax; sets it when passed true and returns whether the module was used on the page.

<small>Source: `framework/extensions/animation-engine/modules/parallax/includes/parallax-helpers.php:26`</small>

### `upw_perf_note` {#upw_perf_note}
*🔌 pluggable*

```php
upw_perf_note( $scope = 'page' )
```

Shared "only loads when used" reassurance, surfaced on the animation pickers so users see — at the point of choice — that the engine won't bloat their pages. Kept HONEST: the runtime is enqueued per-PAGE (not per-effect — one file carries a category's effects, and shared libraries like GSAP load for any effect), so the accurate promise is "loads only on pages that use it", not "only the selected one".

| Parameter | Type | Description |
| --- | --- | --- |
| `$scope` | `string` | 'page' (per-element effects) \| 'site' (site-wide, e.g. cursor) |

<small>Source: `framework/extensions/animation-engine/includes/theme-settings.php:29`</small>

### `upw_phys_slider` {#upw_phys_slider}
*🔌 pluggable*

```php
upw_phys_slider( $label, $val, $min, $max, $step, $desc = '' )
```

Builds a physics slider option field by delegating to the shared upw_anim_slider builder.

<small>Source: `framework/extensions/animation-engine/modules/physics/includes/physics-helpers.php:40`</small>

### `upw_phys_trigger` {#upw_phys_trigger}
*🔌 pluggable*

```php
upw_phys_trigger( $default = 'hover' )
```

Returns a select option field for the physics trigger (hover or click/tap), with the given default.

<small>Source: `framework/extensions/animation-engine/modules/physics/includes/physics-helpers.php:46`</small>

### `upw_physics_effects` {#upw_physics_effects}
*🔌 pluggable*

```php
upw_physics_effects()
```

Valid physics-effect ids — single source of truth for emit + wrapper checks.

<small>Source: `framework/extensions/animation-engine/modules/physics/includes/physics-helpers.php:27`</small>

### `upw_physics_enabled` {#upw_physics_enabled}
*🔌 pluggable*

```php
upw_physics_enabled()
```

Animation Engine — Physics module: helpers.

The setting reader (upw_physics_enabled), the effect-id registry (upw_physics_effects) — the
single source of truth for emit + wrapper checks — and the
small option-builders (upw_phys_slider / upw_phys_trigger) that keep the choices array readable.
Loaded FIRST; the settings + render parts depend on these.

<small>Source: `framework/extensions/animation-engine/modules/physics/includes/physics-helpers.php:15`</small>

### `upw_preloader_enabled` {#upw_preloader_enabled}
*🔌 pluggable*

```php
upw_preloader_enabled()
```

Returns whether the site preloader is enabled in its settings.

<small>Source: `framework/extensions/animation-engine/modules/preloader/includes/preloader-helpers.php:109`</small>

### `upw_preloader_inner` {#upw_preloader_inner}
*🔌 pluggable*

```php
upw_preloader_inner( $style, $has_logo )
```

The animator markup for a preloader style (built into the overlay).

<small>Source: `framework/extensions/animation-engine/modules/preloader/includes/preloader-helpers.php:39`</small>

### `upw_preloader_settings` {#upw_preloader_settings}
*🔌 pluggable*

```php
upw_preloader_settings()
```

Resolve + cache the preloader settings for this request.

<small>Source: `framework/extensions/animation-engine/modules/preloader/includes/preloader-helpers.php:64`</small>

### `upw_preloader_style_opt` {#upw_preloader_style_opt}
*🔌 pluggable*

```php
upw_preloader_style_opt( $key, $default = null )
```

Read a per-style option for the CURRENT style from the `preloader_style` multi-picker reveal. Future preloader styles that ship their own options (declared in the style's `choices` reveal group) read them through this — e.g. upw_preloader_style_opt( 'count', 5 ).

<small>Source: `framework/extensions/animation-engine/modules/preloader/includes/preloader-helpers.php:121`</small>

### `upw_preloader_styles` {#upw_preloader_styles}
*🔌 pluggable*

```php
upw_preloader_styles()
```

Animation Engine — Preloader module: helpers.

The style registry, the per-style animator markup, the request-cached settings reader, the
enabled flag and the per-style option reader. Loaded first by preloader.php (the settings +
render parts depend on these). All wrapped in function_exists guards.

<small>Source: `framework/extensions/animation-engine/modules/preloader/includes/preloader-helpers.php:14`</small>

### `upw_prlx_slider` {#upw_prlx_slider}
*🔌 pluggable*

```php
upw_prlx_slider( $label, $val, $min, $max, $step, $desc = '' )
```

Builds a parallax slider option field by delegating to the shared upw_anim_slider builder.

<small>Source: `framework/extensions/animation-engine/modules/parallax/includes/parallax-helpers.php:37`</small>

### `upw_prlx_switch` {#upw_prlx_switch}
*🔌 pluggable*

```php
upw_prlx_switch( $label, $desc = '', $default_yes = false )
```

Returns a parallax on/off switch option field with the given label, description, and default.

<small>Source: `framework/extensions/animation-engine/modules/parallax/includes/parallax-helpers.php:43`</small>

### `upw_pt_enabled` {#upw_pt_enabled}
*🔌 pluggable*

```php
upw_pt_enabled()
```

Returns whether page transitions are enabled and not in the admin.

<small>Source: `framework/extensions/animation-engine/modules/page-transitions/includes/page-transitions-helpers.php:29`</small>

### `upw_pt_page_has_shared` {#upw_pt_page_has_shared}
*🔌 pluggable*

```php
upw_pt_page_has_shared()
```

Does the page being shown carry a Shared Element card (its builder content), or does a filter say so?

<small>Source: `framework/extensions/animation-engine/modules/page-transitions/includes/shared-elements.php:45`</small>

### `upw_pt_resolve` {#upw_pt_resolve}
*🔌 pluggable*

```php
upw_pt_resolve()
```

Read the transition multi-picker into a normalized [ type, dir, count, total ].

<small>Source: `framework/extensions/animation-engine/modules/page-transitions/includes/page-transitions-helpers.php:47`</small>

### `upw_pt_setting` {#upw_pt_setting}
*🔌 pluggable*

```php
upw_pt_setting( $key, $default = '' )
```

Animation Engine — Page Transitions module: helpers.

Setting reader, the transition-type registry, and the multi-picker resolver (single source of
truth for the picker + the runtime's normalized [ type, dir, count, total ]). Loaded first by
page-transitions.php (the settings + enqueue parts depend on these). All wrapped in
function_exists guards.

<small>Source: `framework/extensions/animation-engine/modules/page-transitions/includes/page-transitions-helpers.php:15`</small>

### `upw_pt_shared_name` {#upw_pt_shared_name}
*🔌 pluggable*

```php
upw_pt_shared_name( $raw )
```

A Shared Element name as a CSS-safe view-transition-name (`&#123;post&#125;` → the current post's ID), or ''.

<small>Source: `framework/extensions/animation-engine/modules/page-transitions/includes/shared-elements.php:31`</small>

### `upw_pt_shared_posts` {#upw_pt_shared_posts}
*🔌 pluggable*

```php
upw_pt_shared_posts()
```

"Featured images and titles flow into their post" (independent of the overlay's own Enable switch).

<small>Source: `framework/extensions/animation-engine/modules/page-transitions/includes/shared-elements.php:24`</small>

### `upw_pt_types` {#upw_pt_types}
*🔌 pluggable*

```php
upw_pt_types()
```

Returns the list of valid page-transition type keys.

<small>Source: `framework/extensions/animation-engine/modules/page-transitions/includes/page-transitions-helpers.php:36`</small>

### `upw_riv_content_ok` {#upw_riv_content_ok}
*🔌 pluggable*

```php
upw_riv_content_ok( $file )
```

A Rive .riv binary begins with the ASCII fingerprint "RIVE"; older builds may differ, so we accept the fingerprint OR any non-text binary head (not starting with '&lt;' — i.e. not HTML/SVG).

<small>Source: `framework/extensions/animation-engine/includes/riv-upload.php:21`</small>

### `upw_scroll_enabled` {#upw_scroll_enabled}
*🔌 pluggable*

```php
upw_scroll_enabled()
```

Returns whether the Scroll Motion module is enabled in Theme Settings (defaults to enabled).

<small>Source: `framework/extensions/animation-engine/includes/effects-control.php:26`</small>

### `upw_scroll_loop_enabled` {#upw_scroll_loop_enabled}
*🔌 pluggable*

```php
upw_scroll_loop_enabled()
```

Returns whether the Infinite Scroll Loop module is enabled in Theme Settings (defaults to enabled).

<small>Source: `framework/extensions/animation-engine/includes/effects-control.php:39`</small>

### `upw_scroll_reveal_enabled` {#upw_scroll_reveal_enabled}
*🔌 pluggable*

```php
upw_scroll_reveal_enabled()
```

Animation Engine — Scroll Reveal module: helpers.

The global master-switch reader and the per-request used-flag (gates the footer enqueue).
Loaded first by scroll-reveal.php — the settings + render parts depend on these. All wrapped
in function_exists guards.

<small>Source: `framework/extensions/animation-engine/modules/scroll-reveal/includes/scroll-reveal-helpers.php:14`</small>

### `upw_scroll_text_highlight_enabled` {#upw_scroll_text_highlight_enabled}
*🔌 pluggable*

```php
upw_scroll_text_highlight_enabled()
```

Animation Engine — Scroll Text Highlight module.

Reveals an element's words one-by-one as it scrolls through the viewport (the "scrollytelling"
read): each word goes from muted to full as the reader scrolls past it. Four styles — fill
(colour), fade (opacity), blur (blur→sharp) and marker (highlighter sweep). Per-element (attaches
from the Animations tab). The runtime splits the text into word/char spans and scrubs an .is-on
class from a passive, rAF-throttled scroll check — no library. Assets load only on pages that use
it. Global on/off: Theme Settings → Animations → Effects.

Saved value shape (multi-picker, picker id `mode`):
  [ 'mode' =&gt; 'off'|'&lt;style&gt;', '&lt;style&gt;' =&gt; [ split, active_color, duration, once ] ]

<small>Source: `framework/extensions/animation-engine/modules/scroll-text-highlight/scroll-text-highlight.php:20`</small>

### `upw_scroll_var_enabled` {#upw_scroll_var_enabled}
*🔌 pluggable*

```php
upw_scroll_var_enabled()
```

Returns whether the Scroll Variable module is enabled in Theme Settings (defaults to enabled).

<small>Source: `framework/extensions/animation-engine/modules/scroll-var/scroll-var.php:23`</small>

### `upw_scroll_var_options` {#upw_scroll_var_options}
*🔌 pluggable*

```php
upw_scroll_var_options()
```

The revealed options behind the tile (shared by the single `on` mode).

<small>Source: `framework/extensions/animation-engine/modules/scroll-var/scroll-var.php:48`</small>

### `upw_scroll_var_sanitize_name` {#upw_scroll_var_sanitize_name}
*🔌 pluggable*

```php
upw_scroll_var_sanitize_name( $name )
```

Sanitize a user string into a valid CSS custom-property name, forcing a leading `--`.

<small>Source: `framework/extensions/animation-engine/modules/scroll-var/scroll-var.php:35`</small>

### `upw_scrollprog_enabled` {#upw_scrollprog_enabled}
*🔌 pluggable*

```php
upw_scrollprog_enabled()
```

Animation Engine — Scroll Progress module.

A site-wide reading-progress indicator with 16 styles — bars (solid/gradient/glow/segmented/
pill/labelled/under-nav/liquid), a side edge bar, corner ring / ring-with-number / gauge /
battery, a %-counter or reading-time chip, and section scroll-spy dots. Tiny self-contained
JS/CSS, enqueued site-wide only when enabled. Configured in Theme Settings → Animations →
Scroll Progress (its own tab — a page-level indicator, not a per-element effect).

<small>Source: `framework/extensions/animation-engine/modules/scroll-progress/scroll-progress.php:16`</small>

### `upw_scrollytelling_directional` {#upw_scrollytelling_directional}
*🔌 pluggable*

```php
upw_scrollytelling_directional()
```

Styles that expose a Direction sub-option (up / down / left / right).

<small>Source: `framework/extensions/animation-engine/modules/scrollytelling/includes/scrollytelling-helpers.php:68`</small>

### `upw_scrollytelling_enabled` {#upw_scrollytelling_enabled}
*🔌 pluggable*

```php
upw_scrollytelling_enabled()
```

Animation Engine — Scrollytelling module: helpers.

Global master-switch reader, per-request used-flag, and the style registry (single source of
truth for the picker + the wrapper checks). Loaded first by scrollytelling.php. All wrapped in
function_exists guards.

<small>Source: `framework/extensions/animation-engine/modules/scrollytelling/includes/scrollytelling-helpers.php:14`</small>

### `upw_scrollytelling_style_keys` {#upw_scrollytelling_style_keys}
*🔌 pluggable*

```php
upw_scrollytelling_style_keys()
```

Returns the keys of the available scrollytelling styles.

<small>Source: `framework/extensions/animation-engine/modules/scrollytelling/includes/scrollytelling-helpers.php:75`</small>

### `upw_scrollytelling_styles` {#upw_scrollytelling_styles}
*🔌 pluggable*

```php
upw_scrollytelling_styles()
```

The valid style keys (label registry) — shared by the picker + the wrapper filter.

<small>Source: `framework/extensions/animation-engine/modules/scrollytelling/includes/scrollytelling-helpers.php:26`</small>

### `upw_site_timelines_clean` {#upw_site_timelines_clean}

```php
upw_site_timelines_clean( $list )
```

Site-wide timelines: played on every page. Only class targets mean the same thing on every page, so a site timeline keeps only its class tracks (and a class, or nothing, as the element that starts it).

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:292`</small>

### `upw_site_timelines_get` {#upw_site_timelines_get}

```php
upw_site_timelines_get()
```

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:307`</small>

### `upw_site_timelines_save` {#upw_site_timelines_save}

```php
upw_site_timelines_save( $list )
```

**Returns** `array\|WP_Error` the list as saved

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:314`</small>

### `upw_skf_enabled` {#upw_skf_enabled}
*🔌 pluggable*

```php
upw_skf_enabled()
```

Global master switch (defaults to enabled, like every other module).

<small>Source: `framework/extensions/animation-engine/modules/scroll-keyframes/scroll-keyframes.php:28`</small>

### `upw_skf_flag` {#upw_skf_flag}
*🔌 pluggable*

```php
upw_skf_flag( $set = false )
```

Static used-flag for Scroll Keyframes; sets it when passed true and returns whether the module was used on the page.

<small>Source: `framework/extensions/animation-engine/modules/scroll-keyframes/scroll-keyframes.php:40`</small>

### `upw_smoothscroll_enabled` {#upw_smoothscroll_enabled}
*🔌 pluggable*

```php
upw_smoothscroll_enabled()
```

Returns whether smooth scrolling is enabled in Theme Settings (defaults to off).

<small>Source: `framework/extensions/animation-engine/modules/smooth-scroll/smooth-scroll.php:22`</small>

### `upw_sp_color` {#upw_sp_color}
*🔌 pluggable*

```php
upw_sp_color( $default_hex, $label = null )
```

Returns a compact color option field for the scroll-progress bar, defaulting to the given hex.

<small>Source: `framework/extensions/animation-engine/modules/scroll-progress/scroll-progress.php:27`</small>

### `upw_states_compile` {#upw_states_compile}
*🔌 pluggable*

```php
upw_states_compile( $value )
```

The element's named states (States card, I3) as runtime config, or [] when off.

**Returns** `array` [ [ 'n' =&gt; name, 'x','y','sc','r','op','bl', 'cls', 'd', 'e', 'start' =&gt; 0\|1, 'g' =&gt; group, 'inert' =&gt; 0\|1 ], … ]

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-helpers.php:207`</small>

### `upw_states_name` {#upw_states_name}
*🔌 pluggable*

```php
upw_states_name( $s )
```

A state name as a CSS-class-safe slug ("Open menu" → "open-menu").

<small>Source: `framework/extensions/animation-engine/modules/interactions/includes/interactions-helpers.php:194`</small>

### `upw_sth_resolve_color` {#upw_sth_resolve_color}
*🔌 pluggable*

```php
upw_sth_resolve_color( $val )
```

Resolve a compact-color value (array or legacy string) to a CSS color.

<small>Source: `framework/extensions/animation-engine/modules/scroll-text-highlight/scroll-text-highlight.php:60`</small>

### `upw_sth_styles` {#upw_sth_styles}
*🔌 pluggable*

```php
upw_sth_styles()
```

Returns the map of scroll-text-highlight style keys to their translated labels.

<small>Source: `framework/extensions/animation-engine/modules/scroll-text-highlight/scroll-text-highlight.php:32`</small>

### `upw_sticky_stack_enabled` {#upw_sticky_stack_enabled}
*🔌 pluggable*

```php
upw_sticky_stack_enabled()
```

Returns whether the Sticky Card Stack module is enabled in Theme Settings (defaults to enabled).

<small>Source: `framework/extensions/animation-engine/modules/sticky-stack/sticky-stack.php:23`</small>

### `upw_sticky_stack_styles` {#upw_sticky_stack_styles}
*🔌 pluggable*

```php
upw_sticky_stack_styles()
```

The valid style keys (shared by the wrapper filter + needs-wrapper).

<small>Source: `framework/extensions/animation-engine/modules/sticky-stack/sticky-stack.php:130`</small>

### `upw_studio_scene_link` {#upw_studio_scene_link}

```php
upw_studio_scene_link( $link )
```

A layer's link, if it is one the player follows (web, same-site, anchor, mailto: and tel: addresses; never script or data ones). Mirrors SAFE_HREF in the player's types.ts.

| Parameter | Type | Description |
| --- | --- | --- |
| `$link` | `mixed` | The layer's `link` value. |

**Returns** `array\|null` array( 'href' =&gt; …, 'newTab' =&gt; bool ) or null.

<small>Source: `framework/extensions/animation-engine/shortcodes/studio-scene/class-fw-shortcode-studio-scene.php:93`</small>

### `upw_studio_scene_parse` {#upw_studio_scene_parse}

```php
upw_studio_scene_parse( $raw )
```

Reads the `scene` att: a scene file, or the Studio's embed code (the scene sits in its &lt;script type="application/json"&gt;). Returns the decoded scene array, or null if it isn't one.

| Parameter | Type | Description |
| --- | --- | --- |
| `$raw` | `string` | — |

**Returns** `array\|null`

<small>Source: `framework/extensions/animation-engine/shortcodes/studio-scene/class-fw-shortcode-studio-scene.php:35`</small>

### `upw_studio_scene_shape` {#upw_studio_scene_shape}

```php
upw_studio_scene_shape( $value, $orig )
```

Gives a decoded scene array back the object / list shape of the original JSON, so encoding it again keeps `&#123;&#125;` as `&#123;&#125;` (PHP's arrays cannot tell an empty object from an empty list). Keys the view added (no original) encode as usual.

| Parameter | Type | Description |
| --- | --- | --- |
| `$value` | `mixed` | The (possibly changed) array value. |
| `$orig` | `mixed` | The same place in json_decode( $raw ) without assoc, or null. |

**Returns** `mixed`

<small>Source: `framework/extensions/animation-engine/shortcodes/studio-scene/class-fw-shortcode-studio-scene.php:67`</small>

### `upw_studio_scene_studio_url` {#upw_studio_scene_studio_url}

```php
upw_studio_scene_studio_url()
```

Kinetic Scenes' address (filterable, e.g. to a local copy while developing the Studio).

<small>Source: `framework/extensions/animation-engine/shortcodes/studio-scene/class-fw-shortcode-studio-scene.php:19`</small>

### `upw_studio_scene_tools_html` {#upw_studio_scene_tools_html}

```php
upw_studio_scene_tools_html()
```

The builder buttons + live summary under the Scene field (rendered by an `html` option).

<small>Source: `framework/extensions/animation-engine/shortcodes/studio-scene/class-fw-shortcode-studio-scene.php:342`</small>

### `upw_studio_scene_transcript_html` {#upw_studio_scene_transcript_html}

```php
upw_studio_scene_transcript_html( array $scene, $headline = '' )
```

The transcript as a visually hidden block (the player keeps it and hides the animated copy from screen readers). Empty for a decorative scene or one without text.

| Parameter | Type | Description |
| --- | --- | --- |
| `$scene` | `array` | — |
| `$headline` | `string` | See upw_studio_scene_transcript_items(). |

**Returns** `string` HTML.

<small>Source: `framework/extensions/animation-engine/shortcodes/studio-scene/class-fw-shortcode-studio-scene.php:321`</small>

### `upw_studio_scene_transcript_items` {#upw_studio_scene_transcript_items}

```php
upw_studio_scene_transcript_items( array $scene, $headline = '' )
```

The scene's words as plain text for search engines and screen readers, in reading order: the headline as a heading, each act's headline one level below, the rest as paragraphs. A port of the player's sceneTranscript() (packages/player/src/transcript.ts in the Studio); keep the two in step.

| Parameter | Type | Description |
| --- | --- | --- |
| `$scene` | `array` | A parsed scene. |
| `$headline` | `string` | 'h1' \| 'h2' \| 'h3' \| 'p' (the scene's own setting when empty). |

**Returns** `array` List of array( 'level' =&gt; 0-6, 'text' =&gt; string ); empty for a decorative scene.

<small>Source: `framework/extensions/animation-engine/shortcodes/studio-scene/class-fw-shortcode-studio-scene.php:113`</small>

### `upw_text_color` {#upw_text_color}
*🔌 pluggable*

```php
upw_text_color( $val, $fallback = '' )
```

Resolve a preset-or-custom color to a CSS string (reuses the hover resolver).

<small>Source: `framework/extensions/animation-engine/modules/text-effects/includes/text-effects-helpers.php:57`</small>

### `upw_text_color_field` {#upw_text_color_field}
*🔌 pluggable*

```php
upw_text_color_field( $label, $kind = 'text', $default_hex = '', $desc = '' )
```

A palette-preset color field, reusing the hover module's helper when present.

<small>Source: `framework/extensions/animation-engine/modules/text-effects/includes/text-effects-helpers.php:45`</small>

### `upw_text_effects` {#upw_text_effects}
*🔌 pluggable*

```php
upw_text_effects()
```

The valid text-effect ids — single source of truth for emit + wrapper checks.

<small>Source: `framework/extensions/animation-engine/modules/text-effects/includes/text-effects-helpers.php:28`</small>

### `upw_text_enabled` {#upw_text_enabled}
*🔌 pluggable*

```php
upw_text_enabled()
```

Global master switch (Theme Settings → Animations → Text).

<small>Source: `framework/extensions/animation-engine/modules/text-effects/includes/text-effects-helpers.php:16`</small>

### `upw_text_trigger_list` {#upw_text_trigger_list}
*🔌 pluggable*

```php
upw_text_trigger_list( $raw )
```

Normalise a multi-select trigger value (array of view/load/click/hover, or a legacy scalar, or empty) into a space-separated list for data-text-trigger. Shared by every one-shot effect whose trigger is the multi image-picker (reveal family, scramble, typewriter, countup, splitflap, matrix). Defaults to 'view'.

<small>Source: `framework/extensions/animation-engine/modules/text-effects/includes/text-effects-render.php:24`</small>

### `upw_timeline_presets_clean` {#upw_timeline_presets_clean}

```php
upw_timeline_presets_clean( $list )
```

Motion presets: a named set of keyframes (and, for a class, a stagger and order) to start a track from. &#123; id, name, frames: [ … ], stagger?, order? &#125;, at most 100.

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:332`</small>

### `upw_timeline_presets_get` {#upw_timeline_presets_get}

```php
upw_timeline_presets_get()
```

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:374`</small>

### `upw_timeline_presets_save` {#upw_timeline_presets_save}

```php
upw_timeline_presets_save( $list )
```

<small>Source: `framework/extensions/animation-engine/modules/page-timelines/page-timelines.php:380`</small>

### `upw_timing_get_overrides` {#upw_timing_get_overrides}
*🔌 pluggable*

```php
upw_timing_get_overrides( $post_id )
```

Read the sanitized overrides map for a post: [ key =&gt; [ 'start'=&gt;..., 'end'=&gt;... ] ].

<small>Source: `framework/extensions/animation-engine/modules/scroll-timeline-editor/timing-overrides.php:101`</small>

### `upw_timing_sanitize_kf` {#upw_timing_sanitize_kf}
*🔌 pluggable*

```php
upw_timing_sanitize_kf( $raw )
```

Clamp a Scroll Keyframes beat-positions override to a monotonic list of 2–8 floats in [0,1]. Accepts an array or a comma-separated string ("0,0.35,1"). Returns [] if it isn't a usable list.

<small>Source: `framework/extensions/animation-engine/modules/scroll-timeline-editor/timing-overrides.php:42`</small>

### `upw_timing_sanitize_kfs` {#upw_timing_sanitize_kfs}
*🔌 pluggable*

```php
upw_timing_sanitize_kfs( $raw )
```

Clamp a Scroll Keyframes per-beat STATE override to a list (≤8) of `&#123; v:&#123;prop:val&#125;, ease &#125; | null`. Accepts an array (from stored meta) or a JSON string (from the save POST). Each `v` prop is clamped to a sane range; `ease` must be one of the known curves. Returns [] if nothing usable remains.

<small>Source: `framework/extensions/animation-engine/modules/scroll-timeline-editor/timing-overrides.php:69`</small>

### `upw_timing_sanitize_pos` {#upw_timing_sanitize_pos}
*🔌 pluggable*

```php
upw_timing_sanitize_pos( $v )
```

Clamp a start/end value to a GSAP-safe ScrollTrigger position string, e.g. `top 73.4%`, `bottom 40%`, `+=600`, `center center`. Returns '' for anything outside that shape.

<small>Source: `framework/extensions/animation-engine/modules/scroll-timeline-editor/timing-overrides.php:28`</small>

### `upw_viewport_units_enabled` {#upw_viewport_units_enabled}
*🔌 pluggable*

```php
upw_viewport_units_enabled()
```

Animation Engine — Viewport Units module.

Publishes STABLE viewport-unit CSS custom properties site-wide on
document.documentElement: --vh = innerHeight/100 (px) and --vw = innerWidth/100
(px). Updated on resize + orientationchange only (never on scroll), so mobile
viewport units don't jump when the address bar shows/hides. Use them in custom
CSS as calc(var(--vh) * 100) for a jump-free 100vh, or var(--vw) for fluid
sizing. Tiny dependency-free JS, enqueued site-wide only when enabled.
Configured in Theme Settings → Animations → Viewport Units.

<small>Source: `framework/extensions/animation-engine/modules/viewport-units/viewport-units.php:18`</small>

← Back to [Functions overview](./index.md)
