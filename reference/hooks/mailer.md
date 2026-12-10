---
title: Mailer — hooks
sidebar_label: Mailer
slug: /hooks/mailer
description: Actions and filters exposed by the UnysonPlus Mailer subsystem.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Mailer — hooks

**4 hooks** — 0 actions · 4 filters.

| Hook | Type | Summary |
| --- | --- | --- |
| [`fw_ext_mailer_before_send`](#h-fw-ext-mailer-before-send) | filter | Filters the email object just before it is dispatched by the mailer send method. |
| [`fw_ext_mailer_default_method`](#h-fw-ext-mailer-default-method) | filter | Filters the send method used when none has been chosen (default: WordPress mail). |
| [`fw_ext_mailer_handle_wp_mail`](#h-fw-ext-mailer-handle-wp-mail) | filter | Filters whether the Mailer settings apply to every wp_mail() email (default true). |
| [`fw_ext_mailer_send_methods`](#h-fw-ext-mailer-send-methods) | filter | Filters the available mailer send methods, letting listeners register additional delivery backends. |

---

### `fw_ext_mailer_before_send` {#h-fw-ext-mailer-before-send}
*🧪 filter*

Filters the email object just before it is dispatched by the mailer send method.

```php
add_filter( 'fw_ext_mailer_before_send', $callback );
```
<small>Fired in: `framework/extensions/mailer/class-fw-extension-mailer.php:182`</small>

### `fw_ext_mailer_default_method` {#h-fw-ext-mailer-default-method}
*🧪 filter*

Filters the send method used when none has been chosen (default: WordPress mail).

```php
add_filter( 'fw_ext_mailer_default_method', $callback );
```
<small>Fired in: `framework/extensions/mailer/class-fw-extension-mailer.php:238`</small>

### `fw_ext_mailer_handle_wp_mail` {#h-fw-ext-mailer-handle-wp-mail}
*🧪 filter*

Filters whether the Mailer settings apply to every wp_mail() email (default true).

```php
add_filter( 'fw_ext_mailer_handle_wp_mail', $callback );
```
<small>Fired in: `framework/extensions/mailer/class-fw-extension-mailer.php:43`</small>

### `fw_ext_mailer_send_methods` {#h-fw-ext-mailer-send-methods}
*🧪 filter*

Filters the available mailer send methods, letting listeners register additional delivery backends.

```php
add_filter( 'fw_ext_mailer_send_methods', $callback );
```
<small>Fired in: `framework/extensions/mailer/class-fw-extension-mailer.php:249`</small>

← Back to [Hooks overview](./index.md)
