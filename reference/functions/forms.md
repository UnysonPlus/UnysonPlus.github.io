---
title: Forms — functions
sidebar_label: Forms
slug: /functions/forms
description: Public PHP helper functions in the UnysonPlus Forms subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Forms — functions

**6 public functions.** 2 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`fw_ext_contact_form_page_choices`](#fw_ext_contact_form_page_choices) | Published pages for "Thank-you Page", read straight from the posts table. get_pages() would run WP_Query and its hooks while element options are being built, and those hooks can ask for element options again; on the page builder's options request that recursed until PHP ran out of memory. Memoised per request. |
| [`fw_ext_contact_forms_get_option`](#fw_ext_contact_forms_get_option) | Returns value of the form option |
| [`fw_ext_forms_ai_add`](#fw_ext_forms_ai_add) | — |
| [`fw_ext_forms_ai_item`](#fw_ext_forms_ai_item) | One normalised form-builder item. |
| [`fw_ext_forms_ai_register`](#fw_ext_forms_ai_register) | — |
| [`fw_ext_forms_ai_types`](#fw_ext_forms_ai_types) | — |

---

### `fw_ext_contact_form_page_choices` {#fw_ext_contact_form_page_choices}
*🔌 pluggable*

```php
fw_ext_contact_form_page_choices()
```

Published pages for "Thank-you Page", read straight from the posts table. get_pages() would run WP_Query and its hooks while element options are being built, and those hooks can ask for element options again; on the page builder's options request that recursed until PHP ran out of memory. Memoised per request.

**Returns** `array` page ID =&gt; title

<small>Source: `framework/extensions/forms/extensions/contact-forms/shortcodes/contact-form/options.php:14`</small>

### `fw_ext_contact_forms_get_option` {#fw_ext_contact_forms_get_option}

```php
fw_ext_contact_forms_get_option( $form_id, $multikey = null )
```

Returns value of the form option

| Parameter | Type | Description |
| --- | --- | --- |
| `$form_id` | — | — |
| `$multikey` | `null` | — |

**Returns** `mixed`

<small>Source: `framework/extensions/forms/extensions/contact-forms/helpers.php:13`</small>

### `fw_ext_forms_ai_add` {#fw_ext_forms_ai_add}

```php
fw_ext_forms_ai_add( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/forms/includes/ai-abilities.php:147`</small>

### `fw_ext_forms_ai_item` {#fw_ext_forms_ai_item}

```php
fw_ext_forms_ai_item( array $f, $i, array &$errors )
```

One normalised form-builder item.

| Parameter | Type | Description |
| --- | --- | --- |
| `$f` | `array` | &#123; type, label?, required?, width?, choices?, …other options &#125; |
| `$i` | `int` | — |
| `$errors` | `array` | — |

**Returns** `array\|null`

<small>Source: `framework/extensions/forms/includes/ai-abilities.php:41`</small>

### `fw_ext_forms_ai_register` {#fw_ext_forms_ai_register}
*🔌 pluggable*

```php
fw_ext_forms_ai_register()
```

<small>Source: `framework/extensions/forms/includes/ai-abilities.php:73`</small>

### `fw_ext_forms_ai_types` {#fw_ext_forms_ai_types}

```php
fw_ext_forms_ai_types()
```

**Returns** `array` type =&gt; item-type object (the form builder's registered field types).

<small>Source: `framework/extensions/forms/includes/ai-abilities.php:21`</small>

← Back to [Functions overview](./index.md)
