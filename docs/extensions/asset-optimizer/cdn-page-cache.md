---
sidebar_position: 8
title: "CDN page cache — serve whole pages from Cloudflare, cleared automatically"
sidebar_label: "CDN page cache"
description: "Let Cloudflare keep whole WordPress pages and answer visitors in milliseconds, with the cache cleared automatically every time you save a page, a menu or Theme Settings. Free, no page-cache plugin needed."
keywords: [wordpress page cache, cloudflare cache html wordpress, cloudflare cache everything wordpress, automatic cache purge, time to first byte, ttfb, server response time]
---

# CDN page cache

Everything else in the Asset Optimizer shortens what the browser does with a page once it has it. This
setting shortens the wait for the page itself.

WordPress builds every page from scratch on every view. On ordinary hosting that takes one to three
seconds before the first byte leaves the server, and PageSpeed reports it as **"Reduce initial server
response time"**. A CDN in front of your site can answer from a data centre near the visitor in a few
hundredths of a second instead, if two things are true:

1. it is **allowed to keep your pages** (by default a CDN keeps images, CSS and JavaScript, never HTML), and
2. something **tells it when a page has changed**, so an edit does not sit unseen for hours.

**CDN page cache** does both. It marks the pages that are safe to keep, and it clears the CDN's copies
automatically whenever you change something visitors can see.

