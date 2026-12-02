---
sidebar_position: 3
title: "Free WordPress Custom Post Type Plugin"
sidebar_label: "Post Types & Taxonomies"
description: "Free WordPress custom post types and taxonomies plugin — register CPTs and custom taxonomies from the admin with no code. A free alternative to Custom Post Type UI (CPT UI) and Pods."
---

# Post Types &amp; Taxonomies

<div class="ext-hero">
  <span class="ext-hero__badge">FREE!</span>
  <p class="ext-hero__title">Custom post types in minutes — no code.</p>
  <p class="ext-hero__sub">Register custom post types and taxonomies straight from the WordPress admin — labels, supports, rewrite rules and more, with no code and no cost.</p>
</div>

Create custom post types and taxonomies from the WordPress admin — no code required. Start from a
**blueprint** for a common content type, or build one row by row: labels, key, supported editor
features, URLs, visibility and archive behaviour.

New to the terms? A **post type** is a *kind* of content — Posts and Pages are WordPress's built-in ones, and a **custom post type** adds your own (Products, Events, Recipes…). A **taxonomy** is a way to *group* that content — the familiar **Categories** and **Tags** are taxonomies, and you can add your own (a *Cuisine* taxonomy for recipes, say). In short: post types are the *things*, taxonomies are the *labels* you sort them by.

Post types created here can also be targeted by the [Custom Fields](./custom-fields.md) extension,
displayed with the `[posts]` element, and edited with the Page Builder.

<img src="/img/post-types-page.png" alt="The Post Types & Taxonomies admin page" width="1260" />

The screen has four tabs:

| Tab | What it holds |
| --- | --- |
| **Post Types** | The two definition lists, plus a live overview of what is registered and how much content each type holds. |
| **Blueprints** | One-click packs — post type, its taxonomies, and a matching field group. |
| **Ordering** | Drag-and-drop ordering, switched on per post type — including post types a theme or plugin registers. |
| **Tools** | JSON export / import (including Custom Post Type UI imports), PHP code export, and the key-rename migration. |

:::tip[💡 Web dev tip: model content with the right type]
When content is genuinely a different *kind* of thing — Products, Events, Team Members — give it its own **custom post type** rather than forcing it into Posts or Pages. You get cleaner data, purpose-built fields, tidier URLs and templates that target exactly that content — which pays off in both maintenance and SEO.
:::

## Blueprints

The fastest way to get a working content type. Pick a blueprint and click **Install** — it creates
the post type, the taxonomies that belong with it, and (when [Custom Fields](./custom-fields.md) is
active) a matching field group, all wired together.

| Blueprint | What you get |
| --- | --- |
| **Testimonials** | Quotes with author, role, company, URL and a 1-5 rating slider; a Testimonial Category taxonomy. |
| **Team Members** | Profiles with job title, email, phone, LinkedIn, bio and an optional link to a WordPress user; a hierarchical Department taxonomy; ordered by menu order. |
| **Case Studies** | Client, project URL, year, headline result, a gallery and related case studies; Sector and Service taxonomies; Page Builder enabled. |
| **FAQ** | Manually ordered questions grouped by Topic. Non-public — designed to be pulled into a page. |
| **Services** | Hierarchical, with summary, price and an icon picker; Page Builder enabled. |
| **Events** | Start and end date-times, venue, address, booking URL and a video embed; single-select Event Type; sorted oldest first. |
| **Properties** | Price, beds, baths, floor area with units, a map location, gallery and virtual tour; single-select Property Type, hierarchical Location with nested URLs, flat Features. |
| **Job Listings** | Location, salary range, closing date, apply URL and a hiring manager; Department and Contract Type. Kept out of site search. |
| **Locations** | Address, phone, email, opening hours and a map location; hierarchical so a region can contain its sites. |
| **Recipes** | Servings, prep/cook time, repeating ingredient and step lists and a video; Cuisine, Course and Dietary taxonomies. |
| **Downloads** | A resource library — file, version, size and a gated flag; Download Category. |

:::tip
Blueprints only ever **add**. Anything whose key already exists — from another blueprint, another
plugin, or your own row — is reported and left exactly as it is, so installing one can never damage
existing content, and re-installing is safe.
:::

<img src="/img/post-types-blueprints.png" alt="The Blueprints tab — a card per ready-made content type" width="1260" />

