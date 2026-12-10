---
title: Other Extensions — functions
sidebar_label: Other Extensions
slug: /functions/other-extensions
description: Public PHP helper functions in the UnysonPlus Other Extensions subsystem — signatures, parameters, and return values.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Other Extensions — functions

**141 public functions.** 78 are 🔌 pluggable (`function_exists()`-guarded, so a theme/child can override them).

| Function | Summary |
| --- | --- |
| [`fw_ai_register_ability`](#fw_ai_register_ability) | Register an AI ability for the AI Assistant — call inside `fw_ai_assistant_register_abilities`. See FW_AI_Toolkit for the arguments. |
| [`fw_ai_snapshot`](#fw_ai_snapshot) | Snapshot options / post meta before an AI write; returns the revision id undo-change restores. |
| [`fw_crm`](#fw_crm) | The CRM's public API, or null while the CRM extension is not active. |
| [`fw_ext_admin_skin_menu_groups`](#fw_ext_admin_skin_menu_groups) | Sidebar group map: which top-level admin menu items sit under which group heading. Keys are matched (in order) against a menu item's &lt;li&gt; id, its classes and its first link's href, so the same table covers core screens ("menu-posts"), post types ("menu-posts-product"), and plugin pages ("toplevel_page_wc-admin", "admin.php?page=fw-extensions"). |
| [`fw_ext_animated_icons_ai_files`](#fw_ext_animated_icons_ai_files) | — |
| [`fw_ext_animated_icons_ai_register`](#fw_ext_animated_icons_ai_register) | — |
| [`fw_ext_chat_ai_register`](#fw_ext_chat_ai_register) | — |
| [`fw_ext_chat_ai_schema`](#fw_ext_chat_ai_schema) | — |
| [`fw_ext_crm_ai_automations`](#fw_ext_crm_ai_automations) | — |
| [`fw_ext_crm_ai_automations_register`](#fw_ext_crm_ai_automations_register) | — |
| [`fw_ext_crm_ai_campaign_from_template`](#fw_ext_crm_ai_campaign_from_template) | — |
| [`fw_ext_crm_ai_describe`](#fw_ext_crm_ai_describe) | — |
| [`fw_ext_crm_ai_describe_steps`](#fw_ext_crm_ai_describe_steps) | A step tree in plain words. |
| [`fw_ext_crm_ai_email_register`](#fw_ext_crm_ai_email_register) | — |
| [`fw_ext_crm_ai_email_templates`](#fw_ext_crm_ai_email_templates) | — |
| [`fw_ext_crm_ai_list_row`](#fw_ext_crm_ai_list_row) | A list or tag as the abilities show it. |
| [`fw_ext_crm_ai_option`](#fw_ext_crm_ai_option) | — |
| [`fw_ext_crm_ai_pipeline_register`](#fw_ext_crm_ai_pipeline_register) | — |
| [`fw_ext_crm_ai_pipelines`](#fw_ext_crm_ai_pipelines) | — |
| [`fw_ext_crm_ai_register`](#fw_ext_crm_ai_register) | — |
| [`fw_ext_crm_ai_save_automation`](#fw_ext_crm_ai_save_automation) | — |
| [`fw_ext_crm_ai_save_campaign`](#fw_ext_crm_ai_save_campaign) | — |
| [`fw_ext_crm_ai_save_lists`](#fw_ext_crm_ai_save_lists) | — |
| [`fw_ext_crm_ai_save_pipeline`](#fw_ext_crm_ai_save_pipeline) | — |
| [`fw_ext_crm_ai_save_segment`](#fw_ext_crm_ai_save_segment) | — |
| [`fw_ext_crm_ai_scoring`](#fw_ext_crm_ai_scoring) | — |
| [`fw_ext_crm_ai_scoring_register`](#fw_ext_crm_ai_scoring_register) | — |
| [`fw_ext_crm_ai_sending`](#fw_ext_crm_ai_sending) | — |
| [`fw_ext_crm_ai_settings`](#fw_ext_crm_ai_settings) | — |
| [`fw_ext_crm_ai_slug`](#fw_ext_crm_ai_slug) | Turn a list / tag reference (slug, id or title) into its slug, or null. |
| [`fw_ext_crm_ai_step_ids`](#fw_ext_crm_ai_step_ids) | Give every step (and branch step) an id. |
| [`fw_ext_hfbuilder_render`](#fw_ext_hfbuilder_render) | Render a header/footer preset's page-builder content by ID, returning the INNER HTML only (the theme wraps it in &lt;header&gt;/&lt;footer&gt; so header chrome, type/behavior classes and hooks stay theme-side). |
| [`fw_ext_hfbuilder_unwrap_auto_sections`](#fw_ext_hfbuilder_unwrap_auto_sections) | Strip [section auto_generated="true"]…[/section] wrappers (user-authored sections are preserved). Reuses the snippets implementation when present so the two stay in lockstep. Name preserved from the former header-footer-builder extension (also reused by fw_ext_hfbuilder_render above). |
| [`fw_ext_membership_ai_atts`](#fw_ext_membership_ai_atts) | — |
| [`fw_ext_membership_ai_builder_page`](#fw_ext_membership_ai_builder_page) | A page holding one element (and an optional heading), stored the way the builder stores it (the kit's building-pages.md recipe): post row first, then the flat json + builder_active keys and the fw_options aggregate, written last with no render in between. |
| [`fw_ext_membership_ai_describe`](#fw_ext_membership_ai_describe) | — |
| [`fw_ext_membership_ai_emails`](#fw_ext_membership_ai_emails) | — |
| [`fw_ext_membership_ai_find_members`](#fw_ext_membership_ai_find_members) | — |
| [`fw_ext_membership_ai_manage_member`](#fw_ext_membership_ai_manage_member) | — |
| [`fw_ext_membership_ai_membership_out`](#fw_ext_membership_ai_membership_out) | — |
| [`fw_ext_membership_ai_modules`](#fw_ext_membership_ai_modules) | — |
| [`fw_ext_membership_ai_needs`](#fw_ext_membership_ai_needs) | — |
| [`fw_ext_membership_ai_payment_settings`](#fw_ext_membership_ai_payment_settings) | — |
| [`fw_ext_membership_ai_plan`](#fw_ext_membership_ai_plan) | — |
| [`fw_ext_membership_ai_plan_ids`](#fw_ext_membership_ai_plan_ids) | — |
| [`fw_ext_membership_ai_profile_fields`](#fw_ext_membership_ai_profile_fields) | — |
| [`fw_ext_membership_ai_register`](#fw_ext_membership_ai_register) | — |
| [`fw_ext_membership_ai_register_manage`](#fw_ext_membership_ai_register_manage) | — |
| [`fw_ext_membership_ai_report`](#fw_ext_membership_ai_report) | — |
| [`fw_ext_membership_ai_save_coupon`](#fw_ext_membership_ai_save_coupon) | — |
| [`fw_ext_membership_ai_save_course`](#fw_ext_membership_ai_save_course) | — |
| [`fw_ext_membership_ai_save_plan`](#fw_ext_membership_ai_save_plan) | — |
| [`fw_ext_membership_ai_save_rule`](#fw_ext_membership_ai_save_rule) | — |
| [`fw_ext_membership_ai_sell_item`](#fw_ext_membership_ai_sell_item) | — |
| [`fw_ext_membership_ai_settings`](#fw_ext_membership_ai_settings) | — |
| [`fw_ext_membership_ai_setup_pages`](#fw_ext_membership_ai_setup_pages) | — |
| [`fw_ext_seo_ai_fields`](#fw_ext_seo_ai_fields) | Editable per-page fields (FW_SEO_Store names) the AI may set. |
| [`fw_ext_seo_ai_page`](#fw_ext_seo_ai_page) | The resolved SEO of one post. |
| [`fw_ext_seo_ai_register`](#fw_ext_seo_ai_register) | — |
| [`fw_ext_short_links_create`](#fw_ext_short_links_create) | Create a link with the same rules as the admin screen. Unset keys take the site defaults; an empty slug is generated. |
| [`fw_ext_short_links_get`](#fw_ext_short_links_get) | A link by id or slug (trashed links included — check -&gt;deleted_at). |
| [`fw_ext_short_links_url`](#fw_ext_short_links_url) | The public short URL of a link (by id, slug or row), or '' when there is none. |
| [`fw_ext_theme_builder_ai_conditions`](#fw_ext_theme_builder_ai_conditions) | Loads the conditions helper outside wp-admin (REST / MCP requests). |
| [`fw_ext_theme_builder_ai_part_ref`](#fw_ext_theme_builder_ai_part_ref) | — |
| [`fw_ext_theme_builder_ai_parts`](#fw_ext_theme_builder_ai_parts) | — |
| [`fw_ext_theme_builder_ai_register`](#fw_ext_theme_builder_ai_register) | — |
| [`fw_ext_theme_builder_ai_save_template`](#fw_ext_theme_builder_ai_save_template) | — |
| [`fw_ext_theme_builder_print_body_region`](#fw_ext_theme_builder_print_body_region) | ECHO a Body Template's content region for the current request, handling the three render modes (singular / archive-loop / static) and the Loop Layout meta. Single source of truth shared by the unysonplus-theme body wrapper (views/body-template.php) and the theme-independent standalone document (views/standalone-template.php) so both stay in lockstep. Caller supplies the surrounding chrome (header/footer); this only prints the body region. |
| [`fw_ext_theme_builder_render_body`](#fw_ext_theme_builder_render_body) | Render an up_body Body Template's page-builder content by ID, returning the full HTML (sections preserved — unlike a header/footer, a body owns its own sections). Recursion-guarded; returns '' for invalid/unpublished posts, the wrong post type, or when the page-builder extension is inactive. |
| [`fw_ext_woocommerce_ai_after_restore`](#fw_ext_woocommerce_ai_after_restore) | After an AI undo restored a product's meta, re-save it through WooCommerce so its caches and lookup tables agree with the restored values. |
| [`fw_ext_woocommerce_ai_product_meta`](#fw_ext_woocommerce_ai_product_meta) | Product meta keys a save can touch (snapshotted for undo). |
| [`fw_ext_woocommerce_ai_register`](#fw_ext_woocommerce_ai_register) | — |
| [`fw_ext_woocommerce_ai_row`](#fw_ext_woocommerce_ai_row) | — |
| [`fw_ext_woocommerce_ai_save_product`](#fw_ext_woocommerce_ai_save_product) | — |
| [`fw_ext_woocommerce_ai_settings_schema`](#fw_ext_woocommerce_ai_settings_schema) | — |
| [`fw_language_current`](#fw_language_current) | The language of this request. |
| [`fw_language_of`](#fw_language_of) | A post's language code. |
| [`fw_language_translations`](#fw_language_translations) | A post's translation set: code =&gt; post ID. |
| [`fw_language_url`](#fw_language_url) | Where language $code's version of the current page (or $post_id) is. |
| [`fw_languages`](#fw_languages) | The site languages: code =&gt; [ name, code, locale, prefix, default ]. |
| [`fw_languages_link`](#fw_languages_link) | Link $new_id as the $code translation of $src_id (used by the AI Assistant's translate_page). |
| [`fw_live_editor_is_canvas`](#fw_live_editor_is_canvas) | Whether this request renders the Live Editor: its screen or its canvas (Edit or Preview). Floating front-end tools (the Scroll Ruler, the Scroll Timeline, the chat bubble) check it and stay off the canvas. False when the Live Editor is off. |
| [`fw_live_editor_scroll_tools`](#fw_live_editor_scroll_tools) | Whether this request is the Live Editor's Preview canvas opened with Animate › Scroll tools: the one place the Scroll Ruler and the Scroll Timeline load (Animation Creator A5). False when the Live Editor is off. |
| [`fw_mbr_bar_chart`](#fw_mbr_bar_chart) | A small bar chart (inline SVG, no library). |
| [`fw_seo_archive_title`](#fw_seo_archive_title) | A readable title for whatever archive the context describes. |
| [`fw_seo_at_handle`](#fw_seo_at_handle) | Normalise a social handle to `@name`. |
| [`fw_seo_auto_description`](#fw_seo_auto_description) | Generate a description from whatever the context is about. |
| [`fw_seo_canonical_url`](#fw_seo_canonical_url) | The canonical URL for a context, paging included. |
| [`fw_seo_context`](#fw_seo_context) | The SEO context for the current request, resolved once. |
| [`fw_seo_description`](#fw_seo_description) | The resolved meta description for the current request. |
| [`fw_seo_description_limit`](#fw_seo_description_limit) | How long an auto-generated description may be. |
| [`fw_seo_og_type`](#fw_seo_og_type) | The Open Graph object type for a context. |
| [`fw_seo_paged_url`](#fw_seo_paged_url) | Append the pagination segment to a URL, honouring plain permalinks. |
| [`fw_seo_primary_term`](#fw_seo_primary_term) | A post's primary term in a taxonomy. |
| [`fw_seo_robots`](#fw_seo_robots) | The robots directives for a context, as an ordered list. |
| [`fw_seo_scalar`](#fw_seo_scalar) | Meta values can be anything; a tag needs a string. |
| [`fw_seo_separator`](#fw_seo_separator) | The configured title separator. |
| [`fw_seo_sitemap_date`](#fw_seo_sitemap_date) | A GMT datetime as W3C, which is the only format the sitemap schema takes. |
| [`fw_seo_sitemap_post_count`](#fw_seo_sitemap_post_count) | — |
| [`fw_seo_sitemap_post_images`](#fw_seo_sitemap_post_images) | Images to list for a post: the featured image, plus any in the content. |
| [`fw_seo_sitemap_post_query_args`](#fw_seo_sitemap_post_query_args) | The shared query for a post-type sitemap page. |
| [`fw_seo_sitemap_post_urls`](#fw_seo_sitemap_post_urls) | — |
| [`fw_seo_sitemap_source_enabled`](#fw_seo_sitemap_source_enabled) | Should this source contribute URLs? |
| [`fw_seo_sitemap_term_count`](#fw_seo_sitemap_term_count) | — |
| [`fw_seo_sitemap_term_urls`](#fw_seo_sitemap_term_urls) | — |
| [`fw_seo_term_names`](#fw_seo_term_names) | A post's terms in one taxonomy, comma separated. |
| [`fw_seo_title`](#fw_seo_title) | The resolved SEO title for the current request. |
| [`fw_seo_truncate`](#fw_seo_truncate) | Trim to a character limit on a word boundary, never mid-word. |
| [`fw_seo_uninstall_site`](#fw_seo_uninstall_site) | Remove every trace of the extension from the current site. |
| [`fw_sm_compat_filter_plugins`](#fw_sm_compat_filter_plugins) | Trim the active plugin list to the whitelist. |
| [`fw_sm_compat_filter_site_plugins`](#fw_sm_compat_filter_site_plugins) | The network-activated equivalent, which is keyed by plugin file. |
| [`fw_sm_compat_is_migration_request`](#fw_sm_compat_is_migration_request) | Is the current request one of ours? |
| [`fw_sm_compat_stub_theme`](#fw_sm_compat_stub_theme) | Point the theme at the bundled stub. |
| [`fw_sm_compat_whitelist`](#fw_sm_compat_whitelist) | The plugins that must stay loaded. |
| [`fw_tb_part_usage_map`](#fw_tb_part_usage_map) | Which Template uses which part — built once per request. |
| [`fw_tb_preview_url`](#fw_tb_preview_url) | Build a front-end preview URL. `$args` accepts `template` =&gt; id, or any of `header`/`body`/`footer` =&gt; id. `$against` is the page URL to preview on (defaults to the site home). |
| [`fw_tb_templates_using_part`](#fw_tb_templates_using_part) | The Templates that reference a given Header/Body/Footer preset. |
| [`fw_tpl_lib__fetch_json`](#fw_tpl_lib__fetch_json) | GET a URL and json_decode it. Returns array\|WP_Error. |
| [`fw_tpl_lib__import_assets`](#fw_tpl_lib__import_assets) | A template's own pictures. In the template, a picture is the relative path "assets/&lt;file&gt;" (an image option's url, or any string such as a background). On install each file is downloaded from beside the template and added to the Media Library once (the same file installed again, by this or another template, reuses its attachment), and the template is rewritten to the attachment: url → its address, and attachment_id beside it when the option has one. So a starter page arrives with its photos, on the site's own server, replaceable in the Media Library like any other. |
| [`fw_tpl_lib__read_envelope_json`](#fw_tpl_lib__read_envelope_json) | Read an export-envelope file and return its inner `json` string if valid for the given kind, else ''. Used for both bundled and installed templates. |
| [`fw_tpl_lib__rrmdir`](#fw_tpl_lib__rrmdir) | Recursively delete a directory (temp + uninstall). |
| [`fw_tpl_lib__validate_envelope`](#fw_tpl_lib__validate_envelope) | Validate a downloaded/bundled export envelope: it must be an _fw_template_export for the page-builder of the expected kind, whose inner `json` decodes to a non-empty builder tree. |
| [`fw_tpl_lib_allowed_kinds`](#fw_tpl_lib_allowed_kinds) | The template kinds the builder's predefined lists accept. |
| [`fw_tpl_lib_builder_payload`](#fw_tpl_lib_builder_payload) | The full data the in-builder panel renders: library items (with the builder tree attached for insertable ones), the user's saved templates, categories, and catalog availability. |
| [`fw_tpl_lib_bundled_catalog`](#fw_tpl_lib_bundled_catalog) | The bundled catalog: reads templates/catalog.json shipped in the extension (same shape as the remote catalog's `templates` map, minus base_url — the thumb path is resolved against the bundled folder URI). Cached per request. |
| [`fw_tpl_lib_bundled_dir`](#fw_tpl_lib_bundled_dir) | Absolute path of the bundled-templates folder shipped in the extension. |
| [`fw_tpl_lib_bundled_uri`](#fw_tpl_lib_bundled_uri) | Public URI of the bundled-templates folder (for thumbnails). |
| [`fw_tpl_lib_catalog`](#fw_tpl_lib_catalog) | Fetch + decode the remote catalog, cached in a transient (12h). Returns a normalized array, or an empty shape on failure (cached briefly so a flaky network doesn't retry on every page load). |
| [`fw_tpl_lib_catalog_url`](#fw_tpl_lib_catalog_url) | URL of the catalog.json describing installable templates. Filterable. |
| [`fw_tpl_lib_feed_predefined`](#fw_tpl_lib_feed_predefined) | Filter callback: append this library's templates of $kind to the builder's predefined list. |
| [`fw_tpl_lib_install`](#fw_tpl_lib_install) | Download one template envelope from the catalog into the uploads install dir. Atomic: writes into a temp dir, then renames into place. |
| [`fw_tpl_lib_install_dir`](#fw_tpl_lib_install_dir) | Absolute path of the uploads install dir (no trailing slash). Filterable. |
| [`fw_tpl_lib_installed_meta`](#fw_tpl_lib_installed_meta) | Decoded meta.json for one installed template, or null. |
| [`fw_tpl_lib_installed_slugs`](#fw_tpl_lib_installed_slugs) | Slugs of templates installed under uploads (a dir with template.json + meta.json). |
| [`fw_tpl_lib_installer_categories`](#fw_tpl_lib_installer_categories) | Distinct category names across the current item list (sorted). |
| [`fw_tpl_lib_installer_items`](#fw_tpl_lib_installer_items) | Flat list the admin grid renders, one entry per template: &#123; slug, title, category, kind, description, thumb, state: 'bundled'\|'installed'\|'available' &#125; |
| [`fw_tpl_lib_installer_payload`](#fw_tpl_lib_installer_payload) | Everything the admin grid JS needs, localized as `upwTemplateLibrary`. |
| [`fw_tpl_lib_registered_templates`](#fw_tpl_lib_registered_templates) | All templates to register, keyed slug =&gt; &#123; title, kind, json &#125;. Bundled first, then installed (installed wins on a slug clash). Cached per request. |
| [`fw_tpl_lib_uninstall`](#fw_tpl_lib_uninstall) | Remove an installed template. Bundled templates have no uploads dir, so this is a no-op error for them. |
| [`fw_tpl_lib_user_templates`](#fw_tpl_lib_user_templates) | The current user's own saved page-builder templates, scanned straight from the wp_options rows the builder writes (one per saved template, keyed by a documented prefix per kind). Predefined/library templates are NOT stored as options, so this returns only user-saved ones — exactly the "My Templates" set. The heavy `json` body is fetched lazily on insert via the builder's own load endpoint, so this stays light. |
| [`fw_vi_collector_content_dir`](#fw_vi_collector_content_dir) | — |

---

### `fw_ai_register_ability` {#fw_ai_register_ability}
*🔌 pluggable*

```php
fw_ai_register_ability( $slug, array $args )
```

Register an AI ability for the AI Assistant — call inside `fw_ai_assistant_register_abilities`. See FW_AI_Toolkit for the arguments.

| Parameter | Type | Description |
| --- | --- | --- |
| `$slug` | `string` | — |
| `$args` | `array` | — |

**Returns** `WP_Ability\|null`

<small>Source: `framework/extensions/ai-assistant/includes/class-fw-ai-toolkit.php:443`</small>

### `fw_ai_snapshot` {#fw_ai_snapshot}
*🔌 pluggable*

```php
fw_ai_snapshot( array $spec, $ability, $note = '' )
```

Snapshot options / post meta before an AI write; returns the revision id undo-change restores.

| Parameter | Type | Description |
| --- | --- | --- |
| `$spec` | `array` | &#123; options?: string[], post_meta?: &#123; &lt;post_id&gt;: string[] &#125; &#125; |
| `$ability` | `string` | — |
| `$note` | `string` | — |

**Returns** `int`

<small>Source: `framework/extensions/ai-assistant/includes/class-fw-ai-toolkit.php:457`</small>

### `fw_crm` {#fw_crm}
*🔌 pluggable*

```php
fw_crm()
```

The CRM's public API, or null while the CRM extension is not active.

**Returns** `FW_CRM_API\|null`

<small>Source: `framework/extensions/crm/includes/class-fw-crm-api.php:508`</small>

### `fw_ext_admin_skin_menu_groups` {#fw_ext_admin_skin_menu_groups}

```php
fw_ext_admin_skin_menu_groups()
```

Sidebar group map: which top-level admin menu items sit under which group heading. Keys are matched (in order) against a menu item's &lt;li&gt; id, its classes and its first link's href, so the same table covers core screens ("menu-posts"), post types ("menu-posts-product"), and plugin pages ("toplevel_page_wc-admin", "admin.php?page=fw-extensions").

Items nothing matches land in the trailing "plugins" group in their
original order, so a plugin the map has never heard of is still reachable
and still grouped sensibly (it is, after all, a plugin). Post types not
listed are treated as content and go to Workspace.

**Returns** `array&#123;groups:` array&lt;string,string&gt;, map: array&lt;string,string&gt;, cpt_group: string, fallback: string&#125;

<small>Source: `framework/extensions/admin-skin/includes/menu-groups.php:19`</small>

### `fw_ext_animated_icons_ai_files` {#fw_ext_animated_icons_ai_files}

```php
fw_ext_animated_icons_ai_files( $dir, $ext )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$dir` | `array` | &#123; path, url &#125; from fw_upw_uploads_dir(). |
| `$ext` | `string` | — |

**Returns** `array[]` &#123; name, url &#125;

<small>Source: `framework/extensions/animated-icons/includes/ai-abilities.php:25`</small>

### `fw_ext_animated_icons_ai_register` {#fw_ext_animated_icons_ai_register}
*🔌 pluggable*

```php
fw_ext_animated_icons_ai_register()
```

<small>Source: `framework/extensions/animated-icons/includes/ai-abilities.php:39`</small>

### `fw_ext_chat_ai_register` {#fw_ext_chat_ai_register}
*🔌 pluggable*

```php
fw_ext_chat_ai_register()
```

<small>Source: `framework/extensions/chat/includes/ai-abilities.php:29`</small>

### `fw_ext_chat_ai_schema` {#fw_ext_chat_ai_schema}

```php
fw_ext_chat_ai_schema()
```

**Returns** `array` id =&gt; option

<small>Source: `framework/extensions/chat/includes/ai-abilities.php:19`</small>

### `fw_ext_crm_ai_automations` {#fw_ext_crm_ai_automations}

```php
fw_ext_crm_ai_automations()
```

**Returns** `array`

<small>Source: `framework/extensions/crm/modules/automations/ai-abilities.php:77`</small>

### `fw_ext_crm_ai_automations_register` {#fw_ext_crm_ai_automations_register}
*🔌 pluggable*

```php
fw_ext_crm_ai_automations_register()
```

<small>Source: `framework/extensions/crm/modules/automations/ai-abilities.php:19`</small>

### `fw_ext_crm_ai_campaign_from_template` {#fw_ext_crm_ai_campaign_from_template}

```php
fw_ext_crm_ai_campaign_from_template( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/crm/modules/email/ai-abilities.php:92`</small>

### `fw_ext_crm_ai_describe` {#fw_ext_crm_ai_describe}

```php
fw_ext_crm_ai_describe()
```

**Returns** `array`

<small>Source: `framework/extensions/crm/includes/ai-abilities.php:145`</small>

### `fw_ext_crm_ai_describe_steps` {#fw_ext_crm_ai_describe_steps}

```php
fw_ext_crm_ai_describe_steps( array $steps )
```

A step tree in plain words.

| Parameter | Type | Description |
| --- | --- | --- |
| `$steps` | `array` | — |

**Returns** `array`

<small>Source: `framework/extensions/crm/modules/automations/ai-abilities.php:58`</small>

### `fw_ext_crm_ai_email_register` {#fw_ext_crm_ai_email_register}
*🔌 pluggable*

```php
fw_ext_crm_ai_email_register()
```

<small>Source: `framework/extensions/crm/modules/email/ai-abilities.php:18`</small>

### `fw_ext_crm_ai_email_templates` {#fw_ext_crm_ai_email_templates}

```php
fw_ext_crm_ai_email_templates()
```

**Returns** `array`

<small>Source: `framework/extensions/crm/modules/email/ai-abilities.php:71`</small>

### `fw_ext_crm_ai_list_row` {#fw_ext_crm_ai_list_row}

```php
fw_ext_crm_ai_list_row( $row, array $counts )
```

A list or tag as the abilities show it.

| Parameter | Type | Description |
| --- | --- | --- |
| `$row` | `object` | — |
| `$counts` | `array` | object_id =&gt; subscribed count |

**Returns** `array`

<small>Source: `framework/extensions/crm/includes/ai-abilities.php:35`</small>

### `fw_ext_crm_ai_option` {#fw_ext_crm_ai_option}

```php
fw_ext_crm_ai_option()
```

**Returns** `string` The option backing this extension's settings.

<small>Source: `framework/extensions/crm/includes/ai-abilities.php:24`</small>

### `fw_ext_crm_ai_pipeline_register` {#fw_ext_crm_ai_pipeline_register}
*🔌 pluggable*

```php
fw_ext_crm_ai_pipeline_register()
```

<small>Source: `framework/extensions/crm/modules/pipeline/ai-abilities.php:19`</small>

### `fw_ext_crm_ai_pipelines` {#fw_ext_crm_ai_pipelines}

```php
fw_ext_crm_ai_pipelines()
```

**Returns** `array`

<small>Source: `framework/extensions/crm/modules/pipeline/ai-abilities.php:52`</small>

### `fw_ext_crm_ai_register` {#fw_ext_crm_ai_register}
*🔌 pluggable*

```php
fw_ext_crm_ai_register()
```

<small>Source: `framework/extensions/crm/includes/ai-abilities.php:66`</small>

### `fw_ext_crm_ai_save_automation` {#fw_ext_crm_ai_save_automation}

```php
fw_ext_crm_ai_save_automation( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/crm/modules/automations/ai-abilities.php:135`</small>

### `fw_ext_crm_ai_save_campaign` {#fw_ext_crm_ai_save_campaign}

```php
fw_ext_crm_ai_save_campaign( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/crm/includes/ai-abilities.php:357`</small>

### `fw_ext_crm_ai_save_lists` {#fw_ext_crm_ai_save_lists}

```php
fw_ext_crm_ai_save_lists( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/crm/includes/ai-abilities.php:213`</small>

### `fw_ext_crm_ai_save_pipeline` {#fw_ext_crm_ai_save_pipeline}

```php
fw_ext_crm_ai_save_pipeline( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/crm/modules/pipeline/ai-abilities.php:83`</small>

### `fw_ext_crm_ai_save_segment` {#fw_ext_crm_ai_save_segment}

```php
fw_ext_crm_ai_save_segment( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/crm/includes/ai-abilities.php:264`</small>

### `fw_ext_crm_ai_scoring` {#fw_ext_crm_ai_scoring}

```php
fw_ext_crm_ai_scoring( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/crm/modules/scoring/ai-abilities.php:40`</small>

### `fw_ext_crm_ai_scoring_register` {#fw_ext_crm_ai_scoring_register}
*🔌 pluggable*

```php
fw_ext_crm_ai_scoring_register()
```

<small>Source: `framework/extensions/crm/modules/scoring/ai-abilities.php:16`</small>

### `fw_ext_crm_ai_sending` {#fw_ext_crm_ai_sending}

```php
fw_ext_crm_ai_sending( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/crm/modules/email/ai-abilities.php:170`</small>

### `fw_ext_crm_ai_settings` {#fw_ext_crm_ai_settings}

```php
fw_ext_crm_ai_settings( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/crm/includes/ai-abilities.php:308`</small>

### `fw_ext_crm_ai_slug` {#fw_ext_crm_ai_slug}

```php
fw_ext_crm_ai_slug( $ref, $type )
```

Turn a list / tag reference (slug, id or title) into its slug, or null.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ref` | `mixed` | — |
| `$type` | `string` | list \| tag |

**Returns** `string\|null`

<small>Source: `framework/extensions/crm/includes/ai-abilities.php:52`</small>

### `fw_ext_crm_ai_step_ids` {#fw_ext_crm_ai_step_ids}

```php
fw_ext_crm_ai_step_ids( array $steps )
```

Give every step (and branch step) an id.

| Parameter | Type | Description |
| --- | --- | --- |
| `$steps` | `array` | — |

**Returns** `array`

<small>Source: `framework/extensions/crm/modules/automations/ai-abilities.php:119`</small>

### `fw_ext_hfbuilder_render` {#fw_ext_hfbuilder_render}
*🔌 pluggable*

```php
fw_ext_hfbuilder_render( $post_id, $kind = 'header' )
```

Render a header/footer preset's page-builder content by ID, returning the INNER HTML only (the theme wraps it in &lt;header&gt;/&lt;footer&gt; so header chrome, type/behavior classes and hooks stay theme-side).

Strips the auto-generated &lt;section&gt; wrappers the items-corrector adds around
root rows/columns, then do_shortcode(). Returns '' for invalid/unpublished
posts, wrong post type, re-entrant (cyclic) calls, or when the page-builder
extension is inactive.

NOTE: name + signature preserved verbatim from the former header-footer-builder
extension — the parent theme calls fw_ext_hfbuilder_render() directly
(inc/includes/header-footer-presets.php), so keeping the name means the theme
needs no edits after the absorb. function_exists guard keeps a stale copy of
the old extension (if any) from fataling on redeclare.

| Parameter | Type | Description |
| --- | --- | --- |
| `$post_id` | `int` | — |
| `$kind` | `string` | 'header'\|'footer' |

**Returns** `string`

<small>Source: `framework/extensions/theme-builder/helpers.php:26`</small>

### `fw_ext_hfbuilder_unwrap_auto_sections` {#fw_ext_hfbuilder_unwrap_auto_sections}
*🔌 pluggable*

```php
fw_ext_hfbuilder_unwrap_auto_sections( $shortcodes )
```

Strip [section auto_generated="true"]…[/section] wrappers (user-authored sections are preserved). Reuses the snippets implementation when present so the two stay in lockstep. Name preserved from the former header-footer-builder extension (also reused by fw_ext_hfbuilder_render above).

| Parameter | Type | Description |
| --- | --- | --- |
| `$shortcodes` | `string` | — |

**Returns** `string`

<small>Source: `framework/extensions/theme-builder/helpers.php:68`</small>

### `fw_ext_membership_ai_atts` {#fw_ext_membership_ai_atts}

```php
fw_ext_membership_ai_atts( $tag, array $over = array() )
```

**Returns** `array` An element's atts with every option at its default (the views read missing atts as empty).

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:273`</small>

### `fw_ext_membership_ai_builder_page` {#fw_ext_membership_ai_builder_page}

```php
fw_ext_membership_ai_builder_page( $title, $shortcode, $heading = '' )
```

A page holding one element (and an optional heading), stored the way the builder stores it (the kit's building-pages.md recipe): post row first, then the flat json + builder_active keys and the fw_options aggregate, written last with no render in between.

**Returns** `int\|WP_Error` The page id.

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:286`</small>

### `fw_ext_membership_ai_describe` {#fw_ext_membership_ai_describe}

```php
fw_ext_membership_ai_describe()
```

**Returns** `array`

<small>Source: `framework/extensions/membership/includes/ai-abilities.php:101`</small>

### `fw_ext_membership_ai_emails` {#fw_ext_membership_ai_emails}

```php
fw_ext_membership_ai_emails( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:705`</small>

### `fw_ext_membership_ai_find_members` {#fw_ext_membership_ai_find_members}

```php
fw_ext_membership_ai_find_members( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:412`</small>

### `fw_ext_membership_ai_manage_member` {#fw_ext_membership_ai_manage_member}

```php
fw_ext_membership_ai_manage_member( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:436`</small>

### `fw_ext_membership_ai_membership_out` {#fw_ext_membership_ai_membership_out}

```php
fw_ext_membership_ai_membership_out( array $m )
```

**Returns** `array` A membership as the abilities show it.

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:255`</small>

### `fw_ext_membership_ai_modules` {#fw_ext_membership_ai_modules}

```php
fw_ext_membership_ai_modules( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:370`</small>

### `fw_ext_membership_ai_needs` {#fw_ext_membership_ai_needs}

```php
fw_ext_membership_ai_needs( $class, $module_label )
```

**Returns** `WP_Error\|null` An error when a module the ability needs is off.

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:220`</small>

### `fw_ext_membership_ai_payment_settings` {#fw_ext_membership_ai_payment_settings}

```php
fw_ext_membership_ai_payment_settings( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:528`</small>

### `fw_ext_membership_ai_plan` {#fw_ext_membership_ai_plan}

```php
fw_ext_membership_ai_plan( $ref )
```

**Returns** `array\|null` A plan by slug, id or name.

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:225`</small>

### `fw_ext_membership_ai_plan_ids` {#fw_ext_membership_ai_plan_ids}

```php
fw_ext_membership_ai_plan_ids( $refs )
```

**Returns** `int[]\|WP_Error` Plan ids for a list of slugs / names.

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:242`</small>

### `fw_ext_membership_ai_profile_fields` {#fw_ext_membership_ai_profile_fields}

```php
fw_ext_membership_ai_profile_fields( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:736`</small>

### `fw_ext_membership_ai_register` {#fw_ext_membership_ai_register}
*🔌 pluggable*

```php
fw_ext_membership_ai_register()
```

<small>Source: `framework/extensions/membership/includes/ai-abilities.php:23`</small>

### `fw_ext_membership_ai_register_manage` {#fw_ext_membership_ai_register_manage}
*🔌 pluggable*

```php
fw_ext_membership_ai_register_manage()
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:29`</small>

### `fw_ext_membership_ai_report` {#fw_ext_membership_ai_report}

```php
fw_ext_membership_ai_report( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:789`</small>

### `fw_ext_membership_ai_save_coupon` {#fw_ext_membership_ai_save_coupon}

```php
fw_ext_membership_ai_save_coupon( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:595`</small>

### `fw_ext_membership_ai_save_course` {#fw_ext_membership_ai_save_course}

```php
fw_ext_membership_ai_save_course( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:622`</small>

### `fw_ext_membership_ai_save_plan` {#fw_ext_membership_ai_save_plan}

```php
fw_ext_membership_ai_save_plan( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/membership/includes/ai-abilities.php:147`</small>

### `fw_ext_membership_ai_save_rule` {#fw_ext_membership_ai_save_rule}

```php
fw_ext_membership_ai_save_rule( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/membership/includes/ai-abilities.php:228`</small>

### `fw_ext_membership_ai_sell_item` {#fw_ext_membership_ai_sell_item}

```php
fw_ext_membership_ai_sell_item( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:769`</small>

### `fw_ext_membership_ai_settings` {#fw_ext_membership_ai_settings}

```php
fw_ext_membership_ai_settings( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array`

<small>Source: `framework/extensions/membership/includes/ai-abilities.php:304`</small>

### `fw_ext_membership_ai_setup_pages` {#fw_ext_membership_ai_setup_pages}

```php
fw_ext_membership_ai_setup_pages( $in )
```

<small>Source: `framework/extensions/membership/includes/ai-abilities-manage.php:318`</small>

### `fw_ext_seo_ai_fields` {#fw_ext_seo_ai_fields}

```php
fw_ext_seo_ai_fields()
```

Editable per-page fields (FW_SEO_Store names) the AI may set.

<small>Source: `framework/extensions/seo/includes/ai-abilities.php:22`</small>

### `fw_ext_seo_ai_page` {#fw_ext_seo_ai_page}

```php
fw_ext_seo_ai_page( $post_id )
```

The resolved SEO of one post.

| Parameter | Type | Description |
| --- | --- | --- |
| `$post_id` | `int` | — |

**Returns** `array`

<small>Source: `framework/extensions/seo/includes/ai-abilities.php:32`</small>

### `fw_ext_seo_ai_register` {#fw_ext_seo_ai_register}
*🔌 pluggable*

```php
fw_ext_seo_ai_register()
```

<small>Source: `framework/extensions/seo/includes/ai-abilities.php:71`</small>

### `fw_ext_short_links_create` {#fw_ext_short_links_create}
*🔌 pluggable*

```php
fw_ext_short_links_create( array $data )
```

Create a link with the same rules as the admin screen. Unset keys take the site defaults; an empty slug is generated.

fallback_url, nofollow, sponsored, new_window, param_forwarding, track

| Parameter | Type | Description |
| --- | --- | --- |
| `$data` | `array` | target_url (required), slug, title, notes, redirect_type, status, |

**Returns** `object\|WP_Error`

<small>Source: `framework/extensions/short-links/helpers.php:54`</small>

### `fw_ext_short_links_get` {#fw_ext_short_links_get}
*🔌 pluggable*

```php
fw_ext_short_links_get( $id_or_slug )
```

A link by id or slug (trashed links included — check -&gt;deleted_at).

| Parameter | Type | Description |
| --- | --- | --- |
| `$id_or_slug` | `int\|string` | — |

**Returns** `object\|null`

<small>Source: `framework/extensions/short-links/helpers.php:18`</small>

### `fw_ext_short_links_url` {#fw_ext_short_links_url}
*🔌 pluggable*

```php
fw_ext_short_links_url( $link )
```

The public short URL of a link (by id, slug or row), or '' when there is none.

| Parameter | Type | Description |
| --- | --- | --- |
| `$link` | `int\|string\|object` | — |

**Returns** `string`

<small>Source: `framework/extensions/short-links/helpers.php:35`</small>

### `fw_ext_theme_builder_ai_conditions` {#fw_ext_theme_builder_ai_conditions}

```php
fw_ext_theme_builder_ai_conditions()
```

Loads the conditions helper outside wp-admin (REST / MCP requests).

<small>Source: `framework/extensions/theme-builder/includes/ai-abilities.php:24`</small>

### `fw_ext_theme_builder_ai_part_ref` {#fw_ext_theme_builder_ai_part_ref}

```php
fw_ext_theme_builder_ai_part_ref( $id )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$id` | `int` | — |

**Returns** `array\|null` &#123; id, title &#125;

<small>Source: `framework/extensions/theme-builder/includes/ai-abilities.php:39`</small>

### `fw_ext_theme_builder_ai_parts` {#fw_ext_theme_builder_ai_parts}

```php
fw_ext_theme_builder_ai_parts()
```

**Returns** `array` part post type =&gt; kind

<small>Source: `framework/extensions/theme-builder/includes/ai-abilities.php:31`</small>

### `fw_ext_theme_builder_ai_register` {#fw_ext_theme_builder_ai_register}
*🔌 pluggable*

```php
fw_ext_theme_builder_ai_register()
```

<small>Source: `framework/extensions/theme-builder/includes/ai-abilities.php:44`</small>

### `fw_ext_theme_builder_ai_save_template` {#fw_ext_theme_builder_ai_save_template}

```php
fw_ext_theme_builder_ai_save_template( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/theme-builder/includes/ai-abilities.php:117`</small>

### `fw_ext_theme_builder_print_body_region` {#fw_ext_theme_builder_print_body_region}
*🔌 pluggable*

```php
fw_ext_theme_builder_print_body_region( $body_id )
```

ECHO a Body Template's content region for the current request, handling the three render modes (singular / archive-loop / static) and the Loop Layout meta. Single source of truth shared by the unysonplus-theme body wrapper (views/body-template.php) and the theme-independent standalone document (views/standalone-template.php) so both stay in lockstep. Caller supplies the surrounding chrome (header/footer); this only prints the body region.

| Parameter | Type | Description |
| --- | --- | --- |
| `$body_id` | `int` | — |

**Returns** `void`

<small>Source: `framework/extensions/theme-builder/helpers.php:136`</small>

### `fw_ext_theme_builder_render_body` {#fw_ext_theme_builder_render_body}
*🔌 pluggable*

```php
fw_ext_theme_builder_render_body( $post_id )
```

Render an up_body Body Template's page-builder content by ID, returning the full HTML (sections preserved — unlike a header/footer, a body owns its own sections). Recursion-guarded; returns '' for invalid/unpublished posts, the wrong post type, or when the page-builder extension is inactive.

Not yet wired into the front end (the body template_include path lands with the
render-wiring phase) — exposed now so the resolver + future wiring share one
render entry point.

| Parameter | Type | Description |
| --- | --- | --- |
| `$post_id` | `int` | — |

**Returns** `string`

<small>Source: `framework/extensions/theme-builder/helpers.php:99`</small>

### `fw_ext_woocommerce_ai_after_restore` {#fw_ext_woocommerce_ai_after_restore}

```php
fw_ext_woocommerce_ai_after_restore( $rev )
```

After an AI undo restored a product's meta, re-save it through WooCommerce so its caches and lookup tables agree with the restored values.

| Parameter | Type | Description |
| --- | --- | --- |
| `$rev` | `array` | — |

<small>Source: `framework/extensions/woocommerce/includes/ai-abilities.php:297`</small>

### `fw_ext_woocommerce_ai_product_meta` {#fw_ext_woocommerce_ai_product_meta}

```php
fw_ext_woocommerce_ai_product_meta()
```

Product meta keys a save can touch (snapshotted for undo).

<small>Source: `framework/extensions/woocommerce/includes/ai-abilities.php:36`</small>

### `fw_ext_woocommerce_ai_register` {#fw_ext_woocommerce_ai_register}
*🔌 pluggable*

```php
fw_ext_woocommerce_ai_register()
```

<small>Source: `framework/extensions/woocommerce/includes/ai-abilities.php:63`</small>

### `fw_ext_woocommerce_ai_row` {#fw_ext_woocommerce_ai_row}

```php
fw_ext_woocommerce_ai_row( $p )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$p` | `WC_Product` | — |

**Returns** `array`

<small>Source: `framework/extensions/woocommerce/includes/ai-abilities.php:44`</small>

### `fw_ext_woocommerce_ai_save_product` {#fw_ext_woocommerce_ai_save_product}

```php
fw_ext_woocommerce_ai_save_product( $in )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$in` | `array` | — |

**Returns** `array\|WP_Error`

<small>Source: `framework/extensions/woocommerce/includes/ai-abilities.php:172`</small>

### `fw_ext_woocommerce_ai_settings_schema` {#fw_ext_woocommerce_ai_settings_schema}

```php
fw_ext_woocommerce_ai_settings_schema()
```

**Returns** `array` id =&gt; option — the settings page's leaves.

<small>Source: `framework/extensions/woocommerce/includes/ai-abilities.php:24`</small>

### `fw_language_current` {#fw_language_current}
*🔌 pluggable*

```php
fw_language_current()
```

The language of this request.

<small>Source: `framework/extensions/languages/includes/class-fw-languages.php:550`</small>

### `fw_language_of` {#fw_language_of}
*🔌 pluggable*

```php
fw_language_of( $post_id )
```

A post's language code.

<small>Source: `framework/extensions/languages/includes/class-fw-languages.php:554`</small>

### `fw_language_translations` {#fw_language_translations}
*🔌 pluggable*

```php
fw_language_translations( $post_id )
```

A post's translation set: code =&gt; post ID.

<small>Source: `framework/extensions/languages/includes/class-fw-languages.php:558`</small>

### `fw_language_url` {#fw_language_url}
*🔌 pluggable*

```php
fw_language_url( $code, $post_id = null )
```

Where language $code's version of the current page (or $post_id) is.

<small>Source: `framework/extensions/languages/includes/class-fw-languages.php:562`</small>

### `fw_languages` {#fw_languages}
*🔌 pluggable*

```php
fw_languages()
```

The site languages: code =&gt; [ name, code, locale, prefix, default ].

<small>Source: `framework/extensions/languages/includes/class-fw-languages.php:546`</small>

### `fw_languages_link` {#fw_languages_link}
*🔌 pluggable*

```php
fw_languages_link( $src_id, $new_id, $code )
```

Link $new_id as the $code translation of $src_id (used by the AI Assistant's translate_page).

<small>Source: `framework/extensions/languages/includes/class-fw-languages.php:566`</small>

### `fw_live_editor_is_canvas` {#fw_live_editor_is_canvas}
*🔌 pluggable*

```php
fw_live_editor_is_canvas()
```

Whether this request renders the Live Editor: its screen or its canvas (Edit or Preview). Floating front-end tools (the Scroll Ruler, the Scroll Timeline, the chat bubble) check it and stay off the canvas. False when the Live Editor is off.

**Returns** `bool`

<small>Source: `framework/extensions/live-editor/class-fw-extension-live-editor.php:3053`</small>

### `fw_live_editor_scroll_tools` {#fw_live_editor_scroll_tools}
*🔌 pluggable*

```php
fw_live_editor_scroll_tools()
```

Whether this request is the Live Editor's Preview canvas opened with Animate › Scroll tools: the one place the Scroll Ruler and the Scroll Timeline load (Animation Creator A5). False when the Live Editor is off.

**Returns** `bool`

<small>Source: `framework/extensions/live-editor/class-fw-extension-live-editor.php:3066`</small>

### `fw_mbr_bar_chart` {#fw_mbr_bar_chart}

```php
fw_mbr_bar_chart( array $values, $title )
```

A small bar chart (inline SVG, no library).

| Parameter | Type | Description |
| --- | --- | --- |
| `$values` | `array` | label =&gt; number |
| `$title` | `string` | — |

**Returns** `string`

<small>Source: `framework/extensions/membership/modules/analytics/analytics.php:48`</small>

### `fw_seo_archive_title` {#fw_seo_archive_title}
*🔌 pluggable*

```php
fw_seo_archive_title( FW_SEO_Context $ctx )
```

A readable title for whatever archive the context describes.

Deliberately not get_the_archive_title(): that prefixes with "Category:"
and friends, which is right on a page heading and wrong inside a &lt;title&gt;.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ctx` | `FW_SEO_Context` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:212`</small>

### `fw_seo_at_handle` {#fw_seo_at_handle}
*🔌 pluggable*

```php
fw_seo_at_handle( $value )
```

Normalise a social handle to `@name`.

People paste all three of `name`, `@name` and the full profile URL, and
Twitter's tag only accepts the middle one — so accept all three rather
than emitting a tag that silently does nothing.

| Parameter | Type | Description |
| --- | --- | --- |
| `$value` | `string` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:496`</small>

### `fw_seo_auto_description` {#fw_seo_auto_description}
*🔌 pluggable*

```php
fw_seo_auto_description( FW_SEO_Context $ctx )
```

Generate a description from whatever the context is about.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ctx` | `FW_SEO_Context` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:263`</small>

### `fw_seo_canonical_url` {#fw_seo_canonical_url}
*🔌 pluggable*

```php
fw_seo_canonical_url( FW_SEO_Context $ctx )
```

The canonical URL for a context, paging included.

Page two of an archive is its own canonical, not a duplicate of page one —
pointing every page at page one hides the rest of the archive from the
index, which is the opposite of what the setting is usually reached for.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ctx` | `FW_SEO_Context` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:313`</small>

### `fw_seo_context` {#fw_seo_context}
*🔌 pluggable*

```php
fw_seo_context()
```

The SEO context for the current request, resolved once.

**Returns** `FW_SEO_Context\|null` Null before the `wp` action has run.

<small>Source: `framework/extensions/seo/helpers.php:18`</small>

### `fw_seo_description` {#fw_seo_description}
*🔌 pluggable*

```php
fw_seo_description()
```

The resolved meta description for the current request.

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:444`</small>

### `fw_seo_description_limit` {#fw_seo_description_limit}
*🔌 pluggable*

```php
fw_seo_description_limit()
```

How long an auto-generated description may be.

Only auto-generated text is trimmed — a description the user wrote is
theirs, and silently cutting it would be worse than letting a search
engine decide where to end the snippet.

**Returns** `int`

<small>Source: `framework/extensions/seo/helpers.php:49`</small>

### `fw_seo_og_type` {#fw_seo_og_type}
*🔌 pluggable*

```php
fw_seo_og_type( FW_SEO_Context $ctx )
```

The Open Graph object type for a context.

Kept narrow on purpose. Open Graph defines a long list of types, most of
which change how a card renders only on networks nobody targets, and
claiming `article` for a contact page is a small lie that costs a real
signal. Anything that is not a dated, authored post is a `website`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ctx` | `FW_SEO_Context` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:464`</small>

### `fw_seo_paged_url` {#fw_seo_paged_url}
*🔌 pluggable*

```php
fw_seo_paged_url( $url, $page )
```

Append the pagination segment to a URL, honouring plain permalinks.

| Parameter | Type | Description |
| --- | --- | --- |
| `$url` | `string` | — |
| `$page` | `int` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:340`</small>

### `fw_seo_primary_term` {#fw_seo_primary_term}
*🔌 pluggable*

```php
fw_seo_primary_term( $post_id, $taxonomy )
```

A post's primary term in a taxonomy.

A post filed in several unrelated terms has no natural "main" one, so
picking the first would change between requests as terms are reordered.
An editor-chosen primary term recorded by Yoast or Rank Math is honoured
first — the breadcrumbs extension already reads the same keys, and the two
disagreeing about a post's category would be worse than either choice.

| Parameter | Type | Description |
| --- | --- | --- |
| `$post_id` | `int` | — |
| `$taxonomy` | `string` | — |

**Returns** `WP_Term\|null`

<small>Source: `framework/extensions/seo/helpers.php:167`</small>

### `fw_seo_robots` {#fw_seo_robots}
*🔌 pluggable*

```php
fw_seo_robots( FW_SEO_Context $ctx )
```

The robots directives for a context, as an ordered list.

Resolution order is deliberate: a per-object override wins over the
per-location setting, which wins over the site-wide defaults — and the
site's own "Discourage search engines" checkbox beats all of them, because
silently indexing a site whose owner asked us not to would be indefensible.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ctx` | `FW_SEO_Context` | — |

**Returns** `array&lt;int,string&gt;`

<small>Source: `framework/extensions/seo/helpers.php:370`</small>

### `fw_seo_scalar` {#fw_seo_scalar}
*🔌 pluggable*

```php
fw_seo_scalar( $value )
```

Meta values can be anything; a tag needs a string.

| Parameter | Type | Description |
| --- | --- | --- |
| `$value` | `mixed` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:105`</small>

### `fw_seo_separator` {#fw_seo_separator}
*🔌 pluggable*

```php
fw_seo_separator()
```

The configured title separator.

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:31`</small>

### `fw_seo_sitemap_date` {#fw_seo_sitemap_date}
*🔌 pluggable*

```php
fw_seo_sitemap_date( $gmt_datetime )
```

A GMT datetime as W3C, which is the only format the sitemap schema takes.

| Parameter | Type | Description |
| --- | --- | --- |
| `$gmt_datetime` | `string` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/includes/sitemap-providers.php:130`</small>

### `fw_seo_sitemap_post_count` {#fw_seo_sitemap_post_count}
*🔌 pluggable*

```php
fw_seo_sitemap_post_count( $post_type )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$post_type` | `string` | — |

**Returns** `int`

<small>Source: `framework/extensions/seo/includes/sitemap-providers.php:176`</small>

### `fw_seo_sitemap_post_images` {#fw_seo_sitemap_post_images}
*🔌 pluggable*

```php
fw_seo_sitemap_post_images( WP_Post $post )
```

Images to list for a post: the featured image, plus any in the content.

Capped deliberately — a gallery page can carry hundreds, and a sitemap
listing every thumbnail on a site is mostly weight.

| Parameter | Type | Description |
| --- | --- | --- |
| `$post` | `WP_Post` | — |

**Returns** `array&lt;int,string&gt;`

<small>Source: `framework/extensions/seo/includes/sitemap-providers.php:244`</small>

### `fw_seo_sitemap_post_query_args` {#fw_seo_sitemap_post_query_args}
*🔌 pluggable*

```php
fw_seo_sitemap_post_query_args( $post_type )
```

The shared query for a post-type sitemap page.

The noindex exclusion is a plain meta query, which is only possible
because the overrides live in discrete meta keys rather than inside a
serialised option blob.

| Parameter | Type | Description |
| --- | --- | --- |
| `$post_type` | `string` | — |

**Returns** `array`

<small>Source: `framework/extensions/seo/includes/sitemap-providers.php:149`</small>

### `fw_seo_sitemap_post_urls` {#fw_seo_sitemap_post_urls}
*🔌 pluggable*

```php
fw_seo_sitemap_post_urls( $post_type, $page, $per_page )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$post_type` | `string` | — |
| `$page` | `int` | — |
| `$per_page` | `int` | — |

**Returns** `array&lt;int,array&gt;`

<small>Source: `framework/extensions/seo/includes/sitemap-providers.php:197`</small>

### `fw_seo_sitemap_source_enabled` {#fw_seo_sitemap_source_enabled}
*🔌 pluggable*

```php
fw_seo_sitemap_source_enabled( $location_key, $setting_id )
```

Should this source contribute URLs?

Called at request time, never at file scope. Reading the extension
settings while this file is being included would force Unyson's
option-type initialisation before the page-builder extension has
registered its `page-builder` type, which fatals every builder page.

| Parameter | Type | Description |
| --- | --- | --- |
| `$location_key` | `string` | A FW_SEO_Locations key, e.g. 'post:page'. |
| `$setting_id` | `string` | The Sitemap-tab switch for this source. |

**Returns** `bool`

<small>Source: `framework/extensions/seo/includes/sitemap-providers.php:113`</small>

### `fw_seo_sitemap_term_count` {#fw_seo_sitemap_term_count}
*🔌 pluggable*

```php
fw_seo_sitemap_term_count( $taxonomy )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$taxonomy` | `string` | — |

**Returns** `int`

<small>Source: `framework/extensions/seo/includes/sitemap-providers.php:291`</small>

### `fw_seo_sitemap_term_urls` {#fw_seo_sitemap_term_urls}
*🔌 pluggable*

```php
fw_seo_sitemap_term_urls( $taxonomy, $page, $per_page )
```

| Parameter | Type | Description |
| --- | --- | --- |
| `$taxonomy` | `string` | — |
| `$page` | `int` | — |
| `$per_page` | `int` | — |

**Returns** `array&lt;int,array&gt;`

<small>Source: `framework/extensions/seo/includes/sitemap-providers.php:309`</small>

### `fw_seo_term_names` {#fw_seo_term_names}
*🔌 pluggable*

```php
fw_seo_term_names( $post_id, $taxonomy )
```

A post's terms in one taxonomy, comma separated.

| Parameter | Type | Description |
| --- | --- | --- |
| `$post_id` | `int` | — |
| `$taxonomy` | `string` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:135`</small>

### `fw_seo_title` {#fw_seo_title}
*🔌 pluggable*

```php
fw_seo_title()
```

The resolved SEO title for the current request.

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:431`</small>

### `fw_seo_truncate` {#fw_seo_truncate}
*🔌 pluggable*

```php
fw_seo_truncate( $text, $limit )
```

Trim to a character limit on a word boundary, never mid-word.

| Parameter | Type | Description |
| --- | --- | --- |
| `$text` | `string` | — |
| `$limit` | `int` | — |

**Returns** `string`

<small>Source: `framework/extensions/seo/helpers.php:64`</small>

### `fw_seo_uninstall_site` {#fw_seo_uninstall_site}
*🔌 pluggable*

```php
fw_seo_uninstall_site( $only_if_asked = true )
```

Remove every trace of the extension from the current site.

| Parameter | Type | Description |
| --- | --- | --- |
| `$only_if_asked` | `bool` | Check the site's own setting first. |

<small>Source: `framework/extensions/seo/uninstall.php:25`</small>

### `fw_sm_compat_filter_plugins` {#fw_sm_compat_filter_plugins}

```php
fw_sm_compat_filter_plugins( $plugins )
```

Trim the active plugin list to the whitelist.

| Parameter | Type | Description |
| --- | --- | --- |
| `$plugins` | `mixed` | — |

**Returns** `array`

<small>Source: `framework/extensions/site-migration/compatibility/fw-site-migration-compatibility.php:98`</small>

### `fw_sm_compat_filter_site_plugins` {#fw_sm_compat_filter_site_plugins}

```php
fw_sm_compat_filter_site_plugins( $plugins )
```

The network-activated equivalent, which is keyed by plugin file.

| Parameter | Type | Description |
| --- | --- | --- |
| `$plugins` | `mixed` | — |

**Returns** `array`

<small>Source: `framework/extensions/site-migration/compatibility/fw-site-migration-compatibility.php:130`</small>

### `fw_sm_compat_is_migration_request` {#fw_sm_compat_is_migration_request}

```php
fw_sm_compat_is_migration_request()
```

Is the current request one of ours?

Kept narrow on purpose. Getting a false positive here means a real page load
renders with half its plugins missing, which is far worse than a migration
slice running with the full stack loaded.

**Returns** `bool`

<small>Source: `framework/extensions/site-migration/compatibility/fw-site-migration-compatibility.php:44`</small>

### `fw_sm_compat_stub_theme` {#fw_sm_compat_stub_theme}

```php
fw_sm_compat_stub_theme( $dir )
```

Point the theme at the bundled stub.

A theme's functions.php can do anything at all — register post types, open
connections, enqueue a megabyte of code. None of it is wanted here, and a
migration request renders no front end, so a stub with an empty functions.php
is strictly better.

| Parameter | Type | Description |
| --- | --- | --- |
| `$dir` | `string` | — |

**Returns** `string`

<small>Source: `framework/extensions/site-migration/compatibility/fw-site-migration-compatibility.php:164`</small>

### `fw_sm_compat_whitelist` {#fw_sm_compat_whitelist}

```php
fw_sm_compat_whitelist()
```

The plugins that must stay loaded.

UnysonPlus itself, obviously — the migration lives inside it. Anything else a
site genuinely needs can be added through the option below, which the
extension writes and this file reads without loading any framework code.

**Returns** `string[]`

<small>Source: `framework/extensions/site-migration/compatibility/fw-site-migration-compatibility.php:77`</small>

### `fw_tb_part_usage_map` {#fw_tb_part_usage_map}

```php
fw_tb_part_usage_map()
```

Which Template uses which part — built once per request.

A Header/Body/Footer preset can be shared by any number of Templates, and
nothing on the preset's own screens used to say so, which made deleting a
shared header a silent way to blank the chrome on several parts of the site at
once. Both the preset list tables and the preset editor read this.

One pass over the Templates (2 queries, since WP primes the meta cache in bulk)
rather than a query per preset, so a list table of 20 presets costs the same as
one.

**Returns** `array&lt;int,int[]&gt;` part id =&gt; template ids

<small>Source: `framework/extensions/theme-builder/helpers.php:206`</small>

### `fw_tb_preview_url` {#fw_tb_preview_url}

```php
fw_tb_preview_url( $args, $against = '' )
```

Build a front-end preview URL. `$args` accepts `template` =&gt; id, or any of `header`/`body`/`footer` =&gt; id. `$against` is the page URL to preview on (defaults to the site home).

| Parameter | Type | Description |
| --- | --- | --- |
| `$args` | `array` | — |
| `$against` | `string` | — |

**Returns** `string`

<small>Source: `framework/extensions/theme-builder/hooks.php:221`</small>

### `fw_tb_templates_using_part` {#fw_tb_templates_using_part}

```php
fw_tb_templates_using_part( $part_id )
```

The Templates that reference a given Header/Body/Footer preset.

| Parameter | Type | Description |
| --- | --- | --- |
| `$part_id` | `int` | — |

**Returns** `int[]` template ids (empty when nothing uses it)

<small>Source: `framework/extensions/theme-builder/helpers.php:250`</small>

### `fw_tpl_lib__fetch_json` {#fw_tpl_lib__fetch_json}
*🔌 pluggable*

```php
fw_tpl_lib__fetch_json( $url )
```

GET a URL and json_decode it. Returns array|WP_Error.

<small>Source: `framework/extensions/template-library/includes/installer.php:390`</small>

### `fw_tpl_lib__import_assets` {#fw_tpl_lib__import_assets}
*🔌 pluggable*

```php
fw_tpl_lib__import_assets( array &$envelope, $base, $title )
```

A template's own pictures. In the template, a picture is the relative path "assets/&lt;file&gt;" (an image option's url, or any string such as a background). On install each file is downloaded from beside the template and added to the Media Library once (the same file installed again, by this or another template, reuses its attachment), and the template is rewritten to the attachment: url → its address, and attachment_id beside it when the option has one. So a starter page arrives with its photos, on the site's own server, replaceable in the Media Library like any other.

| Parameter | Type | Description |
| --- | --- | --- |
| `$envelope` | `array` | The export envelope (its `json` is rewritten in place). |
| `$base` | `string` | URL of the template's folder (…/templates/&lt;slug&gt;/). |
| `$title` | `string` | Template title, for the attachments' descriptions. |

**Returns** `int\|WP_Error` How many pictures were imported or reused.

<small>Source: `framework/extensions/template-library/includes/installer.php:283`</small>

### `fw_tpl_lib__read_envelope_json` {#fw_tpl_lib__read_envelope_json}
*🔌 pluggable*

```php
fw_tpl_lib__read_envelope_json( $file, $kind )
```

Read an export-envelope file and return its inner `json` string if valid for the given kind, else ''. Used for both bundled and installed templates.

<small>Source: `framework/extensions/template-library/includes/predefined-templates.php:74`</small>

### `fw_tpl_lib__rrmdir` {#fw_tpl_lib__rrmdir}
*🔌 pluggable*

```php
fw_tpl_lib__rrmdir( $dir )
```

Recursively delete a directory (temp + uninstall).

<small>Source: `framework/extensions/template-library/includes/installer.php:407`</small>

### `fw_tpl_lib__validate_envelope` {#fw_tpl_lib__validate_envelope}
*🔌 pluggable*

```php
fw_tpl_lib__validate_envelope( $envelope, $kind )
```

Validate a downloaded/bundled export envelope: it must be an _fw_template_export for the page-builder of the expected kind, whose inner `json` decodes to a non-empty builder tree.

| Parameter | Type | Description |
| --- | --- | --- |
| `$envelope` | `array` | Decoded envelope. |
| `$kind` | `string` | Expected kind (section\|column\|full). |

**Returns** `true\|WP_Error`

<small>Source: `framework/extensions/template-library/includes/installer.php:365`</small>

### `fw_tpl_lib_allowed_kinds` {#fw_tpl_lib_allowed_kinds}
*🔌 pluggable*

```php
fw_tpl_lib_allowed_kinds()
```

The template kinds the builder's predefined lists accept.

<small>Source: `framework/extensions/template-library/includes/installer.php:51`</small>

### `fw_tpl_lib_builder_payload` {#fw_tpl_lib_builder_payload}
*🔌 pluggable*

```php
fw_tpl_lib_builder_payload()
```

The full data the in-builder panel renders: library items (with the builder tree attached for insertable ones), the user's saved templates, categories, and catalog availability.

<small>Source: `framework/extensions/template-library/includes/builder-panel.php:75`</small>

### `fw_tpl_lib_bundled_catalog` {#fw_tpl_lib_bundled_catalog}
*🔌 pluggable*

```php
fw_tpl_lib_bundled_catalog()
```

The bundled catalog: reads templates/catalog.json shipped in the extension (same shape as the remote catalog's `templates` map, minus base_url — the thumb path is resolved against the bundled folder URI). Cached per request.

**Returns** `array` slug =&gt; &#123; slug, title, category, kind, description, thumb &#125;

<small>Source: `framework/extensions/template-library/includes/predefined-templates.php:30`</small>

### `fw_tpl_lib_bundled_dir` {#fw_tpl_lib_bundled_dir}
*🔌 pluggable*

```php
fw_tpl_lib_bundled_dir()
```

Absolute path of the bundled-templates folder shipped in the extension.

<small>Source: `framework/extensions/template-library/includes/installer.php:35`</small>

### `fw_tpl_lib_bundled_uri` {#fw_tpl_lib_bundled_uri}
*🔌 pluggable*

```php
fw_tpl_lib_bundled_uri()
```

Public URI of the bundled-templates folder (for thumbnails).

<small>Source: `framework/extensions/template-library/includes/installer.php:43`</small>

### `fw_tpl_lib_catalog` {#fw_tpl_lib_catalog}
*🔌 pluggable*

```php
fw_tpl_lib_catalog( $force = false )
```

Fetch + decode the remote catalog, cached in a transient (12h). Returns a normalized array, or an empty shape on failure (cached briefly so a flaky network doesn't retry on every page load).

| Parameter | Type | Description |
| --- | --- | --- |
| `$force` | `bool` | Bypass the transient (explicit "refresh"). |

**Returns** `array` &#123; version:int, base_url:string, templates:&#123; slug =&gt; &#123;...&#125; &#125; &#125;

<small>Source: `framework/extensions/template-library/includes/installer.php:80`</small>

### `fw_tpl_lib_catalog_url` {#fw_tpl_lib_catalog_url}
*🔌 pluggable*

```php
fw_tpl_lib_catalog_url()
```

URL of the catalog.json describing installable templates. Filterable.

<small>Source: `framework/extensions/template-library/includes/installer.php:62`</small>

### `fw_tpl_lib_feed_predefined` {#fw_tpl_lib_feed_predefined}
*🔌 pluggable*

```php
fw_tpl_lib_feed_predefined( $templates, $kind )
```

Filter callback: append this library's templates of $kind to the builder's predefined list.

| Parameter | Type | Description |
| --- | --- | --- |
| `$templates` | `array` | Existing predefined templates (id =&gt; &#123;title, json&#125;). |
| `$kind` | `string` | section\|column\|full |

**Returns** `array`

<small>Source: `framework/extensions/template-library/includes/predefined-templates.php:128`</small>

### `fw_tpl_lib_install` {#fw_tpl_lib_install}
*🔌 pluggable*

```php
fw_tpl_lib_install( $slug )
```

Download one template envelope from the catalog into the uploads install dir. Atomic: writes into a temp dir, then renames into place.

| Parameter | Type | Description |
| --- | --- | --- |
| `$slug` | `string` | — |

**Returns** `true\|WP_Error`

<small>Source: `framework/extensions/template-library/includes/installer.php:180`</small>

### `fw_tpl_lib_install_dir` {#fw_tpl_lib_install_dir}
*🔌 pluggable*

```php
fw_tpl_lib_install_dir()
```

Absolute path of the uploads install dir (no trailing slash). Filterable.

<small>Source: `framework/extensions/template-library/includes/installer.php:27`</small>

### `fw_tpl_lib_installed_meta` {#fw_tpl_lib_installed_meta}
*🔌 pluggable*

```php
fw_tpl_lib_installed_meta( $slug )
```

Decoded meta.json for one installed template, or null.

<small>Source: `framework/extensions/template-library/includes/installer.php:159`</small>

### `fw_tpl_lib_installed_slugs` {#fw_tpl_lib_installed_slugs}
*🔌 pluggable*

```php
fw_tpl_lib_installed_slugs()
```

Slugs of templates installed under uploads (a dir with template.json + meta.json).

<small>Source: `framework/extensions/template-library/includes/installer.php:141`</small>

### `fw_tpl_lib_installer_categories` {#fw_tpl_lib_installer_categories}
*🔌 pluggable*

```php
fw_tpl_lib_installer_categories( $items = null )
```

Distinct category names across the current item list (sorted).

<small>Source: `framework/extensions/template-library/includes/installer.php:490`</small>

### `fw_tpl_lib_installer_items` {#fw_tpl_lib_installer_items}
*🔌 pluggable*

```php
fw_tpl_lib_installer_items()
```

Flat list the admin grid renders, one entry per template: &#123; slug, title, category, kind, description, thumb, state: 'bundled'|'installed'|'available' &#125;

Bundled templates (shipped in the extension) are always present and can't be
removed. Installed templates were downloaded and can be removed. Catalog
entries not present locally are available to install.

<small>Source: `framework/extensions/template-library/includes/installer.php:430`</small>

### `fw_tpl_lib_installer_payload` {#fw_tpl_lib_installer_payload}
*🔌 pluggable*

```php
fw_tpl_lib_installer_payload()
```

Everything the admin grid JS needs, localized as `upwTemplateLibrary`.

<small>Source: `framework/extensions/template-library/includes/installer.php:504`</small>

### `fw_tpl_lib_registered_templates` {#fw_tpl_lib_registered_templates}
*🔌 pluggable*

```php
fw_tpl_lib_registered_templates()
```

All templates to register, keyed slug =&gt; &#123; title, kind, json &#125;. Bundled first, then installed (installed wins on a slug clash). Cached per request.

<small>Source: `framework/extensions/template-library/includes/predefined-templates.php:87`</small>

### `fw_tpl_lib_uninstall` {#fw_tpl_lib_uninstall}
*🔌 pluggable*

```php
fw_tpl_lib_uninstall( $slug )
```

Remove an installed template. Bundled templates have no uploads dir, so this is a no-op error for them.

| Parameter | Type | Description |
| --- | --- | --- |
| `$slug` | `string` | — |

**Returns** `true\|WP_Error`

<small>Source: `framework/extensions/template-library/includes/installer.php:254`</small>

### `fw_tpl_lib_user_templates` {#fw_tpl_lib_user_templates}
*🔌 pluggable*

```php
fw_tpl_lib_user_templates()
```

The current user's own saved page-builder templates, scanned straight from the wp_options rows the builder writes (one per saved template, keyed by a documented prefix per kind). Predefined/library templates are NOT stored as options, so this returns only user-saved ones — exactly the "My Templates" set. The heavy `json` body is fetched lazily on insert via the builder's own load endpoint, so this stays light.

**Returns** `array` list of &#123; id, title, kind, created &#125;

<small>Source: `framework/extensions/template-library/includes/builder-panel.php:29`</small>

### `fw_vi_collector_content_dir` {#fw_vi_collector_content_dir}

```php
fw_vi_collector_content_dir()
```

**Returns** `string\|null` the content directory (wp-content), no trailing slash

<small>Source: `framework/extensions/visitor-insights/collector/collect.php:34`</small>

← Back to [Functions overview](./index.md)
