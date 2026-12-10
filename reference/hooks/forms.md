---
title: Forms — hooks
sidebar_label: Forms
slug: /hooks/forms
description: Actions and filters exposed by the UnysonPlus Forms subsystem.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Forms — hooks

**53 hooks** — 17 actions · 36 filters.

| Hook | Type | Summary |
| --- | --- | --- |
| [`fw_ext_forms_action_failed`](#h-fw-ext-forms-action-failed) | action | Fires when an action fails. The visitor never sees this. |
| [`fw_ext_forms_action_ran`](#h-fw-ext-forms-action-ran) | action | Fires after an action ran. |
| [`fw_ext_forms_actions`](#h-fw-ext-forms-actions) | filter | Register form actions. Append instances of FW_Forms_Action. |
| [`fw_ext_forms_ai_generate_available`](#h-fw-ext-forms-ai-generate-available) | filter | Whether "describe a form" is offered. |
| [`fw_ext_forms_analytics`](#h-fw-ext-forms-analytics) | filter | Filters whether forms count views, starts and abandons. |
| [`fw_ext_forms_autocomplete_hint`](#h-fw-ext-forms-autocomplete-hint) | filter | Filter the autofill hint for a text field. |
| [`fw_ext_forms_autoresponder_attachments`](#h-fw-ext-forms-autoresponder-attachments) | filter | Filters the confirmation email's attachments (absolute paths), e.g. a PDF copy. |
| [`fw_ext_forms_confirmation_url`](#h-fw-ext-forms-confirmation-url) | filter | Filters where the visitor goes after a successful submission ('' = stay on the page and show the message). The quiz uses it to send each score range to its own page. |
| [`fw_ext_forms_currency`](#h-fw-ext-forms-currency) | filter | Filters the currency form prices and payments use. |
| [`fw_ext_forms_draft_email`](#h-fw-ext-forms-draft-email) | filter | Filters the "continue your form" email: &#123; to, subject, message &#125;. |
| [`fw_ext_forms_entries_capability`](#h-fw-ext-forms-entries-capability) | filter | Filters the capability (default manage_options) required to see form entries. |
| [`fw_ext_forms_entries_column`](#h-fw-ext-forms-entries-column) | filter | Filters the HTML of an added entries column. |
| [`fw_ext_forms_entries_columns`](#h-fw-ext-forms-entries-columns) | filter | Filters the entries list columns. A column added here is filled through the `fw_ext_forms_entries_column` filter. |
| [`fw_ext_forms_entries_deleted`](#h-fw-ext-forms-entries-deleted) | action | Fires after entries are deleted (their notes, payments' links… can follow). |
| [`fw_ext_forms_entry_action`](#h-fw-ext-forms-entry-action) | filter | Handle an entry action added elsewhere (e.g. "Mark paid"). Return a notice message to show, or '' if the action is not yours. |
| [`fw_ext_forms_entry_approval`](#h-fw-ext-forms-entry-approval) | action | Fires after an entry is approved or rejected. |
| [`fw_ext_forms_entry_before_insert`](#h-fw-ext-forms-entry-before-insert) | filter | Filters an entry before it is stored. Return an empty array to skip it. |
| [`fw_ext_forms_entry_edited`](#h-fw-ext-forms-entry-edited) | action | Fires after a sender edited their entry. |
| [`fw_ext_forms_entry_note`](#h-fw-ext-forms-entry-note) | action | Fires after something is recorded on an entry. |
| [`fw_ext_forms_entry_panels`](#h-fw-ext-forms-entry-panels) | action | Add panels to a single entry (its payment, for instance). |
| [`fw_ext_forms_entry_stored`](#h-fw-ext-forms-entry-stored) | action | Fires after a form entry has been stored. |
| [`fw_ext_forms_form_settings`](#h-fw-ext-forms-form-settings) | filter | Filters the saved settings of the form being submitted. A form type (e.g. contact-forms) returns the stored element atts for `$data['id']`. |
| [`fw_ext_forms_frontend_submit`](#h-fw-ext-forms-frontend-submit) | action | Fires after a frontend form is submitted, passing form id, type, instance, and process data for post-submit handling. |
| [`fw_ext_forms_gateways`](#h-fw-ext-forms-gateways) | filter | Register payment methods for forms. Append FW_Forms_Gateway instances. |
| [`fw_ext_forms_merge_tags`](#h-fw-ext-forms-merge-tags) | filter | Add or change answer tags. |
| [`fw_ext_forms_notification_attachments`](#h-fw-ext-forms-notification-attachments) | filter | Filters the notification email's attachments (absolute paths). Uploaded files are there already; a PDF copy of the answers is added here when the form asks for one. |
| [`fw_ext_forms_order`](#h-fw-ext-forms-order) | filter | Filters a submission's order (add a fee, a discount, a tax line). |
| [`fw_ext_forms_payment_created`](#h-fw-ext-forms-payment-created) | action | Fires after a form payment is recorded. |
| [`fw_ext_forms_payment_paid`](#h-fw-ext-forms-payment-paid) | action | — |
| [`fw_ext_forms_payment_status`](#h-fw-ext-forms-payment-status) | action | Fires when a form payment changes status. |
| [`fw_ext_forms_post_created`](#h-fw-ext-forms-post-created) | action | Fires after a form created a post. |
| [`fw_ext_forms_pre_process`](#h-fw-ext-forms-pre-process) | filter | Lets a listener handle a submission itself, before the form type processes it (the notification, the actions, the stored entry). Return array( 'redirect' =&gt; url ) to stop there; null to go on. Used by "senders edit their entry". |
| [`fw_ext_forms_prefill_values`](#h-fw-ext-forms-prefill-values) | filter | Change the starting values of a form's fields. |
| [`fw_ext_forms_secret_field_types`](#h-fw-ext-forms-secret-field-types) | filter | Field types whose value is a secret (a password): never stored in Entries, never included in the notification email, never given to form actions as a field. An action that needs one reads it from the raw submit payload. |
| [`fw_ext_forms_spam_check`](#h-fw-ext-forms-spam-check) | filter | Last word on a submission. Return a non-empty reason to mark it spam. |
| [`fw_ext_forms_starters`](#h-fw-ext-forms-starters) | filter | Add or remove form starters. Each: title, items, and optionally desc, icon (dashicon name), group (enquiries \| bookings \| events \| applications \| surveys \| marketing) and settings (subject_message, submit_button_text, success_message). |
| [`fw_ext_forms_store_entries`](#h-fw-ext-forms-store-entries) | filter | Filters whether form submissions are stored as entries (default: the Forms setting, on). |
| [`fw_ext_forms_stripe_session`](#h-fw-ext-forms-stripe-session) | filter | Filters the Stripe Checkout session for a form payment (add tax, allow promotion codes…). |
| [`fw_ext_forms_subscription_status`](#h-fw-ext-forms-subscription-status) | action | Fires when a form subscription changes status. |
| [`fw_ext_forms_validate_submission`](#h-fw-ext-forms-validate-submission) | filter | Lets a form action (or anything else) refuse a submission that passed field validation, with a message the visitor sees — a registration whose email already has an account, for one. Return the errors array, adding `key =&gt; message` to refuse. Runs only when the fields themselves are valid. |
| [`fw_ext_forms_view_edit_link`](#h-fw-ext-forms-view-edit-link) | filter | Filters the "Edit" link HTML shown with an entry in a view ('' = none). |
| [`fw_ext_forms_webhook_payload`](#h-fw-ext-forms-webhook-payload) | filter | Filters the data a webhook sends. |
| [`fw_option_type_form_builder_init`](#h-fw-option-type-form-builder-init) | action | Fires after the Form Builder option type loads its item classes, letting extensions register additional form-builder items. |
| [`fw:ext:contact-forms:email:bcc`](#h-fw-ext-contact-forms-email-bcc) | filter | Filters the BCC recipient map used when a contact-form submission email is sent. |
| [`fw:ext:contact-forms:email:cc`](#h-fw-ext-contact-forms-email-cc) | filter | Filters the CC recipient map used when a contact-form submission email is sent. |
| [`fw:ext:contact-forms:mail-failed`](#h-fw-ext-contact-forms-mail-failed) | action | Fires when a contact-form notification email fails but the submission is stored as an entry. |
| [`fw:ext:contact-forms:sent`](#h-fw-ext-contact-forms-sent) | action | Fires after a contact-form email is sent successfully, passing the entry data so listeners can log or react to the submission. |
| [`fw:ext:forms:attr:class`](#h-fw-ext-forms-attr-class) | filter | Filters the CSS class string applied to the rendered form element. |
| [`fw:ext:forms:builder:load-item:form-header-title`](#h-fw-ext-forms-builder-load-item-form-header-title) | filter | Filters whether a new contact form seeds a default form-header-title item into the form builder. |
| [`fw:ext:forms:collect-uploads`](#h-fw-ext-forms-collect-uploads) | filter | Filters the collected uploaded files (from File Upload fields) mapped by shortcode, after validation passes. |
| [`unysonplus_default_form_style_presets`](#h-unysonplus-default-form-style-presets) | filter | Filters the shipped Form Styles presets (used until the site saves its own). |
| [`unysonplus_form_style_presets`](#h-unysonplus-form-style-presets) | filter | Filters the Form Styles presets, saved or shipped. |
| [`unysonplus_forms_style_targets`](#h-unysonplus-forms-style-targets) | filter | — |

---

### `fw_ext_forms_action_failed` {#h-fw-ext-forms-action-failed}
*🎬 action*

Fires when an action fails. The visitor never sees this.

```php
add_action( 'fw_ext_forms_action_failed', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/actions/class-fw-forms-actions.php:174`</small>

### `fw_ext_forms_action_ran` {#h-fw-ext-forms-action-ran}
*🎬 action*

Fires after an action ran.

```php
add_action( 'fw_ext_forms_action_ran', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/actions/class-fw-forms-actions.php:182`</small>

### `fw_ext_forms_actions` {#h-fw-ext-forms-actions}
*🧪 filter*

Register form actions. Append instances of FW_Forms_Action.

```php
add_filter( 'fw_ext_forms_actions', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/actions/class-fw-forms-actions.php:56`</small>

### `fw_ext_forms_ai_generate_available` {#h-fw-ext-forms-ai-generate-available}
*🧪 filter*

Whether "describe a form" is offered.

```php
add_filter( 'fw_ext_forms_ai_generate_available', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/ai/class-fw-forms-ai-generate.php:52`</small>

### `fw_ext_forms_analytics` {#h-fw-ext-forms-analytics}
*🧪 filter*

Filters whether forms count views, starts and abandons.

```php
add_filter( 'fw_ext_forms_analytics', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/analytics/class-fw-forms-analytics.php:34`</small>

### `fw_ext_forms_autocomplete_hint` {#h-fw-ext-forms-autocomplete-hint}
*🧪 filter*

Filter the autofill hint for a text field.

```php
add_filter( 'fw_ext_forms_autocomplete_hint', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/class-fw-forms-autocomplete.php:60`</small>

### `fw_ext_forms_autoresponder_attachments` {#h-fw-ext-forms-autoresponder-attachments}
*🧪 filter*

Filters the confirmation email's attachments (absolute paths), e.g. a PDF copy.

```php
add_filter( 'fw_ext_forms_autoresponder_attachments', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/actions/class-fw-forms-action-autoresponder.php:141`</small>

### `fw_ext_forms_confirmation_url` {#h-fw-ext-forms-confirmation-url}
*🧪 filter*

Filters where the visitor goes after a successful submission ('' = stay on the page and show the message). The quiz uses it to send each score range to its own page.

```php
add_filter( 'fw_ext_forms_confirmation_url', $callback );
```
<small>Fired in: `framework/extensions/forms/extensions/contact-forms/class-fw-extension-contact-forms.php:396`</small>

### `fw_ext_forms_currency` {#h-fw-ext-forms-currency}
*🧪 filter*

Filters the currency form prices and payments use.

```php
add_filter( 'fw_ext_forms_currency', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/payments/class-fw-forms-money.php:26`</small>

### `fw_ext_forms_draft_email` {#h-fw-ext-forms-draft-email}
*🧪 filter*

Filters the "continue your form" email: &#123; to, subject, message &#125;.

```php
add_filter( 'fw_ext_forms_draft_email', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/drafts/class-fw-forms-drafts.php:173`</small>

### `fw_ext_forms_entries_capability` {#h-fw-ext-forms-entries-capability}
*🧪 filter*

Filters the capability (default manage_options) required to see form entries.

```php
add_filter( 'fw_ext_forms_entries_capability', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries-admin.php:100`</small>

### `fw_ext_forms_entries_column` {#h-fw-ext-forms-entries-column}
*🧪 filter*

Filters the HTML of an added entries column.

```php
add_filter( 'fw_ext_forms_entries_column', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries-list-table.php:102`</small>

### `fw_ext_forms_entries_columns` {#h-fw-ext-forms-entries-columns}
*🧪 filter*

Filters the entries list columns. A column added here is filled through the `fw_ext_forms_entries_column` filter.

```php
add_filter( 'fw_ext_forms_entries_columns', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries-list-table.php:83`</small>

### `fw_ext_forms_entries_deleted` {#h-fw-ext-forms-entries-deleted}
*🎬 action*

Fires after entries are deleted (their notes, payments' links… can follow).

```php
add_action( 'fw_ext_forms_entries_deleted', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries.php:151`</small>

### `fw_ext_forms_entry_action` {#h-fw-ext-forms-entry-action}
*🧪 filter*

Handle an entry action added elsewhere (e.g. "Mark paid"). Return a notice message to show, or '' if the action is not yours.

```php
add_filter( 'fw_ext_forms_entry_action', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries-admin.php:277`</small>

### `fw_ext_forms_entry_approval` {#h-fw-ext-forms-entry-approval}
*🎬 action*

Fires after an entry is approved or rejected.

```php
add_action( 'fw_ext_forms_entry_approval', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/workflow/class-fw-forms-approval.php:119`</small>

### `fw_ext_forms_entry_before_insert` {#h-fw-ext-forms-entry-before-insert}
*🧪 filter*

Filters an entry before it is stored. Return an empty array to skip it.

```php
add_filter( 'fw_ext_forms_entry_before_insert', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries-capture.php:114`</small>

### `fw_ext_forms_entry_edited` {#h-fw-ext-forms-entry-edited}
*🎬 action*

Fires after a sender edited their entry.

```php
add_action( 'fw_ext_forms_entry_edited', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/views/class-fw-forms-entry-edit.php:164`</small>

### `fw_ext_forms_entry_note` {#h-fw-ext-forms-entry-note}
*🎬 action*

Fires after something is recorded on an entry.

```php
add_action( 'fw_ext_forms_entry_note', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entry-notes.php:67`</small>

### `fw_ext_forms_entry_panels` {#h-fw-ext-forms-entry-panels}
*🎬 action*

Add panels to a single entry (its payment, for instance).

```php
add_action( 'fw_ext_forms_entry_panels', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries-admin.php:528`</small>

### `fw_ext_forms_entry_stored` {#h-fw-ext-forms-entry-stored}
*🎬 action*

Fires after a form entry has been stored.

```php
add_action( 'fw_ext_forms_entry_stored', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries-capture.php:130`</small>

### `fw_ext_forms_form_settings` {#h-fw-ext-forms-form-settings}
*🧪 filter*

Filters the saved settings of the form being submitted. A form type (e.g. contact-forms) returns the stored element atts for `$data['id']`.

```php
add_filter( 'fw_ext_forms_form_settings', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/actions/class-fw-forms-actions.php:264`</small>

### `fw_ext_forms_frontend_submit` {#h-fw-ext-forms-frontend-submit}
*🎬 action*

Fires after a frontend form is submitted, passing form id, type, instance, and process data for post-submit handling.

```php
add_action( 'fw_ext_forms_frontend_submit', $callback );
```
<small>Fired in: `framework/extensions/forms/class-fw-extension-forms.php:639`</small>

### `fw_ext_forms_gateways` {#h-fw-ext-forms-gateways}
*🧪 filter*

Register payment methods for forms. Append FW_Forms_Gateway instances.

```php
add_filter( 'fw_ext_forms_gateways', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/payments/class-fw-forms-payments.php:436`</small>

### `fw_ext_forms_merge_tags` {#h-fw-ext-forms-merge-tags}
*🧪 filter*

Add or change answer tags.

```php
add_filter( 'fw_ext_forms_merge_tags', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/notifications/class-fw-forms-merge-tags.php:72`</small>

### `fw_ext_forms_notification_attachments` {#h-fw-ext-forms-notification-attachments}
*🧪 filter*

Filters the notification email's attachments (absolute paths). Uploaded files are there already; a PDF copy of the answers is added here when the form asks for one.

```php
add_filter( 'fw_ext_forms_notification_attachments', $callback );
```
<small>Fired in: `framework/extensions/forms/extensions/contact-forms/class-fw-extension-contact-forms.php:234`</small>

### `fw_ext_forms_order` {#h-fw-ext-forms-order}
*🧪 filter*

Filters a submission's order (add a fee, a discount, a tax line).

```php
add_filter( 'fw_ext_forms_order', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/payments/class-fw-forms-order.php:243`</small>

### `fw_ext_forms_payment_created` {#h-fw-ext-forms-payment-created}
*🎬 action*

Fires after a form payment is recorded.

```php
add_action( 'fw_ext_forms_payment_created', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/payments/class-fw-forms-payments.php:329`</small>

### `fw_ext_forms_payment_paid` {#h-fw-ext-forms-payment-paid}
*🎬 action*

```php
add_action( 'fw_ext_forms_payment_paid', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/payments/class-fw-forms-payments.php:364`</small>

### `fw_ext_forms_payment_status` {#h-fw-ext-forms-payment-status}
*🎬 action*

Fires when a form payment changes status.

```php
add_action( 'fw_ext_forms_payment_status', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/payments/class-fw-forms-payments.php:362`</small>

### `fw_ext_forms_post_created` {#h-fw-ext-forms-post-created}
*🎬 action*

Fires after a form created a post.

```php
add_action( 'fw_ext_forms_post_created', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/actions/class-fw-forms-action-create-post.php:100`</small>

### `fw_ext_forms_pre_process` {#h-fw-ext-forms-pre-process}
*🧪 filter*

Lets a listener handle a submission itself, before the form type processes it (the notification, the actions, the stored entry). Return array( 'redirect' =&gt; url ) to stop there; null to go on. Used by "senders edit their entry".

```php
add_filter( 'fw_ext_forms_pre_process', $callback );
```
<small>Fired in: `framework/extensions/forms/class-fw-extension-forms.php:607`</small>

### `fw_ext_forms_prefill_values` {#h-fw-ext-forms-prefill-values}
*🧪 filter*

Change the starting values of a form's fields.

```php
add_filter( 'fw_ext_forms_prefill_values', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/prefill/class-fw-forms-prefill.php:111`</small>

### `fw_ext_forms_secret_field_types` {#h-fw-ext-forms-secret-field-types}
*🧪 filter*

Field types whose value is a secret (a password): never stored in Entries, never included in the notification email, never given to form actions as a field. An action that needs one reads it from the raw submit payload.

```php
add_filter( 'fw_ext_forms_secret_field_types', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries-capture.php:155`</small>

### `fw_ext_forms_spam_check` {#h-fw-ext-forms-spam-check}
*🧪 filter*

Last word on a submission. Return a non-empty reason to mark it spam.

```php
add_filter( 'fw_ext_forms_spam_check', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/spam/class-fw-forms-spam-filter.php:120`</small>

### `fw_ext_forms_starters` {#h-fw-ext-forms-starters}
*🧪 filter*

Add or remove form starters. Each: title, items, and optionally desc, icon (dashicon name), group (enquiries | bookings | events | applications | surveys | marketing) and settings (subject_message, submit_button_text, success_message).

```php
add_filter( 'fw_ext_forms_starters', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/class-fw-forms-starters.php:84`</small>

### `fw_ext_forms_store_entries` {#h-fw-ext-forms-store-entries}
*🧪 filter*

Filters whether form submissions are stored as entries (default: the Forms setting, on).

```php
add_filter( 'fw_ext_forms_store_entries', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/entries/class-fw-forms-entries-capture.php:54`</small>

### `fw_ext_forms_stripe_session` {#h-fw-ext-forms-stripe-session}
*🧪 filter · 2 call sites*

Filters the Stripe Checkout session for a form payment (add tax, allow promotion codes…).

```php
add_filter( 'fw_ext_forms_stripe_session', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/payments/gateways/class-fw-forms-gateway-stripe.php:152`</small>

### `fw_ext_forms_subscription_status` {#h-fw-ext-forms-subscription-status}
*🎬 action*

Fires when a form subscription changes status.

```php
add_action( 'fw_ext_forms_subscription_status', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/payments/class-fw-forms-subscriptions.php:164`</small>

### `fw_ext_forms_validate_submission` {#h-fw-ext-forms-validate-submission}
*🧪 filter*

Lets a form action (or anything else) refuse a submission that passed field validation, with a message the visitor sees — a registration whose email already has an account, for one. Return the errors array, adding `key =&gt; message` to refuse. Runs only when the fields themselves are valid.

```php
add_filter( 'fw_ext_forms_validate_submission', $callback );
```
<small>Fired in: `framework/extensions/forms/class-fw-extension-forms.php:492`</small>

### `fw_ext_forms_view_edit_link` {#h-fw-ext-forms-view-edit-link}
*🧪 filter*

Filters the "Edit" link HTML shown with an entry in a view ('' = none).

```php
add_filter( 'fw_ext_forms_view_edit_link', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/views/class-fw-forms-views.php:241`</small>

### `fw_ext_forms_webhook_payload` {#h-fw-ext-forms-webhook-payload}
*🧪 filter*

Filters the data a webhook sends.

```php
add_filter( 'fw_ext_forms_webhook_payload', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/actions/class-fw-forms-action-webhook.php:64`</small>

### `fw_option_type_form_builder_init` {#h-fw-option-type-form-builder-init}
*🎬 action*

Fires after the Form Builder option type loads its item classes, letting extensions register additional form-builder items.

```php
add_action( 'fw_option_type_form_builder_init', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/option-types/form-builder/class-fw-option-type-form-builder.php:43`</small>

### `fw:ext:contact-forms:email:bcc` {#h-fw-ext-contact-forms-email-bcc}
*🧪 filter*

Filters the BCC recipient map used when a contact-form submission email is sent.

```php
add_filter( 'fw:ext:contact-forms:email:bcc', $callback );
```
<small>Fired in: `framework/extensions/forms/extensions/contact-forms/class-fw-extension-contact-forms.php:224`</small>

### `fw:ext:contact-forms:email:cc` {#h-fw-ext-contact-forms-email-cc}
*🧪 filter*

Filters the CC recipient map used when a contact-form submission email is sent.

```php
add_filter( 'fw:ext:contact-forms:email:cc', $callback );
```
<small>Fired in: `framework/extensions/forms/extensions/contact-forms/class-fw-extension-contact-forms.php:218`</small>

### `fw:ext:contact-forms:mail-failed` {#h-fw-ext-contact-forms-mail-failed}
*🎬 action*

Fires when a contact-form notification email fails but the submission is stored as an entry.

```php
add_action( 'fw:ext:contact-forms:mail-failed', $callback );
```
<small>Fired in: `framework/extensions/forms/extensions/contact-forms/class-fw-extension-contact-forms.php:351`</small>

### `fw:ext:contact-forms:sent` {#h-fw-ext-contact-forms-sent}
*🎬 action*

Fires after a contact-form email is sent successfully, passing the entry data so listeners can log or react to the submission.

```php
add_action( 'fw:ext:contact-forms:sent', $callback );
```
<small>Fired in: `framework/extensions/forms/extensions/contact-forms/class-fw-extension-contact-forms.php:326`</small>

### `fw:ext:forms:attr:class` {#h-fw-ext-forms-attr-class}
*🧪 filter*

Filters the CSS class string applied to the rendered form element.

```php
add_filter( 'fw:ext:forms:attr:class', $callback );
```
<small>Fired in: `framework/extensions/forms/class-fw-extension-forms.php:339`</small>

### `fw:ext:forms:builder:load-item:form-header-title` {#h-fw-ext-forms-builder-load-item-form-header-title}
*🧪 filter · 2 call sites*

Filters whether a new contact form seeds a default form-header-title item into the form builder.

```php
add_filter( 'fw:ext:forms:builder:load-item:form-header-title', $callback );
```
<small>Fired in: `framework/extensions/forms/extensions/contact-forms/shortcodes/contact-form/options.php:54`</small>

### `fw:ext:forms:collect-uploads` {#h-fw-ext-forms-collect-uploads}
*🧪 filter*

Filters the collected uploaded files (from File Upload fields) mapped by shortcode, after validation passes.

```php
add_filter( 'fw:ext:forms:collect-uploads', $callback );
```
<small>Fired in: `framework/extensions/forms/class-fw-extension-forms.php:584`</small>

### `unysonplus_default_form_style_presets` {#h-unysonplus-default-form-style-presets}
*🧪 filter*

Filters the shipped Form Styles presets (used until the site saves its own).

```php
add_filter( 'unysonplus_default_form_style_presets', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/styles/class-fw-forms-style-presets.php:135`</small>

### `unysonplus_form_style_presets` {#h-unysonplus-form-style-presets}
*🧪 filter*

Filters the Form Styles presets, saved or shipped.

```php
add_filter( 'unysonplus_form_style_presets', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/styles/class-fw-forms-style-presets.php:147`</small>

### `unysonplus_forms_style_targets` {#h-unysonplus-forms-style-targets}
*🧪 filter*

```php
add_filter( 'unysonplus_forms_style_targets', $callback );
```
<small>Fired in: `framework/extensions/forms/includes/styles/class-fw-forms-style-presets.php:240`</small>

← Back to [Hooks overview](./index.md)