Developers can register their own with the `fw_ext_post_types_blueprints` filter.

## Post type options

Each row's popup is split into tabs.

<img src="/img/post-types-popup-general.png" alt="A post type's options popup, showing its General tab" width="1200" />

### General

| Option | What it sets |
| --- | --- |
| **Enabled** | Whether the type is registered. Turn this off to switch a post type off *without* deleting its definition — see [Removing a post type](#removing-a-post-type). |
| **Singular / Plural labels** | The display names (e.g. "Project" / "Projects"). |
| **Key (slug)** | The post type's identifier. Max 20 characters, permanent — but see [Renaming a post type key](#renaming-a-post-type-key). |
| **Description** | Shown in the REST schema and by some plugins. |
| **Supports** | Which editor panels are enabled: title, editor, featured image, excerpt, author, comments, revisions, page attributes, native custom fields. |
| **Page Builder** | Enables the Unyson+ Page Builder on this post type. Equivalent to ticking it on the Page Builder settings page — you don't need to do both. |
| **Hierarchical** | Page-like (parent/child) vs post-like. |
| **Menu icon** | A Dashicon, an uploaded PNG/JPG, raw SVG markup, or none. |
| **Menu position** | Its position in the admin menu. |

### Visibility

**Public** is the master switch; the rest default to sensible values derived from it, and you only
change them for a non-standard combination.

| Option | What it sets |
| --- | --- |
| **Public** | Visible on the front end and queryable. |
| **Publicly queryable** | Whether front-end URLs resolve for this type. |
| **Exclude from search** | Keeps the type out of site search while it stays otherwise public. |
| **Available in menus** | Whether it appears in the Appearance → Menus editor. |
| **Admin screens / Admin menu item / Admin bar** | Which parts of the admin UI are generated. |
| **Block editor / REST** | Gutenberg and the REST API. |
| **REST base** | The endpoint name under `/wp-json/wp/v2/`. Worth setting deliberately if anything headless consumes the type (see [Headless WordPress](/headless)). |
| **Exportable** | Whether it's included in Tools → Export. |

### URLs

| Option | What it sets |
| --- | --- |
| **URL slug** | The slug used in permalinks. Lets a post type keyed `book` live at `/books/`. |
| **Use permalink prefix** | Whether the site's permalink base is prepended. |
| **Has archive** | Whether the type gets an archive page. |
| **Archive slug** | A different path for the archive than for single items — e.g. items at `/book/…`, archive at `/library/`. |

:::caution
If your permalink structure starts with a prefix such as `/blog/`, leaving **Use permalink prefix**
on puts every item of every custom type underneath it (`/blog/books/…`). Turn it off for clean
`/books/…` URLs — this is usually what you want.
:::

### Taxonomies

**Built-in taxonomies** attaches WordPress' own Categories and/or Tags to the post type, sharing the
same terms as your posts. To keep terms separate, create your own taxonomy instead.

### Archive

Optional overrides applied to this type's archive page only — **items per page**, **order by**
(title, menu order, last modified, comment count, random) and **direction**. Blank inherits the
site-wide setting.

### Labels

Optional overrides for individual admin strings — the menu item, "All items", "Add new", "Edit",
"View", "Search", the empty-state message, the archive title, and the featured-image box (so a Book
can say "Cover" and a Team Member "Headshot"). Anything left blank keeps the label generated from
the singular and plural names.

## Taxonomy options

| Tab | What it holds |
| --- | --- |
| **General** | Enabled, singular/plural labels, key (max 32), the **post types it attaches to** (required), description, hierarchical (Category-style) vs flat (Tag-style), and an optional **default term** assigned when none is chosen. |
| **Editor** | The **term selector** — default checkboxes/tag input, **single select (radio buttons)**, or hidden — plus the admin column, Quick Edit and tag-cloud toggles. |
| **Visibility & URLs** | Public, availability in menus, REST + REST base, URL slug, permalink prefix, and **nested term URLs** (`/genre/fiction/thriller/`). |
| **Labels** | The same optional per-string overrides as post types. |

:::tip
**Single select** is the right choice for anything mutually exclusive — a status, a property type, a
course. It enforces exactly one term per item, which the default checkbox box cannot.
:::

## What the screen tells you

Above the lists, an overview table shows every definition with its **status** (Registered, Disabled,
Not registered, No key), a live **content count**, and links straight to that type's list, "Add
new", and its fields.

Validation runs when you save and reports, per row, anything that will not register: a missing,
unusable, over-length or reserved key; a duplicate key; a post type and taxonomy sharing a key; a
key another plugin already owns; a taxonomy attached to no post types. It also warns about softer
problems — a URL slug that collides with an existing page, an archive enabled on a non-public type,
a non-numeric menu position.

:::note
Validation never blocks a save. Your definitions are always stored exactly as entered, so nothing is
lost while you fix the problem — the notices just explain what will not register, and why.
:::

## Removing a post type

Removing a row does **not** delete content. It stops registering the type, which makes the existing
posts invisible — no admin menu, no edit screen, and their URLs stop resolving — while the data
stays in the database.

So the screen treats removal as recoverable: it asks for confirmation, and every removal is recorded
in a **Recently removed** panel showing how much content is now orphaned, with a **Restore** button
that brings the type and its content back exactly as they were.

:::tip
To switch a post type off, untick **Enabled** on its General tab rather than deleting the row. The
definition and its content stay intact, and turning it back on is instant.
:::

## Ordering (drag and drop)

Some lists need a hand-picked order: a casino toplist where a site must be number 1, team members in
seniority, testimonials with the best one first. WordPress gives every item an order number
(`menu_order`, the same one Pages use) but no way to set it except typing numbers one by one. The
**Ordering** tab adds drag and drop.

<img src="/img/post-types-ordering.png" alt="The Ordering tab, with a switch per post type" width="1672" />

### Switch it on

1. Open **Unyson+ → Post Types → Ordering**.
2. Tick each post type that needs a manual order and click **Save ordering settings**.

Every post type with an admin screen is listed, in two groups: **Your post types** (made on this
screen) and **Other post types** — Posts, Pages and the ones a **theme or plugin registers in code**.
A review or listing type added by a theme is ordered exactly like one made here, and it does not need
to be redefined in this extension.

The first time a type is switched on, its items are numbered in their **current date order, newest
first**, so a list that was sorted by date looks the same until you drag something.

### Drag the rows

Open the type's list (for example **Reviews → All Reviews**, or use the **Reorder items →** link on
the Ordering tab). Each row has a drag handle and its position number. Drag a row by the handle and
drop it: the order **saves at once** ("Order saved." appears next to the title) and the numbers update.

