---
title: Site Converter — functions
sidebar_label: Site Converter
slug: /functions/site-converter
description: Public PHP helper functions in the UnysonPlus Site Converter subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Site Converter — functions

**17 public functions.** 0 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`sc_anim_ai_opt`](#sc_anim_ai_opt) | "Refine with AI" entrance-animation sub-option (opt_anim_ai '1'/'0'). Only meaningful when sc_anim_opt() is on AND a capture-service URL is available; the mapper then asks the local AI to re-pick each element's effect/timing on top of the deterministic base. Default OFF. |
| [`sc_anim_opt`](#sc_anim_opt) | Read the Convert panel's "Add entrance animations" checkbox (posted as opt_anim '1'/'0'). When on, the mapper gives each section's content a deterministic, sequential reveal-on-scroll. Default OFF, so a conversion is never animated unless the user asks. Threaded into the build via $opts['entrance_anim']. |
| [`sc_anim_svc`](#sc_anim_svc) | The capture-service base URL for the entrance-animation AI refinement round-trip. Prefers the dedicated opt_anim_svc field, falling back to the chrome-refine service URL the panel already posts. Empty when the AI sub-option is off (so the mapper stays deterministic). |
| [`sc_clean_screenshot_b64`](#sc_clean_screenshot_b64) | Sanitize a posted screenshot data string into a clean, verified base64 PNG payload (no data: prefix), or '' when it isn't a real PNG. Strips any `data:image/...;base64,` prefix + whitespace, then validates strict base64 that decodes to PNG-magic bytes. Used by the URL-conversion flow to carry the capture service's screenshot.png into the generated theme. Returns the RAW base64 string (the theme generator decodes it when writing screenshot.png). |
| [`sc_cs_bg`](#sc_cs_bg) | A non-transparent `background-color` value from a data-sc-cs string, or '' (transparent / absent). |
| [`sc_css`](#sc_css) | Read a single CSS property value from an element's captured `data-sc-cs` computed-style attribute. '' if absent. |
| [`sc_hifi_opt`](#sc_hifi_opt) | Read the "High-fidelity CSS" convert option from the posted request. The Convert panel's checkbox posts `fw_sc_hifi` (=1 when checked, absent when unchecked) alongside a hidden `fw_sc_hifi_present` that always posts, so an ABSENT `fw_sc_hifi` with the present-flag = the user unchecked it (→ false); a request with NEITHER field (a programmatic / back-compat caller) defaults ON. The service/URL flow posts `fw_sc_hifi` explicitly as '1'/'0'. DEFAULT ON — parity with build_bundle's own default. |
| [`sc_int_list`](#sc_int_list) | Parse a comma/space list of non-negative ints ("0, 2 3" → [0,2,3]). Empty → []. |
| [`sc_menu_css`](#sc_menu_css) | CSS for the dynamic header menu (`wp_nav_menu` with class `.sc-menu`), derived from the source nav's CAPTURED computed look (color, size, weight, spacing, dropdown) so the live WordPress menu matches the source. Hover/active uses the brand accent (computed hover isn't readable at capture). Framework-agnostic — no Bootstrap/Tailwind classes involved. |
| [`sc_pad`](#sc_pad) | Read a padding side ('top'\|'bottom') from an element's computed style, handling BOTH the `padding-top` longhand AND the `padding` shorthand (`padding:T R B L` / `T V` / `T RL B` — the capture often emits the shorthand, e.g. the golden fixture footer `padding:64px 0px 32px`). Returns the length string or ''. |
| [`sc_pad_top_px`](#sc_pad_top_px) | The computed top padding (px) of an element from data-sc-cs — reads a `padding-top:` or the top value of a `padding:` shorthand (the first length). 0 when none. |
| [`sc_pad_x`](#sc_pad_x) | Horizontal (LEFT) padding of an element from its computed `padding-left` / `padding` shorthand (px string or ''). |
| [`sc_padding_box`](#sc_padding_box) | An element's computed padding box &#123; top, right, bottom, left &#125; in px from its data-sc-cs (shorthand or per side). |
| [`sc_target_opt`](#sc_target_opt) | OUTPUT TARGET request reader — the slug of a selectable registered target (FW_SC_Targets), else the default 'page-builder'. A roadmap slug therefore still converts to the native output. |
| [`sc_tw_wrap`](#sc_tw_wrap) | Wrap verbatim source markup in the converter's `.sc-tw` scope. |
| [`sc_vocab_opt`](#sc_vocab_opt) | BLOCK VOCABULARY request reader — 'enriched' (UnysonPlus blocks) or the default 'core'. |
| [`sc_wc_opt`](#sc_wc_opt) | Read the Convert panel's "Map to WooCommerce" option. The mapper only emits WooCommerce shortcodes (a live [wc_products] feed for a detected product grid) when this returns true — which requires BOTH WooCommerce to be ACTIVE on this site (there is nothing to map to otherwise) AND the checkbox ticked (posted as opt_woocommerce '1'/'0'). Default OFF, so a non-store conversion is never altered. |

---

### `sc_anim_ai_opt` {#sc_anim_ai_opt}

```php
sc_anim_ai_opt()
```

"Refine with AI" entrance-animation sub-option (opt_anim_ai '1'/'0'). Only meaningful when sc_anim_opt() is on AND a capture-service URL is available; the mapper then asks the local AI to re-pick each element's effect/timing on top of the deterministic base. Default OFF.

**Returns** `bool`

<small>Source: `framework/extensions/site-converter/class-fw-extension-site-converter.php:3072`</small>

### `sc_anim_opt` {#sc_anim_opt}

```php
sc_anim_opt()
```

Read the Convert panel's "Add entrance animations" checkbox (posted as opt_anim '1'/'0'). When on, the mapper gives each section's content a deterministic, sequential reveal-on-scroll. Default OFF, so a conversion is never animated unless the user asks. Threaded into the build via $opts['entrance_anim'].

**Returns** `bool`

<small>Source: `framework/extensions/site-converter/class-fw-extension-site-converter.php:3057`</small>

### `sc_anim_svc` {#sc_anim_svc}

```php
sc_anim_svc()
```

The capture-service base URL for the entrance-animation AI refinement round-trip. Prefers the dedicated opt_anim_svc field, falling back to the chrome-refine service URL the panel already posts. Empty when the AI sub-option is off (so the mapper stays deterministic).

**Returns** `string`

<small>Source: `framework/extensions/site-converter/class-fw-extension-site-converter.php:3084`</small>

### `sc_clean_screenshot_b64` {#sc_clean_screenshot_b64}

```php
sc_clean_screenshot_b64( $raw )
```

Sanitize a posted screenshot data string into a clean, verified base64 PNG payload (no data: prefix), or '' when it isn't a real PNG. Strips any `data:image/...;base64,` prefix + whitespace, then validates strict base64 that decodes to PNG-magic bytes. Used by the URL-conversion flow to carry the capture service's screenshot.png into the generated theme. Returns the RAW base64 string (the theme generator decodes it when writing screenshot.png).

| Parameter | Type | Description |
| --- | --- | --- |
| `$raw` | `mixed` | posted value ($_POST['fw_sc_screenshot_b64']) |

**Returns** `string` clean base64, or ''

<small>Source: `framework/extensions/site-converter/class-fw-extension-site-converter.php:3101`</small>

### `sc_cs_bg` {#sc_cs_bg}

```php
sc_cs_bg( $cs )
```

A non-transparent `background-color` value from a data-sc-cs string, or '' (transparent / absent).

<small>Source: `framework/extensions/site-converter/includes/class-fw-site-converter-stitch.php:11321`</small>

### `sc_css` {#sc_css}

```php
sc_css( $el, $prop )
```

Read a single CSS property value from an element's captured `data-sc-cs` computed-style attribute. '' if absent.

<small>Source: `framework/extensions/site-converter/includes/class-fw-site-converter-stitch.php:7506`</small>

### `sc_hifi_opt` {#sc_hifi_opt}

```php
sc_hifi_opt()
```

Read the "High-fidelity CSS" convert option from the posted request. The Convert panel's checkbox posts `fw_sc_hifi` (=1 when checked, absent when unchecked) alongside a hidden `fw_sc_hifi_present` that always posts, so an ABSENT `fw_sc_hifi` with the present-flag = the user unchecked it (→ false); a request with NEITHER field (a programmatic / back-compat caller) defaults ON. The service/URL flow posts `fw_sc_hifi` explicitly as '1'/'0'. DEFAULT ON — parity with build_bundle's own default.

**Returns** `bool` whether the hi-fi faithful base is requested.

<small>Source: `framework/extensions/site-converter/class-fw-extension-site-converter.php:3027`</small>

### `sc_int_list` {#sc_int_list}

```php
sc_int_list( $raw )
```

Parse a comma/space list of non-negative ints ("0, 2 3" → [0,2,3]). Empty → [].

<small>Source: `framework/extensions/site-converter/class-fw-extension-site-converter.php:3010`</small>

### `sc_menu_css` {#sc_menu_css}

```php
sc_menu_css( array $cfg )
```

CSS for the dynamic header menu (`wp_nav_menu` with class `.sc-menu`), derived from the source nav's CAPTURED computed look (color, size, weight, spacing, dropdown) so the live WordPress menu matches the source. Hover/active uses the brand accent (computed hover isn't readable at capture). Framework-agnostic — no Bootstrap/Tailwind classes involved.

<small>Source: `framework/extensions/site-converter/includes/class-fw-site-converter-theme-generator.php:2640`</small>

### `sc_pad` {#sc_pad}

```php
sc_pad( $el, $side )
```

Read a padding side ('top'|'bottom') from an element's computed style, handling BOTH the `padding-top` longhand AND the `padding` shorthand (`padding:T R B L` / `T V` / `T RL B` — the capture often emits the shorthand, e.g. the golden fixture footer `padding:64px 0px 32px`). Returns the length string or ''.

<small>Source: `framework/extensions/site-converter/includes/class-fw-site-converter-stitch.php:11771`</small>

### `sc_pad_top_px` {#sc_pad_top_px}

```php
sc_pad_top_px( $el )
```

The computed top padding (px) of an element from data-sc-cs — reads a `padding-top:` or the top value of a `padding:` shorthand (the first length). 0 when none.

<small>Source: `framework/extensions/site-converter/includes/class-fw-site-converter-stitch.php:27770`</small>

### `sc_pad_x` {#sc_pad_x}

```php
sc_pad_x( $el )
```

Horizontal (LEFT) padding of an element from its computed `padding-left` / `padding` shorthand (px string or '').

<small>Source: `framework/extensions/site-converter/includes/class-fw-site-converter-stitch.php:12578`</small>

### `sc_padding_box` {#sc_padding_box}

```php
sc_padding_box( $el )
```

An element's computed padding box &#123; top, right, bottom, left &#125; in px from its data-sc-cs (shorthand or per side).

<small>Source: `framework/extensions/site-converter/includes/class-fw-site-converter-stitch.php:18582`</small>

### `sc_target_opt` {#sc_target_opt}

```php
sc_target_opt()
```

OUTPUT TARGET request reader — the slug of a selectable registered target (FW_SC_Targets), else the default 'page-builder'. A roadmap slug therefore still converts to the native output.

<small>Source: `framework/extensions/site-converter/class-fw-extension-site-converter.php:1593`</small>

### `sc_tw_wrap` {#sc_tw_wrap}

```php
sc_tw_wrap( $html )
```

Wrap verbatim source markup in the converter's `.sc-tw` scope.

The carried Tailwind utility rules are emitted SCOPED to `.sc-tw` (see hidden_utils_css() and the
snippet branch in n_tabs) so they cannot leak onto the rest of the site. Verbatim markup placed
INSIDE a native shortcode — a tabs pane, an accordion panel — sits outside every `.sc-tw`
wrapper, so those rules never reach it and the markup renders unstyled.

Measured on seesea.a second AI-page generator.top: a panel's `grid md:grid-cols-2 lg:grid-cols-3` computed
`display:block` and matched exactly ONE rule on the page (`*&#123;box-sizing&#125;`), its images fell back
to `img&#123;height:auto&#125;` and rendered 1358x1358, and the section came out 9,980px against a 1,472px
source — the whole page 1.89x too tall. The same page had six `.sc-tw` wrappers elsewhere, and a
site whose grid DID sit inside one (codecraft-ai) rendered correctly with 7 matching rules.
See 08-render-audit.md 8.9 / 8.13.

No-ops for plain text, an already-wrapped block, and a `[snippet]` reference (the snippet CPT
carries its own `.sc-tw` wrapper).

| Parameter | Type | Description |
| --- | --- | --- |
| `$html` | `string` | — |

**Returns** `string`

<small>Source: `framework/extensions/site-converter/includes/class-fw-site-converter-mapper.php:7596`</small>

### `sc_vocab_opt` {#sc_vocab_opt}

```php
sc_vocab_opt()
```

BLOCK VOCABULARY request reader — 'enriched' (UnysonPlus blocks) or the default 'core'.

<small>Source: `framework/extensions/site-converter/class-fw-extension-site-converter.php:1639`</small>

### `sc_wc_opt` {#sc_wc_opt}

```php
sc_wc_opt()
```

Read the Convert panel's "Map to WooCommerce" option. The mapper only emits WooCommerce shortcodes (a live [wc_products] feed for a detected product grid) when this returns true — which requires BOTH WooCommerce to be ACTIVE on this site (there is nothing to map to otherwise) AND the checkbox ticked (posted as opt_woocommerce '1'/'0'). Default OFF, so a non-store conversion is never altered.

**Returns** `bool`

<small>Source: `framework/extensions/site-converter/class-fw-extension-site-converter.php:3042`</small>

← Back to [Functions overview](./index.md)
