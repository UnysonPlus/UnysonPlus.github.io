---
title: Other Extensions — hooks
sidebar_label: Other Extensions
slug: /hooks/other-extensions
description: Actions and filters exposed by the UnysonPlus Other Extensions subsystem.
hide_table_of_contents: true
---

<!-- ⚠️ GENERATED — do not edit by hand. Edit the framework docblocks, then run: php scripts/extract-php-api.php … && node scripts/gen-php-api.mjs -->

# Other Extensions — hooks

**449 hooks** — 171 actions · 278 filters.

| Hook | Type | Summary |
| --- | --- | --- |
| [`fw_ai_assistant_allow_local_app_passwords`](#h-fw-ai-assistant-allow-local-app-passwords) | filter | Filters whether the AI Assistant enables Application Passwords on a plain-HTTP local development host. |
| [`fw_ai_assistant_capture_service_url`](#h-fw-ai-assistant-capture-service-url) | filter | Filters the capture service URL the AI Assistant's convert-url ability renders pages with. |
| [`fw_ai_assistant_change_restored`](#h-fw-ai-assistant-change-restored) | action | Fires after the AI Assistant undoes a change (so an extension can flush caches). |
| [`fw_ai_assistant_register_abilities`](#h-fw-ai-assistant-register-abilities) | action | Fires when extensions should register their AI abilities with fw_ai_register_ability(). Only fires while the AI Assistant extension is active on WordPress 6.9+. |
| [`fw_ai_assistant_settings_saved`](#h-fw-ai-assistant-settings-saved) | action | Fires after the AI Assistant changes Theme Settings (old values, new values). |
| [`fw_ai_assistant_tree_saved`](#h-fw-ai-assistant-tree-saved) | action | Fires after the AI Assistant stores a page-builder tree on a post. |
| [`fw_ai_assistant_visual_atts`](#h-fw-ai-assistant-visual-atts) | filter | Filters the option ids an element must fill for its main visual (icon / image / file), checked by render-check. |
| [`fw_ai_build_docs_base`](#h-fw-ai-build-docs-base) | filter | Filters the base URL the build-docs ability reads the AI Dev Kit docs from. |
| [`fw_ai_php_writable`](#h-fw-ai-php-writable) | filter | Filters whether this request may create .php files (a host integration, or a test, can say no). |
| [`fw_builder_sync_providers`](#h-fw-builder-sync-providers) | filter | — |
| [`fw_crm_show_maps`](#h-fw-crm-show-maps) | filter | — |
| [`fw_ext_admin_skin_bg_presets`](#h-fw-ext-admin-skin-bg-presets) | filter | Filters the bundled background gradient presets. |
| [`fw_ext_admin_skin_commands`](#h-fw-ext-admin-skin-commands) | filter | Filters the UnysonPlus commands added to the Command Palette. |
| [`fw_ext_admin_skin_customizer_enabled`](#h-fw-ext-admin-skin-customizer-enabled) | filter | Filters whether the skin applies to the Customizer's control pane. |
| [`fw_ext_admin_skin_enabled`](#h-fw-ext-admin-skin-enabled) | filter | Filters whether the admin skin applies to the current request. |
| [`fw_ext_admin_skin_hidden_screen_redirect`](#h-fw-ext-admin-skin-hidden-screen-redirect) | filter | Filters where a hidden block-theme-only screen redirects to. |
| [`fw_ext_admin_skin_hide_screen`](#h-fw-ext-admin-skin-hide-screen) | filter | Filters whether the admin skin hides a block-theme-only screen ('design' = the Site Editor, 'fonts' = the Font Library). |
| [`fw_ext_admin_skin_login_enabled`](#h-fw-ext-admin-skin-login-enabled) | filter | Filters whether the skin applies to wp-login.php. |
| [`fw_ext_admin_skin_menu_groups`](#h-fw-ext-admin-skin-menu-groups) | filter | Filters the sidebar grouping config. `map` is matched by substring against each item's id, class list and href, in order, so a theme can route its own post type or a plugin page into a group. |
| [`fw_ext_admin_skin_plugin_partials`](#h-fw-ext-admin-skin-plugin-partials) | filter | Filters the per-plugin CSS partial slugs loaded on the current admin screen. |
| [`fw_ext_admin_skin_skins`](#h-fw-ext-admin-skin-skins) | filter | Filters the discovered admin skins (slug =&gt; skin.json data) so a theme or extension can register one from its own folder. |
| [`fw_ext_blocks_definitions`](#h-fw-ext-blocks-definitions) | filter | Filters the registered block definitions keyed by directory name. |
| [`fw_ext_bookings_booked`](#h-fw-ext-bookings-booked) | action | Fires after a form made a booking. |
| [`fw_ext_bookings_busy`](#h-fw-ext-bookings-busy) | filter | Adds busy periods from elsewhere (an imported calendar). Each is &#123; start, end &#125; as 'Y-m-d H:i:s' site time, and takes every unit. |
| [`fw_ext_bookings_capability`](#h-fw-ext-bookings-capability) | filter | Filters who can see and answer bookings (default: editors). |
| [`fw_ext_bookings_created`](#h-fw-ext-bookings-created) | action | Fires after a booking or a block is stored. |
| [`fw_ext_bookings_crm`](#h-fw-ext-bookings-crm) | filter | Filters whether bookings are brought into the CRM (default: whenever the CRM is active). |
| [`fw_ext_bookings_deleted`](#h-fw-ext-bookings-deleted) | action | — |
| [`fw_ext_bookings_guest_mail`](#h-fw-ext-bookings-guest-mail) | filter | Filters the body of an email to the guest. |
| [`fw_ext_bookings_import_sources`](#h-fw-ext-bookings-import-sources) | filter | Filters where bookings can be imported from. See the class comment for the shape. |
| [`fw_ext_bookings_ref_prefix`](#h-fw-ext-bookings-ref-prefix) | filter | Filters the prefix of booking references ("BK"). |
| [`fw_ext_bookings_release_unpaid`](#h-fw-ext-bookings-release-unpaid) | filter | Filters whether an unpaid online booking is released. |
| [`fw_ext_bookings_reminder`](#h-fw-ext-bookings-reminder) | action | Fires when a booking's reminder or thank-you is due (whether or not the email went out). The CRM connection turns it into the bookings.reminder / bookings.ended triggers. |
| [`fw_ext_bookings_reminder_mail`](#h-fw-ext-bookings-reminder-mail) | filter | Filters a reminder or thank-you email before it is sent. Return false to not send it (it stays marked as sent, so it is not tried again). |
| [`fw_ext_bookings_status`](#h-fw-ext-bookings-status) | action | Fires after a booking's status changed. |
| [`fw_ext_bookings_status_mail`](#h-fw-ext-bookings-status-mail) | filter | Filters whether the guest is emailed when their booking is confirmed or declined. |
| [`fw_ext_chat_capability`](#h-fw-ext-chat-capability) | filter | — |
| [`fw_ext_chat_channel_svg`](#h-fw-ext-chat-channel-svg) | filter | Filters a channel's inline icon SVG; return a non-empty string to supply one for a custom channel key. |
| [`fw_ext_chat_channels`](#h-fw-ext-chat-channels) | filter | Filters the active chat channels (add, remove or reorder; see the shape above). |
| [`fw_ext_chat_export_data`](#h-fw-ext-chat-export-data) | filter | Filters the JSON export; another extension can add its own data (e.g. the AI Assistant's knowledge files). |
| [`fw_ext_chat_import_data`](#h-fw-ext-chat-import-data) | action | Fires on import, so an extension that added data to the export can read it back. |
| [`fw_ext_chat_settings_fields`](#h-fw-ext-chat-settings-fields) | filter | Filters the Chat settings. Add fields for a channel of your own to $options['chat_button']['inner-options']; read them back with FW_Extension_Chat::get_option(). |
| [`fw_ext_chat_settings_saved`](#h-fw-ext-chat-settings-saved) | filter | Fires after Chat → Settings is saved (also with any files sent by the form, which is multipart). Return extra lines for the "Settings saved." notice. |
| [`fw_ext_chat_visitor_ip`](#h-fw-ext-chat-visitor-ip) | filter | Filters the visitor's IP address (e.g. to read a trusted proxy header). |
| [`fw_ext_elementor_widgets`](#h-fw-ext-elementor-widgets) | filter | — |
| [`fw_ext_forms_entry_form_title`](#h-fw-ext-forms-entry-form-title) | filter | Filters the title recorded on an entry. Forms core only knows the id; each form type answers with something human (the contact form gives its email subject), because only it knows where that is stored. |
| [`fw_ext_hfbuilder_disabled_elements`](#h-fw-ext-hfbuilder-disabled-elements) | filter | — |
| [`fw_ext_hfbuilder_strip_auto_sections`](#h-fw-ext-hfbuilder-strip-auto-sections) | filter | — |
| [`fw_ext_short_links_api_rate_limit`](#h-fw-ext-short-links-api-rate-limit) | filter | Filters the per-key request limit per minute. |
| [`fw_ext_short_links_before_redirect`](#h-fw-ext-short-links-before-redirect) | action | Fires right before the redirect is sent. |
| [`fw_ext_short_links_bot_regex`](#h-fw-ext-short-links-bot-regex) | filter | Filters the user-agent regex that marks a request as a bot. |
| [`fw_ext_short_links_click`](#h-fw-ext-short-links-click) | action | Fires after a click is recorded (counts-only mode passes no row id). |
| [`fw_ext_short_links_deleted`](#h-fw-ext-short-links-deleted) | action | Fires after links are trashed (false) or permanently deleted (true). |
| [`fw_ext_short_links_prepare`](#h-fw-ext-short-links-prepare) | filter | Filters a link's validated data before it is written. Return a WP_Error to reject it. |
| [`fw_ext_short_links_reserved_slugs`](#h-fw-ext-short-links-reserved-slugs) | filter | Filters the slug patterns (fnmatch wildcards) a short link may not use. |
| [`fw_ext_short_links_resolve`](#h-fw-ext-short-links-resolve) | filter | Filters the link resolved for a request (null = not a short link). |
| [`fw_ext_short_links_restored`](#h-fw-ext-short-links-restored) | action | Fires after links are restored from the trash. |
| [`fw_ext_short_links_saved`](#h-fw-ext-short-links-saved) | action | Fires after a short link is created or updated. |
| [`fw_ext_short_links_should_track`](#h-fw-ext-short-links-should-track) | filter | Filters whether this click is recorded. |
| [`fw_ext_short_links_target_url`](#h-fw-ext-short-links-target-url) | filter | Filters the final destination URL. Return '' to let WordPress handle the request instead. |
| [`fw_ext_site_migration_default_streams`](#h-fw-ext-site-migration-default-streams) | filter | — |
| [`fw_ext_site_migration_excludes`](#h-fw-ext-site-migration-excludes) | filter | Filters the glob patterns excluded from a migration file stage. |
| [`fw_ext_site_migration_finished`](#h-fw-ext-site-migration-finished) | action | Fires once a migration has stopped, whatever the outcome. |
| [`fw_ext_site_migration_include_table`](#h-fw-ext-site-migration-include-table) | filter | Filters whether a table is included in a migration export. |
| [`fw_ext_site_migration_preserved_options`](#h-fw-ext-site-migration-preserved-options) | filter | Filters the options whose destination values survive an import. |
| [`fw_ext_site_migration_rows_per_query`](#h-fw-ext-site-migration-rows-per-query) | filter | Filters how many rows of a table are read per query. |
| [`fw_ext_site_migration_sslverify`](#h-fw-ext-site-migration-sslverify) | filter | — |
| [`fw_ext_visitor_insights_channel_hosts`](#h-fw-ext-visitor-insights-channel-hosts) | filter | — |
| [`fw_ext_visitor_insights_nav`](#h-fw-ext-visitor-insights-nav) | filter | Filters the Visitor Insights sidebar: group =&gt; &#123; label, items: view =&gt; &#123; label, icon, cap? &#125; &#125;. |
| [`fw_ext_visitor_insights_purge_cache`](#h-fw-ext-visitor-insights-purge-cache) | action | Fires when Visitor Insights needs cached pages refreshed; hook your own cache here. |
| [`fw_ext_visitor_insights_recordings_cap`](#h-fw-ext-visitor-insights-recordings-cap) | filter | — |
| [`fw_ext_visitor_insights_view_cap`](#h-fw-ext-visitor-insights-view-cap) | filter | — |
| [`fw_extension_settings_form_saved:admin-skin`](#h-fw-extension-settings-form-saved-admin-skin) | action | Preserved from the Extensions-manager save path, so anything already listening for these settings keeps working now the form lives here. |
| [`fw_extension_settings_form_saved:seo`](#h-fw-extension-settings-form-saved-seo) | action | Preserved from the Extensions-manager save path, so anything already listening for the settings to change keeps working now that the form lives somewhere else. |
| [`fw_extension_settings_form_saved:woocommerce`](#h-fw-extension-settings-form-saved-woocommerce) | action | Preserved from the Extensions-manager save path, so anything already listening for these settings keeps working now the form lives elsewhere. |
| [`fw_languages_post_types`](#h-fw-languages-post-types) | filter | — |
| [`fw_le_checklist_items`](#h-fw-le-checklist-items) | filter | — |
| [`fw_le_comment_emails`](#h-fw-le-comment-emails) | filter | — |
| [`fw_le_revisions_max_bytes`](#h-fw-le-revisions-max-bytes) | filter | Filters the maximum stored bytes allowed per post for Live Editor revision history. |
| [`fw_le_staging_published`](#h-fw-le-staging-published) | action | — |
| [`fw_pos_alert_recipient`](#h-fw-pos-alert-recipient) | filter | — |
| [`fw_pos_apply_event`](#h-fw-pos-apply-event) | filter | Apply a normalized ledger event to the active store. |
| [`fw_pos_diagnostics_url`](#h-fw-pos-diagnostics-url) | filter | Filter where the diagnostic report should be sent. |
| [`fw_pos_event_applied`](#h-fw-pos-event-applied) | action | Fires after an event has been applied to the store. |
| [`fw_pos_event_failed`](#h-fw-pos-event-failed) | action | Fires when an event has exhausted its retries. |
| [`fw_pos_field_owner`](#h-fw-pos-field-owner) | filter | Filter the default owner of a field. |
| [`fw_pos_gtin_meta_keys`](#h-fw-pos-gtin-meta-keys) | filter | Meta keys searched for a product barcode, in order. |
| [`fw_pos_providers`](#h-fw-pos-providers) | filter | Register a POS provider driver. |
| [`fw_pos_reconciled`](#h-fw-pos-reconciled) | action | Fires after a reconciliation sweep. |
| [`fw_pos_store_driver`](#h-fw-pos-store-driver) | filter | Override the active store driver id. |
| [`fw_pos_store_drivers`](#h-fw-pos-store-drivers) | filter | Register a store driver. |
| [`fw_seo_auto_description`](#h-fw-seo-auto-description) | filter | Filters the auto-generated meta description before it is trimmed to length. |
| [`fw_seo_canonical_url`](#h-fw-seo-canonical-url) | filter | Filters the canonical URL emitted for the current context. |
| [`fw_seo_card_font`](#h-fw-seo-card-font) | filter | Filters the TrueType font used to draw generated share images. |
| [`fw_seo_chain_stage`](#h-fw-seo-chain-stage) | filter | Filters one stage of the SEO value chain (override, template, auto, fallback). |
| [`fw_seo_collect_head`](#h-fw-seo-collect-head) | action | Fires so providers can add their tags to the SEO head bag. |
| [`fw_seo_context`](#h-fw-seo-context) | filter | Filters the SEO context resolved from the main query, before it is cached for the request. |
| [`fw_seo_csv_columns`](#h-fw-seo-csv-columns) | filter | Filters the columns of the SEO bulk-edit spreadsheet. |
| [`fw_seo_description_limit`](#h-fw-seo-description-limit) | filter | Filters the character limit applied to auto-generated meta descriptions. |
| [`fw_seo_head_tags`](#h-fw-seo-head-tags) | filter | Filters the complete SEO head bag immediately before it is printed. |
| [`fw_seo_image_atts`](#h-fw-seo-image-atts) | filter | Filters which shortcode atts the SEO image finder reads, keyed by shortcode tag. |
| [`fw_seo_import_sources`](#h-fw-seo-import-sources) | filter | Filters the SEO import source definitions. |
| [`fw_seo_locations`](#h-fw-seo-locations) | filter | Filters the list of locations that can carry SEO title/description templates. |
| [`fw_seo_object_tabs`](#h-fw-seo-object-tabs) | filter | Filters the SEO metabox tabs shown on the post editor and term edit screens. |
| [`fw_seo_og_type`](#h-fw-seo-og-type) | filter | Filters the Open Graph object type for the current page. |
| [`fw_seo_page_image`](#h-fw-seo-page-image) | filter | Filters the image found for a page, before the site-wide default applies. |
| [`fw_seo_post_text`](#h-fw-seo-post-text) | filter | Filters the plain prose extracted from a post for SEO auto-generation. |
| [`fw_seo_post_types`](#h-fw-seo-post-types) | filter | Filters the post types the SEO extension manages (templates + editor metabox). |
| [`fw_seo_primary_term_meta_keys`](#h-fw-seo-primary-term-meta-keys) | filter | Filters the post meta keys consulted for an editor-chosen primary term. |
| [`fw_seo_prose_atts`](#h-fw-seo-prose-atts) | filter | Filters which shortcode atts the SEO description extractor treats as prose, keyed by shortcode tag. |
| [`fw_seo_register_fields`](#h-fw-seo-register-fields) | action | Fires after the built-in SEO fields are registered. Register custom fields here. |
| [`fw_seo_register_sitemap_providers`](#h-fw-seo-register-sitemap-providers) | action | Fires after the built-in sitemap providers are registered. |
| [`fw_seo_register_tags`](#h-fw-seo-register-tags) | action | Fires after the built-in SEO tags are registered. Register custom %%tags%% here. |
| [`fw_seo_robots`](#h-fw-seo-robots) | filter | Filters the robots directives emitted for the current context. |
| [`fw_seo_schema_graph`](#h-fw-seo-schema-graph) | filter | Filters the complete JSON-LD graph before it is printed. |
| [`fw_seo_schema_same_as`](#h-fw-seo-schema-same-as) | filter | Filters the sameAs profile URLs on the site's identity node. |
| [`fw_seo_search_log_is_human`](#h-fw-seo-search-log-is-human) | filter | Filters whether the current request counts as a human search. |
| [`fw_seo_separator`](#h-fw-seo-separator) | filter | Filters the separator character used by the %%sep%% tag. |
| [`fw_seo_settings_options`](#h-fw-seo-settings-options) | filter | Filters the SEO extension settings options tree. |
| [`fw_seo_should_emit`](#h-fw-seo-should-emit) | filter | Filters whether the SEO extension emits its tags at all. |
| [`fw_seo_site_private`](#h-fw-seo-site-private) | filter | Whether the site is deliberately not public (core Workspaces: "No public website"). Being invisible to search engines is then the point, not a problem to warn about. |
| [`fw_seo_sitemap_images_per_url`](#h-fw-seo-sitemap-images-per-url) | filter | Filters how many images a single sitemap entry may list. |
| [`fw_seo_sitemap_index_entries`](#h-fw-seo-sitemap-index-entries) | filter | Filters the entries listed in the sitemap index. |
| [`fw_seo_sitemap_per_page`](#h-fw-seo-sitemap-per-page) | filter | Filters how many URLs each sitemap file holds. Google's hard ceiling is 50,000. |
| [`fw_seo_sitemap_post_images`](#h-fw-seo-sitemap-post-images) | filter | Filters the images listed for one post in the image sitemap. |
| [`fw_seo_sitemap_post_query_args`](#h-fw-seo-sitemap-post-query-args) | filter | Filters the WP_Query arguments used to build a post-type sitemap. |
| [`fw_seo_sitemap_urls`](#h-fw-seo-sitemap-urls) | filter | Filters one sitemap page's URL entries. |
| [`fw_seo_tag_browser_rows`](#h-fw-seo-tag-browser-rows) | filter | Filters the SEO tag browser rows shown in the editor and settings screens. |
| [`fw_seo_tag_modifier`](#h-fw-seo-tag-modifier) | filter | Filters the result of an unrecognised SEO tag modifier, so custom modifiers can be added. |
| [`fw_seo_tag_value`](#h-fw-seo-tag-value) | filter | Filters one resolved SEO tag value. $value is null when no tag or family matched the id, which is how an unknown %%tag%% is told apart from one that legitimately resolved to an empty string. |
| [`fw_seo_taxonomies`](#h-fw-seo-taxonomies) | filter | Filters the taxonomies the SEO extension manages (templates + term fields). |
| [`fw_seo_template`](#h-fw-seo-template) | filter | Filters the raw SEO template for a field before its tags are resolved. |
| [`fw_seo_uptime_urls`](#h-fw-seo-uptime-urls) | filter | Filters the addresses the hourly server-error check fetches. |
| [`fw_seo_value`](#h-fw-seo-value) | filter | Filters the final resolved value of an SEO field. $source names the winning stage. |
| [`fw_sm_php_create_allowed`](#h-fw-sm-php-create-allowed) | filter | Override the probe — e.g. force the wp-admin "Finish migration" step when testing. |
| [`fw_theme_builder_chrome_elements`](#h-fw-theme-builder-chrome-elements) | filter | — |
| [`fw_theme_builder_native_theme`](#h-fw-theme-builder-native-theme) | filter | — |
| [`fw_theme_builder_resolved`](#h-fw-theme-builder-resolved) | filter | Filter the resolved Template parts for this request. The admin-gated live preview (see hooks.php) uses this to force a Template/preset onto a real page before it's published/assigned. `$best` is the normally-resolved array (or null when nothing matched); return an array of the same shape to override. |
| [`fw_theme_builder_swap_pattern`](#h-fw-theme-builder-swap-pattern) | filter | — |
| [`fw_tpl_lib_catalog_url`](#h-fw-tpl-lib-catalog-url) | filter | Filters the URL of the Template Library remote catalog.json that lists installable templates. |
| [`fw_tpl_lib_install_dir`](#h-fw-tpl-lib-install-dir) | filter | Filters the absolute uploads path where installed templates are stored (default uploads/unysonplus/templates). |
| [`fw_vi_experiment_content_changed`](#h-fw-vi-experiment-content-changed) | action | — |
| [`unysonplus_crm_activity_logged`](#h-unysonplus-crm-activity-logged) | action | Fires after a timeline entry is written. |
| [`unysonplus_crm_activity_types`](#h-unysonplus-crm-activity-types) | filter | Filters the CRM timeline entry types: type =&gt; &#123; label, icon (a dashicons class) &#125;. |
| [`unysonplus_crm_audit_days`](#h-unysonplus-crm-audit-days) | filter | Filters how many days audit log entries are kept (0 = forever). |
| [`unysonplus_crm_audit_record`](#h-unysonplus-crm-audit-record) | filter | Filters whether to record an audit entry (return false to skip it). |
| [`unysonplus_crm_automation_actions`](#h-unysonplus-crm-automation-actions) | filter | Filters the automation actions. See the developer docs, "Automation registration". |
| [`unysonplus_crm_automation_condition_fields`](#h-unysonplus-crm-automation-condition-fields) | filter | Filters the fields automation conditions can test. Add `test` (callable( $contact, $rule, $run )) for your own. |
| [`unysonplus_crm_automation_event`](#h-unysonplus-crm-automation-event) | action | Fires after a form submission reached the CRM: ( $contact_id, $ctx, $created ). |
| [`unysonplus_crm_automation_finished`](#h-unysonplus-crm-automation-finished) | action | Fires after a contact finishes an automation. |
| [`unysonplus_crm_automation_loop_stopped`](#h-unysonplus-crm-automation-loop-stopped) | action | Fires when the loop guard stops an event from starting automations. |
| [`unysonplus_crm_automation_recipes`](#h-unysonplus-crm-automation-recipes) | filter | Filters the ready-made automations offered on the Automations screen. |
| [`unysonplus_crm_automation_run_now`](#h-unysonplus-crm-automation-run-now) | filter | — |
| [`unysonplus_crm_automation_saved`](#h-unysonplus-crm-automation-saved) | action | Fires after an automation is saved. |
| [`unysonplus_crm_automation_started`](#h-unysonplus-crm-automation-started) | action | Fires after a contact enters an automation. |
| [`unysonplus_crm_automation_triggers`](#h-unysonplus-crm-automation-triggers) | filter | Filters the automation triggers. See the developer docs, "Automation registration". |
| [`unysonplus_crm_batch_size`](#h-unysonplus-crm-batch-size) | filter | Filters the number of recipients sent per campaign tick (capped at 500), letting hosts tune against SMTP rate limits. |
| [`unysonplus_crm_bin_days`](#h-unysonplus-crm-bin-days) | filter | Filters how many days contacts and companies stay in the CRM bin (0 = until emptied by hand). |
| [`unysonplus_crm_calendar_events`](#h-unysonplus-crm-calendar-events) | filter | Add events to the CRM calendar. |
| [`unysonplus_crm_campaign_deleted`](#h-unysonplus-crm-campaign-deleted) | action | Fired after a campaign and its queue are deleted. |
| [`unysonplus_crm_campaign_mail`](#h-unysonplus-crm-campaign-mail) | filter | Filters the campaign email array (to, subject, body, headers) for a subscriber just before wp_mail() sends it. |
| [`unysonplus_crm_campaign_paused`](#h-unysonplus-crm-campaign-paused) | action | Fired when a send is paused. The queue is retained. |
| [`unysonplus_crm_campaign_resumed`](#h-unysonplus-crm-campaign-resumed) | action | Fires after a paused campaign is set back to sending or scheduled, passing the refreshed campaign object. |
| [`unysonplus_crm_campaign_saved`](#h-unysonplus-crm-campaign-saved) | action | Fired after a campaign is created or edited. |
| [`unysonplus_crm_campaign_scheduled`](#h-unysonplus-crm-campaign-scheduled) | action | Fired when a campaign is queued for sending (now or later). |
| [`unysonplus_crm_campaign_sent`](#h-unysonplus-crm-campaign-sent) | action | Fired once a campaign's queue is drained. |
| [`unysonplus_crm_campaign_started`](#h-unysonplus-crm-campaign-started) | action | Fired when a campaign's queue has been built and sending begins. |
| [`unysonplus_crm_capability`](#h-unysonplus-crm-capability) | filter | Filters the capability required to reach the CRM admin screen and REST endpoints (default fw_crm_access: administrators, CRM Managers and Sales Reps). |
| [`unysonplus_crm_case_created`](#h-unysonplus-crm-case-created) | action | Fires after a case is opened. |
| [`unysonplus_crm_case_deleted`](#h-unysonplus-crm-case-deleted) | action | Fires after a case is deleted. |
| [`unysonplus_crm_case_status_changed`](#h-unysonplus-crm-case-status-changed) | action | Fires after a case's status changes. |
| [`unysonplus_crm_case_statuses`](#h-unysonplus-crm-case-statuses) | filter | Filters the case statuses, in board order: status =&gt; &#123; label, done &#125;. |
| [`unysonplus_crm_case_updated`](#h-unysonplus-crm-case-updated) | action | Fires after a case changes. |
| [`unysonplus_crm_channel_sent`](#h-unysonplus-crm-channel-sent) | action | Fires after a message went out on a channel. |
| [`unysonplus_crm_channels`](#h-unysonplus-crm-channels) | filter | Filters the message channels: id =&gt; &#123; label, icon, address, send, available &#125;. |
| [`unysonplus_crm_commerce_provider_labels`](#h-unysonplus-crm-commerce-provider-labels) | filter | — |
| [`unysonplus_crm_company_created`](#h-unysonplus-crm-company-created) | action | Fires after a company is created. |
| [`unysonplus_crm_company_deleted`](#h-unysonplus-crm-company-deleted) | action | Fires after a company is deleted for good. |
| [`unysonplus_crm_company_updated`](#h-unysonplus-crm-company-updated) | action | Fires after a company changes. |
| [`unysonplus_crm_confirm_token_ttl`](#h-unysonplus-crm-confirm-token-ttl) | filter | Filters the lifetime in seconds of a double-opt-in confirmation token (default 48 hours). |
| [`unysonplus_crm_confirm_url`](#h-unysonplus-crm-confirm-url) | filter | Filters the double-opt-in confirmation link built for a subscriber from their confirm token. |
| [`unysonplus_crm_consent_recorded`](#h-unysonplus-crm-consent-recorded) | action | Fires after a consent record is written (granted or withdrawn). |
| [`unysonplus_crm_contact`](#h-unysonplus-crm-contact) | filter | Filters a contact as the CRM API returns it. |
| [`unysonplus_crm_contact_created`](#h-unysonplus-crm-contact-created) | action | Fires after a contact is created through the CRM API. |
| [`unysonplus_crm_contact_deleted`](#h-unysonplus-crm-contact-deleted) | action | Fires after a contact is deleted for good. |
| [`unysonplus_crm_contact_restored`](#h-unysonplus-crm-contact-restored) | action | Fires after a contact comes back from the bin. |
| [`unysonplus_crm_contact_trashed`](#h-unysonplus-crm-contact-trashed) | action | Fires after a contact is moved to the bin. |
| [`unysonplus_crm_contact_updated`](#h-unysonplus-crm-contact-updated) | action | Fires after a contact changes: the contact now, the row before, and the changed columns as field =&gt; &#123; old, new &#125; (custom fields are not included). |
| [`unysonplus_crm_contacts_merged`](#h-unysonplus-crm-contacts-merged) | action | Fires after a merge: the kept contact's id, and the deleted contact's row as it was. Extensions holding their own references to $removed-&gt;id move them here. |
| [`unysonplus_crm_contacts_merging`](#h-unysonplus-crm-contacts-merging) | action | Fires before two contacts are merged: the one kept, the one that will be deleted. |
| [`unysonplus_crm_crumbs`](#h-unysonplus-crm-crumbs) | filter | Filters the breadcrumbs of a CRM view: [ [ label, url? ], …, [ title ] ]. |
| [`unysonplus_crm_csv_fields`](#h-unysonplus-crm-csv-fields) | filter | Filters the column map used when exporting contacts to CSV. |
| [`unysonplus_crm_dashboard_cards`](#h-unysonplus-crm-dashboard-cards) | filter | Filters the cards on the CRM home screen. |
| [`unysonplus_crm_deal_created`](#h-unysonplus-crm-deal-created) | action | Fires after a deal is created. |
| [`unysonplus_crm_deal_deleted`](#h-unysonplus-crm-deal-deleted) | action | Fires after a deal is deleted for good. |
| [`unysonplus_crm_deal_lost`](#h-unysonplus-crm-deal-lost) | action | Fires when a deal is lost. |
| [`unysonplus_crm_deal_stage_changed`](#h-unysonplus-crm-deal-stage-changed) | action | Fires after a deal changes stage: the deal, the old stage, the new stage. |
| [`unysonplus_crm_deal_trashed`](#h-unysonplus-crm-deal-trashed) | action | Fires after a deal is moved to the bin. |
| [`unysonplus_crm_deal_updated`](#h-unysonplus-crm-deal-updated) | action | Fires after a deal changes: the deal now, the row before, the changed columns. |
| [`unysonplus_crm_deal_won`](#h-unysonplus-crm-deal-won) | action | Fires when a deal is won. |
| [`unysonplus_crm_default_currency`](#h-unysonplus-crm-default-currency) | filter | Filters the CRM's default deal currency. |
| [`unysonplus_crm_digest_queued`](#h-unysonplus-crm-digest-queued) | action | Fires after a post digest was queued as a campaign. |
| [`unysonplus_crm_direct_email`](#h-unysonplus-crm-direct-email) | filter | Filters a one-to-one email before it is sent. |
| [`unysonplus_crm_direct_email_sent`](#h-unysonplus-crm-direct-email-sent) | action | Fires after a one-to-one email is sent. |
| [`unysonplus_crm_email_block`](#h-unysonplus-crm-email-block) | filter | Filters the HTML of a single compiled email block during Email Builder document compilation. |
| [`unysonplus_crm_email_defaults`](#h-unysonplus-crm-email-defaults) | filter | Filters the built-in global email styles (width, colors, font, line height) used as the compile context. |
| [`unysonplus_crm_email_document`](#h-unysonplus-crm-email-document) | filter | Filters the complete compiled email HTML document, with access to the row markup and style context. |
| [`unysonplus_crm_email_event`](#h-unysonplus-crm-email-event) | action | Fires for each counted campaign event (open, click, bounce, soft_bounce, complaint, unsubscribe). |
| [`unysonplus_crm_email_received`](#h-unysonplus-crm-email-received) | action | Fires when a contact's email reaches the timeline. |
| [`unysonplus_crm_email_templates`](#h-unysonplus-crm-email-templates) | filter | Filters the list of starter templates offered in the Email Builder. |
| [`unysonplus_crm_email_widths`](#h-unysonplus-crm-email-widths) | filter | Filters the coarse column-width vocabulary (id to row fraction) the email builder offers. |
| [`unysonplus_crm_endpoint_page`](#h-unysonplus-crm-endpoint-page) | filter | Filters the public confirm/unsubscribe page body; return a string to replace the default response entirely. |
| [`unysonplus_crm_event`](#h-unysonplus-crm-event) | action | Every change in the CRM, one shape. See FW_CRM_Events::catalogue() for the events and their data. |
| [`unysonplus_crm_event_names`](#h-unysonplus-crm-event-names) | filter | Filters the event names offered in scoring rules, segments and automations. |
| [`unysonplus_crm_event_recorded`](#h-unysonplus-crm-event-recorded) | action | Fires after a contact event is stored. |
| [`unysonplus_crm_events_catalogue`](#h-unysonplus-crm-events-catalogue) | filter | Filters the events catalogue. Extensions add their own `&lt;extension&gt;.&lt;event&gt;` slugs here and fire them with FW_CRM_Events::emit(). |
| [`unysonplus_crm_exported`](#h-unysonplus-crm-exported) | action | Fires before contacts are exported: the filters, and how many rows. |
| [`unysonplus_crm_field_map`](#h-unysonplus-crm-field-map) | filter | Filters the outbound subscriber field map a provider sends to its ESP, given the subscriber and provider slug. |
| [`unysonplus_crm_field_types`](#h-unysonplus-crm-field-types) | filter | Filters the CRM custom field types. |
| [`unysonplus_crm_fields_updated`](#h-unysonplus-crm-fields-updated) | action | Fires after a record's custom field values change. |
| [`unysonplus_crm_file_attached`](#h-unysonplus-crm-file-attached) | action | Fires after a file is attached to a CRM record. |
| [`unysonplus_crm_file_detached`](#h-unysonplus-crm-file-detached) | action | Fires after a file is unlinked from a CRM record. |
| [`unysonplus_crm_form_submitted`](#h-unysonplus-crm-form-submitted) | action | Fires after a form submission reached the CRM: ( $contact_id, $ctx, $created ). |
| [`unysonplus_crm_form_targets`](#h-unysonplus-crm-form-targets) | filter | Filters the contact fields a form answer can be saved to: target =&gt; label. |
| [`unysonplus_crm_handle_action`](#h-unysonplus-crm-handle-action) | filter | Lets modules and extensions handle their own CRM admin actions. Return redirect args (or array( '_back' =&gt; $admin_url )) when the action was yours. |
| [`unysonplus_crm_import_fields`](#h-unysonplus-crm-import-fields) | filter | Filters the fields an import column can map to. |
| [`unysonplus_crm_import_finished`](#h-unysonplus-crm-import-finished) | action | Fires when an import finishes: the import (with totals). |
| [`unysonplus_crm_import_seconds`](#h-unysonplus-crm-import-seconds) | filter | — |
| [`unysonplus_crm_import_started`](#h-unysonplus-crm-import-started) | action | Fires when an import starts: the file name, rows, mapped fields and target lists. |
| [`unysonplus_crm_import_undone`](#h-unysonplus-crm-import-undone) | action | Fires after an import was undone: the import, and &#123; deleted, restored &#125;. |
| [`unysonplus_crm_integrations`](#h-unysonplus-crm-integrations) | filter | Filters the registered integrations (id =&gt; args, as register()). |
| [`unysonplus_crm_lifecycle_stages`](#h-unysonplus-crm-lifecycle-stages) | filter | Filters the CRM lifecycle stages (slug =&gt; label, in order). |
| [`unysonplus_crm_linked`](#h-unysonplus-crm-linked) | action | Fires after two CRM records are linked. |
| [`unysonplus_crm_list_deleted`](#h-unysonplus-crm-list-deleted) | action | Fired after a list or tag is deleted. The row is already gone — this is a copy. |
| [`unysonplus_crm_list_saved`](#h-unysonplus-crm-list-saved) | action | Fired after a list or tag is created or edited. |
| [`unysonplus_crm_list_status_changed`](#h-unysonplus-crm-list-status-changed) | action | Fires when a contact's status on a list changes: contact id, list id, the old status (null = never on it) and the new one. |
| [`unysonplus_crm_lost_reasons`](#h-unysonplus-crm-lost-reasons) | filter | Filters the lost reasons offered when a deal is marked lost. |
| [`unysonplus_crm_mail`](#h-unysonplus-crm-mail) | filter | Filters an outgoing transactional subscriber email array (to, subject, body, headers) before it is sent, given the subscriber and email kind. |
| [`unysonplus_crm_mail_html`](#h-unysonplus-crm-mail-html) | filter | Filters the sendable HTML for a pre-compiled email document body before delivery. |
| [`unysonplus_crm_mail_placeholders`](#h-unysonplus-crm-mail-placeholders) | filter | Filters the placeholder-to-value map used to personalize email text for a subscriber. |
| [`unysonplus_crm_mail_service_sent`](#h-unysonplus-crm-mail-service-sent) | action | Fires after a CRM email was handed to an email service. |
| [`unysonplus_crm_mail_services`](#h-unysonplus-crm-mail-services) | filter | Filters the email services: id =&gt; class name (a subclass of FW_CRM_Mail_Service). |
| [`unysonplus_crm_managed_by_label`](#h-unysonplus-crm-managed-by-label) | filter | Filters the display name of an extension that manages CRM tags, lists or fields. |
| [`unysonplus_crm_module_can_disable`](#h-unysonplus-crm-module-can-disable) | filter | Filters whether a module may be turned off right now (return a WP_Error to refuse, e.g. while it is busy). |
| [`unysonplus_crm_module_groups`](#h-unysonplus-crm-module-groups) | filter | Filters the module groups on the Modules screen: id =&gt; label. |
| [`unysonplus_crm_module_toggled`](#h-unysonplus-crm-module-toggled) | action | Fires after a module is turned on or off. |
| [`unysonplus_crm_modules`](#h-unysonplus-crm-modules) | filter | Filters the CRM modules: id =&gt; &#123; label, description, icon, group, default, requires, requires_text, available, soon &#125;. |
| [`unysonplus_crm_modules_after`](#h-unysonplus-crm-modules-after) | action | Fires below the module switches (the integrations registry lists connected extensions here). |
| [`unysonplus_crm_nav`](#h-unysonplus-crm-nav) | filter | Filters the CRM sidebar. Modules and companion extensions (Membership, for one) add their areas here: group =&gt; &#123; label, items: view =&gt; &#123; label, icon, url?, soon?, cap? &#125; &#125;. An item with `cap` shows only to people holding it. |
| [`unysonplus_crm_object_url`](#h-unysonplus-crm-object-url) | filter | Filters the link of a custom object record in its panel ('' = plain text). |
| [`unysonplus_crm_pipeline_saved`](#h-unysonplus-crm-pipeline-saved) | action | Fires after a pipeline or its stages change. |
| [`unysonplus_crm_pivot_changed`](#h-unysonplus-crm-pivot-changed) | action | Fires when a tag (or other non-list object) is put on a contact. |
| [`unysonplus_crm_preferences_saved`](#h-unysonplus-crm-preferences-saved) | action | Fires after a subscriber saved their list preferences. |
| [`unysonplus_crm_preferences_url`](#h-unysonplus-crm-preferences-url) | filter | Filters the preference-centre URL for a subscriber (default: the home URL with the token as a query arg). |
| [`unysonplus_crm_preview_subscriber`](#h-unysonplus-crm-preview-subscriber) | filter | Filters the stand-in subscriber object a campaign preview is rendered against. |
| [`unysonplus_crm_product_saved`](#h-unysonplus-crm-product-saved) | action | Fires after a CRM product is created or changed. |
| [`unysonplus_crm_providers`](#h-unysonplus-crm-providers) | filter | Filters the registered ESP provider map (keyed by slug) so add-ons can register integrations. |
| [`unysonplus_crm_record_actions`](#h-unysonplus-crm-record-actions) | action | Buttons in a record's header (contact, company or deal), before Edit. |
| [`unysonplus_crm_record_exists`](#h-unysonplus-crm-record-exists) | filter | Filters whether a record a link field points to exists (deal, case and future types). |
| [`unysonplus_crm_register_objects`](#h-unysonplus-crm-register-objects) | action | Register custom objects here: do_action( … ) runs once, after every extension has loaded. |
| [`unysonplus_crm_render_view`](#h-unysonplus-crm-render-view) | action | Renders a CRM view added through the `unysonplus_crm_nav` filter. |
| [`unysonplus_crm_scanner_seconds`](#h-unysonplus-crm-scanner-seconds) | filter | Filters how many seconds after sending a click is treated as a link scanner (default 5). |
| [`unysonplus_crm_score_changed`](#h-unysonplus-crm-score-changed) | action | Fires after a contact's score changes. |
| [`unysonplus_crm_segment_deleted`](#h-unysonplus-crm-segment-deleted) | action | Fired after a segment is deleted. |
| [`unysonplus_crm_segment_fields`](#h-unysonplus-crm-segment-fields) | filter | Filters the fields segment rules can use (key =&gt; &#123; label, type, group, … &#125;). |
| [`unysonplus_crm_segment_saved`](#h-unysonplus-crm-segment-saved) | action | Fired after a segment is created or edited. |
| [`unysonplus_crm_send_presets`](#h-unysonplus-crm-send-presets) | filter | Filters the CRM's sending-rate presets. |
| [`unysonplus_crm_send_rate`](#h-unysonplus-crm-send-rate) | filter | Filters the effective sending rate &#123; preset, per_hour, per_second &#125;. |
| [`unysonplus_crm_settings_saved`](#h-unysonplus-crm-settings-saved) | action | Fires after the CRM settings are saved: the keys that changed. |
| [`unysonplus_crm_settings_sections`](#h-unysonplus-crm-settings-sections) | action | Extra sections on the CRM settings screen (managers), above the settings form. |
| [`unysonplus_crm_setup_uses`](#h-unysonplus-crm-setup-uses) | filter | Filters the first-run starting points: id =&gt; &#123; label, description, icon, modules[] &#125;. |
| [`unysonplus_crm_site_activity_allowed`](#h-unysonplus-crm-site-activity-allowed) | filter | Filters whether site activity may be recorded for this request. |
| [`unysonplus_crm_smart_link_clicked`](#h-unysonplus-crm-smart-link-clicked) | action | Fires after a smart link tagged the contact who clicked it. |
| [`unysonplus_crm_subscriber_added`](#h-unysonplus-crm-subscriber-added) | action | Fired once, when a brand-new subscriber row is created. |
| [`unysonplus_crm_subscriber_confirmed`](#h-unysonplus-crm-subscriber-confirmed) | action | Fired when double opt-in completes. |
| [`unysonplus_crm_subscriber_data`](#h-unysonplus-crm-subscriber-data) | filter | Filters a subscriber row immediately before it is written, the shared seam for CSV import and ESP adapters. |
| [`unysonplus_crm_subscriber_deleted`](#h-unysonplus-crm-subscriber-deleted) | action | Fired after a hard delete. The row is already gone — this is a copy. |
| [`unysonplus_crm_subscriber_imported`](#h-unysonplus-crm-subscriber-imported) | action | Fired per row during a CSV import. |
| [`unysonplus_crm_subscriber_opted_in`](#h-unysonplus-crm-subscriber-opted-in) | action | Fired when an existing contact who never subscribed signs up for email. |
| [`unysonplus_crm_subscriber_resubscribed`](#h-unysonplus-crm-subscriber-resubscribed) | action | Fired when a previously opted-out address comes back — distinct from _added. |
| [`unysonplus_crm_subscriber_unsubscribed`](#h-unysonplus-crm-subscriber-unsubscribed) | action | Fired on opt-out, from any path. |
| [`unysonplus_crm_subscriber_updated`](#h-unysonplus-crm-subscriber-updated) | action | Fired when an existing subscriber's data changed. |
| [`unysonplus_crm_subscriber_view_after`](#h-unysonplus-crm-subscriber-view-after) | action | Fires under the contact's timeline. The Forms bridge lists the person's form entries here. |
| [`unysonplus_crm_tag_renamed`](#h-unysonplus-crm-tag-renamed) | action | Fires after a tag is renamed: the tag row before, and after. |
| [`unysonplus_crm_tags_merged`](#h-unysonplus-crm-tags-merged) | action | Fires after one tag is merged into another (the removed tag's row, the kept tag's row). |
| [`unysonplus_crm_task_completed`](#h-unysonplus-crm-task-completed) | action | Fires after a task is completed. |
| [`unysonplus_crm_task_created`](#h-unysonplus-crm-task-created) | action | Fires after a task is created. |
| [`unysonplus_crm_task_reminders`](#h-unysonplus-crm-task-reminders) | filter | Filters whether the CRM emails task reminders (default true). |
| [`unysonplus_crm_task_types`](#h-unysonplus-crm-task-types) | filter | Filters the task types (type =&gt; &#123; label, icon &#125;). |
| [`unysonplus_crm_task_updated`](#h-unysonplus-crm-task-updated) | action | Fires after a task changes. |
| [`unysonplus_crm_tick_seconds`](#h-unysonplus-crm-tick-seconds) | filter | Filters how many seconds one sending tick may spend sending (default 30). |
| [`unysonplus_crm_unlinked`](#h-unysonplus-crm-unlinked) | action | Fires after two CRM records are unlinked. |
| [`unysonplus_crm_unsubscribe_url`](#h-unysonplus-crm-unsubscribe-url) | filter | Filters the unsubscribe link built for a subscriber from their unsubscribe token. |
| [`unysonplus_crm_user_linked`](#h-unysonplus-crm-user-linked) | action | Fires after a contact is linked to a WordPress user. |
| [`unysonplus_crm_user_unlinked`](#h-unysonplus-crm-user-unlinked) | action | Fires after a contact's WordPress user link is removed: contact id, the user id it had. |
| [`unysonplus_crm_validate`](#h-unysonplus-crm-validate) | filter | Filters signup acceptance before storing; return a WP_Error to veto an address via blocklist or spam checks. |
| [`unysonplus_crm_webhook_allow_local`](#h-unysonplus-crm-webhook-allow-local) | filter | Filters whether webhooks may be sent to local and private network addresses. |
| [`unysonplus_crm_webhook_delivered`](#h-unysonplus-crm-webhook-delivered) | action | Fires after a webhook delivery attempt. |
| [`unysonplus_crm_webhook_events`](#h-unysonplus-crm-webhook-events) | filter | Filters the webhook events: slug =&gt; &#123; label, group &#125;. Fire your own with do_action( 'unysonplus_crm_webhook', $slug, $data ). |
| [`unysonplus_crm_webhook_log_days`](#h-unysonplus-crm-webhook-log-days) | filter | Filters how many days the webhook delivery log keeps finished deliveries. |
| [`unysonplus_crm_webhook_payload`](#h-unysonplus-crm-webhook-payload) | filter | Filters a webhook payload before it is queued. Return null to skip this endpoint. |
| [`unysonplus_crm_webhook_request_args`](#h-unysonplus-crm-webhook-request-args) | filter | Filters the request a webhook delivery sends (headers, timeout). |
| [`unysonplus_crm_woo_products`](#h-unysonplus-crm-woo-products) | filter | Filters whether WooCommerce products are offered on deals (default: when WooCommerce is active). |
| [`unysonplus_membership_access_denied`](#h-unysonplus-membership-access-denied) | action | Someone was turned away from a page (the Security module logs it). |
| [`unysonplus_membership_account_action`](#h-unysonplus-membership-account-action) | filter | A module's own account action (nonce already checked). Return a notice code, or redirect and exit yourself. |
| [`unysonplus_membership_account_cancel_html`](#h-unysonplus-membership-account-cancel-html) | filter | The cancel control for one membership (the Retention module sends it through a short flow). |
| [`unysonplus_membership_account_guest_takeover`](#h-unysonplus-membership-account-guest-takeover) | filter | A step for visitors that replaces the login form (the Groups module's team invitation). |
| [`unysonplus_membership_account_membership`](#h-unysonplus-membership-account-membership) | action | More for one membership (the Payments module adds "Change plan"). |
| [`unysonplus_membership_account_notices`](#h-unysonplus-membership-account-notices) | filter | Notices a module adds for its own account actions: code =&gt; [ success\|error, message ]. |
| [`unysonplus_membership_account_sections`](#h-unysonplus-membership-account-sections) | action | Lets modules add sections to the member's account page (Payments adds receipts). |
| [`unysonplus_membership_account_takeover`](#h-unysonplus-membership-account-takeover) | filter | A step that takes over the account page (the Retention module's cancellation flow). |
| [`unysonplus_membership_admin_action`](#h-unysonplus-membership-admin-action) | filter | Lets a module handle its own admin actions. Return an array of query args to redirect to, or null to leave the action unhandled. |
| [`unysonplus_membership_awaiting_approval`](#h-unysonplus-membership-awaiting-approval) | action | — |
| [`unysonplus_membership_capability`](#h-unysonplus-membership-capability) | filter | — |
| [`unysonplus_membership_changed`](#h-unysonplus-membership-changed) | action | — |
| [`unysonplus_membership_checked_in`](#h-unysonplus-membership-checked-in) | action | A member was checked in at the door. |
| [`unysonplus_membership_checkin_capability`](#h-unysonplus-membership-checkin-capability) | filter | — |
| [`unysonplus_membership_checkout_completed`](#h-unysonplus-membership-checkout-completed) | action | A checkout completed (paid or free): coupons count the use here. |
| [`unysonplus_membership_checkout_fields`](#h-unysonplus-membership-checkout-fields) | action | More fields in the payment form. |
| [`unysonplus_membership_checkout_password_optional`](#h-unysonplus-membership-checkout-password-optional) | filter | — |
| [`unysonplus_membership_checkout_price_fields`](#h-unysonplus-membership-checkout-price-fields) | action | Fields that change the price (the Tax module adds country / region / VAT number). |
| [`unysonplus_membership_checkout_start`](#h-unysonplus-membership-checkout-start) | filter | Run a different kind of checkout (the Gifts module): return its result to use it instead. |
| [`unysonplus_membership_checkout_takeover`](#h-unysonplus-membership-checkout-takeover) | filter | Replace the checkout with another step (the Gifts module's redeem page). |
| [`unysonplus_membership_course_completed`](#h-unysonplus-membership-course-completed) | action | A student completed every lesson of a course. |
| [`unysonplus_membership_course_enrolled`](#h-unysonplus-membership-course-enrolled) | action | A student started a course. |
| [`unysonplus_membership_cron_hooks`](#h-unysonplus-membership-cron-hooks) | filter | The modules' scheduled jobs (they schedule themselves again only while switched on). |
| [`unysonplus_membership_default_currency`](#h-unysonplus-membership-default-currency) | filter | — |
| [`unysonplus_membership_denied_html`](#h-unysonplus-membership-denied-html) | filter | Filters the HTML shown in place of protected content. |
| [`unysonplus_membership_email`](#h-unysonplus-membership-email) | filter | Filters a member email just before it is sent. Return false to stop it. |
| [`unysonplus_membership_email_catalogue`](#h-unysonplus-membership-email-catalogue) | filter | Filters the member emails: modules add theirs (key =&gt; &#123; label, to, when, subject, body &#125;). |
| [`unysonplus_membership_email_vars`](#h-unysonplus-membership-email-vars) | filter | More placeholder values for an email (&#123;update_card_url&#125; from the Retention module…). |
| [`unysonplus_membership_export_columns`](#h-unysonplus-membership-export-columns) | filter | — |
| [`unysonplus_membership_export_row`](#h-unysonplus-membership-export-row) | filter | Change or add export columns (add the same keys to unysonplus_membership_export_columns). |
| [`unysonplus_membership_file_downloaded`](#h-unysonplus-membership-file-downloaded) | action | Fires after a protected file is served. |
| [`unysonplus_membership_file_send`](#h-unysonplus-membership-file-send) | filter | Let the web server send the file (X-Sendfile / X-Accel-Redirect): return true after setting the header. |
| [`unysonplus_membership_form_style`](#h-unysonplus-membership-form-style) | filter | The Form Styles preset the login form wears, so it matches the site's other forms ('default' = the site's default form style, a `formp-*` class = that one, '' = Membership's own look). Needs Forms. |
| [`unysonplus_membership_gateways`](#h-unysonplus-membership-gateways) | filter | Register payment gateways: append FW_Membership_Gateway instances. |
| [`unysonplus_membership_item_unlocked`](#h-unysonplus-membership-item-unlocked) | filter | True when the person owns this one item (Pay per item), whatever the rules say. |
| [`unysonplus_membership_jobs`](#h-unysonplus-membership-jobs) | filter | Filters the jobs on the Scheduled jobs card: hook =&gt; array( label, seconds between runs ). A module that schedules its own job adds it here (and to `unysonplus_membership_cron_hooks`, so its last run is recorded). |
| [`unysonplus_membership_lesson_completed`](#h-unysonplus-membership-lesson-completed) | action | — |
| [`unysonplus_membership_login_form_after`](#h-unysonplus-membership-login-form-after) | filter | More ways to log in under the form (a login link by email, a passkey). |
| [`unysonplus_membership_login_method`](#h-unysonplus-membership-login-method) | filter | — |
| [`unysonplus_membership_main_denied`](#h-unysonplus-membership-main-denied) | filter | The verdict for the page being viewed (decided once per request). The metered paywall returns null here to let a free read through. |
| [`unysonplus_membership_member_panels`](#h-unysonplus-membership-member-panels) | action | More panels on a member's page, main column (the Security module's log). |
| [`unysonplus_membership_member_side_panels`](#h-unysonplus-membership-member-side-panels) | action | More panels on a member's page, side column (passkeys, sessions). |
| [`unysonplus_membership_modules`](#h-unysonplus-membership-modules) | filter | Filters the module registry, for add-on modules (see the docblock above). |
| [`unysonplus_membership_nav`](#h-unysonplus-membership-nav) | filter | Filters the Membership sidebar. Modules add their areas here: group =&gt; &#123; label, items: view =&gt; &#123; label, icon, soon?, url? &#125; &#125;. A view added here renders on the `unysonplus_membership_render_view` action. |
| [`unysonplus_membership_new_install_shared`](#h-unysonplus-membership-new-install-shared) | filter | Whether a new install starts on the shared Payments system. |
| [`unysonplus_membership_payment_paid`](#h-unysonplus-membership-payment-paid) | action | A payment with no membership was paid (the Gifts module makes the gift). |
| [`unysonplus_membership_payment_paid_other`](#h-unysonplus-membership-payment-paid-other) | action | A payment with no membership was paid (the Gifts module makes the gift). |
| [`unysonplus_membership_payment_refunded`](#h-unysonplus-membership-payment-refunded) | action | — |
| [`unysonplus_membership_payment_settings_panels`](#h-unysonplus-membership-payment-settings-panels) | action | More payment settings panels (the Tax module adds its own). |
| [`unysonplus_membership_plan_main_panels`](#h-unysonplus-membership-plan-main-panels) | action | More panels in the plan's main column (Payments: Checkout extras). |
| [`unysonplus_membership_plan_option_fields`](#h-unysonplus-membership-plan-option-fields) | action | More plan options (Groups: team seats). |
| [`unysonplus_membership_plan_settings`](#h-unysonplus-membership-plan-settings) | filter | Plan settings a module adds (Groups: team_seats), read from the posted form. |
| [`unysonplus_membership_profile_saved`](#h-unysonplus-membership-profile-saved) | action | Fires after a member's profile fields were saved. |
| [`unysonplus_membership_prompt_args`](#h-unysonplus-membership-prompt-args) | filter | Prompt text for this denial (Drip says when it opens; Pay per item offers the item). |
| [`unysonplus_membership_quiz_taken`](#h-unysonplus-membership-quiz-taken) | action | A quiz was taken. |
| [`unysonplus_membership_quote`](#h-unysonplus-membership-quote) | filter | Adjust a quote: discounts, tax. Add messages to `errors` to refuse it. |
| [`unysonplus_membership_registered`](#h-unysonplus-membership-registered) | action | Fires after Membership created an account from a sign-up form. |
| [`unysonplus_membership_render_view`](#h-unysonplus-membership-render-view) | action | Renders a Membership view added through the `unysonplus_membership_nav` filter. |
| [`unysonplus_membership_renewal_grace_days`](#h-unysonplus-membership-renewal-grace-days) | filter | — |
| [`unysonplus_membership_renewal_upcoming`](#h-unysonplus-membership-renewal-upcoming) | action | A renewal is coming: &#123; date (unix), amount, currency, card_exp_month, card_exp_year, card_last4 &#125;. |
| [`unysonplus_membership_rule_opens_at`](#h-unysonplus-membership-rule-opens-at) | filter | When the rule opens for this person (local unix time; 0 = now). The Drip module answers it; until then the rule counts as not passed. |
| [`unysonplus_membership_rule_option_fields`](#h-unysonplus-membership-rule-option-fields) | action | More rule options (Drip: opens after N days or on a date; Metered paywall: free reads). |
| [`unysonplus_membership_rule_passes`](#h-unysonplus-membership-rule-passes) | filter | Lets a module (the CRM connection, courses) pass a rule on its own conditions. |
| [`unysonplus_membership_rule_who_extra`](#h-unysonplus-membership-rule-who-extra) | filter | Conditions a module adds to "Who can see it" (read from the posted form). |
| [`unysonplus_membership_rule_who_fields`](#h-unysonplus-membership-rule-who-fields) | action | More "Who can see it" choices (the CRM connection adds tags, lists and segments). |
| [`unysonplus_membership_save_payment_settings`](#h-unysonplus-membership-save-payment-settings) | filter | Settings a module keeps in this option (the Tax module stores `tax`). |
| [`unysonplus_membership_save_settings`](#h-unysonplus-membership-save-settings) | action | A module saves its own panel of Membership → Settings. |
| [`unysonplus_membership_settings_panels`](#h-unysonplus-membership-settings-panels) | action | More panels in Membership → Settings (saved on unysonplus_membership_save_settings). |
| [`unysonplus_membership_stripe_session`](#h-unysonplus-membership-stripe-session) | filter | Filters the Stripe Checkout session parameters (add tax, allow promotion codes…). |
| [`unysonplus_membership_vat_check`](#h-unysonplus-membership-vat-check) | filter | Short-circuit the VIES check (tests, or another validation service): return true / false / null. |
| [`unysonplus_membership_webhook_allow_local`](#h-unysonplus-membership-webhook-allow-local) | filter | Local addresses are refused (wp_safe_remote_post) so a webhook cannot be aimed at the server's own network. Return true to allow them, e.g. for a receiver on a test site. |
| [`unysonplus_membership_webhook_data`](#h-unysonplus-membership-webhook-data) | filter | Change or add to the data a webhook sends for an event. |
| [`unysonplus_membership_webhook_events`](#h-unysonplus-membership-webhook-events) | filter | Add events a custom module sends with FW_Membership_Webhooks::emit(). |
| [`unysonplus_payments_admin_settings_top`](#h-unysonplus-payments-admin-settings-top) | action | Panels above the provider settings (who uses this system). |
| [`unysonplus_payments_admin_side`](#h-unysonplus-payments-admin-side) | action | Add a panel beside a payment (documents, notes). |
| [`unysonplus_payments_capability`](#h-unysonplus-payments-capability) | filter | Who may see payments and refund them. |
| [`unysonplus_payments_changed`](#h-unysonplus-payments-changed) | action | — |
| [`unysonplus_payments_coupon_check`](#h-unysonplus-payments-coupon-check) | filter | Filters whether a coupon can be used: return a WP_Error to refuse it. |
| [`unysonplus_payments_created`](#h-unysonplus-payments-created) | action | — |
| [`unysonplus_payments_gateways`](#h-unysonplus-payments-gateways) | filter | Register payment providers: append FW_Payments_Gateway instances. |
| [`unysonplus_payments_invoice_for`](#h-unysonplus-payments-invoice-for) | filter | Filters whether Payments makes the invoice for a charge. |
| [`unysonplus_payments_invoice_issued`](#h-unysonplus-payments-invoice-issued) | action | Fires when an invoice or a credit note is issued. |
| [`unysonplus_payments_mercadopago_preference`](#h-unysonplus-payments-mercadopago-preference) | filter | Filters the Mercado Pago preference for a charge. |
| [`unysonplus_payments_methods`](#h-unysonplus-payments-methods) | filter | Filters the methods offered for an order (reorder, hide, rename). |
| [`unysonplus_payments_mollie_payment`](#h-unysonplus-payments-mollie-payment) | filter | Filters the Mollie payment for a charge. |
| [`unysonplus_payments_paymongo_api_version`](#h-unysonplus-payments-paymongo-api-version) | filter | The API version used for Checkout Sessions (v1 makes the payment intent at once; v2 when the payer pays). |
| [`unysonplus_payments_paymongo_session`](#h-unysonplus-payments-paymongo-session) | filter | Filters the PayMongo Checkout Session for a charge. |
| [`unysonplus_payments_paystack_transaction`](#h-unysonplus-payments-paystack-transaction) | filter | Filters the Paystack transaction for a charge. |
| [`unysonplus_payments_razorpay_currencies`](#h-unysonplus-payments-razorpay-currencies) | filter | The currencies Razorpay is offered for (an account with international payments takes more). |
| [`unysonplus_payments_razorpay_link`](#h-unysonplus-payments-razorpay-link) | filter | Filters the Razorpay payment link for a charge. |
| [`unysonplus_payments_refunded`](#h-unysonplus-payments-refunded) | action | — |
| [`unysonplus_payments_sources`](#h-unysonplus-payments-sources) | filter | Names for the extensions that take payments: slug =&gt; label. |
| [`unysonplus_payments_stripe_session`](#h-unysonplus-payments-stripe-session) | filter | Filters the Stripe Checkout session for a charge (limit payment method types, add a locale…). |
| [`unysonplus_payments_stripe_subscription_session`](#h-unysonplus-payments-stripe-subscription-session) | filter | Filters the Stripe Checkout session for a subscription. |
| [`unysonplus_payments_subscription_changed`](#h-unysonplus-payments-subscription-changed) | action | — |
| [`unysonplus_payments_subscription_extra_charge`](#h-unysonplus-payments-subscription-extra-charge) | action | — |
| [`unysonplus_payments_subscription_renewal_failed`](#h-unysonplus-payments-subscription-renewal-failed) | action | — |
| [`unysonplus_payments_subscription_renewed`](#h-unysonplus-payments-subscription-renewed) | action | — |
| [`unysonplus_payments_subscription_upcoming`](#h-unysonplus-payments-subscription-upcoming) | action | — |
| [`unysonplus_payments_tax_rate`](#h-unysonplus-payments-tax-rate) | filter | Filters the tax rate for a country (a reduced rate for a kind of product, an exemption). |
| [`unysonplus_payments_users`](#h-unysonplus-payments-users) | filter | Filters the list of extensions that take payments and the system each uses. |
| [`unysonplus_payments_xendit_channels`](#h-unysonplus-payments-xendit-channels) | filter | Filters the Xendit methods offered by name and their channel codes (a code changed, a new channel). currency =&gt; method id =&gt; &#123; label, description, channels[] &#125;. |
| [`unysonplus_payments_xendit_invoice`](#h-unysonplus-payments-xendit-invoice) | filter | Filters the Xendit invoice for a charge. |
| [`unysonplus_shop_after_single`](#h-unysonplus-shop-after-single) | action | Fires after everything on the product page. |
| [`unysonplus_shop_before_single`](#h-unysonplus-shop-before-single) | action | Fires before the product page's main block. |
| [`unysonplus_shop_capability`](#h-unysonplus-shop-capability) | filter | Who may run the shop. |
| [`unysonplus_shop_card`](#h-unysonplus-shop-card) | filter | Filters a product card's HTML. |
| [`unysonplus_shop_cart`](#h-unysonplus-shop-cart) | filter | Filters the cart as it is read. |
| [`unysonplus_shop_catalog_button`](#h-unysonplus-shop-catalog-button) | filter | Filters the catalog-mode button of a product. |
| [`unysonplus_shop_countries`](#h-unysonplus-shop-countries) | filter | Filters the list of countries (rename one, add a territory). |
| [`unysonplus_shop_customer_role`](#h-unysonplus-shop-customer-role) | filter | The role of an account made at checkout. |
| [`unysonplus_shop_downloaded`](#h-unysonplus-shop-downloaded) | action | Fires when a customer downloads a file. |
| [`unysonplus_shop_email`](#h-unysonplus-shop-email) | filter | Change an order email, or return false to stop it. |
| [`unysonplus_shop_enquiry`](#h-unysonplus-shop-enquiry) | action | Fires after a visitor asked about a product. |
| [`unysonplus_shop_enquiry_mail`](#h-unysonplus-shop-enquiry-mail) | filter | Filters the email the owner gets for an enquiry (&#123; to, subject, body, headers &#125;); false sends nothing. |
| [`unysonplus_shop_enquiry_to_crm`](#h-unysonplus-shop-enquiry-to-crm) | filter | Whether shop enquiries go to the CRM. |
| [`unysonplus_shop_imported`](#h-unysonplus-shop-imported) | action | Fires after an import (not after a dry run). |
| [`unysonplus_shop_low_stock`](#h-unysonplus-shop-low-stock) | action | Fires once when a variant's stock falls to its "running low" level. |
| [`unysonplus_shop_low_stock_mail`](#h-unysonplus-shop-low-stock-mail) | filter | Filters the low-stock email (&#123; to, subject, body &#125;); false sends nothing. |
| [`unysonplus_shop_order_created`](#h-unysonplus-shop-order-created) | action | Fires when an order is created (before it is paid). |
| [`unysonplus_shop_order_refund`](#h-unysonplus-shop-order-refund) | action | Fires after money was given back on an order. |
| [`unysonplus_shop_order_status`](#h-unysonplus-shop-order-status) | action | Fires after any status change. |
| [`unysonplus_shop_price_html`](#h-unysonplus-shop-price-html) | filter | Filters a price's HTML. |
| [`unysonplus_shop_product`](#h-unysonplus-shop-product) | filter | Filters a product as it is read. |
| [`unysonplus_shop_product_action`](#h-unysonplus-shop-product-action) | filter | Replace the product page's button (the cart does, when the shop sells). Return HTML to use it. |
| [`unysonplus_shop_product_saved`](#h-unysonplus-shop-product-saved) | action | Fires after a product was saved through the shop (the editor, an import, code). |
| [`unysonplus_shop_products_query`](#h-unysonplus-shop-products-query) | filter | Filters the query for a list of products. |
| [`unysonplus_shop_selling`](#h-unysonplus-shop-selling) | filter | Whether the shop sells (a cart and a checkout), or only shows its products. |
| [`unysonplus_shop_setting`](#h-unysonplus-shop-setting) | filter | Filters one shop setting as it is read. |
| [`unysonplus_shop_shipping_methods`](#h-unysonplus-shop-shipping-methods) | filter | Filters the delivery methods for an address (add a carrier's live rates). |
| [`unysonplus_shop_shows_price`](#h-unysonplus-shop-shows-price) | filter | Filters whether a product's price is shown to the current visitor. |
| [`unysonplus_shop_single`](#h-unysonplus-shop-single) | filter | Filters the product page's main block. |
| [`unysonplus_shop_specs`](#h-unysonplus-shop-specs) | filter | Filters a product's extra fields before they are shown (hide one, add your own row). |
| [`unysonplus_shop_stock_changed`](#h-unysonplus-shop-stock-changed) | action | Fires after a variant's stock changed. |
| [`unysonplus_shop_totals`](#h-unysonplus-shop-totals) | filter | Filters a cart's totals (add a fee: change `total` with it). |
| [`upw_security_not_found_url`](#h-upw-security-not-found-url) | filter | Filters the front-end URL a blocked wp-admin request is sent to for a themed 404. |
| [`upwc_bis_max_subscribers`](#h-upwc-bis-max-subscribers) | filter | Cap the sign-ups one product will hold, so a script cannot grow a single meta row without bound. |
| [`upwc_bis_notification`](#h-upwc-bis-notification) | filter | Filter the restock notification before it is sent. |
| [`upwc_mini_cart_empty`](#h-upwc-mini-cart-empty) | action | Fires inside the empty mini-cart render before default markup, letting a theme output its own empty-cart block. |
| [`upwc_mini_cart_empty_html`](#h-upwc-mini-cart-empty-html) | filter | Filters the rendered empty mini-cart HTML before it is returned. |
| [`upwc_swatch_color_meta_keys`](#h-upwc-swatch-color-meta-keys) | filter | — |
| [`upwc_swatch_image_meta_keys`](#h-upwc-swatch-image-meta-keys) | filter | — |
| [`upwc_swatches_max_options`](#h-upwc-swatches-max-options) | filter | — |
| [`upwc_wc_free_shipping_threshold`](#h-upwc-wc-free-shipping-threshold) | filter | Filters the detected free-shipping minimum-amount threshold used by the WooCommerce integration. |
| [`upwc_wishlist_max_items`](#h-upwc-wishlist-max-items) | filter | Maximum products one wishlist can hold. |
| [`upwc_wishlist_saved`](#h-upwc-wishlist-saved) | action | Fires after the wishlist changes (add, remove or merge). |

---

### `fw_ai_assistant_allow_local_app_passwords` {#h-fw-ai-assistant-allow-local-app-passwords}
*🧪 filter*

Filters whether the AI Assistant enables Application Passwords on a plain-HTTP local development host.

```php
add_filter( 'fw_ai_assistant_allow_local_app_passwords', $callback );
```
<small>Fired in: `framework/extensions/ai-assistant/includes/class-fw-ai-mcp.php:95`</small>

### `fw_ai_assistant_capture_service_url` {#h-fw-ai-assistant-capture-service-url}
*🧪 filter*

Filters the capture service URL the AI Assistant's convert-url ability renders pages with.

```php
add_filter( 'fw_ai_assistant_capture_service_url', $callback );
```
<small>Fired in: `framework/extensions/ai-assistant/includes/class-fw-ai-build.php:243`</small>

### `fw_ai_assistant_change_restored` {#h-fw-ai-assistant-change-restored}
*🎬 action*

Fires after the AI Assistant undoes a change (so an extension can flush caches).

```php
add_action( 'fw_ai_assistant_change_restored', $callback );
```
<small>Fired in: `framework/extensions/ai-assistant/includes/class-fw-ai-toolkit.php:424`</small>

### `fw_ai_assistant_register_abilities` {#h-fw-ai-assistant-register-abilities}
*🎬 action*

Fires when extensions should register their AI abilities with fw_ai_register_ability(). Only fires while the AI Assistant extension is active on WordPress 6.9+.

```php
add_action( 'fw_ai_assistant_register_abilities', $callback );
```
<small>Fired in: `framework/extensions/ai-assistant/includes/class-fw-ai-toolkit.php:53`</small>

### `fw_ai_assistant_settings_saved` {#h-fw-ai-assistant-settings-saved}
*🎬 action*

Fires after the AI Assistant changes Theme Settings (old values, new values).

```php
add_action( 'fw_ai_assistant_settings_saved', $callback );
```
<small>Fired in: `framework/extensions/ai-assistant/includes/class-fw-ai-settings.php:584`</small>

### `fw_ai_assistant_tree_saved` {#h-fw-ai-assistant-tree-saved}
*🎬 action*

Fires after the AI Assistant stores a page-builder tree on a post.

```php
add_action( 'fw_ai_assistant_tree_saved', $callback );
```
<small>Fired in: `framework/extensions/ai-assistant/includes/class-fw-ai-store.php:186`</small>

### `fw_ai_assistant_visual_atts` {#h-fw-ai-assistant-visual-atts}
*🧪 filter*

Filters the option ids an element must fill for its main visual (icon / image / file), checked by render-check.

```php
add_filter( 'fw_ai_assistant_visual_atts', $callback );
```
<small>Fired in: `framework/extensions/ai-assistant/includes/class-fw-ai-check.php:272`</small>

### `fw_ai_build_docs_base` {#h-fw-ai-build-docs-base}
*🧪 filter*

Filters the base URL the build-docs ability reads the AI Dev Kit docs from.

```php
add_filter( 'fw_ai_build_docs_base', $callback );
```
<small>Fired in: `framework/extensions/ai-assistant/includes/class-fw-ai-docs.php:30`</small>

### `fw_ai_php_writable` {#h-fw-ai-php-writable}
*🧪 filter*

Filters whether this request may create .php files (a host integration, or a test, can say no).

```php
add_filter( 'fw_ai_php_writable', $callback );
```
<small>Fired in: `framework/extensions/ai-assistant/includes/class-fw-ai-queue.php:49`</small>

### `fw_builder_sync_providers` {#h-fw-builder-sync-providers}
*🧪 filter*

```php
add_filter( 'fw_builder_sync_providers', $callback );
```
<small>Fired in: `framework/extensions/elementor/class-fw-extension-elementor.php:514`</small>

### `fw_crm_show_maps` {#h-fw-crm-show-maps}
*🧪 filter*

```php
add_filter( 'fw_crm_show_maps', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/admin/class-fw-crm-admin-contacts.php:583`</small>

### `fw_ext_admin_skin_bg_presets` {#h-fw-ext-admin-skin-bg-presets}
*🧪 filter*

Filters the bundled background gradient presets.

```php
add_filter( 'fw_ext_admin_skin_bg_presets', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/class-fw-extension-admin-skin.php:520`</small>

### `fw_ext_admin_skin_commands` {#h-fw-ext-admin-skin-commands}
*🧪 filter*

Filters the UnysonPlus commands added to the Command Palette.

```php
add_filter( 'fw_ext_admin_skin_commands', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/class-fw-extension-admin-skin.php:1120`</small>

### `fw_ext_admin_skin_customizer_enabled` {#h-fw-ext-admin-skin-customizer-enabled}
*🧪 filter*

Filters whether the skin applies to the Customizer's control pane.

```php
add_filter( 'fw_ext_admin_skin_customizer_enabled', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/class-fw-extension-admin-skin.php:1400`</small>

### `fw_ext_admin_skin_enabled` {#h-fw-ext-admin-skin-enabled}
*🧪 filter*

Filters whether the admin skin applies to the current request.

```php
add_filter( 'fw_ext_admin_skin_enabled', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/class-fw-extension-admin-skin.php:388`</small>

### `fw_ext_admin_skin_hidden_screen_redirect` {#h-fw-ext-admin-skin-hidden-screen-redirect}
*🧪 filter*

Filters where a hidden block-theme-only screen redirects to.

```php
add_filter( 'fw_ext_admin_skin_hidden_screen_redirect', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/class-fw-extension-admin-skin.php:158`</small>

### `fw_ext_admin_skin_hide_screen` {#h-fw-ext-admin-skin-hide-screen}
*🧪 filter*

Filters whether the admin skin hides a block-theme-only screen ('design' = the Site Editor, 'fonts' = the Font Library).

```php
add_filter( 'fw_ext_admin_skin_hide_screen', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/class-fw-extension-admin-skin.php:120`</small>

### `fw_ext_admin_skin_login_enabled` {#h-fw-ext-admin-skin-login-enabled}
*🧪 filter*

Filters whether the skin applies to wp-login.php.

```php
add_filter( 'fw_ext_admin_skin_login_enabled', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/class-fw-extension-admin-skin.php:1482`</small>

### `fw_ext_admin_skin_menu_groups` {#h-fw-ext-admin-skin-menu-groups}
*🧪 filter*

Filters the sidebar grouping config. `map` is matched by substring against each item's id, class list and href, in order, so a theme can route its own post type or a plugin page into a group.

```php
add_filter( 'fw_ext_admin_skin_menu_groups', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/includes/menu-groups.php:108`</small>

### `fw_ext_admin_skin_plugin_partials` {#h-fw-ext-admin-skin-plugin-partials}
*🧪 filter*

Filters the per-plugin CSS partial slugs loaded on the current admin screen.

```php
add_filter( 'fw_ext_admin_skin_plugin_partials', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/class-fw-extension-admin-skin.php:1170`</small>

### `fw_ext_admin_skin_skins` {#h-fw-ext-admin-skin-skins}
*🧪 filter*

Filters the discovered admin skins (slug =&gt; skin.json data) so a theme or extension can register one from its own folder.

```php
add_filter( 'fw_ext_admin_skin_skins', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/includes/class-fw-admin-skin-registry.php:99`</small>

### `fw_ext_blocks_definitions` {#h-fw-ext-blocks-definitions}
*🧪 filter*

Filters the registered block definitions keyed by directory name.

```php
add_filter( 'fw_ext_blocks_definitions', $callback );
```
<small>Fired in: `framework/extensions/blocks/class-fw-extension-blocks.php:880`</small>

### `fw_ext_bookings_booked` {#h-fw-ext-bookings-booked}
*🎬 action*

Fires after a form made a booking.

```php
add_action( 'fw_ext_bookings_booked', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/forms/class-fw-bookings-reserve-action.php:94`</small>

### `fw_ext_bookings_busy` {#h-fw-ext-bookings-busy}
*🧪 filter*

Adds busy periods from elsewhere (an imported calendar). Each is &#123; start, end &#125; as 'Y-m-d H:i:s' site time, and takes every unit.

```php
add_filter( 'fw_ext_bookings_busy', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/class-fw-bookings-availability.php:72`</small>

### `fw_ext_bookings_capability` {#h-fw-ext-bookings-capability}
*🧪 filter*

Filters who can see and answer bookings (default: editors).

```php
add_filter( 'fw_ext_bookings_capability', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/admin/class-fw-bookings-admin.php:21`</small>

### `fw_ext_bookings_created` {#h-fw-ext-bookings-created}
*🎬 action*

Fires after a booking or a block is stored.

```php
add_action( 'fw_ext_bookings_created', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/class-fw-bookings-store.php:133`</small>

### `fw_ext_bookings_crm` {#h-fw-ext-bookings-crm}
*🧪 filter*

Filters whether bookings are brought into the CRM (default: whenever the CRM is active).

```php
add_filter( 'fw_ext_bookings_crm', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/crm/class-fw-bookings-crm.php:42`</small>

### `fw_ext_bookings_deleted` {#h-fw-ext-bookings-deleted}
*🎬 action*

```php
add_action( 'fw_ext_bookings_deleted', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/class-fw-bookings-store.php:222`</small>

### `fw_ext_bookings_guest_mail` {#h-fw-ext-bookings-guest-mail}
*🧪 filter*

Filters the body of an email to the guest.

```php
add_filter( 'fw_ext_bookings_guest_mail', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/class-fw-bookings-service.php:189`</small>

### `fw_ext_bookings_import_sources` {#h-fw-ext-bookings-import-sources}
*🧪 filter*

Filters where bookings can be imported from. See the class comment for the shape.

```php
add_filter( 'fw_ext_bookings_import_sources', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/tools/class-fw-bookings-import.php:76`</small>

### `fw_ext_bookings_ref_prefix` {#h-fw-ext-bookings-ref-prefix}
*🧪 filter*

Filters the prefix of booking references ("BK").

```php
add_filter( 'fw_ext_bookings_ref_prefix', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/class-fw-bookings-store.php:77`</small>

### `fw_ext_bookings_release_unpaid` {#h-fw-ext-bookings-release-unpaid}
*🧪 filter*

Filters whether an unpaid online booking is released.

```php
add_filter( 'fw_ext_bookings_release_unpaid', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/forms/class-fw-bookings-payments.php:122`</small>

### `fw_ext_bookings_reminder` {#h-fw-ext-bookings-reminder}
*🎬 action*

Fires when a booking's reminder or thank-you is due (whether or not the email went out). The CRM connection turns it into the bookings.reminder / bookings.ended triggers.

```php
add_action( 'fw_ext_bookings_reminder', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/class-fw-bookings-reminders.php:102`</small>

### `fw_ext_bookings_reminder_mail` {#h-fw-ext-bookings-reminder-mail}
*🧪 filter*

Filters a reminder or thank-you email before it is sent. Return false to not send it (it stays marked as sent, so it is not tried again).

```php
add_filter( 'fw_ext_bookings_reminder_mail', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/class-fw-bookings-reminders.php:90`</small>

### `fw_ext_bookings_status` {#h-fw-ext-bookings-status}
*🎬 action*

Fires after a booking's status changed.

```php
add_action( 'fw_ext_bookings_status', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/class-fw-bookings-store.php:183`</small>

### `fw_ext_bookings_status_mail` {#h-fw-ext-bookings-status-mail}
*🧪 filter*

Filters whether the guest is emailed when their booking is confirmed or declined.

```php
add_filter( 'fw_ext_bookings_status_mail', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/class-fw-bookings-service.php:207`</small>

### `fw_ext_chat_capability` {#h-fw-ext-chat-capability}
*🧪 filter*

```php
add_filter( 'fw_ext_chat_capability', $callback );
```
<small>Fired in: `framework/extensions/chat/includes/class-fw-chat-admin.php:43`</small>

### `fw_ext_chat_channel_svg` {#h-fw-ext-chat-channel-svg}
*🧪 filter*

Filters a channel's inline icon SVG; return a non-empty string to supply one for a custom channel key.

```php
add_filter( 'fw_ext_chat_channel_svg', $callback );
```
<small>Fired in: `framework/extensions/chat/class-fw-extension-chat.php:487`</small>

### `fw_ext_chat_channels` {#h-fw-ext-chat-channels}
*🧪 filter*

Filters the active chat channels (add, remove or reorder; see the shape above).

```php
add_filter( 'fw_ext_chat_channels', $callback );
```
<small>Fired in: `framework/extensions/chat/class-fw-extension-chat.php:345`</small>

### `fw_ext_chat_export_data` {#h-fw-ext-chat-export-data}
*🧪 filter*

Filters the JSON export; another extension can add its own data (e.g. the AI Assistant's knowledge files).

```php
add_filter( 'fw_ext_chat_export_data', $callback );
```
<small>Fired in: `framework/extensions/chat/includes/class-fw-chat-transfer.php:82`</small>

### `fw_ext_chat_import_data` {#h-fw-ext-chat-import-data}
*🎬 action*

Fires on import, so an extension that added data to the export can read it back.

```php
add_action( 'fw_ext_chat_import_data', $callback );
```
<small>Fired in: `framework/extensions/chat/includes/class-fw-chat-transfer.php:237`</small>

### `fw_ext_chat_settings_fields` {#h-fw-ext-chat-settings-fields}
*🧪 filter*

Filters the Chat settings. Add fields for a channel of your own to $options['chat_button']['inner-options']; read them back with FW_Extension_Chat::get_option().

```php
add_filter( 'fw_ext_chat_settings_fields', $callback );
```
<small>Fired in: `framework/extensions/chat/class-fw-extension-chat.php:72`</small>

### `fw_ext_chat_settings_saved` {#h-fw-ext-chat-settings-saved}
*🧪 filter*

Fires after Chat → Settings is saved (also with any files sent by the form, which is multipart). Return extra lines for the "Settings saved." notice.

```php
add_filter( 'fw_ext_chat_settings_saved', $callback );
```
<small>Fired in: `framework/extensions/chat/includes/class-fw-chat-admin.php:196`</small>

### `fw_ext_chat_visitor_ip` {#h-fw-ext-chat-visitor-ip}
*🧪 filter*

Filters the visitor's IP address (e.g. to read a trusted proxy header).

```php
add_filter( 'fw_ext_chat_visitor_ip', $callback );
```
<small>Fired in: `framework/extensions/chat/includes/class-fw-chat-rest.php:76`</small>

### `fw_ext_elementor_widgets` {#h-fw-ext-elementor-widgets}
*🧪 filter*

```php
add_filter( 'fw_ext_elementor_widgets', $callback );
```
<small>Fired in: `framework/extensions/elementor/class-fw-extension-elementor.php:132`</small>

### `fw_ext_forms_entry_form_title` {#h-fw-ext-forms-entry-form-title}
*🧪 filter · 3 call sites*

Filters the title recorded on an entry. Forms core only knows the id; each form type answers with something human (the contact form gives its email subject), because only it knows where that is stored.

```php
add_filter( 'fw_ext_forms_entry_form_title', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/forms/class-fw-crm-forms-action-subscribe.php:194`</small>

### `fw_ext_hfbuilder_disabled_elements` {#h-fw-ext-hfbuilder-disabled-elements}
*🧪 filter*

```php
add_filter( 'fw_ext_hfbuilder_disabled_elements', $callback );
```
<small>Fired in: `framework/extensions/theme-builder/hooks.php:823`</small>

### `fw_ext_hfbuilder_strip_auto_sections` {#h-fw-ext-hfbuilder-strip-auto-sections}
*🧪 filter*

```php
add_filter( 'fw_ext_hfbuilder_strip_auto_sections', $callback );
```
<small>Fired in: `framework/extensions/theme-builder/helpers.php:47`</small>

### `fw_ext_short_links_api_rate_limit` {#h-fw-ext-short-links-api-rate-limit}
*🧪 filter*

Filters the per-key request limit per minute.

```php
add_filter( 'fw_ext_short_links_api_rate_limit', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-keys.php:182`</small>

### `fw_ext_short_links_before_redirect` {#h-fw-ext-short-links-before-redirect}
*🎬 action*

Fires right before the redirect is sent.

```php
add_action( 'fw_ext_short_links_before_redirect', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-redirect.php:74`</small>

### `fw_ext_short_links_bot_regex` {#h-fw-ext-short-links-bot-regex}
*🧪 filter*

Filters the user-agent regex that marks a request as a bot.

```php
add_filter( 'fw_ext_short_links_bot_regex', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-tracker.php:173`</small>

### `fw_ext_short_links_click` {#h-fw-ext-short-links-click}
*🎬 action*

Fires after a click is recorded (counts-only mode passes no row id).

```php
add_action( 'fw_ext_short_links_click', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-tracker.php:386`</small>

### `fw_ext_short_links_deleted` {#h-fw-ext-short-links-deleted}
*🎬 action · 2 call sites*

Fires after links are trashed (false) or permanently deleted (true).

```php
add_action( 'fw_ext_short_links_deleted', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-service.php:510`</small>

### `fw_ext_short_links_prepare` {#h-fw-ext-short-links-prepare}
*🧪 filter*

Filters a link's validated data before it is written. Return a WP_Error to reject it.

```php
add_filter( 'fw_ext_short_links_prepare', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-service.php:416`</small>

### `fw_ext_short_links_reserved_slugs` {#h-fw-ext-short-links-reserved-slugs}
*🧪 filter*

Filters the slug patterns (fnmatch wildcards) a short link may not use.

```php
add_filter( 'fw_ext_short_links_reserved_slugs', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-service.php:175`</small>

### `fw_ext_short_links_resolve` {#h-fw-ext-short-links-resolve}
*🧪 filter*

Filters the link resolved for a request (null = not a short link).

```php
add_filter( 'fw_ext_short_links_resolve', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-redirect.php:46`</small>

### `fw_ext_short_links_restored` {#h-fw-ext-short-links-restored}
*🎬 action*

Fires after links are restored from the trash.

```php
add_action( 'fw_ext_short_links_restored', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-service.php:524`</small>

### `fw_ext_short_links_saved` {#h-fw-ext-short-links-saved}
*🎬 action · 2 call sites*

Fires after a short link is created or updated.

```php
add_action( 'fw_ext_short_links_saved', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-service.php:452`</small>

### `fw_ext_short_links_should_track` {#h-fw-ext-short-links-should-track}
*🧪 filter*

Filters whether this click is recorded.

```php
add_filter( 'fw_ext_short_links_should_track', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-tracker.php:272`</small>

### `fw_ext_short_links_target_url` {#h-fw-ext-short-links-target-url}
*🧪 filter*

Filters the final destination URL. Return '' to let WordPress handle the request instead.

```php
add_filter( 'fw_ext_short_links_target_url', $callback );
```
<small>Fired in: `framework/extensions/short-links/includes/class-fw-short-links-redirect.php:65`</small>

### `fw_ext_site_migration_default_streams` {#h-fw-ext-site-migration-default-streams}
*🧪 filter*

```php
add_filter( 'fw_ext_site_migration_default_streams', $callback );
```
<small>Fired in: `framework/extensions/site-migration/includes/class-fw-sm-runner.php:1819`</small>

### `fw_ext_site_migration_excludes` {#h-fw-ext-site-migration-excludes}
*🧪 filter*

Filters the glob patterns excluded from a migration file stage.

```php
add_filter( 'fw_ext_site_migration_excludes', $callback );
```
<small>Fired in: `framework/extensions/site-migration/includes/class-fw-sm-file-scanner.php:175`</small>

### `fw_ext_site_migration_finished` {#h-fw-ext-site-migration-finished}
*🎬 action*

Fires once a migration has stopped, whatever the outcome.

```php
add_action( 'fw_ext_site_migration_finished', $callback );
```
<small>Fired in: `framework/extensions/site-migration/includes/class-fw-sm-state.php:184`</small>

### `fw_ext_site_migration_include_table` {#h-fw-ext-site-migration-include-table}
*🧪 filter*

Filters whether a table is included in a migration export.

```php
add_filter( 'fw_ext_site_migration_include_table', $callback );
```
<small>Fired in: `framework/extensions/site-migration/includes/class-fw-sm-db-export.php:206`</small>

### `fw_ext_site_migration_preserved_options` {#h-fw-ext-site-migration-preserved-options}
*🧪 filter*

Filters the options whose destination values survive an import.

```php
add_filter( 'fw_ext_site_migration_preserved_options', $callback );
```
<small>Fired in: `framework/extensions/site-migration/includes/class-fw-sm-importer.php:65`</small>

### `fw_ext_site_migration_rows_per_query` {#h-fw-ext-site-migration-rows-per-query}
*🧪 filter*

Filters how many rows of a table are read per query.

```php
add_filter( 'fw_ext_site_migration_rows_per_query', $callback );
```
<small>Fired in: `framework/extensions/site-migration/includes/class-fw-sm-db-export.php:519`</small>

### `fw_ext_site_migration_sslverify` {#h-fw-ext-site-migration-sslverify}
*🧪 filter · 2 call sites*

```php
add_filter( 'fw_ext_site_migration_sslverify', $callback );
```
<small>Fired in: `framework/extensions/site-migration/includes/class-fw-sm-sender.php:640`</small>

### `fw_ext_visitor_insights_channel_hosts` {#h-fw-ext-visitor-insights-channel-hosts}
*🧪 filter*

```php
add_filter( 'fw_ext_visitor_insights_channel_hosts', $callback );
```
<small>Fired in: `framework/extensions/visitor-insights/includes/class-fw-vi-channels.php:48`</small>

### `fw_ext_visitor_insights_nav` {#h-fw-ext-visitor-insights-nav}
*🧪 filter*

Filters the Visitor Insights sidebar: group =&gt; &#123; label, items: view =&gt; &#123; label, icon, cap? &#125; &#125;.

```php
add_filter( 'fw_ext_visitor_insights_nav', $callback );
```
<small>Fired in: `framework/extensions/visitor-insights/includes/class-fw-vi-app.php:112`</small>

### `fw_ext_visitor_insights_purge_cache` {#h-fw-ext-visitor-insights-purge-cache}
*🎬 action*

Fires when Visitor Insights needs cached pages refreshed; hook your own cache here.

```php
add_action( 'fw_ext_visitor_insights_purge_cache', $callback );
```
<small>Fired in: `framework/extensions/visitor-insights/includes/class-fw-vi-cache.php:38`</small>

### `fw_ext_visitor_insights_recordings_cap` {#h-fw-ext-visitor-insights-recordings-cap}
*🧪 filter*

```php
add_filter( 'fw_ext_visitor_insights_recordings_cap', $callback );
```
<small>Fired in: `framework/extensions/visitor-insights/includes/class-fw-vi-recordings.php:64`</small>

### `fw_ext_visitor_insights_view_cap` {#h-fw-ext-visitor-insights-view-cap}
*🧪 filter · 3 call sites*

```php
add_filter( 'fw_ext_visitor_insights_view_cap', $callback );
```
<small>Fired in: `framework/extensions/visitor-insights/includes/class-fw-vi-admin-page.php:57`</small>

### `fw_extension_settings_form_saved:admin-skin` {#h-fw-extension-settings-form-saved-admin-skin}
*🎬 action*

Preserved from the Extensions-manager save path, so anything already listening for these settings keeps working now the form lives here.

```php
add_action( 'fw_extension_settings_form_saved:admin-skin', $callback );
```
<small>Fired in: `framework/extensions/admin-skin/includes/class-fw-admin-skin-settings-page.php:158`</small>

### `fw_extension_settings_form_saved:seo` {#h-fw-extension-settings-form-saved-seo}
*🎬 action · 3 call sites*

Preserved from the Extensions-manager save path, so anything already listening for the settings to change keeps working now that the form lives somewhere else.

```php
add_action( 'fw_extension_settings_form_saved:seo', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-settings-page.php:216`</small>

### `fw_extension_settings_form_saved:woocommerce` {#h-fw-extension-settings-form-saved-woocommerce}
*🎬 action*

Preserved from the Extensions-manager save path, so anything already listening for these settings keeps working now the form lives elsewhere.

```php
add_action( 'fw_extension_settings_form_saved:woocommerce', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/class-fw-woocommerce-settings-page.php:137`</small>

### `fw_languages_post_types` {#h-fw-languages-post-types}
*🧪 filter*

```php
add_filter( 'fw_languages_post_types', $callback );
```
<small>Fired in: `framework/extensions/languages/includes/class-fw-languages.php:134`</small>

### `fw_le_checklist_items` {#h-fw-le-checklist-items}
*🧪 filter*

```php
add_filter( 'fw_le_checklist_items', $callback );
```
<small>Fired in: `framework/extensions/live-editor/includes/class-fw-le-checklist.php:115`</small>

### `fw_le_comment_emails` {#h-fw-le-comment-emails}
*🧪 filter*

```php
add_filter( 'fw_le_comment_emails', $callback );
```
<small>Fired in: `framework/extensions/live-editor/includes/class-fw-le-collab.php:294`</small>

### `fw_le_revisions_max_bytes` {#h-fw-le-revisions-max-bytes}
*🧪 filter*

Filters the maximum stored bytes allowed per post for Live Editor revision history.

```php
add_filter( 'fw_le_revisions_max_bytes', $callback );
```
<small>Fired in: `framework/extensions/live-editor/class-fw-extension-live-editor.php:2645`</small>

### `fw_le_staging_published` {#h-fw-le-staging-published}
*🎬 action*

```php
add_action( 'fw_le_staging_published', $callback );
```
<small>Fired in: `framework/extensions/live-editor/includes/class-fw-le-collab.php:423`</small>

### `fw_pos_alert_recipient` {#h-fw-pos-alert-recipient}
*🧪 filter*

```php
add_filter( 'fw_pos_alert_recipient', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/class-fw-pos-health.php:260`</small>

### `fw_pos_apply_event` {#h-fw-pos-apply-event}
*🧪 filter*

Apply a normalized ledger event to the active store.

```php
add_filter( 'fw_pos_apply_event', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/class-fw-pos-queue.php:211`</small>

### `fw_pos_diagnostics_url` {#h-fw-pos-diagnostics-url}
*🧪 filter*

Filter where the diagnostic report should be sent.

```php
add_filter( 'fw_pos_diagnostics_url', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/class-fw-pos-diagnostics.php:373`</small>

### `fw_pos_event_applied` {#h-fw-pos-event-applied}
*🎬 action*

Fires after an event has been applied to the store.

```php
add_action( 'fw_pos_event_applied', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/class-fw-pos-queue.php:239`</small>

### `fw_pos_event_failed` {#h-fw-pos-event-failed}
*🎬 action*

Fires when an event has exhausted its retries.

```php
add_action( 'fw_pos_event_failed', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/class-fw-pos-queue.php:265`</small>

### `fw_pos_field_owner` {#h-fw-pos-field-owner}
*🧪 filter*

Filter the default owner of a field.

```php
add_filter( 'fw_pos_field_owner', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/class-fw-pos-policy.php:99`</small>

### `fw_pos_gtin_meta_keys` {#h-fw-pos-gtin-meta-keys}
*🧪 filter*

Meta keys searched for a product barcode, in order.

```php
add_filter( 'fw_pos_gtin_meta_keys', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/stores/class-fw-pos-store-woocommerce.php:464`</small>

### `fw_pos_providers` {#h-fw-pos-providers}
*🧪 filter*

Register a POS provider driver.

```php
add_filter( 'fw_pos_providers', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/providers/class-fw-pos-providers.php:31`</small>

### `fw_pos_reconciled` {#h-fw-pos-reconciled}
*🎬 action*

Fires after a reconciliation sweep.

```php
add_action( 'fw_pos_reconciled', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/class-fw-pos-reconciler.php:251`</small>

### `fw_pos_store_driver` {#h-fw-pos-store-driver}
*🧪 filter*

Override the active store driver id.

```php
add_filter( 'fw_pos_store_driver', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/stores/class-fw-pos-stores.php:109`</small>

### `fw_pos_store_drivers` {#h-fw-pos-store-drivers}
*🧪 filter*

Register a store driver.

```php
add_filter( 'fw_pos_store_drivers', $callback );
```
<small>Fired in: `framework/extensions/pos-sync/includes/stores/class-fw-pos-stores.php:39`</small>

### `fw_seo_auto_description` {#h-fw-seo-auto-description}
*🧪 filter*

Filters the auto-generated meta description before it is trimmed to length.

```php
add_filter( 'fw_seo_auto_description', $callback );
```
<small>Fired in: `framework/extensions/seo/helpers.php:297`</small>

### `fw_seo_canonical_url` {#h-fw-seo-canonical-url}
*🧪 filter*

Filters the canonical URL emitted for the current context.

```php
add_filter( 'fw_seo_canonical_url', $callback );
```
<small>Fired in: `framework/extensions/seo/helpers.php:327`</small>

### `fw_seo_card_font` {#h-fw-seo-card-font}
*🧪 filter*

Filters the TrueType font used to draw generated share images.

```php
add_filter( 'fw_seo_card_font', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-card.php:108`</small>

### `fw_seo_chain_stage` {#h-fw-seo-chain-stage}
*🧪 filter*

Filters one stage of the SEO value chain (override, template, auto, fallback).

```php
add_filter( 'fw_seo_chain_stage', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-chain.php:137`</small>

### `fw_seo_collect_head` {#h-fw-seo-collect-head}
*🎬 action*

Fires so providers can add their tags to the SEO head bag.

```php
add_action( 'fw_seo_collect_head', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-head.php:80`</small>

### `fw_seo_context` {#h-fw-seo-context}
*🧪 filter · 3 call sites*

Filters the SEO context resolved from the main query, before it is cached for the request.

```php
add_filter( 'fw_seo_context', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-context.php:139`</small>

### `fw_seo_csv_columns` {#h-fw-seo-csv-columns}
*🧪 filter*

Filters the columns of the SEO bulk-edit spreadsheet.

```php
add_filter( 'fw_seo_csv_columns', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-csv.php:58`</small>

### `fw_seo_description_limit` {#h-fw-seo-description-limit}
*🧪 filter*

Filters the character limit applied to auto-generated meta descriptions.

```php
add_filter( 'fw_seo_description_limit', $callback );
```
<small>Fired in: `framework/extensions/seo/helpers.php:51`</small>

### `fw_seo_head_tags` {#h-fw-seo-head-tags}
*🧪 filter*

Filters the complete SEO head bag immediately before it is printed.

```php
add_filter( 'fw_seo_head_tags', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-head.php:83`</small>

### `fw_seo_image_atts` {#h-fw-seo-image-atts}
*🧪 filter*

Filters which shortcode atts the SEO image finder reads, keyed by shortcode tag.

```php
add_filter( 'fw_seo_image_atts', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-image.php:46`</small>

### `fw_seo_import_sources` {#h-fw-seo-import-sources}
*🧪 filter*

Filters the SEO import source definitions.

```php
add_filter( 'fw_seo_import_sources', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-import.php:212`</small>

### `fw_seo_locations` {#h-fw-seo-locations}
*🧪 filter*

Filters the list of locations that can carry SEO title/description templates.

```php
add_filter( 'fw_seo_locations', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-locations.php:111`</small>

### `fw_seo_object_tabs` {#h-fw-seo-object-tabs}
*🧪 filter*

Filters the SEO metabox tabs shown on the post editor and term edit screens.

```php
add_filter( 'fw_seo_object_tabs', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-admin.php:764`</small>

### `fw_seo_og_type` {#h-fw-seo-og-type}
*🧪 filter*

Filters the Open Graph object type for the current page.

```php
add_filter( 'fw_seo_og_type', $callback );
```
<small>Fired in: `framework/extensions/seo/helpers.php:480`</small>

### `fw_seo_page_image` {#h-fw-seo-page-image}
*🧪 filter*

Filters the image found for a page, before the site-wide default applies.

```php
add_filter( 'fw_seo_page_image', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-image.php:96`</small>

### `fw_seo_post_text` {#h-fw-seo-post-text}
*🧪 filter*

Filters the plain prose extracted from a post for SEO auto-generation.

```php
add_filter( 'fw_seo_post_text', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-content.php:111`</small>

### `fw_seo_post_types` {#h-fw-seo-post-types}
*🧪 filter*

Filters the post types the SEO extension manages (templates + editor metabox).

```php
add_filter( 'fw_seo_post_types', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-locations.php:127`</small>

### `fw_seo_primary_term_meta_keys` {#h-fw-seo-primary-term-meta-keys}
*🧪 filter*

Filters the post meta keys consulted for an editor-chosen primary term.

```php
add_filter( 'fw_seo_primary_term_meta_keys', $callback );
```
<small>Fired in: `framework/extensions/seo/helpers.php:175`</small>

### `fw_seo_prose_atts` {#h-fw-seo-prose-atts}
*🧪 filter*

Filters which shortcode atts the SEO description extractor treats as prose, keyed by shortcode tag.

```php
add_filter( 'fw_seo_prose_atts', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-content.php:31`</small>

### `fw_seo_register_fields` {#h-fw-seo-register-fields}
*🎬 action*

Fires after the built-in SEO fields are registered. Register custom fields here.

```php
add_action( 'fw_seo_register_fields', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-chain.php:81`</small>

### `fw_seo_register_sitemap_providers` {#h-fw-seo-register-sitemap-providers}
*🎬 action*

Fires after the built-in sitemap providers are registered.

```php
add_action( 'fw_seo_register_sitemap_providers', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-sitemap.php:74`</small>

### `fw_seo_register_tags` {#h-fw-seo-register-tags}
*🎬 action*

Fires after the built-in SEO tags are registered. Register custom %%tags%% here.

```php
add_action( 'fw_seo_register_tags', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-tags.php:116`</small>

### `fw_seo_robots` {#h-fw-seo-robots}
*🧪 filter*

Filters the robots directives emitted for the current context.

```php
add_filter( 'fw_seo_robots', $callback );
```
<small>Fired in: `framework/extensions/seo/helpers.php:419`</small>

### `fw_seo_schema_graph` {#h-fw-seo-schema-graph}
*🧪 filter*

Filters the complete JSON-LD graph before it is printed.

```php
add_filter( 'fw_seo_schema_graph', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-schema.php:200`</small>

### `fw_seo_schema_same_as` {#h-fw-seo-schema-same-as}
*🧪 filter*

Filters the sameAs profile URLs on the site's identity node.

```php
add_filter( 'fw_seo_schema_same_as', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-schema.php:279`</small>

### `fw_seo_search_log_is_human` {#h-fw-seo-search-log-is-human}
*🧪 filter*

Filters whether the current request counts as a human search.

```php
add_filter( 'fw_seo_search_log_is_human', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-search-log.php:149`</small>

### `fw_seo_separator` {#h-fw-seo-separator}
*🧪 filter*

Filters the separator character used by the %%sep%% tag.

```php
add_filter( 'fw_seo_separator', $callback );
```
<small>Fired in: `framework/extensions/seo/helpers.php:35`</small>

### `fw_seo_settings_options` {#h-fw-seo-settings-options}
*🧪 filter*

Filters the SEO extension settings options tree.

```php
add_filter( 'fw_seo_settings_options', $callback );
```
<small>Fired in: `framework/extensions/seo/settings-options.php:1650`</small>

### `fw_seo_should_emit` {#h-fw-seo-should-emit}
*🧪 filter*

Filters whether the SEO extension emits its tags at all.

```php
add_filter( 'fw_seo_should_emit', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-conflict.php:52`</small>

### `fw_seo_site_private` {#h-fw-seo-site-private}
*🧪 filter*

Whether the site is deliberately not public (core Workspaces: "No public website"). Being invisible to search engines is then the point, not a problem to warn about.

```php
add_filter( 'fw_seo_site_private', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-health.php:410`</small>

### `fw_seo_sitemap_images_per_url` {#h-fw-seo-sitemap-images-per-url}
*🧪 filter*

Filters how many images a single sitemap entry may list.

```php
add_filter( 'fw_seo_sitemap_images_per_url', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/sitemap-providers.php:279`</small>

### `fw_seo_sitemap_index_entries` {#h-fw-seo-sitemap-index-entries}
*🧪 filter*

Filters the entries listed in the sitemap index.

```php
add_filter( 'fw_seo_sitemap_index_entries', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-sitemap.php:339`</small>

### `fw_seo_sitemap_per_page` {#h-fw-seo-sitemap-per-page}
*🧪 filter*

Filters how many URLs each sitemap file holds. Google's hard ceiling is 50,000.

```php
add_filter( 'fw_seo_sitemap_per_page', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-sitemap.php:93`</small>

### `fw_seo_sitemap_post_images` {#h-fw-seo-sitemap-post-images}
*🧪 filter*

Filters the images listed for one post in the image sitemap.

```php
add_filter( 'fw_seo_sitemap_post_images', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/sitemap-providers.php:276`</small>

### `fw_seo_sitemap_post_query_args` {#h-fw-seo-sitemap-post-query-args}
*🧪 filter*

Filters the WP_Query arguments used to build a post-type sitemap.

```php
add_filter( 'fw_seo_sitemap_post_query_args', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/sitemap-providers.php:166`</small>

### `fw_seo_sitemap_urls` {#h-fw-seo-sitemap-urls}
*🧪 filter*

Filters one sitemap page's URL entries.

```php
add_filter( 'fw_seo_sitemap_urls', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-sitemap.php:370`</small>

### `fw_seo_tag_browser_rows` {#h-fw-seo-tag-browser-rows}
*🧪 filter*

Filters the SEO tag browser rows shown in the editor and settings screens.

```php
add_filter( 'fw_seo_tag_browser_rows', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-tags.php:557`</small>

### `fw_seo_tag_modifier` {#h-fw-seo-tag-modifier}
*🧪 filter*

Filters the result of an unrecognised SEO tag modifier, so custom modifiers can be added.

```php
add_filter( 'fw_seo_tag_modifier', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-tags.php:424`</small>

### `fw_seo_tag_value` {#h-fw-seo-tag-value}
*🧪 filter*

Filters one resolved SEO tag value. $value is null when no tag or family matched the id, which is how an unknown %%tag%% is told apart from one that legitimately resolved to an empty string.

```php
add_filter( 'fw_seo_tag_value', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-tags.php:379`</small>

### `fw_seo_taxonomies` {#h-fw-seo-taxonomies}
*🧪 filter*

Filters the taxonomies the SEO extension manages (templates + term fields).

```php
add_filter( 'fw_seo_taxonomies', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-locations.php:141`</small>

### `fw_seo_template` {#h-fw-seo-template}
*🧪 filter*

Filters the raw SEO template for a field before its tags are resolved.

```php
add_filter( 'fw_seo_template', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-settings.php:116`</small>

### `fw_seo_uptime_urls` {#h-fw-seo-uptime-urls}
*🧪 filter*

Filters the addresses the hourly server-error check fetches.

```php
add_filter( 'fw_seo_uptime_urls', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-uptime.php:191`</small>

### `fw_seo_value` {#h-fw-seo-value}
*🧪 filter*

Filters the final resolved value of an SEO field. $source names the winning stage.

```php
add_filter( 'fw_seo_value', $callback );
```
<small>Fired in: `framework/extensions/seo/includes/class-fw-seo-chain.php:151`</small>

### `fw_sm_php_create_allowed` {#h-fw-sm-php-create-allowed}
*🧪 filter*

Override the probe — e.g. force the wp-admin "Finish migration" step when testing.

```php
add_filter( 'fw_sm_php_create_allowed', $callback );
```
<small>Fired in: `framework/extensions/site-migration/includes/class-fw-sm-receiver.php:124`</small>

### `fw_theme_builder_chrome_elements` {#h-fw-theme-builder-chrome-elements}
*🧪 filter*

```php
add_filter( 'fw_theme_builder_chrome_elements', $callback );
```
<small>Fired in: `framework/extensions/theme-builder/hooks.php:960`</small>

### `fw_theme_builder_native_theme` {#h-fw-theme-builder-native-theme}
*🧪 filter*

```php
add_filter( 'fw_theme_builder_native_theme', $callback );
```
<small>Fired in: `framework/extensions/theme-builder/hooks.php:128`</small>

### `fw_theme_builder_resolved` {#h-fw-theme-builder-resolved}
*🧪 filter*

Filter the resolved Template parts for this request. The admin-gated live preview (see hooks.php) uses this to force a Template/preset onto a real page before it's published/assigned. `$best` is the normally-resolved array (or null when nothing matched); return an array of the same shape to override.

```php
add_filter( 'fw_theme_builder_resolved', $callback );
```
<small>Fired in: `framework/extensions/theme-builder/includes/class-fw-theme-builder-resolver.php:143`</small>

### `fw_theme_builder_swap_pattern` {#h-fw-theme-builder-swap-pattern}
*🧪 filter*

```php
add_filter( 'fw_theme_builder_swap_pattern', $callback );
```
<small>Fired in: `framework/extensions/theme-builder/hooks.php:658`</small>

### `fw_tpl_lib_catalog_url` {#h-fw-tpl-lib-catalog-url}
*🧪 filter*

Filters the URL of the Template Library remote catalog.json that lists installable templates.

```php
add_filter( 'fw_tpl_lib_catalog_url', $callback );
```
<small>Fired in: `framework/extensions/template-library/includes/installer.php:64`</small>

### `fw_tpl_lib_install_dir` {#h-fw-tpl-lib-install-dir}
*🧪 filter*

Filters the absolute uploads path where installed templates are stored (default uploads/unysonplus/templates).

```php
add_filter( 'fw_tpl_lib_install_dir', $callback );
```
<small>Fired in: `framework/extensions/template-library/includes/installer.php:29`</small>

### `fw_vi_experiment_content_changed` {#h-fw-vi-experiment-content-changed}
*🎬 action*

```php
add_action( 'fw_vi_experiment_content_changed', $callback );
```
<small>Fired in: `framework/extensions/visitor-insights/includes/class-fw-vi-experiments.php:219`</small>

### `unysonplus_crm_activity_logged` {#h-unysonplus-crm-activity-logged}
*🎬 action*

Fires after a timeline entry is written.

```php
add_action( 'unysonplus_crm_activity_logged', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-activity.php:144`</small>

### `unysonplus_crm_activity_types` {#h-unysonplus-crm-activity-types}
*🧪 filter*

Filters the CRM timeline entry types: type =&gt; &#123; label, icon (a dashicons class) &#125;.

```php
add_filter( 'unysonplus_crm_activity_types', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-activity.php:90`</small>

### `unysonplus_crm_audit_days` {#h-unysonplus-crm-audit-days}
*🧪 filter · 2 call sites*

Filters how many days audit log entries are kept (0 = forever).

```php
add_filter( 'unysonplus_crm_audit_days', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/admin/class-fw-crm-admin-contacts.php:1718`</small>

### `unysonplus_crm_audit_record` {#h-unysonplus-crm-audit-record}
*🧪 filter*

Filters whether to record an audit entry (return false to skip it).

```php
add_filter( 'unysonplus_crm_audit_record', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-audit.php:137`</small>

### `unysonplus_crm_automation_actions` {#h-unysonplus-crm-automation-actions}
*🧪 filter*

Filters the automation actions. See the developer docs, "Automation registration".

```php
add_filter( 'unysonplus_crm_automation_actions', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/automations/class-fw-crm-automations.php:53`</small>

### `unysonplus_crm_automation_condition_fields` {#h-unysonplus-crm-automation-condition-fields}
*🧪 filter*

Filters the fields automation conditions can test. Add `test` (callable( $contact, $rule, $run )) for your own.

```php
add_filter( 'unysonplus_crm_automation_condition_fields', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/automations/class-fw-crm-conditions.php:84`</small>

### `unysonplus_crm_automation_event` {#h-unysonplus-crm-automation-event}
*🎬 action · 13 call sites*

Fires after a form submission reached the CRM: ( $contact_id, $ctx, $created ).

```php
add_action( 'unysonplus_crm_automation_event', $callback );
```
<small>Fired in: `framework/extensions/bookings/includes/crm/class-fw-bookings-crm.php:159`</small>

### `unysonplus_crm_automation_finished` {#h-unysonplus-crm-automation-finished}
*🎬 action*

Fires after a contact finishes an automation.

```php
add_action( 'unysonplus_crm_automation_finished', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/automations/class-fw-crm-runner.php:248`</small>

### `unysonplus_crm_automation_loop_stopped` {#h-unysonplus-crm-automation-loop-stopped}
*🎬 action*

Fires when the loop guard stops an event from starting automations.

```php
add_action( 'unysonplus_crm_automation_loop_stopped', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/automations/class-fw-crm-automation-guard.php:54`</small>

### `unysonplus_crm_automation_recipes` {#h-unysonplus-crm-automation-recipes}
*🧪 filter*

Filters the ready-made automations offered on the Automations screen.

```php
add_filter( 'unysonplus_crm_automation_recipes', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/automations/class-fw-crm-automations.php:511`</small>

### `unysonplus_crm_automation_run_now` {#h-unysonplus-crm-automation-run-now}
*🧪 filter*

```php
add_filter( 'unysonplus_crm_automation_run_now', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/automations/class-fw-crm-automations.php:376`</small>

### `unysonplus_crm_automation_saved` {#h-unysonplus-crm-automation-saved}
*🎬 action*

Fires after an automation is saved.

```php
add_action( 'unysonplus_crm_automation_saved', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/automations/class-fw-crm-automations.php:182`</small>

### `unysonplus_crm_automation_started` {#h-unysonplus-crm-automation-started}
*🎬 action*

Fires after a contact enters an automation.

```php
add_action( 'unysonplus_crm_automation_started', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/automations/class-fw-crm-automations.php:372`</small>

### `unysonplus_crm_automation_triggers` {#h-unysonplus-crm-automation-triggers}
*🧪 filter*

Filters the automation triggers. See the developer docs, "Automation registration".

```php
add_filter( 'unysonplus_crm_automation_triggers', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/automations/class-fw-crm-automations.php:43`</small>

### `unysonplus_crm_batch_size` {#h-unysonplus-crm-batch-size}
*🧪 filter*

Filters the number of recipients sent per campaign tick (capped at 500), letting hosts tune against SMTP rate limits.

```php
add_filter( 'unysonplus_crm_batch_size', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-sender.php:493`</small>

### `unysonplus_crm_bin_days` {#h-unysonplus-crm-bin-days}
*🧪 filter*

Filters how many days contacts and companies stay in the CRM bin (0 = until emptied by hand).

```php
add_filter( 'unysonplus_crm_bin_days', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-trash.php:35`</small>

### `unysonplus_crm_calendar_events` {#h-unysonplus-crm-calendar-events}
*🧪 filter*

Add events to the CRM calendar.

```php
add_filter( 'unysonplus_crm_calendar_events', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/calendar/class-fw-crm-calendar.php:122`</small>

### `unysonplus_crm_campaign_deleted` {#h-unysonplus-crm-campaign-deleted}
*🎬 action*

Fired after a campaign and its queue are deleted.

```php
add_action( 'unysonplus_crm_campaign_deleted', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:990`</small>

### `unysonplus_crm_campaign_mail` {#h-unysonplus-crm-campaign-mail}
*🧪 filter*

Filters the campaign email array (to, subject, body, headers) for a subscriber just before wp_mail() sends it.

```php
add_filter( 'unysonplus_crm_campaign_mail', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-sender.php:348`</small>

### `unysonplus_crm_campaign_paused` {#h-unysonplus-crm-campaign-paused}
*🎬 action*

Fired when a send is paused. The queue is retained.

```php
add_action( 'unysonplus_crm_campaign_paused', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:941`</small>

### `unysonplus_crm_campaign_resumed` {#h-unysonplus-crm-campaign-resumed}
*🎬 action*

Fires after a paused campaign is set back to sending or scheduled, passing the refreshed campaign object.

```php
add_action( 'unysonplus_crm_campaign_resumed', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:969`</small>

### `unysonplus_crm_campaign_saved` {#h-unysonplus-crm-campaign-saved}
*🎬 action*

Fired after a campaign is created or edited.

```php
add_action( 'unysonplus_crm_campaign_saved', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:835`</small>

### `unysonplus_crm_campaign_scheduled` {#h-unysonplus-crm-campaign-scheduled}
*🎬 action*

Fired when a campaign is queued for sending (now or later).

```php
add_action( 'unysonplus_crm_campaign_scheduled', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:916`</small>

### `unysonplus_crm_campaign_sent` {#h-unysonplus-crm-campaign-sent}
*🎬 action*

Fired once a campaign's queue is drained.

```php
add_action( 'unysonplus_crm_campaign_sent', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-sender.php:445`</small>

### `unysonplus_crm_campaign_started` {#h-unysonplus-crm-campaign-started}
*🎬 action*

Fired when a campaign's queue has been built and sending begins.

```php
add_action( 'unysonplus_crm_campaign_started', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-sender.php:244`</small>

### `unysonplus_crm_capability` {#h-unysonplus-crm-capability}
*🧪 filter*

Filters the capability required to reach the CRM admin screen and REST endpoints (default fw_crm_access: administrators, CRM Managers and Sales Reps).

```php
add_filter( 'unysonplus_crm_capability', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:79`</small>

### `unysonplus_crm_case_created` {#h-unysonplus-crm-case-created}
*🎬 action*

Fires after a case is opened.

```php
add_action( 'unysonplus_crm_case_created', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/cases/class-fw-crm-cases.php:219`</small>

### `unysonplus_crm_case_deleted` {#h-unysonplus-crm-case-deleted}
*🎬 action*

Fires after a case is deleted.

```php
add_action( 'unysonplus_crm_case_deleted', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/cases/class-fw-crm-cases.php:312`</small>

### `unysonplus_crm_case_status_changed` {#h-unysonplus-crm-case-status-changed}
*🎬 action*

Fires after a case's status changes.

```php
add_action( 'unysonplus_crm_case_status_changed', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/cases/class-fw-crm-cases.php:263`</small>

### `unysonplus_crm_case_statuses` {#h-unysonplus-crm-case-statuses}
*🧪 filter*

Filters the case statuses, in board order: status =&gt; &#123; label, done &#125;.

```php
add_filter( 'unysonplus_crm_case_statuses', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/cases/class-fw-crm-cases.php:29`</small>

### `unysonplus_crm_case_updated` {#h-unysonplus-crm-case-updated}
*🎬 action*

Fires after a case changes.

```php
add_action( 'unysonplus_crm_case_updated', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/cases/class-fw-crm-cases.php:275`</small>

### `unysonplus_crm_channel_sent` {#h-unysonplus-crm-channel-sent}
*🎬 action*

Fires after a message went out on a channel.

```php
add_action( 'unysonplus_crm_channel_sent', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-channels.php:96`</small>

### `unysonplus_crm_channels` {#h-unysonplus-crm-channels}
*🧪 filter*

Filters the message channels: id =&gt; &#123; label, icon, address, send, available &#125;.

```php
add_filter( 'unysonplus_crm_channels', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-channels.php:45`</small>

### `unysonplus_crm_commerce_provider_labels` {#h-unysonplus-crm-commerce-provider-labels}
*🧪 filter*

```php
add_filter( 'unysonplus_crm_commerce_provider_labels', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-commerce.php:163`</small>

### `unysonplus_crm_company_created` {#h-unysonplus-crm-company-created}
*🎬 action*

Fires after a company is created.

```php
add_action( 'unysonplus_crm_company_created', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-companies.php:199`</small>

### `unysonplus_crm_company_deleted` {#h-unysonplus-crm-company-deleted}
*🎬 action*

Fires after a company is deleted for good.

```php
add_action( 'unysonplus_crm_company_deleted', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-companies.php:281`</small>

### `unysonplus_crm_company_updated` {#h-unysonplus-crm-company-updated}
*🎬 action*

Fires after a company changes.

```php
add_action( 'unysonplus_crm_company_updated', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-companies.php:233`</small>

### `unysonplus_crm_confirm_token_ttl` {#h-unysonplus-crm-confirm-token-ttl}
*🧪 filter*

Filters the lifetime in seconds of a double-opt-in confirmation token (default 48 hours).

```php
add_filter( 'unysonplus_crm_confirm_token_ttl', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:236`</small>

### `unysonplus_crm_confirm_url` {#h-unysonplus-crm-confirm-url}
*🧪 filter*

Filters the double-opt-in confirmation link built for a subscriber from their confirm token.

```php
add_filter( 'unysonplus_crm_confirm_url', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-endpoints.php:56`</small>

### `unysonplus_crm_consent_recorded` {#h-unysonplus-crm-consent-recorded}
*🎬 action*

Fires after a consent record is written (granted or withdrawn).

```php
add_action( 'unysonplus_crm_consent_recorded', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-consent.php:63`</small>

### `unysonplus_crm_contact` {#h-unysonplus-crm-contact}
*🧪 filter*

Filters a contact as the CRM API returns it.

```php
add_filter( 'unysonplus_crm_contact', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-contacts.php:99`</small>

### `unysonplus_crm_contact_created` {#h-unysonplus-crm-contact-created}
*🎬 action*

Fires after a contact is created through the CRM API.

```php
add_action( 'unysonplus_crm_contact_created', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-contacts.php:154`</small>

### `unysonplus_crm_contact_deleted` {#h-unysonplus-crm-contact-deleted}
*🎬 action*

Fires after a contact is deleted for good.

```php
add_action( 'unysonplus_crm_contact_deleted', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-contacts.php:486`</small>

### `unysonplus_crm_contact_restored` {#h-unysonplus-crm-contact-restored}
*🎬 action*

Fires after a contact comes back from the bin.

```php
add_action( 'unysonplus_crm_contact_restored', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-contacts.php:453`</small>

### `unysonplus_crm_contact_trashed` {#h-unysonplus-crm-contact-trashed}
*🎬 action*

Fires after a contact is moved to the bin.

```php
add_action( 'unysonplus_crm_contact_trashed', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-contacts.php:439`</small>

### `unysonplus_crm_contact_updated` {#h-unysonplus-crm-contact-updated}
*🎬 action*

Fires after a contact changes: the contact now, the row before, and the changed columns as field =&gt; &#123; old, new &#125; (custom fields are not included).

```php
add_action( 'unysonplus_crm_contact_updated', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-contacts.php:239`</small>

### `unysonplus_crm_contacts_merged` {#h-unysonplus-crm-contacts-merged}
*🎬 action*

Fires after a merge: the kept contact's id, and the deleted contact's row as it was. Extensions holding their own references to $removed-&gt;id move them here.

```php
add_action( 'unysonplus_crm_contacts_merged', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-merge.php:276`</small>

### `unysonplus_crm_contacts_merging` {#h-unysonplus-crm-contacts-merging}
*🎬 action*

Fires before two contacts are merged: the one kept, the one that will be deleted.

```php
add_action( 'unysonplus_crm_contacts_merging', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-merge.php:178`</small>

### `unysonplus_crm_crumbs` {#h-unysonplus-crm-crumbs}
*🧪 filter*

Filters the breadcrumbs of a CRM view: [ [ label, url? ], …, [ title ] ].

```php
add_filter( 'unysonplus_crm_crumbs', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-admin-page.php:1066`</small>

### `unysonplus_crm_csv_fields` {#h-unysonplus-crm-csv-fields}
*🧪 filter*

Filters the column map used when exporting contacts to CSV.

```php
add_filter( 'unysonplus_crm_csv_fields', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-csv.php:58`</small>

### `unysonplus_crm_dashboard_cards` {#h-unysonplus-crm-dashboard-cards}
*🧪 filter*

Filters the cards on the CRM home screen.

```php
add_filter( 'unysonplus_crm_dashboard_cards', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/admin/class-fw-crm-dashboard.php:181`</small>

### `unysonplus_crm_deal_created` {#h-unysonplus-crm-deal-created}
*🎬 action*

Fires after a deal is created.

```php
add_action( 'unysonplus_crm_deal_created', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-deals.php:304`</small>

### `unysonplus_crm_deal_deleted` {#h-unysonplus-crm-deal-deleted}
*🎬 action*

Fires after a deal is deleted for good.

```php
add_action( 'unysonplus_crm_deal_deleted', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-deals.php:543`</small>

### `unysonplus_crm_deal_lost` {#h-unysonplus-crm-deal-lost}
*🎬 action*

Fires when a deal is lost.

```php
add_action( 'unysonplus_crm_deal_lost', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-deals.php:410`</small>

### `unysonplus_crm_deal_stage_changed` {#h-unysonplus-crm-deal-stage-changed}
*🎬 action*

Fires after a deal changes stage: the deal, the old stage, the new stage.

```php
add_action( 'unysonplus_crm_deal_stage_changed', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-deals.php:416`</small>

### `unysonplus_crm_deal_trashed` {#h-unysonplus-crm-deal-trashed}
*🎬 action*

Fires after a deal is moved to the bin.

```php
add_action( 'unysonplus_crm_deal_trashed', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-deals.php:507`</small>

### `unysonplus_crm_deal_updated` {#h-unysonplus-crm-deal-updated}
*🎬 action*

Fires after a deal changes: the deal now, the row before, the changed columns.

```php
add_action( 'unysonplus_crm_deal_updated', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-deals.php:364`</small>

### `unysonplus_crm_deal_won` {#h-unysonplus-crm-deal-won}
*🎬 action*

Fires when a deal is won.

```php
add_action( 'unysonplus_crm_deal_won', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-deals.php:406`</small>

### `unysonplus_crm_default_currency` {#h-unysonplus-crm-default-currency}
*🧪 filter*

Filters the CRM's default deal currency.

```php
add_filter( 'unysonplus_crm_default_currency', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-pipelines.php:280`</small>

### `unysonplus_crm_digest_queued` {#h-unysonplus-crm-digest-queued}
*🎬 action*

Fires after a post digest was queued as a campaign.

```php
add_action( 'unysonplus_crm_digest_queued', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-digest.php:142`</small>

### `unysonplus_crm_direct_email` {#h-unysonplus-crm-direct-email}
*🧪 filter*

Filters a one-to-one email before it is sent.

```php
add_filter( 'unysonplus_crm_direct_email', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/conversations/class-fw-crm-direct-email.php:73`</small>

### `unysonplus_crm_direct_email_sent` {#h-unysonplus-crm-direct-email-sent}
*🎬 action*

Fires after a one-to-one email is sent.

```php
add_action( 'unysonplus_crm_direct_email_sent', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/conversations/class-fw-crm-direct-email.php:135`</small>

### `unysonplus_crm_email_block` {#h-unysonplus-crm-email-block}
*🧪 filter*

Filters the HTML of a single compiled email block during Email Builder document compilation.

```php
add_filter( 'unysonplus_crm_email_block', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-email-compiler.php:108`</small>

### `unysonplus_crm_email_defaults` {#h-unysonplus-crm-email-defaults}
*🧪 filter*

Filters the built-in global email styles (width, colors, font, line height) used as the compile context.

```php
add_filter( 'unysonplus_crm_email_defaults', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-email-compiler.php:40`</small>

### `unysonplus_crm_email_document` {#h-unysonplus-crm-email-document}
*🧪 filter*

Filters the complete compiled email HTML document, with access to the row markup and style context.

```php
add_filter( 'unysonplus_crm_email_document', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-email-compiler.php:450`</small>

### `unysonplus_crm_email_event` {#h-unysonplus-crm-email-event}
*🎬 action*

Fires for each counted campaign event (open, click, bounce, soft_bounce, complaint, unsubscribe).

```php
add_action( 'unysonplus_crm_email_event', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-tracking.php:347`</small>

### `unysonplus_crm_email_received` {#h-unysonplus-crm-email-received}
*🎬 action*

Fires when a contact's email reaches the timeline.

```php
add_action( 'unysonplus_crm_email_received', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/conversations/class-fw-crm-inbound-email.php:249`</small>

### `unysonplus_crm_email_templates` {#h-unysonplus-crm-email-templates}
*🧪 filter*

Filters the list of starter templates offered in the Email Builder.

```php
add_filter( 'unysonplus_crm_email_templates', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-email-templates.php:94`</small>

### `unysonplus_crm_email_widths` {#h-unysonplus-crm-email-widths}
*🧪 filter*

Filters the coarse column-width vocabulary (id to row fraction) the email builder offers.

```php
add_filter( 'unysonplus_crm_email_widths', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-email-compiler.php:139`</small>

### `unysonplus_crm_endpoint_page` {#h-unysonplus-crm-endpoint-page}
*🧪 filter*

Filters the public confirm/unsubscribe page body; return a string to replace the default response entirely.

```php
add_filter( 'unysonplus_crm_endpoint_page', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-endpoints.php:408`</small>

### `unysonplus_crm_event` {#h-unysonplus-crm-event}
*🎬 action*

Every change in the CRM, one shape. See FW_CRM_Events::catalogue() for the events and their data.

```php
add_action( 'unysonplus_crm_event', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-events.php:92`</small>

### `unysonplus_crm_event_names` {#h-unysonplus-crm-event-names}
*🧪 filter*

Filters the event names offered in scoring rules, segments and automations.

```php
add_filter( 'unysonplus_crm_event_names', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-events-store.php:186`</small>

### `unysonplus_crm_event_recorded` {#h-unysonplus-crm-event-recorded}
*🎬 action*

Fires after a contact event is stored.

```php
add_action( 'unysonplus_crm_event_recorded', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-events-store.php:100`</small>

### `unysonplus_crm_events_catalogue` {#h-unysonplus-crm-events-catalogue}
*🧪 filter*

Filters the events catalogue. Extensions add their own `&lt;extension&gt;.&lt;event&gt;` slugs here and fire them with FW_CRM_Events::emit().

```php
add_filter( 'unysonplus_crm_events_catalogue', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-events.php:66`</small>

### `unysonplus_crm_exported` {#h-unysonplus-crm-exported}
*🎬 action*

Fires before contacts are exported: the filters, and how many rows.

```php
add_action( 'unysonplus_crm_exported', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-admin-page.php:283`</small>

### `unysonplus_crm_field_map` {#h-unysonplus-crm-field-map}
*🧪 filter*

Filters the outbound subscriber field map a provider sends to its ESP, given the subscriber and provider slug.

```php
add_filter( 'unysonplus_crm_field_map', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/providers/class-fw-crm-provider.php:158`</small>

### `unysonplus_crm_field_types` {#h-unysonplus-crm-field-types}
*🧪 filter*

Filters the CRM custom field types.

```php
add_filter( 'unysonplus_crm_field_types', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-fields.php:45`</small>

### `unysonplus_crm_fields_updated` {#h-unysonplus-crm-fields-updated}
*🎬 action*

Fires after a record's custom field values change.

```php
add_action( 'unysonplus_crm_fields_updated', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-fields.php:279`</small>

### `unysonplus_crm_file_attached` {#h-unysonplus-crm-file-attached}
*🎬 action*

Fires after a file is attached to a CRM record.

```php
add_action( 'unysonplus_crm_file_attached', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-files.php:54`</small>

### `unysonplus_crm_file_detached` {#h-unysonplus-crm-file-detached}
*🎬 action*

Fires after a file is unlinked from a CRM record.

```php
add_action( 'unysonplus_crm_file_detached', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-files.php:75`</small>

### `unysonplus_crm_form_submitted` {#h-unysonplus-crm-form-submitted}
*🎬 action*

Fires after a form submission reached the CRM: ( $contact_id, $ctx, $created ).

```php
add_action( 'unysonplus_crm_form_submitted', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/forms/class-fw-crm-forms-action-subscribe.php:209`</small>

### `unysonplus_crm_form_targets` {#h-unysonplus-crm-form-targets}
*🧪 filter*

Filters the contact fields a form answer can be saved to: target =&gt; label.

```php
add_filter( 'unysonplus_crm_form_targets', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/forms/class-fw-crm-form-map.php:57`</small>

### `unysonplus_crm_handle_action` {#h-unysonplus-crm-handle-action}
*🧪 filter*

Lets modules and extensions handle their own CRM admin actions. Return redirect args (or array( '_back' =&gt; $admin_url )) when the action was yours.

```php
add_filter( 'unysonplus_crm_handle_action', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-admin-page.php:361`</small>

### `unysonplus_crm_import_fields` {#h-unysonplus-crm-import-fields}
*🧪 filter*

Filters the fields an import column can map to.

```php
add_filter( 'unysonplus_crm_import_fields', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-import.php:79`</small>

### `unysonplus_crm_import_finished` {#h-unysonplus-crm-import-finished}
*🎬 action*

Fires when an import finishes: the import (with totals).

```php
add_action( 'unysonplus_crm_import_finished', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-import.php:397`</small>

### `unysonplus_crm_import_seconds` {#h-unysonplus-crm-import-seconds}
*🧪 filter*

```php
add_filter( 'unysonplus_crm_import_seconds', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/admin/class-fw-crm-admin-import.php:114`</small>

### `unysonplus_crm_import_started` {#h-unysonplus-crm-import-started}
*🎬 action*

Fires when an import starts: the file name, rows, mapped fields and target lists.

```php
add_action( 'unysonplus_crm_import_started', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-import.php:324`</small>

### `unysonplus_crm_import_undone` {#h-unysonplus-crm-import-undone}
*🎬 action*

Fires after an import was undone: the import, and &#123; deleted, restored &#125;.

```php
add_action( 'unysonplus_crm_import_undone', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-import.php:768`</small>

### `unysonplus_crm_integrations` {#h-unysonplus-crm-integrations}
*🧪 filter*

Filters the registered integrations (id =&gt; args, as register()).

```php
add_filter( 'unysonplus_crm_integrations', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-integrations.php:102`</small>

### `unysonplus_crm_lifecycle_stages` {#h-unysonplus-crm-lifecycle-stages}
*🧪 filter*

Filters the CRM lifecycle stages (slug =&gt; label, in order).

```php
add_filter( 'unysonplus_crm_lifecycle_stages', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-contacts.php:41`</small>

### `unysonplus_crm_linked` {#h-unysonplus-crm-linked}
*🎬 action*

Fires after two CRM records are linked.

```php
add_action( 'unysonplus_crm_linked', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-relations.php:60`</small>

### `unysonplus_crm_list_deleted` {#h-unysonplus-crm-list-deleted}
*🎬 action*

Fired after a list or tag is deleted. The row is already gone — this is a copy.

```php
add_action( 'unysonplus_crm_list_deleted', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:550`</small>

### `unysonplus_crm_list_saved` {#h-unysonplus-crm-list-saved}
*🎬 action*

Fired after a list or tag is created or edited.

```php
add_action( 'unysonplus_crm_list_saved', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:527`</small>

### `unysonplus_crm_list_status_changed` {#h-unysonplus-crm-list-status-changed}
*🎬 action*

Fires when a contact's status on a list changes: contact id, list id, the old status (null = never on it) and the new one.

```php
add_action( 'unysonplus_crm_list_status_changed', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-list-membership.php:179`</small>

### `unysonplus_crm_lost_reasons` {#h-unysonplus-crm-lost-reasons}
*🧪 filter*

Filters the lost reasons offered when a deal is marked lost.

```php
add_filter( 'unysonplus_crm_lost_reasons', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-pipelines.php:299`</small>

### `unysonplus_crm_mail` {#h-unysonplus-crm-mail}
*🧪 filter*

Filters an outgoing transactional subscriber email array (to, subject, body, headers) before it is sent, given the subscriber and email kind.

```php
add_filter( 'unysonplus_crm_mail', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-mail.php:118`</small>

### `unysonplus_crm_mail_html` {#h-unysonplus-crm-mail-html}
*🧪 filter · 2 call sites*

Filters the sendable HTML for a pre-compiled email document body before delivery.

```php
add_filter( 'unysonplus_crm_mail_html', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-mail.php:284`</small>

### `unysonplus_crm_mail_placeholders` {#h-unysonplus-crm-mail-placeholders}
*🧪 filter*

Filters the placeholder-to-value map used to personalize email text for a subscriber.

```php
add_filter( 'unysonplus_crm_mail_placeholders', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-mail.php:224`</small>

### `unysonplus_crm_mail_service_sent` {#h-unysonplus-crm-mail-service-sent}
*🎬 action*

Fires after a CRM email was handed to an email service.

```php
add_action( 'unysonplus_crm_mail_service_sent', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-senders.php:275`</small>

### `unysonplus_crm_mail_services` {#h-unysonplus-crm-mail-services}
*🧪 filter*

Filters the email services: id =&gt; class name (a subclass of FW_CRM_Mail_Service).

```php
add_filter( 'unysonplus_crm_mail_services', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/services/class-fw-crm-mail-service.php:84`</small>

### `unysonplus_crm_managed_by_label` {#h-unysonplus-crm-managed-by-label}
*🧪 filter*

Filters the display name of an extension that manages CRM tags, lists or fields.

```php
add_filter( 'unysonplus_crm_managed_by_label', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/admin/class-fw-crm-app.php:369`</small>

### `unysonplus_crm_module_can_disable` {#h-unysonplus-crm-module-can-disable}
*🧪 filter*

Filters whether a module may be turned off right now (return a WP_Error to refuse, e.g. while it is busy).

```php
add_filter( 'unysonplus_crm_module_can_disable', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-modules.php:216`</small>

### `unysonplus_crm_module_groups` {#h-unysonplus-crm-module-groups}
*🧪 filter*

Filters the module groups on the Modules screen: id =&gt; label.

```php
add_filter( 'unysonplus_crm_module_groups', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-modules.php:50`</small>

### `unysonplus_crm_module_toggled` {#h-unysonplus-crm-module-toggled}
*🎬 action*

Fires after a module is turned on or off.

```php
add_action( 'unysonplus_crm_module_toggled', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-modules.php:228`</small>

### `unysonplus_crm_modules` {#h-unysonplus-crm-modules}
*🧪 filter*

Filters the CRM modules: id =&gt; &#123; label, description, icon, group, default, requires, requires_text, available, soon &#125;.

```php
add_filter( 'unysonplus_crm_modules', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-modules.php:142`</small>

### `unysonplus_crm_modules_after` {#h-unysonplus-crm-modules-after}
*🎬 action*

Fires below the module switches (the integrations registry lists connected extensions here).

```php
add_action( 'unysonplus_crm_modules_after', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/admin/class-fw-crm-admin-modules.php:101`</small>

### `unysonplus_crm_nav` {#h-unysonplus-crm-nav}
*🧪 filter*

Filters the CRM sidebar. Modules and companion extensions (Membership, for one) add their areas here: group =&gt; &#123; label, items: view =&gt; &#123; label, icon, url?, soon?, cap? &#125; &#125;. An item with `cap` shows only to people holding it.

```php
add_filter( 'unysonplus_crm_nav', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/admin/class-fw-crm-app.php:136`</small>

### `unysonplus_crm_object_url` {#h-unysonplus-crm-object-url}
*🧪 filter*

Filters the link of a custom object record in its panel ('' = plain text).

```php
add_filter( 'unysonplus_crm_object_url', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-objects.php:302`</small>

### `unysonplus_crm_pipeline_saved` {#h-unysonplus-crm-pipeline-saved}
*🎬 action*

Fires after a pipeline or its stages change.

```php
add_action( 'unysonplus_crm_pipeline_saved', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-pipelines.php:204`</small>

### `unysonplus_crm_pivot_changed` {#h-unysonplus-crm-pivot-changed}
*🎬 action · 2 call sites*

Fires when a tag (or other non-list object) is put on a contact.

```php
add_action( 'unysonplus_crm_pivot_changed', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-subscribers.php:571`</small>

### `unysonplus_crm_preferences_saved` {#h-unysonplus-crm-preferences-saved}
*🎬 action*

Fires after a subscriber saved their list preferences.

```php
add_action( 'unysonplus_crm_preferences_saved', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-endpoints.php:295`</small>

### `unysonplus_crm_preferences_url` {#h-unysonplus-crm-preferences-url}
*🧪 filter*

Filters the preference-centre URL for a subscriber (default: the home URL with the token as a query arg).

```php
add_filter( 'unysonplus_crm_preferences_url', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-endpoints.php:97`</small>

### `unysonplus_crm_preview_subscriber` {#h-unysonplus-crm-preview-subscriber}
*🧪 filter*

Filters the stand-in subscriber object a campaign preview is rendered against.

```php
add_filter( 'unysonplus_crm_preview_subscriber', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:1138`</small>

### `unysonplus_crm_product_saved` {#h-unysonplus-crm-product-saved}
*🎬 action*

Fires after a CRM product is created or changed.

```php
add_action( 'unysonplus_crm_product_saved', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-products.php:123`</small>

### `unysonplus_crm_providers` {#h-unysonplus-crm-providers}
*🧪 filter*

Filters the registered ESP provider map (keyed by slug) so add-ons can register integrations.

```php
add_filter( 'unysonplus_crm_providers', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:57`</small>

### `unysonplus_crm_record_actions` {#h-unysonplus-crm-record-actions}
*🎬 action · 4 call sites*

Buttons in a record's header (contact, company or deal), before Edit.

```php
add_action( 'unysonplus_crm_record_actions', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/admin/class-fw-crm-admin-contacts.php:822`</small>

### `unysonplus_crm_record_exists` {#h-unysonplus-crm-record-exists}
*🧪 filter*

Filters whether a record a link field points to exists (deal, case and future types).

```php
add_filter( 'unysonplus_crm_record_exists', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-fields.php:422`</small>

### `unysonplus_crm_register_objects` {#h-unysonplus-crm-register-objects}
*🎬 action*

Register custom objects here: do_action( … ) runs once, after every extension has loaded.

```php
add_action( 'unysonplus_crm_register_objects', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-objects.php:36`</small>

### `unysonplus_crm_render_view` {#h-unysonplus-crm-render-view}
*🎬 action*

Renders a CRM view added through the `unysonplus_crm_nav` filter.

```php
add_action( 'unysonplus_crm_render_view', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-admin-page.php:1149`</small>

### `unysonplus_crm_scanner_seconds` {#h-unysonplus-crm-scanner-seconds}
*🧪 filter*

Filters how many seconds after sending a click is treated as a link scanner (default 5).

```php
add_filter( 'unysonplus_crm_scanner_seconds', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-tracking.php:385`</small>

### `unysonplus_crm_score_changed` {#h-unysonplus-crm-score-changed}
*🎬 action*

Fires after a contact's score changes.

```php
add_action( 'unysonplus_crm_score_changed', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/scoring/class-fw-crm-scoring.php:337`</small>

### `unysonplus_crm_segment_deleted` {#h-unysonplus-crm-segment-deleted}
*🎬 action*

Fired after a segment is deleted.

```php
add_action( 'unysonplus_crm_segment_deleted', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:672`</small>

### `unysonplus_crm_segment_fields` {#h-unysonplus-crm-segment-fields}
*🧪 filter*

Filters the fields segment rules can use (key =&gt; &#123; label, type, group, … &#125;).

```php
add_filter( 'unysonplus_crm_segment_fields', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-segments.php:187`</small>

### `unysonplus_crm_segment_saved` {#h-unysonplus-crm-segment-saved}
*🎬 action*

Fired after a segment is created or edited.

```php
add_action( 'unysonplus_crm_segment_saved', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:651`</small>

### `unysonplus_crm_send_presets` {#h-unysonplus-crm-send-presets}
*🧪 filter*

Filters the CRM's sending-rate presets.

```php
add_filter( 'unysonplus_crm_send_presets', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-sender.php:63`</small>

### `unysonplus_crm_send_rate` {#h-unysonplus-crm-send-rate}
*🧪 filter*

Filters the effective sending rate &#123; preset, per_hour, per_second &#125;.

```php
add_filter( 'unysonplus_crm_send_rate', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-sender.php:86`</small>

### `unysonplus_crm_settings_saved` {#h-unysonplus-crm-settings-saved}
*🎬 action*

Fires after the CRM settings are saved: the keys that changed.

```php
add_action( 'unysonplus_crm_settings_saved', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-admin-page.php:990`</small>

### `unysonplus_crm_settings_sections` {#h-unysonplus-crm-settings-sections}
*🎬 action*

Extra sections on the CRM settings screen (managers), above the settings form.

```php
add_action( 'unysonplus_crm_settings_sections', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-admin-page.php:2006`</small>

### `unysonplus_crm_setup_uses` {#h-unysonplus-crm-setup-uses}
*🧪 filter*

Filters the first-run starting points: id =&gt; &#123; label, description, icon, modules[] &#125;.

```php
add_filter( 'unysonplus_crm_setup_uses', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-modules.php:307`</small>

### `unysonplus_crm_site_activity_allowed` {#h-unysonplus-crm-site-activity-allowed}
*🧪 filter*

Filters whether site activity may be recorded for this request.

```php
add_filter( 'unysonplus_crm_site_activity_allowed', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/scoring/class-fw-crm-site-activity.php:125`</small>

### `unysonplus_crm_smart_link_clicked` {#h-unysonplus-crm-smart-link-clicked}
*🎬 action*

Fires after a smart link tagged the contact who clicked it.

```php
add_action( 'unysonplus_crm_smart_link_clicked', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-smart-links.php:73`</small>

### `unysonplus_crm_subscriber_added` {#h-unysonplus-crm-subscriber-added}
*🎬 action*

Fired once, when a brand-new subscriber row is created.

```php
add_action( 'unysonplus_crm_subscriber_added', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:199`</small>

### `unysonplus_crm_subscriber_confirmed` {#h-unysonplus-crm-subscriber-confirmed}
*🎬 action*

Fired when double opt-in completes.

```php
add_action( 'unysonplus_crm_subscriber_confirmed', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:257`</small>

### `unysonplus_crm_subscriber_data` {#h-unysonplus-crm-subscriber-data}
*🧪 filter · 2 call sites*

Filters a subscriber row immediately before it is written, the shared seam for CSV import and ESP adapters.

```php
add_filter( 'unysonplus_crm_subscriber_data', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:178`</small>

### `unysonplus_crm_subscriber_deleted` {#h-unysonplus-crm-subscriber-deleted}
*🎬 action*

Fired after a hard delete. The row is already gone — this is a copy.

```php
add_action( 'unysonplus_crm_subscriber_deleted', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:393`</small>

### `unysonplus_crm_subscriber_imported` {#h-unysonplus-crm-subscriber-imported}
*🎬 action*

Fired per row during a CSV import.

```php
add_action( 'unysonplus_crm_subscriber_imported', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:456`</small>

### `unysonplus_crm_subscriber_opted_in` {#h-unysonplus-crm-subscriber-opted-in}
*🎬 action*

Fired when an existing contact who never subscribed signs up for email.

```php
add_action( 'unysonplus_crm_subscriber_opted_in', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:205`</small>

### `unysonplus_crm_subscriber_resubscribed` {#h-unysonplus-crm-subscriber-resubscribed}
*🎬 action*

Fired when a previously opted-out address comes back — distinct from _added.

```php
add_action( 'unysonplus_crm_subscriber_resubscribed', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:202`</small>

### `unysonplus_crm_subscriber_unsubscribed` {#h-unysonplus-crm-subscriber-unsubscribed}
*🎬 action*

Fired on opt-out, from any path.

```php
add_action( 'unysonplus_crm_subscriber_unsubscribed', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:330`</small>

### `unysonplus_crm_subscriber_updated` {#h-unysonplus-crm-subscriber-updated}
*🎬 action · 5 call sites*

Fired when an existing subscriber's data changed.

```php
add_action( 'unysonplus_crm_subscriber_updated', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-admin-page.php:631`</small>

### `unysonplus_crm_subscriber_view_after` {#h-unysonplus-crm-subscriber-view-after}
*🎬 action*

Fires under the contact's timeline. The Forms bridge lists the person's form entries here.

```php
add_action( 'unysonplus_crm_subscriber_view_after', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/admin/class-fw-crm-admin-contacts.php:899`</small>

### `unysonplus_crm_tag_renamed` {#h-unysonplus-crm-tag-renamed}
*🎬 action*

Fires after a tag is renamed: the tag row before, and after.

```php
add_action( 'unysonplus_crm_tag_renamed', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-tags.php:136`</small>

### `unysonplus_crm_tags_merged` {#h-unysonplus-crm-tags-merged}
*🎬 action*

Fires after one tag is merged into another (the removed tag's row, the kept tag's row).

```php
add_action( 'unysonplus_crm_tags_merged', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-tags.php:195`</small>

### `unysonplus_crm_task_completed` {#h-unysonplus-crm-task-completed}
*🎬 action*

Fires after a task is completed.

```php
add_action( 'unysonplus_crm_task_completed', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-tasks.php:242`</small>

### `unysonplus_crm_task_created` {#h-unysonplus-crm-task-created}
*🎬 action*

Fires after a task is created.

```php
add_action( 'unysonplus_crm_task_created', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-tasks.php:156`</small>

### `unysonplus_crm_task_reminders` {#h-unysonplus-crm-task-reminders}
*🧪 filter*

Filters whether the CRM emails task reminders (default true).

```php
add_filter( 'unysonplus_crm_task_reminders', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-tasks.php:449`</small>

### `unysonplus_crm_task_types` {#h-unysonplus-crm-task-types}
*🧪 filter*

Filters the task types (type =&gt; &#123; label, icon &#125;).

```php
add_filter( 'unysonplus_crm_task_types', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-tasks.php:38`</small>

### `unysonplus_crm_task_updated` {#h-unysonplus-crm-task-updated}
*🎬 action*

Fires after a task changes.

```php
add_action( 'unysonplus_crm_task_updated', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-tasks.php:192`</small>

### `unysonplus_crm_tick_seconds` {#h-unysonplus-crm-tick-seconds}
*🧪 filter*

Filters how many seconds one sending tick may spend sending (default 30).

```php
add_filter( 'unysonplus_crm_tick_seconds', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/email/class-fw-crm-sender.php:467`</small>

### `unysonplus_crm_unlinked` {#h-unysonplus-crm-unlinked}
*🎬 action*

Fires after two CRM records are unlinked.

```php
add_action( 'unysonplus_crm_unlinked', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-relations.php:93`</small>

### `unysonplus_crm_unsubscribe_url` {#h-unysonplus-crm-unsubscribe-url}
*🧪 filter*

Filters the unsubscribe link built for a subscriber from their unsubscribe token.

```php
add_filter( 'unysonplus_crm_unsubscribe_url', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-endpoints.php:74`</small>

### `unysonplus_crm_user_linked` {#h-unysonplus-crm-user-linked}
*🎬 action*

Fires after a contact is linked to a WordPress user.

```php
add_action( 'unysonplus_crm_user_linked', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-contacts.php:353`</small>

### `unysonplus_crm_user_unlinked` {#h-unysonplus-crm-user-unlinked}
*🎬 action*

Fires after a contact's WordPress user link is removed: contact id, the user id it had.

```php
add_action( 'unysonplus_crm_user_unlinked', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-contacts.php:381`</small>

### `unysonplus_crm_validate` {#h-unysonplus-crm-validate}
*🧪 filter*

Filters signup acceptance before storing; return a WP_Error to veto an address via blocklist or spam checks.

```php
add_filter( 'unysonplus_crm_validate', $callback );
```
<small>Fired in: `framework/extensions/crm/includes/class-fw-crm-service.php:112`</small>

### `unysonplus_crm_webhook_allow_local` {#h-unysonplus-crm-webhook-allow-local}
*🧪 filter*

Filters whether webhooks may be sent to local and private network addresses.

```php
add_filter( 'unysonplus_crm_webhook_allow_local', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/webhooks/class-fw-crm-webhooks.php:409`</small>

### `unysonplus_crm_webhook_delivered` {#h-unysonplus-crm-webhook-delivered}
*🎬 action*

Fires after a webhook delivery attempt.

```php
add_action( 'unysonplus_crm_webhook_delivered', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/webhooks/class-fw-crm-webhooks.php:574`</small>

### `unysonplus_crm_webhook_events` {#h-unysonplus-crm-webhook-events}
*🧪 filter*

Filters the webhook events: slug =&gt; &#123; label, group &#125;. Fire your own with do_action( 'unysonplus_crm_webhook', $slug, $data ).

```php
add_filter( 'unysonplus_crm_webhook_events', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/webhooks/class-fw-crm-webhooks.php:102`</small>

### `unysonplus_crm_webhook_log_days` {#h-unysonplus-crm-webhook-log-days}
*🧪 filter*

Filters how many days the webhook delivery log keeps finished deliveries.

```php
add_filter( 'unysonplus_crm_webhook_log_days', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/webhooks/class-fw-crm-webhooks.php:748`</small>

### `unysonplus_crm_webhook_payload` {#h-unysonplus-crm-webhook-payload}
*🧪 filter*

Filters a webhook payload before it is queued. Return null to skip this endpoint.

```php
add_filter( 'unysonplus_crm_webhook_payload', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/webhooks/class-fw-crm-webhooks.php:455`</small>

### `unysonplus_crm_webhook_request_args` {#h-unysonplus-crm-webhook-request-args}
*🧪 filter*

Filters the request a webhook delivery sends (headers, timeout).

```php
add_filter( 'unysonplus_crm_webhook_request_args', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/webhooks/class-fw-crm-webhooks.php:607`</small>

### `unysonplus_crm_woo_products` {#h-unysonplus-crm-woo-products}
*🧪 filter*

Filters whether WooCommerce products are offered on deals (default: when WooCommerce is active).

```php
add_filter( 'unysonplus_crm_woo_products', $callback );
```
<small>Fired in: `framework/extensions/crm/modules/pipeline/class-fw-crm-products.php:158`</small>

### `unysonplus_membership_access_denied` {#h-unysonplus-membership-access-denied}
*🎬 action*

Someone was turned away from a page (the Security module logs it).

```php
add_action( 'unysonplus_membership_access_denied', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-protect.php:119`</small>

### `unysonplus_membership_account_action` {#h-unysonplus-membership-account-action}
*🧪 filter*

A module's own account action (nonce already checked). Return a notice code, or redirect and exit yourself.

```php
add_filter( 'unysonplus_membership_account_action', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-accounts.php:129`</small>

### `unysonplus_membership_account_cancel_html` {#h-unysonplus-membership-account-cancel-html}
*🧪 filter*

The cancel control for one membership (the Retention module sends it through a short flow).

```php
add_filter( 'unysonplus_membership_account_cancel_html', $callback );
```
<small>Fired in: `framework/extensions/membership/shortcodes/member-account/views/view.php:115`</small>

### `unysonplus_membership_account_guest_takeover` {#h-unysonplus-membership-account-guest-takeover}
*🧪 filter*

A step for visitors that replaces the login form (the Groups module's team invitation).

```php
add_filter( 'unysonplus_membership_account_guest_takeover', $callback );
```
<small>Fired in: `framework/extensions/membership/shortcodes/member-account/views/view.php:27`</small>

### `unysonplus_membership_account_membership` {#h-unysonplus-membership-account-membership}
*🎬 action*

More for one membership (the Payments module adds "Change plan").

```php
add_action( 'unysonplus_membership_account_membership', $callback );
```
<small>Fired in: `framework/extensions/membership/shortcodes/member-account/views/view.php:120`</small>

### `unysonplus_membership_account_notices` {#h-unysonplus-membership-account-notices}
*🧪 filter*

Notices a module adds for its own account actions: code =&gt; [ success|error, message ].

```php
add_filter( 'unysonplus_membership_account_notices', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-accounts.php:77`</small>

### `unysonplus_membership_account_sections` {#h-unysonplus-membership-account-sections}
*🎬 action*

Lets modules add sections to the member's account page (Payments adds receipts).

```php
add_action( 'unysonplus_membership_account_sections', $callback );
```
<small>Fired in: `framework/extensions/membership/shortcodes/member-account/views/view.php:131`</small>

### `unysonplus_membership_account_takeover` {#h-unysonplus-membership-account-takeover}
*🧪 filter*

A step that takes over the account page (the Retention module's cancellation flow).

```php
add_filter( 'unysonplus_membership_account_takeover', $callback );
```
<small>Fired in: `framework/extensions/membership/shortcodes/member-account/views/view.php:49`</small>

### `unysonplus_membership_admin_action` {#h-unysonplus-membership-admin-action}
*🧪 filter*

Lets a module handle its own admin actions. Return an array of query args to redirect to, or null to leave the action unhandled.

```php
add_filter( 'unysonplus_membership_admin_action', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-page.php:205`</small>

### `unysonplus_membership_awaiting_approval` {#h-unysonplus-membership-awaiting-approval}
*🎬 action · 2 call sites*

```php
add_action( 'unysonplus_membership_awaiting_approval', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-verification.php:52`</small>

### `unysonplus_membership_capability` {#h-unysonplus-membership-capability}
*🧪 filter*

```php
add_filter( 'unysonplus_membership_capability', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-service.php:61`</small>

### `unysonplus_membership_changed` {#h-unysonplus-membership-changed}
*🎬 action*

```php
add_action( 'unysonplus_membership_changed', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-events.php:52`</small>

### `unysonplus_membership_checked_in` {#h-unysonplus-membership-checked-in}
*🎬 action*

A member was checked in at the door.

```php
add_action( 'unysonplus_membership_checked_in', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/cards/class-fw-membership-cards.php:195`</small>

### `unysonplus_membership_checkin_capability` {#h-unysonplus-membership-checkin-capability}
*🧪 filter*

```php
add_filter( 'unysonplus_membership_checkin_capability', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/cards/class-fw-membership-cards.php:167`</small>

### `unysonplus_membership_checkout_completed` {#h-unysonplus-membership-checkout-completed}
*🎬 action · 3 call sites*

A checkout completed (paid or free): coupons count the use here.

```php
add_action( 'unysonplus_membership_checkout_completed', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/gifts/class-fw-membership-gifts.php:207`</small>

### `unysonplus_membership_checkout_fields` {#h-unysonplus-membership-checkout-fields}
*🎬 action*

More fields in the payment form.

```php
add_action( 'unysonplus_membership_checkout_fields', $callback );
```
<small>Fired in: `framework/extensions/membership/shortcodes/membership-checkout/views/view.php:321`</small>

### `unysonplus_membership_checkout_password_optional` {#h-unysonplus-membership-checkout-password-optional}
*🧪 filter*

```php
add_filter( 'unysonplus_membership_checkout_password_optional', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-checkout.php:228`</small>

### `unysonplus_membership_checkout_price_fields` {#h-unysonplus-membership-checkout-price-fields}
*🎬 action*

Fields that change the price (the Tax module adds country / region / VAT number).

```php
add_action( 'unysonplus_membership_checkout_price_fields', $callback );
```
<small>Fired in: `framework/extensions/membership/shortcodes/membership-checkout/views/view.php:196`</small>

### `unysonplus_membership_checkout_start` {#h-unysonplus-membership-checkout-start}
*🧪 filter*

Run a different kind of checkout (the Gifts module): return its result to use it instead.

```php
add_filter( 'unysonplus_membership_checkout_start', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-payments-flow.php:100`</small>

### `unysonplus_membership_checkout_takeover` {#h-unysonplus-membership-checkout-takeover}
*🧪 filter*

Replace the checkout with another step (the Gifts module's redeem page).

```php
add_filter( 'unysonplus_membership_checkout_takeover', $callback );
```
<small>Fired in: `framework/extensions/membership/shortcodes/membership-checkout/views/view.php:35`</small>

### `unysonplus_membership_course_completed` {#h-unysonplus-membership-course-completed}
*🎬 action*

A student completed every lesson of a course.

```php
add_action( 'unysonplus_membership_course_completed', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/courses/class-fw-membership-progress.php:122`</small>

### `unysonplus_membership_course_enrolled` {#h-unysonplus-membership-course-enrolled}
*🎬 action*

A student started a course.

```php
add_action( 'unysonplus_membership_course_enrolled', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/courses/class-fw-membership-progress.php:83`</small>

### `unysonplus_membership_cron_hooks` {#h-unysonplus-membership-cron-hooks}
*🧪 filter · 2 call sites*

The modules' scheduled jobs (they schedule themselves again only while switched on).

```php
add_filter( 'unysonplus_membership_cron_hooks', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-installer.php:285`</small>

### `unysonplus_membership_default_currency` {#h-unysonplus-membership-default-currency}
*🧪 filter*

```php
add_filter( 'unysonplus_membership_default_currency', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-plans.php:203`</small>

### `unysonplus_membership_denied_html` {#h-unysonplus-membership-denied-html}
*🧪 filter*

Filters the HTML shown in place of protected content.

```php
add_filter( 'unysonplus_membership_denied_html', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-denied.php:84`</small>

### `unysonplus_membership_email` {#h-unysonplus-membership-email}
*🧪 filter*

Filters a member email just before it is sent. Return false to stop it.

```php
add_filter( 'unysonplus_membership_email', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-emails.php:186`</small>

### `unysonplus_membership_email_catalogue` {#h-unysonplus-membership-email-catalogue}
*🧪 filter*

Filters the member emails: modules add theirs (key =&gt; &#123; label, to, when, subject, body &#125;).

```php
add_filter( 'unysonplus_membership_email_catalogue', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-emails.php:31`</small>

### `unysonplus_membership_email_vars` {#h-unysonplus-membership-email-vars}
*🧪 filter*

More placeholder values for an email (&#123;update_card_url&#125; from the Retention module…).

```php
add_filter( 'unysonplus_membership_email_vars', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-emails.php:161`</small>

### `unysonplus_membership_export_columns` {#h-unysonplus-membership-export-columns}
*🧪 filter*

```php
add_filter( 'unysonplus_membership_export_columns', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-export.php:82`</small>

### `unysonplus_membership_export_row` {#h-unysonplus-membership-export-row}
*🧪 filter*

Change or add export columns (add the same keys to unysonplus_membership_export_columns).

```php
add_filter( 'unysonplus_membership_export_row', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-export.php:72`</small>

### `unysonplus_membership_file_downloaded` {#h-unysonplus-membership-file-downloaded}
*🎬 action*

Fires after a protected file is served.

```php
add_action( 'unysonplus_membership_file_downloaded', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/files/class-fw-membership-files.php:297`</small>

### `unysonplus_membership_file_send` {#h-unysonplus-membership-file-send}
*🧪 filter*

Let the web server send the file (X-Sendfile / X-Accel-Redirect): return true after setting the header.

```php
add_filter( 'unysonplus_membership_file_send', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/files/class-fw-membership-files.php:311`</small>

### `unysonplus_membership_form_style` {#h-unysonplus-membership-form-style}
*🧪 filter*

The Form Styles preset the login form wears, so it matches the site's other forms ('default' = the site's default form style, a `formp-*` class = that one, '' = Membership's own look). Needs Forms.

```php
add_filter( 'unysonplus_membership_form_style', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-accounts.php:274`</small>

### `unysonplus_membership_gateways` {#h-unysonplus-membership-gateways}
*🧪 filter*

Register payment gateways: append FW_Membership_Gateway instances.

```php
add_filter( 'unysonplus_membership_gateways', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-gateways.php:228`</small>

### `unysonplus_membership_item_unlocked` {#h-unysonplus-membership-item-unlocked}
*🧪 filter · 2 call sites*

True when the person owns this one item (Pay per item), whatever the rules say.

```php
add_filter( 'unysonplus_membership_item_unlocked', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-access.php:320`</small>

### `unysonplus_membership_jobs` {#h-unysonplus-membership-jobs}
*🧪 filter*

Filters the jobs on the Scheduled jobs card: hook =&gt; array( label, seconds between runs ). A module that schedules its own job adds it here (and to `unysonplus_membership_cron_hooks`, so its last run is recorded).

```php
add_filter( 'unysonplus_membership_jobs', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-health.php:35`</small>

### `unysonplus_membership_lesson_completed` {#h-unysonplus-membership-lesson-completed}
*🎬 action*

```php
add_action( 'unysonplus_membership_lesson_completed', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/courses/class-fw-membership-progress.php:117`</small>

### `unysonplus_membership_login_form_after` {#h-unysonplus-membership-login-form-after}
*🧪 filter*

More ways to log in under the form (a login link by email, a passkey).

```php
add_filter( 'unysonplus_membership_login_form_after', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-accounts.php:266`</small>

### `unysonplus_membership_login_method` {#h-unysonplus-membership-login-method}
*🧪 filter*

```php
add_filter( 'unysonplus_membership_login_method', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/security/class-fw-membership-log.php:114`</small>

### `unysonplus_membership_main_denied` {#h-unysonplus-membership-main-denied}
*🧪 filter*

The verdict for the page being viewed (decided once per request). The metered paywall returns null here to let a free read through.

```php
add_filter( 'unysonplus_membership_main_denied', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-protect.php:195`</small>

### `unysonplus_membership_member_panels` {#h-unysonplus-membership-member-panels}
*🎬 action*

More panels on a member's page, main column (the Security module's log).

```php
add_action( 'unysonplus_membership_member_panels', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-members.php:375`</small>

### `unysonplus_membership_member_side_panels` {#h-unysonplus-membership-member-side-panels}
*🎬 action*

More panels on a member's page, side column (passkeys, sessions).

```php
add_action( 'unysonplus_membership_member_side_panels', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-members.php:383`</small>

### `unysonplus_membership_modules` {#h-unysonplus-membership-modules}
*🧪 filter*

Filters the module registry, for add-on modules (see the docblock above).

```php
add_filter( 'unysonplus_membership_modules', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-modules.php:76`</small>

### `unysonplus_membership_nav` {#h-unysonplus-membership-nav}
*🧪 filter*

Filters the Membership sidebar. Modules add their areas here: group =&gt; &#123; label, items: view =&gt; &#123; label, icon, soon?, url? &#125; &#125;. A view added here renders on the `unysonplus_membership_render_view` action.

```php
add_filter( 'unysonplus_membership_nav', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-app.php:122`</small>

### `unysonplus_membership_new_install_shared` {#h-unysonplus-membership-new-install-shared}
*🧪 filter*

Whether a new install starts on the shared Payments system.

```php
add_filter( 'unysonplus_membership_new_install_shared', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-gateways.php:300`</small>

### `unysonplus_membership_payment_paid` {#h-unysonplus-membership-payment-paid}
*🎬 action · 4 call sites*

A payment with no membership was paid (the Gifts module makes the gift).

```php
add_action( 'unysonplus_membership_payment_paid', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-payments-flow.php:230`</small>

### `unysonplus_membership_payment_paid_other` {#h-unysonplus-membership-payment-paid-other}
*🎬 action*

A payment with no membership was paid (the Gifts module makes the gift).

```php
add_action( 'unysonplus_membership_payment_paid_other', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-payments-flow.php:229`</small>

### `unysonplus_membership_payment_refunded` {#h-unysonplus-membership-payment-refunded}
*🎬 action*

```php
add_action( 'unysonplus_membership_payment_refunded', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-payments-flow.php:466`</small>

### `unysonplus_membership_payment_settings_panels` {#h-unysonplus-membership-payment-settings-panels}
*🎬 action*

More payment settings panels (the Tax module adds its own).

```php
add_action( 'unysonplus_membership_payment_settings_panels', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/admin/class-fw-membership-admin-payments.php:239`</small>

### `unysonplus_membership_plan_main_panels` {#h-unysonplus-membership-plan-main-panels}
*🎬 action*

More panels in the plan's main column (Payments: Checkout extras).

```php
add_action( 'unysonplus_membership_plan_main_panels', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-plans.php:300`</small>

### `unysonplus_membership_plan_option_fields` {#h-unysonplus-membership-plan-option-fields}
*🎬 action*

More plan options (Groups: team seats).

```php
add_action( 'unysonplus_membership_plan_option_fields', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-plans.php:351`</small>

### `unysonplus_membership_plan_settings` {#h-unysonplus-membership-plan-settings}
*🧪 filter · 2 call sites*

Plan settings a module adds (Groups: team_seats), read from the posted form.

```php
add_filter( 'unysonplus_membership_plan_settings', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-plans.php:47`</small>

### `unysonplus_membership_profile_saved` {#h-unysonplus-membership-profile-saved}
*🎬 action*

Fires after a member's profile fields were saved.

```php
add_action( 'unysonplus_membership_profile_saved', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-profile.php:144`</small>

### `unysonplus_membership_prompt_args` {#h-unysonplus-membership-prompt-args}
*🧪 filter*

Prompt text for this denial (Drip says when it opens; Pay per item offers the item).

```php
add_filter( 'unysonplus_membership_prompt_args', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-denied.php:80`</small>

### `unysonplus_membership_quiz_taken` {#h-unysonplus-membership-quiz-taken}
*🎬 action*

A quiz was taken.

```php
add_action( 'unysonplus_membership_quiz_taken', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/courses/class-fw-membership-quizzes.php:174`</small>

### `unysonplus_membership_quote` {#h-unysonplus-membership-quote}
*🧪 filter*

Adjust a quote: discounts, tax. Add messages to `errors` to refuse it.

```php
add_filter( 'unysonplus_membership_quote', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-payments-flow.php:75`</small>

### `unysonplus_membership_registered` {#h-unysonplus-membership-registered}
*🎬 action*

Fires after Membership created an account from a sign-up form.

```php
add_action( 'unysonplus_membership_registered', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/forms/class-fw-membership-forms-action-register.php:165`</small>

### `unysonplus_membership_render_view` {#h-unysonplus-membership-render-view}
*🎬 action*

Renders a Membership view added through the `unysonplus_membership_nav` filter.

```php
add_action( 'unysonplus_membership_render_view', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-page.php:351`</small>

### `unysonplus_membership_renewal_grace_days` {#h-unysonplus-membership-renewal-grace-days}
*🧪 filter*

```php
add_filter( 'unysonplus_membership_renewal_grace_days', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-payments-flow.php:31`</small>

### `unysonplus_membership_renewal_upcoming` {#h-unysonplus-membership-renewal-upcoming}
*🎬 action · 2 call sites*

A renewal is coming: &#123; date (unix), amount, currency, card_exp_month, card_exp_year, card_last4 &#125;.

```php
add_action( 'unysonplus_membership_renewal_upcoming', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-gateway-bridge.php:580`</small>

### `unysonplus_membership_rule_opens_at` {#h-unysonplus-membership-rule-opens-at}
*🧪 filter*

When the rule opens for this person (local unix time; 0 = now). The Drip module answers it; until then the rule counts as not passed.

```php
add_filter( 'unysonplus_membership_rule_opens_at', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-access.php:289`</small>

### `unysonplus_membership_rule_option_fields` {#h-unysonplus-membership-rule-option-fields}
*🎬 action*

More rule options (Drip: opens after N days or on a date; Metered paywall: free reads).

```php
add_action( 'unysonplus_membership_rule_option_fields', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-rules.php:478`</small>

### `unysonplus_membership_rule_passes` {#h-unysonplus-membership-rule-passes}
*🧪 filter*

Lets a module (the CRM connection, courses) pass a rule on its own conditions.

```php
add_filter( 'unysonplus_membership_rule_passes', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/class-fw-membership-access.php:269`</small>

### `unysonplus_membership_rule_who_extra` {#h-unysonplus-membership-rule-who-extra}
*🧪 filter*

Conditions a module adds to "Who can see it" (read from the posted form).

```php
add_filter( 'unysonplus_membership_rule_who_extra', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-rules.php:56`</small>

### `unysonplus_membership_rule_who_fields` {#h-unysonplus-membership-rule-who-fields}
*🎬 action*

More "Who can see it" choices (the CRM connection adds tags, lists and segments).

```php
add_action( 'unysonplus_membership_rule_who_fields', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-rules.php:456`</small>

### `unysonplus_membership_save_payment_settings` {#h-unysonplus-membership-save-payment-settings}
*🧪 filter*

Settings a module keeps in this option (the Tax module stores `tax`).

```php
add_filter( 'unysonplus_membership_save_payment_settings', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/class-fw-membership-gateways.php:340`</small>

### `unysonplus_membership_save_settings` {#h-unysonplus-membership-save-settings}
*🎬 action*

A module saves its own panel of Membership → Settings.

```php
add_action( 'unysonplus_membership_save_settings', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-settings.php:51`</small>

### `unysonplus_membership_settings_panels` {#h-unysonplus-membership-settings-panels}
*🎬 action*

More panels in Membership → Settings (saved on unysonplus_membership_save_settings).

```php
add_action( 'unysonplus_membership_settings_panels', $callback );
```
<small>Fired in: `framework/extensions/membership/includes/admin/class-fw-membership-admin-settings.php:339`</small>

### `unysonplus_membership_stripe_session` {#h-unysonplus-membership-stripe-session}
*🧪 filter*

Filters the Stripe Checkout session parameters (add tax, allow promotion codes…).

```php
add_filter( 'unysonplus_membership_stripe_session', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/payments/gateways/class-fw-membership-gateway-stripe.php:192`</small>

### `unysonplus_membership_vat_check` {#h-unysonplus-membership-vat-check}
*🧪 filter*

Short-circuit the VIES check (tests, or another validation service): return true / false / null.

```php
add_filter( 'unysonplus_membership_vat_check', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/tax/class-fw-membership-tax.php:96`</small>

### `unysonplus_membership_webhook_allow_local` {#h-unysonplus-membership-webhook-allow-local}
*🧪 filter*

Local addresses are refused (wp_safe_remote_post) so a webhook cannot be aimed at the server's own network. Return true to allow them, e.g. for a receiver on a test site.

```php
add_filter( 'unysonplus_membership_webhook_allow_local', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/webhooks/class-fw-membership-webhooks.php:378`</small>

### `unysonplus_membership_webhook_data` {#h-unysonplus-membership-webhook-data}
*🧪 filter*

Change or add to the data a webhook sends for an event.

```php
add_filter( 'unysonplus_membership_webhook_data', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/webhooks/class-fw-membership-webhooks.php:214`</small>

### `unysonplus_membership_webhook_events` {#h-unysonplus-membership-webhook-events}
*🧪 filter*

Add events a custom module sends with FW_Membership_Webhooks::emit().

```php
add_filter( 'unysonplus_membership_webhook_events', $callback );
```
<small>Fired in: `framework/extensions/membership/modules/webhooks/class-fw-membership-webhooks.php:100`</small>

### `unysonplus_payments_admin_settings_top` {#h-unysonplus-payments-admin-settings-top}
*🎬 action*

Panels above the provider settings (who uses this system).

```php
add_action( 'unysonplus_payments_admin_settings_top', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/admin/class-fw-payments-admin.php:418`</small>

### `unysonplus_payments_admin_side` {#h-unysonplus-payments-admin-side}
*🎬 action*

Add a panel beside a payment (documents, notes).

```php
add_action( 'unysonplus_payments_admin_side', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/admin/class-fw-payments-admin.php:326`</small>

### `unysonplus_payments_capability` {#h-unysonplus-payments-capability}
*🧪 filter*

Who may see payments and refund them.

```php
add_filter( 'unysonplus_payments_capability', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/admin/class-fw-payments-admin.php:24`</small>

### `unysonplus_payments_changed` {#h-unysonplus-payments-changed}
*🎬 action · 2 call sites*

```php
add_action( 'unysonplus_payments_changed', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments.php:306`</small>

### `unysonplus_payments_coupon_check` {#h-unysonplus-payments-coupon-check}
*🧪 filter*

Filters whether a coupon can be used: return a WP_Error to refuse it.

```php
add_filter( 'unysonplus_payments_coupon_check', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-coupons.php:270`</small>

### `unysonplus_payments_created` {#h-unysonplus-payments-created}
*🎬 action · 2 call sites*

```php
add_action( 'unysonplus_payments_created', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-subscriptions.php:156`</small>

### `unysonplus_payments_gateways` {#h-unysonplus-payments-gateways}
*🧪 filter*

Register payment providers: append FW_Payments_Gateway instances.

```php
add_filter( 'unysonplus_payments_gateways', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-gateways.php:37`</small>

### `unysonplus_payments_invoice_for` {#h-unysonplus-payments-invoice-for}
*🧪 filter*

Filters whether Payments makes the invoice for a charge.

```php
add_filter( 'unysonplus_payments_invoice_for', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-invoices.php:305`</small>

### `unysonplus_payments_invoice_issued` {#h-unysonplus-payments-invoice-issued}
*🎬 action*

Fires when an invoice or a credit note is issued.

```php
add_action( 'unysonplus_payments_invoice_issued', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-invoices.php:226`</small>

### `unysonplus_payments_mercadopago_preference` {#h-unysonplus-payments-mercadopago-preference}
*🧪 filter*

Filters the Mercado Pago preference for a charge.

```php
add_filter( 'unysonplus_payments_mercadopago_preference', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-mercadopago.php:131`</small>

### `unysonplus_payments_methods` {#h-unysonplus-payments-methods}
*🧪 filter*

Filters the methods offered for an order (reorder, hide, rename).

```php
add_filter( 'unysonplus_payments_methods', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-gateways.php:93`</small>

### `unysonplus_payments_mollie_payment` {#h-unysonplus-payments-mollie-payment}
*🧪 filter*

Filters the Mollie payment for a charge.

```php
add_filter( 'unysonplus_payments_mollie_payment', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-mollie.php:178`</small>

### `unysonplus_payments_paymongo_api_version` {#h-unysonplus-payments-paymongo-api-version}
*🧪 filter*

The API version used for Checkout Sessions (v1 makes the payment intent at once; v2 when the payer pays).

```php
add_filter( 'unysonplus_payments_paymongo_api_version', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-paymongo.php:198`</small>

### `unysonplus_payments_paymongo_session` {#h-unysonplus-payments-paymongo-session}
*🧪 filter*

Filters the PayMongo Checkout Session for a charge.

```php
add_filter( 'unysonplus_payments_paymongo_session', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-paymongo.php:196`</small>

### `unysonplus_payments_paystack_transaction` {#h-unysonplus-payments-paystack-transaction}
*🧪 filter*

Filters the Paystack transaction for a charge.

```php
add_filter( 'unysonplus_payments_paystack_transaction', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-paystack.php:158`</small>

### `unysonplus_payments_razorpay_currencies` {#h-unysonplus-payments-razorpay-currencies}
*🧪 filter*

The currencies Razorpay is offered for (an account with international payments takes more).

```php
add_filter( 'unysonplus_payments_razorpay_currencies', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-razorpay.php:61`</small>

### `unysonplus_payments_razorpay_link` {#h-unysonplus-payments-razorpay-link}
*🧪 filter*

Filters the Razorpay payment link for a charge.

```php
add_filter( 'unysonplus_payments_razorpay_link', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-razorpay.php:131`</small>

### `unysonplus_payments_refunded` {#h-unysonplus-payments-refunded}
*🎬 action*

```php
add_action( 'unysonplus_payments_refunded', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments.php:305`</small>

### `unysonplus_payments_sources` {#h-unysonplus-payments-sources}
*🧪 filter*

Names for the extensions that take payments: slug =&gt; label.

```php
add_filter( 'unysonplus_payments_sources', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/admin/class-fw-payments-admin.php:65`</small>

### `unysonplus_payments_stripe_session` {#h-unysonplus-payments-stripe-session}
*🧪 filter*

Filters the Stripe Checkout session for a charge (limit payment method types, add a locale…).

```php
add_filter( 'unysonplus_payments_stripe_session', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-stripe.php:192`</small>

### `unysonplus_payments_stripe_subscription_session` {#h-unysonplus-payments-stripe-subscription-session}
*🧪 filter*

Filters the Stripe Checkout session for a subscription.

```php
add_filter( 'unysonplus_payments_stripe_subscription_session', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-stripe.php:590`</small>

### `unysonplus_payments_subscription_changed` {#h-unysonplus-payments-subscription-changed}
*🎬 action*

```php
add_action( 'unysonplus_payments_subscription_changed', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-subscriptions.php:447`</small>

### `unysonplus_payments_subscription_extra_charge` {#h-unysonplus-payments-subscription-extra-charge}
*🎬 action*

```php
add_action( 'unysonplus_payments_subscription_extra_charge', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-subscriptions.php:310`</small>

### `unysonplus_payments_subscription_renewal_failed` {#h-unysonplus-payments-subscription-renewal-failed}
*🎬 action*

```php
add_action( 'unysonplus_payments_subscription_renewal_failed', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-subscriptions.php:290`</small>

### `unysonplus_payments_subscription_renewed` {#h-unysonplus-payments-subscription-renewed}
*🎬 action*

```php
add_action( 'unysonplus_payments_subscription_renewed', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-subscriptions.php:267`</small>

### `unysonplus_payments_subscription_upcoming` {#h-unysonplus-payments-subscription-upcoming}
*🎬 action*

```php
add_action( 'unysonplus_payments_subscription_upcoming', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-subscriptions.php:359`</small>

### `unysonplus_payments_tax_rate` {#h-unysonplus-payments-tax-rate}
*🧪 filter*

Filters the tax rate for a country (a reduced rate for a kind of product, an exemption).

```php
add_filter( 'unysonplus_payments_tax_rate', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-tax.php:101`</small>

### `unysonplus_payments_users` {#h-unysonplus-payments-users}
*🧪 filter*

Filters the list of extensions that take payments and the system each uses.

```php
add_filter( 'unysonplus_payments_users', $callback );
```
<small>Fired in: `framework/extensions/payments/includes/class-fw-payments-migrate.php:71`</small>

### `unysonplus_payments_xendit_channels` {#h-unysonplus-payments-xendit-channels}
*🧪 filter*

Filters the Xendit methods offered by name and their channel codes (a code changed, a new channel). currency =&gt; method id =&gt; &#123; label, description, channels[] &#125;.

```php
add_filter( 'unysonplus_payments_xendit_channels', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-xendit.php:90`</small>

### `unysonplus_payments_xendit_invoice` {#h-unysonplus-payments-xendit-invoice}
*🧪 filter*

Filters the Xendit invoice for a charge.

```php
add_filter( 'unysonplus_payments_xendit_invoice', $callback );
```
<small>Fired in: `framework/extensions/payments/gateways/class-fw-payments-gateway-xendit.php:234`</small>

### `unysonplus_shop_after_single` {#h-unysonplus-shop-after-single}
*🎬 action*

Fires after everything on the product page.

```php
add_action( 'unysonplus_shop_after_single', $callback );
```
<small>Fired in: `framework/extensions/shop/views/single.php:48`</small>

### `unysonplus_shop_before_single` {#h-unysonplus-shop-before-single}
*🎬 action*

Fires before the product page's main block.

```php
add_action( 'unysonplus_shop_before_single', $callback );
```
<small>Fired in: `framework/extensions/shop/views/single.php:35`</small>

### `unysonplus_shop_capability` {#h-unysonplus-shop-capability}
*🧪 filter*

Who may run the shop.

```php
add_filter( 'unysonplus_shop_capability', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/admin/class-fw-shop-admin.php:32`</small>

### `unysonplus_shop_card` {#h-unysonplus-shop-card}
*🧪 filter*

Filters a product card's HTML.

```php
add_filter( 'unysonplus_shop_card', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-render.php:179`</small>

### `unysonplus_shop_cart` {#h-unysonplus-shop-cart}
*🧪 filter*

Filters the cart as it is read.

```php
add_filter( 'unysonplus_shop_cart', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-cart.php:350`</small>

### `unysonplus_shop_catalog_button` {#h-unysonplus-shop-catalog-button}
*🧪 filter*

Filters the catalog-mode button of a product.

```php
add_filter( 'unysonplus_shop_catalog_button', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-catalog-mode.php:81`</small>

### `unysonplus_shop_countries` {#h-unysonplus-shop-countries}
*🧪 filter*

Filters the list of countries (rename one, add a territory).

```php
add_filter( 'unysonplus_shop_countries', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-shipping.php:232`</small>

### `unysonplus_shop_customer_role` {#h-unysonplus-shop-customer-role}
*🧪 filter*

The role of an account made at checkout.

```php
add_filter( 'unysonplus_shop_customer_role', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-checkout.php:295`</small>

### `unysonplus_shop_downloaded` {#h-unysonplus-shop-downloaded}
*🎬 action*

Fires when a customer downloads a file.

```php
add_action( 'unysonplus_shop_downloaded', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-files.php:207`</small>

### `unysonplus_shop_email` {#h-unysonplus-shop-email}
*🧪 filter*

Change an order email, or return false to stop it.

```php
add_filter( 'unysonplus_shop_email', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-emails.php:178`</small>

### `unysonplus_shop_enquiry` {#h-unysonplus-shop-enquiry}
*🎬 action*

Fires after a visitor asked about a product.

```php
add_action( 'unysonplus_shop_enquiry', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-catalog-mode.php:145`</small>

### `unysonplus_shop_enquiry_mail` {#h-unysonplus-shop-enquiry-mail}
*🧪 filter*

Filters the email the owner gets for an enquiry (&#123; to, subject, body, headers &#125;); false sends nothing.

```php
add_filter( 'unysonplus_shop_enquiry_mail', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-catalog-mode.php:248`</small>

### `unysonplus_shop_enquiry_to_crm` {#h-unysonplus-shop-enquiry-to-crm}
*🧪 filter*

Whether shop enquiries go to the CRM.

```php
add_filter( 'unysonplus_shop_enquiry_to_crm', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-catalog-mode.php:261`</small>

### `unysonplus_shop_imported` {#h-unysonplus-shop-imported}
*🎬 action*

Fires after an import (not after a dry run).

```php
add_action( 'unysonplus_shop_imported', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-import-export.php:419`</small>

### `unysonplus_shop_low_stock` {#h-unysonplus-shop-low-stock}
*🎬 action*

Fires once when a variant's stock falls to its "running low" level.

```php
add_action( 'unysonplus_shop_low_stock', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-stock.php:146`</small>

### `unysonplus_shop_low_stock_mail` {#h-unysonplus-shop-low-stock-mail}
*🧪 filter*

Filters the low-stock email (&#123; to, subject, body &#125;); false sends nothing.

```php
add_filter( 'unysonplus_shop_low_stock_mail', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-stock.php:158`</small>

### `unysonplus_shop_order_created` {#h-unysonplus-shop-order-created}
*🎬 action*

Fires when an order is created (before it is paid).

```php
add_action( 'unysonplus_shop_order_created', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-orders.php:124`</small>

### `unysonplus_shop_order_refund` {#h-unysonplus-shop-order-refund}
*🎬 action*

Fires after money was given back on an order.

```php
add_action( 'unysonplus_shop_order_refund', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-checkout.php:458`</small>

### `unysonplus_shop_order_status` {#h-unysonplus-shop-order-status}
*🎬 action*

Fires after any status change.

```php
add_action( 'unysonplus_shop_order_status', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-orders.php:366`</small>

### `unysonplus_shop_price_html` {#h-unysonplus-shop-price-html}
*🧪 filter*

Filters a price's HTML.

```php
add_filter( 'unysonplus_shop_price_html', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-render.php:121`</small>

### `unysonplus_shop_product` {#h-unysonplus-shop-product}
*🧪 filter*

Filters a product as it is read.

```php
add_filter( 'unysonplus_shop_product', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-products.php:256`</small>

### `unysonplus_shop_product_action` {#h-unysonplus-shop-product-action}
*🧪 filter*

Replace the product page's button (the cart does, when the shop sells). Return HTML to use it.

```php
add_filter( 'unysonplus_shop_product_action', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-render.php:395`</small>

### `unysonplus_shop_product_saved` {#h-unysonplus-shop-product-saved}
*🎬 action*

Fires after a product was saved through the shop (the editor, an import, code).

```php
add_action( 'unysonplus_shop_product_saved', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-products.php:468`</small>

### `unysonplus_shop_products_query` {#h-unysonplus-shop-products-query}
*🧪 filter*

Filters the query for a list of products.

```php
add_filter( 'unysonplus_shop_products_query', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-products.php:347`</small>

### `unysonplus_shop_selling` {#h-unysonplus-shop-selling}
*🧪 filter*

Whether the shop sells (a cart and a checkout), or only shows its products.

```php
add_filter( 'unysonplus_shop_selling', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-settings.php:187`</small>

### `unysonplus_shop_setting` {#h-unysonplus-shop-setting}
*🧪 filter*

Filters one shop setting as it is read.

```php
add_filter( 'unysonplus_shop_setting', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-settings.php:95`</small>

### `unysonplus_shop_shipping_methods` {#h-unysonplus-shop-shipping-methods}
*🧪 filter*

Filters the delivery methods for an address (add a carrier's live rates).

```php
add_filter( 'unysonplus_shop_shipping_methods', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-shipping.php:197`</small>

### `unysonplus_shop_shows_price` {#h-unysonplus-shop-shows-price}
*🧪 filter*

Filters whether a product's price is shown to the current visitor.

```php
add_filter( 'unysonplus_shop_shows_price', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-catalog-mode.php:46`</small>

### `unysonplus_shop_single` {#h-unysonplus-shop-single}
*🧪 filter*

Filters the product page's main block.

```php
add_filter( 'unysonplus_shop_single', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-render.php:375`</small>

### `unysonplus_shop_specs` {#h-unysonplus-shop-specs}
*🧪 filter*

Filters a product's extra fields before they are shown (hide one, add your own row).

```php
add_filter( 'unysonplus_shop_specs', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-fields.php:92`</small>

### `unysonplus_shop_stock_changed` {#h-unysonplus-shop-stock-changed}
*🎬 action*

Fires after a variant's stock changed.

```php
add_action( 'unysonplus_shop_stock_changed', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-stock.php:101`</small>

### `unysonplus_shop_totals` {#h-unysonplus-shop-totals}
*🧪 filter*

Filters a cart's totals (add a fee: change `total` with it).

```php
add_filter( 'unysonplus_shop_totals', $callback );
```
<small>Fired in: `framework/extensions/shop/includes/class-fw-shop-cart.php:458`</small>

### `upw_security_not_found_url` {#h-upw-security-not-found-url}
*🧪 filter*

Filters the front-end URL a blocked wp-admin request is sent to for a themed 404.

```php
add_filter( 'upw_security_not_found_url', $callback );
```
<small>Fired in: `framework/extensions/security/lib/class-fw-security-login-url.php:163`</small>

### `upwc_bis_max_subscribers` {#h-upwc-bis-max-subscribers}
*🧪 filter*

Cap the sign-ups one product will hold, so a script cannot grow a single meta row without bound.

```php
add_filter( 'upwc_bis_max_subscribers', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/back-in-stock.php:84`</small>

### `upwc_bis_notification` {#h-upwc-bis-notification}
*🧪 filter*

Filter the restock notification before it is sent.

```php
add_filter( 'upwc_bis_notification', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/back-in-stock.php:232`</small>

### `upwc_mini_cart_empty` {#h-upwc-mini-cart-empty}
*🎬 action*

Fires inside the empty mini-cart render before default markup, letting a theme output its own empty-cart block.

```php
add_action( 'upwc_mini_cart_empty', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/mini-cart-render.php:238`</small>

### `upwc_mini_cart_empty_html` {#h-upwc-mini-cart-empty-html}
*🧪 filter*

Filters the rendered empty mini-cart HTML before it is returned.

```php
add_filter( 'upwc_mini_cart_empty_html', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/mini-cart-render.php:269`</small>

### `upwc_swatch_color_meta_keys` {#h-upwc-swatch-color-meta-keys}
*🧪 filter*

```php
add_filter( 'upwc_swatch_color_meta_keys', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/swatches.php:81`</small>

### `upwc_swatch_image_meta_keys` {#h-upwc-swatch-image-meta-keys}
*🧪 filter*

```php
add_filter( 'upwc_swatch_image_meta_keys', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/swatches.php:93`</small>

### `upwc_swatches_max_options` {#h-upwc-swatches-max-options}
*🧪 filter*

```php
add_filter( 'upwc_swatches_max_options', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/swatches.php:62`</small>

### `upwc_wc_free_shipping_threshold` {#h-upwc-wc-free-shipping-threshold}
*🧪 filter*

Filters the detected free-shipping minimum-amount threshold used by the WooCommerce integration.

```php
add_filter( 'upwc_wc_free_shipping_threshold', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/helpers.php:213`</small>

### `upwc_wishlist_max_items` {#h-upwc-wishlist-max-items}
*🧪 filter*

Maximum products one wishlist can hold.

```php
add_filter( 'upwc_wishlist_max_items', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/wishlist.php:69`</small>

### `upwc_wishlist_saved` {#h-upwc-wishlist-saved}
*🎬 action*

Fires after the wishlist changes (add, remove or merge).

```php
add_action( 'upwc_wishlist_saved', $callback );
```
<small>Fired in: `framework/extensions/woocommerce/includes/wishlist.php:129`</small>

← Back to [Hooks overview](./index.md)