<img src="/img/post-types-drag.png" alt="Dragging a row on an ordered post type's list" width="1040" />

- The list shows items in their manual order. Clicking a column heading still sorts by that column;
  dragging pauses while the list is **sorted, searched or filtered**, because a partial list has no
  single order to save. Clear them to drag again.
- On a list with several pages, dragging reorders the items **on that page** among the places they
  already hold; items on other pages do not move. Raise **Screen Options → Number of items per page**
  to move an item across what are now page boundaries.
- Drafts, private and scheduled items are ordered too, so a draft keeps its place when it is
  published. Trashed items are left out.

### Where the order is used

- **The post type's archive**, and any list that asks for one ordered post type **without choosing an
  order** of its own — `WP_Query` calls, widgets, and elements left on their default sort.
- **Any list set to the manual order**: a query or element sorted by `menu_order`, such as the
  Reviews Table's *Manual (page order)* sort.
- **Not** lists that choose another order. A list sorted by date, title, rating or a picked set of
  items keeps that order, so switching ordering on never quietly reshuffles a page that asked for
  something else. (`get_posts()` sorts by date unless told otherwise, so code using it must pass
  `'orderby' => 'menu_order', 'order' => 'ASC'` to follow the drag order.)

A post type made on this screen with an **Archive → Order by** setting keeps that setting for its
archive.

### Options and limits

| | |
| --- | --- |
| **Who can drag** | Anyone who can edit other people's items of that type (Editors and Administrators by default). The Ordering tab itself needs `manage_options`. |
| **Where it is stored** | The switches in the WP option `fw_ext_post_types_ordering`; the order itself in each item's `menu_order`. Nothing else is added to the database. |
| **Export / import** | The Tools tab's JSON export carries the list of ordered post types (`"ordering"`), and importing it switches the same types on. The item order itself stays with the content. |
| **Switching it off** | Leaves the numbers in place and stops applying them; lists go back to their usual order. Switching it on again picks up the saved order. |
| **For developers** | `FW_Post_Types_Ordering::is_ordered( $type )`; the filter `fw_ext_post_types_apply_order` (return `false` to keep a query out of the manual order); the action `fw_ext_post_types_reordered` ( `$type`, `$ids` in their new order ) after each drop. |