**It works with Cloudflare only** (the free plan is enough). The settings, the token and the rule below are all
Cloudflare's. Another CDN has no settings screen here: a developer can connect one through the
[filters](#for-developers), by pointing the clear request at that service's own purge API.

## What you need

- Your domain running through Cloudflare (the orange cloud is on for the site's DNS record).
- About ten minutes, once.

## Set it up

Do the steps in this order. The order matters: the clearing has to work **before** Cloudflare starts
keeping pages.

### 1. Create an API token that can clear the cache

Open [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens)
(**My Profile → API Tokens**), then **Create Token → Create Custom Token**.

| Field | Value |
| --- | --- |
| Token name | anything, for example `WordPress cache clear` |
| Permissions | **Zone** · **Cache Purge** · **Purge** |
| Zone Resources | **Include** · **Specific zone** · your domain |

Create it and copy the token. It is shown once. This token can do exactly one thing, clear the cache of
that one domain, which is what you want from a token that is stored on a website. Do not use the Global
API Key.

### 2. Copy the zone ID

Open [your domain in Cloudflare](https://dash.cloudflare.com/?to=/:account/:zone) (the link asks which
domain). On its **Overview** page, scroll to the **API** section at the bottom right and copy the **Zone ID**:
32 letters and digits. It is not your Cloudflare e-mail or a user name.

### 3. Switch it on in WordPress

**Unyson+ → Asset Optimizer → Caching → Cloudflare page cache**. The box lists these same steps with the links.

| Setting | What to enter |
| --- | --- |
| **Cloudflare page cache** | On |
| **Keep pages for** | 4 hours is a good start (see [below](#keep-pages-for)) |
| **Cloudflare API token** | the token from step 1 |
| **Cloudflare zone ID** | the Zone ID from step 2 |

Save. Then edit any published page and save it. Under the settings form, the **Cloudflare page cache** line should
now read *"last cleared … ago (this site)"*. If it says **FAILED**, fix the zone ID or the token before
going on.

:::tip[Keeping the token out of the database]
Both values can live in `wp-config.php` instead, and those win over the settings:

```php
define( 'FW_AO_CDN_ZONE',  'your-zone-id' );
define( 'FW_AO_CDN_TOKEN', 'your-token' );
```
:::

:::caution[If your browser fills the two fields in by itself]
Password managers sometimes put your WordPress user name and password into these fields. Check them before
saving: the zone ID is 32 letters and digits, and the token is the long value Cloudflare showed you once.
:::

### 4. Tell Cloudflare that pages may be cached

Open [Caching → Cache Rules](https://dash.cloudflare.com/?to=/:account/:zone/caching/cache-rules) for the
domain, then **Create rule**.

- **Rule name:** `Cache pages for visitors`
- **When incoming requests match:** click **Edit expression** and paste this, with your own host name:

```
(http.host eq "www.example.com"
 and http.request.method in {"GET" "HEAD"}
 and http.request.uri.query eq ""
 and not starts_with(http.request.uri.path, "/wp-admin")
 and not starts_with(http.request.uri.path, "/wp-json")
 and not starts_with(http.request.uri.path, "/wp-login")
 and not http.cookie contains "wordpress_logged_in"
 and not http.cookie contains "wp-postpass"
 and not http.cookie contains "comment_author"
 and not http.cookie contains "woocommerce_items_in_cart"
 and not http.cookie contains "wp_woocommerce_session")
```

- **Cache eligibility:** Eligible for cache
- **Edge TTL:** *Use cache-control header if present, bypass cache if not*
- **Browser TTL:** *Respect origin TTL*

Deploy the rule.

The two TTL choices are what make this safe: Cloudflare keeps a page only when WordPress said it may, and
for only as long as WordPress said. The cookie lines make sure you, while logged in, and a shopper with a
cart never get a stored page.

### 5. Check it

Open a page of your site in a private window, then reload it. In the browser's developer tools
(Network → the page itself → Headers) look for:

| Header | Meaning |
| --- | --- |
| `cf-cache-status: HIT` | Cloudflare answered. The page did not touch WordPress. |
| `cf-cache-status: MISS` / `EXPIRED` | WordPress built it this time; the next view is a HIT. |
| `cf-cache-status: DYNAMIC` | Not cached. The rule is not matching, or the page was marked private. |
| `cf-cache-status: BYPASS` | WordPress marked this page private (see the list below). |

Or from a terminal, twice: `curl -sI https://www.example.com/ | grep -i "cf-cache-status\|cache-control"`.

## Which pages are cached

A page is marked cacheable only when it is the same for every visitor. It is **never** cached when:

- the visitor is logged in;
- the visitor has a cart, a WooCommerce session, has left a comment, or has opened a password-protected page;
- the address has a query string (`?s=`, `?utm_source=`, `?add-to-cart=`, a preview link);
- it is a search result, a 404 page, a feed or a preview;
- it is the WooCommerce cart, checkout or account page;
- the path is on the optimizer's **Exclude URLs** list;
- the response sets a cookie;
- the request is not a normal page view (a form post, an AJAX or REST call).

One more case: the **first view of a page after a cache clear** is not kept. The optimizer learns a page's
stylesheets on that view and builds the better version on the next one, so the CDN is told to wait for
that one. This is why you may see one extra `MISS` after an edit.

## What clears the cache

One clear request is sent at the end of the request that made the change, when any of these happen:

| Change | Examples |
| --- | --- |
| Published content | a page or post saved, published, unpublished, trashed or deleted; a scheduled post going live |
| Page-builder content and fields | builder layouts, custom fields, featured image, SEO values, product prices (saved by someone allowed to edit the post, including an AI assistant connected to the site) |
| Site-wide parts | menus, header and footer templates, widgets, reusable blocks |
| Categories and tags | created, renamed, deleted |
| Settings | Theme Settings, extension settings, site title, front page, permalinks |
| Comments | a comment approved, unapproved or deleted |
| Code | a theme switch, a plugin or extension switched on or off, any update |
| Shop | a product's stock changing |
| The optimizer itself | **Clear cache** and **Re-scan frontend** |

Drafts do not clear anything: a draft changes nothing a visitor can see.

Several saves in a row (a bulk edit, an import) send one clear, then one more about twenty seconds later
that covers the rest.

The clear covers **this site's pages**. If Cloudflare refuses that narrower request, the whole zone is
cleared instead, which also empties the cache of other sites on the same domain (a `shop.` or `blog.`
subdomain). They refill on the next visit. The status line says which of the two happened.

## Keep pages for

How long Cloudflare may answer with its copy before asking WordPress again: 30 minutes, 1 hour, **4 hours**
(default) or 8 hours.

Because saving clears the copy at once, this only matters for things that change **without** anyone saving:
a "posted 3 hours ago" label, an events list that hides past events, a random testimonial. Pick a time you
are happy for those to lag by.

Eight hours is the limit on purpose. Forms on a page carry a security code that WordPress stops accepting
after 12 to 24 hours; a page kept longer than that would show a form that fails when sent.

Browsers never keep the page themselves: each visit asks Cloudflare, and Cloudflare answers from its copy.
So there is nothing for a visitor to hard-refresh.

## The status line

Under the settings form, next to the cache figures:

| It says | Meaning |
| --- | --- |
| *ready. Nothing has needed clearing yet.* | Set up, no change since. |
| *last cleared 2 mins ago (this site), after: content: page #12* | Working. Shows what triggered it. |
| *the last clear … FAILED: HTTP 401 …* | The token or zone ID is wrong, or the token lacks the Cache Purge permission. Visitors may see old pages until it is fixed. |
| *pages are marked cacheable, but the automatic clear is off…* | The token is missing, or the zone ID is not 32 letters and digits. Do not add the Cloudflare rule in this state. |

## Limits and things to know

- **A failed clear means stale pages** for up to the "Keep pages for" time. If you see FAILED, fix it, then
  press **Clear cache** in the optimizer to send a clear by hand.
- **Changes made outside WordPress are not seen**: a file replaced over FTP, a database edit, a deploy.
  Press **Clear cache** afterwards, or purge in Cloudflare.
- **Content that differs per visitor without a cookie** (by country, by time of day, an A/B test rendered
  in PHP) must not be cached. Put those paths in **Exclude URLs**, or use the `fw_ao_edge_cache_cacheable`
  filter.
- **Server-side counters miss cached views.** A view counter or a bot log that runs in PHP only sees the
  views WordPress builds. Visitor Insights counts visits in the browser, so its numbers are not affected;
  only its bot count is lower.
- **Other page-cache plugins:** use one or the other. Two caches in a row make "why am I seeing the old
  page" much harder to answer.
- **Membership or other login systems with their own cookie:** add the cookie's name to the Cloudflare rule
  and to the `fw_ao_edge_cache_personal_cookies` filter. The built-in WordPress login cookie is covered.
- Switching the setting off stops the marking at once; pages Cloudflare already holds expire by themselves
  within the "Keep pages for" time, or purge them in Cloudflare. Remove the Cache Rule too.

## For developers

| Hook | Use |
| --- | --- |
| `fw_ao_edge_cache_cacheable` (filter, bool) | Return `false` to keep the current page out of the CDN. |
| `fw_ao_edge_cache_personal_cookies` (filter, string[]) | Cookie-name prefixes that mean "this visitor gets their own page". |
| `fw_ao_edge_cache_post_type_matters` (filter, bool, `$type`) | Whether a change to this post type clears the cache. |
| `fw_ao_edge_cache_option_matters` (filter, bool, `$option`) | Whether a change to this option clears the cache. |
| `fw_ao_edge_cache_purge` (action, `$why`) | `do_action( 'fw_ao_edge_cache_purge', 'prices imported' )` asks for a clear at the end of the request. |
| `fw_ao_edge_cache_purge_request` (filter, `$request`, `$scope`, `$config`) | Change the outgoing request: `url` and `wp_remote_request` args. |
| `fw_ao_edge_cache_pre_purge` (filter, null, `$why`) | Return `array( 'ok' => bool, 'message' => string )` to replace the call (another CDN, a host's own purge). |

Marked pages are sent `Cache-Control: public, max-age=0, s-maxage=<seconds>` and
`CDN-Cache-Control: max-age=<seconds>`; every other front-end page gets `Cache-Control: private, no-cache, max-age=0`.
`FW_AO_Edge_Cache::skip()` takes the mark back later in the same request, up to the moment output starts.