### Example: set a toplist's number 1

A casino site lists its reviews in a toplist and the editor wants NetBet first and DrückGlück second:

1. **Ordering** tab → tick **Reviews** → Save.
2. **Reviews → All Reviews** → drag NetBet to the top and DrückGlück under it.
3. Make sure the toplist uses the manual order (Reviews Table → sort by *Manual (page order)*, its default). The front page
   now shows them first, and the next change is another drag — no dates or numbers to edit.

## Tools

<img src="/img/post-types-tools.png" alt="The Tools tab — Export, Import, Get PHP code and Rename a post type key" width="1260" />

### Export and import

**Export** downloads every definition as JSON (plus the list of post types that use [drag-and-drop ordering](#ordering-drag-and-drop)) — useful for moving a schema to another site, keeping
it in version control, or bundling it with a theme.

**Import** accepts that file and also a **Custom Post Type UI** export, so an existing schema can be
brought across without retyping it. Both the combined CPT UI file and a single post type or taxonomy
section are understood, including labels, supports, archive slug and menu icon. Existing keys are
never overwritten; an optional Replace mode clears the current definitions first.

### Get PHP code

Generates the `register_post_type()` and `register_taxonomy()` calls equivalent to your definitions,
ready to paste into a child theme's `functions.php`, with label strings wrapped in `__()` against a
text domain you choose.

The extension is only a UI over those exact calls, so moving a definition into code changes nothing
about your existing content — it keeps working, and you can then delete the row. Use it when you want
a definition in version control, or shipped inside a distributable theme.

### Renaming a post type key

A post type key is normally permanent, because changing it orphans everything already saved under it.
This tool migrates the content with the key: it rewrites the post type of every existing item,
updates the definition, and re-points any taxonomy attached to the old key.

:::caution
This rewrites rows in the database. Back up before running it on a site with a lot of content. The
tool refuses reserved keys and keys already registered by something else, and shows how many items
will move before you run it.
:::

## How it registers

Definitions are stored in the extension's settings and registered with `register_post_type()` /
`register_taxonomy()` on the WordPress `init` hook (priority 20, post types before taxonomies). A
save that changed something schedules a `flush_rewrite_rules()` that runs on `wp_loaded` on the next
request, so permalinks work immediately without disturbing rewrite rules that other plugins register
later in `init`.

Developers can adjust the arguments before registration with the `fw_ext_post_types_args` and
`fw_ext_post_types_taxonomy_args` filters, react to schema changes with the `fw_ext_post_types_saved`
action, and tune archive queries with `fw_ext_post_types_archive_query`. Every user-created type also
gets `fw-cpt-single-{key}` / `fw-cpt-archive-{key}` body classes for styling.

See [Per-extension hooks](../hooks/extension-hooks.md) for the full list.

## Typical workflow

1. Activate **Post Types &amp; Taxonomies** from **Unyson+ → Extensions**.
2. Open the **Blueprints** tab and install the closest match — or add a **Post Type** by hand.
3. Adjust the labels, URL slug and archive behaviour on the row's tabs.
4. Optionally add a **Taxonomy** and attach it to the post type(s).
5. Save. The overview table confirms what registered and how much content each type holds, and
   [Custom Fields](./custom-fields.md) adds meta boxes to your new post types.

## With the AI Assistant

When the [AI Assistant (Beta)](../extensions/ai-assistant/index.md) extension is active, the AI can model content types:

- **`post-types-list`** — the defined post types and taxonomies, and the ready-made blueprints.
- **`post-types-save`** and **`post-types-save-taxonomy`** — create or update a post type (names, supports,
  page builder, archive, icon) or a taxonomy — through the same save as this screen, so permalinks are
  refreshed.
- **`post-types-install-blueprint`** — add a blueprint (team, events, testimonials …) without overwriting
  anything.

Every change can be undone. Try *"Add an Events post type with an Event type category, using the page builder."*
