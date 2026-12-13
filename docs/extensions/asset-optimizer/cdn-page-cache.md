---
sidebar_position: 8
title: "Cloudflare page cache for WordPress — set it up step by step"
sidebar_label: "Cloudflare page cache"
description: "Step-by-step guide with screenshots: let Cloudflare keep whole WordPress pages and answer visitors in a fraction of a second, with the cache cleared automatically every time you save. Free plan, no page-cache plugin."
keywords: [wordpress page cache, cloudflare cache html wordpress, cloudflare cache everything wordpress, cloudflare api token cache purge, cloudflare zone id, cloudflare cache rule wordpress, automatic cache purge, time to first byte, ttfb, server response time]
---

# Cloudflare page cache

Everything else in the Asset Optimizer shortens what the browser does with a page once it has it. This
setting shortens the wait for the page itself.

WordPress builds every page from scratch on every view. On ordinary hosting that takes one to three
seconds before the first byte leaves the server, and PageSpeed reports it as **"Reduce initial server
response time"**. Cloudflare can answer from a data centre near the visitor instead, if two things are true:

1. it is **allowed to keep your pages** (by default it keeps images, CSS and JavaScript, never HTML), and
2. something **tells it when a page has changed**, so an edit does not sit unseen for hours.

**Cloudflare page cache** does both. It marks the pages that are safe to keep, and it clears Cloudflare's
copies automatically whenever you change something visitors can see.

On the site this was built for, the wait for the home page went from about **2 to 6 seconds** to about
**0.25 seconds**, and the PageSpeed-style score rose from 71 to 86 on desktop and from 34 to 53 on mobile,
with nothing else changed.

**It works with Cloudflare only** (the free plan is enough). The settings, the token and the rule below are all
Cloudflare's. Another CDN has no settings screen here: a developer can connect one through the
[filters](#for-developers), by pointing the clear request at that service's own purge API.

## What you need

- Your domain already running through Cloudflare (the orange cloud is on for the site's DNS record).
- The Asset Optimizer extension, active.
- About ten minutes, once.

## Set it up

There are five steps. **Do them in this order**: the clearing has to work before Cloudflare starts keeping
pages, or you could be left looking at old pages you cannot refresh.

| Step | Where | What you do |
| --- | --- | --- |
| [1](#step-1-create-the-api-token) | Cloudflare | Create an API token that can clear the cache |
| [2](#step-2-copy-the-zone-id) | Cloudflare | Copy your domain's Zone ID |
| [3](#step-3-switch-it-on-in-wordpress) | WordPress | Paste both, switch the cache on, check a clear works |
| [4](#step-4-add-the-cache-rule) | Cloudflare | Add one Cache Rule that allows pages to be cached |
| [5](#step-5-check-it) | Your browser | Confirm pages now come from Cloudflare |

In the screenshots the domain is shown as `yourdomain.com`, and the token and IDs are made-up examples.

### Step 1: Create the API token {#step-1-create-the-api-token}

The token is what lets WordPress tell Cloudflare "drop your copies". It is given **one** permission, so
even if it leaked it could do nothing but clear your cache.

**1.** Open [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens)
(your profile icon → **My Profile** → **API tokens**) and click **Create token**.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/token-1-list.png" alt="The API tokens page in Cloudflare with the Create token button" width="980" />

**2.** Give it a name you will recognise (for example your site's name). Under **Policies**, click
**Start from scratch** and choose **Start with a Zone policy**. Skip the ready-made rows, including
"WordPress": they grant more than is needed.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/token-2-zone-policy.png" alt="Create token: Start from scratch, then Start with a Zone policy" width="960" />

**3.** In the policy that opens, set **Include** · **Specific zone** · your domain. Not "All zones".

<img src="/img/extensions/asset-optimizer/cdn-page-cache/token-3-zone.png" alt="The Zone policy limited to one specific zone" width="956" />

**4.** In the permission list below it, open **Cache & Performance** and tick **Cache Purge: Purge**.
Nothing else. The group then shows **1/7**. Leave **Token expiration** on **No expiration**, otherwise
the automatic clearing stops on the day the token runs out, and leave the IP address filter empty.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/token-4-cache-purge.png" alt="Cache and Performance opened with Cache Purge ticked, and No expiration selected" width="896" />

**5.** Click **Continue to summary**. It should list your domain and **Cache Purge: Purge**, nothing more.
Click **Create Token**.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/token-5-summary.png" alt="The token summary: one domain, Cache Purge: Purge, no expiration" width="900" />

**6.** Copy the token now with the copy button. **Cloudflare shows it only this once.** Keep the tab open
until you have pasted it in step 3.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/token-6-created.png" alt="The token was created; copy it now because it is shown only once" width="800" />

:::caution[Not the Global API Key]
Do not use the **Global API Key** from the *API keys* page, and not your Cloudflare password. Those can
change everything in your account. A token with the single Cache Purge permission is all this needs.
:::

### Step 2: Copy the Zone ID {#step-2-copy-the-zone-id}

Open [your domain in Cloudflare](https://dash.cloudflare.com/?to=/:account/:zone) (the link asks which
domain). On its **Overview** page, scroll down: at the bottom of the right-hand column is a box named
**API**. Copy the **Zone ID** with its copy button.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/zone-id.png" alt="The API box on the domain Overview page, with Zone ID and Account ID" width="360" />

It is 32 letters and digits. Take the **Zone ID**, not the Account ID below it, and not your e-mail or a
user name.

### Step 3: Switch it on in WordPress {#step-3-switch-it-on-in-wordpress}

Go to **Unyson+ → Asset Optimizer** and open the **Caching** tab.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/wp-tabs.png" alt="The Asset Optimizer tabs, with Caching" width="560" />

In the **Cloudflare page cache** box (it lists these same steps, with the links):

| Setting | What to enter |
| --- | --- |
| **Cloudflare API token** | the token from step 1 |
| **Cloudflare zone ID** | the Zone ID from step 2 |
| **Cloudflare page cache** | switch it to **Yes** |
| **Keep pages for** | leave **4 hours** to start (see [below](#keep-pages-for)) |

<img src="/img/extensions/asset-optimizer/cdn-page-cache/wp-settings.png" alt="The Cloudflare page cache box: the set-up steps, the switch, Keep pages for, the API token and the zone ID" width="1672" />

Click **Save Changes**.

:::caution[If your browser fills the two fields in by itself]
Password managers sometimes put your WordPress user name and password into these fields. Check them before
saving: the zone ID is 32 letters and digits, and the token is the long value Cloudflare showed you once.
:::

**Now test the clear.** Open any published page, click **Update**, then come back to the Asset Optimizer
screen. There is no pop-up: the result is on the line just above the *Cache* figures, under the
**Save Changes** button.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/wp-status.png" alt="The status line: Cloudflare page cache: last cleared 2 minutes ago (this site), after: content: page #12" width="640" />

- **"last cleared … ago"** means it works. Go on to step 4.
- **"FAILED"** means the token or the zone ID is wrong. Fix it before step 4; see [The status line](#the-status-line).

At this point nothing is cached yet. WordPress is only marking pages, and Cloudflare ignores the marks
until the rule in the next step exists.

:::tip[Keeping the token out of the database]
Both values can live in `wp-config.php` instead, and those win over the settings:

```php
define( 'FW_AO_CDN_ZONE',  'your-zone-id' );
define( 'FW_AO_CDN_TOKEN', 'your-token' );
```
:::

### Step 4: Add the Cache Rule {#step-4-add-the-cache-rule}

This is the step that makes pages fast. It tells Cloudflare that pages may be kept, and for whom they must
never be.

**1.** In Cloudflare, open your domain, then **Caching → Cache Rules**
([direct link](https://dash.cloudflare.com/?to=/:account/:zone/caching/cache-rules)). Click **Create rule**
and choose **Cache Rules**.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/rule-1-create.png" alt="Caching, Cache Rules: Create rule, then Cache Rules" width="1342" />

**2.** Name it `Cache pages for visitors`. Under **If incoming requests match…** keep **Custom filter
expression**, click **Edit expression**, delete the default text in the box, and paste this with **your own
host name** on the first line (with `www.` if your site uses it):

```
(http.host eq "www.yourdomain.com"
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

Under **Then…**, choose **Eligible for cache**.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/rule-2-expression.png" alt="The rule expression pasted in, and Cache eligibility set to Eligible for cache" width="925" />

What the expression says, line by line: only this site; only normal page views; no addresses with a query
string; never the admin, the REST API or the login page; and never for someone who is logged in, has opened
a password-protected page, has commented, or has a shop cart or session.

**3.** Scroll down and set the two time settings:

- **Edge TTL:** *Use cache-control header if present, bypass cache if not*
- **Browser TTL:** *Respect origin TTL*

<img src="/img/extensions/asset-optimizer/cdn-page-cache/rule-3-ttl.png" alt="Edge TTL: use cache-control header if present, bypass cache if not. Browser TTL: respect origin TTL" width="925" />

These two choices are what make the rule safe: Cloudflare keeps a page **only** when WordPress marked it,
and only for as long as WordPress said. A page WordPress marks private is never kept, whatever the rule
matches.

**4.** Leave every other setting as it is. At the bottom, wait for **Rule validation passed** and click
**Deploy**.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/rule-4-deploy.png" alt="Rule validation passed, and the Deploy button" width="925" />

The rule is now listed as **Active**.

<img src="/img/extensions/asset-optimizer/cdn-page-cache/rule-5-active.png" alt="The Cache Rules list with the new rule active" width="1342" />

### Step 5: Check it {#step-5-check-it}

Open a page of your site in a **private window** (so you are logged out) and reload it two or three times.
In the browser's developer tools (F12 → Network → click the page itself → Headers), look for
`cf-cache-status`:

| Header | Meaning |
| --- | --- |
| `cf-cache-status: HIT` | Cloudflare answered. The page did not touch WordPress. This is the goal. |
| `cf-cache-status: MISS` / `EXPIRED` | WordPress built it this time; the next view is a HIT. |
| `cf-cache-status: BYPASS` | WordPress marked this view private (see the list below). Normal for the first view after a clear. |
| `cf-cache-status: DYNAMIC` | Not cached. The rule is not matching (check the host name on its first line), or you are logged in. |

Or from a terminal, three times in a row:

```
curl -sI https://www.yourdomain.com/ | grep -i "cf-cache-status\|cache-control"
```

A working set-up looks like this: the first view after a change is `BYPASS` or `MISS` and takes as long as
it always did; from the second or third view on it is `HIT` and arrives in a fraction of a second.

**Last check:** edit a page, save it, and reload it in the private window. Your change should be there, and
the header goes back to `MISS` once before it is a `HIT` again.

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
| The optimizer itself | **Clear all caches** and **Re-scan frontend** |

Drafts do not clear anything: a draft changes nothing a visitor can see.

Several saves in a row (a bulk edit, an import) send one clear, then one more about twenty seconds later
that covers the rest.

The clear covers **this site's pages**. If Cloudflare refuses that narrower request, the whole zone is
cleared instead, which also empties the cache of other sites on the same domain (a `shop.` or `blog.`
subdomain). They refill on the next visit. The status line says which of the two happened.

### Clearing it yourself {#clear-it-yourself}

The automatic clear follows what WordPress can see change. It cannot see files uploaded by FTP, a
database import, or a setting changed in Cloudflare. After one of those, press **Clear Cloudflare
cache** at the bottom of the Asset Optimizer screen, beside **Clear all caches** and **Re-scan frontend**.

It clears this site's pages at once and tells you on the next screen whether Cloudflare accepted it;
if it did not, the reason is in the [status line](#the-status-line). The button is there only when
the page cache is on and a valid zone ID and token are saved. 

While the page cache is connected, the optimizer's **Clear cache** button is named **Clear all caches**,
because it clears Cloudflare as well as the combined CSS and JavaScript files:

| Button | Combined CSS / JS files | Cloudflare's page copies |
|---|---|---|
| **Clear all caches** | deleted (rebuilt on the next visit) | cleared |
| **Clear Cloudflare cache** | kept | cleared |

Neither button locks after a click: clearing twice does no harm, and you may need it again after a
second upload.

## Warm pages after a clear {#warm-pages-after-a-clear}

A cache clear empties every page at once. The next visitor to each page then waits for WordPress to
build it, about a second on ordinary hosting, and the very first view after a clear is slower still,
because the combined CSS and JavaScript files have to be rebuilt as well. **Warm pages after a clear**
takes those slow views off your visitors: after each clear, the site fetches its own main pages in the
background, so they are ready before anyone asks for them.

It is off by default. Switch it on under **Caching › Cloudflare page cache**, below the zone ID, and save.

<img src="/img/extensions/asset-optimizer/warm-pages.png" alt="Warm pages after a clear switched on, and the Also warm box with two extra paths" width="1658" />

### Which pages it fetches

1. The home page.
2. Every page linked from a menu that is assigned to a menu location (header, footer and so on). Links
   to other sites, and items such as `#`, `tel:` and `mailto:`, are skipped.
3. The lines in **Also warm**: one page per line, as a path (`/pricing/`) or a full address on this
   site. Use it for pages that matter but are not in a menu, such as a landing page for an advert.

The list stops at **30 pages**. An address on another site, or one with a query string (`?utm=…`), is
left out: Cloudflare never keeps those.

### When it runs

- About **half a minute** after a successful clear, whether the clear was automatic (you saved a page)
  or you pressed **Clear Cloudflare cache** or **Clear all caches**.
- **Once per burst.** Ten saves in a row cause one warm-up, half a minute after the last of them.
- In the background, in WordPress's scheduler (WP-Cron), a few pages at a time. Each run spends up to
  20 seconds and hands the rest of the list to the next run.
- A page that answers with its first, still-learning copy (see [Step 5](#step-5-check-it)) is fetched a
  second time, so what is left is the finished page.

### What it does and does not do

| | |
|---|---|
| The combined CSS and JavaScript files, and each page's own trimmed stylesheet | Rebuilt for everyone. No visitor sees the slower "first view after a clear". |
| Cloudflare's stored copy of the page | Refilled at the Cloudflare location **nearest your web server**. Cloudflare keeps a separate copy at each of its locations, so a visitor far from the server may still get a page built by WordPress, once. |
| With **Tiered Cache** on in Cloudflare (Caching › Tiered Cache; Smart Tiered Cache is on the free plan) | Cloudflare's other locations take the page from the one near your server instead of from WordPress, so the warm-up serves visitors everywhere. Recommended with this option. |

So it shortens the wait after a clear; it does not remove it for every visitor in every country unless
Tiered Cache is on.

### The warm-up status line

With the option on, a second line appears under the page cache [status line](#the-status-line):

| It says | Meaning |
| --- | --- |
| *ready. It runs after the next cache clear.* | Switched on, nothing has been cleared since. |
| *12 pages are waiting to be fetched…* | A clear has happened and the warm-up is queued. |
| *12 of 12 pages fetched 3 mins ago.* | The last warm-up fetched every page. |
| *10 of 12 pages fetched … 2 could not be fetched (last error: HTTP 404 …)* | Some pages failed. The error names the last one: a menu link to a page that no longer exists (404), or a server that is not allowed to request its own address (a timeout or connection error). |

### Limits

- **It needs WP-Cron.** WordPress's scheduler starts when somebody visits the site (any page, or the
  admin). On a site with no visits at all, the warm-up waits for the first one. If `DISABLE_WP_CRON` is
  set and a real cron job calls `wp-cron.php`, it runs on that job's schedule.
- **The server must be able to request its own public address.** A few hosts block that; the status
  line then shows the error and nothing else is affected.
- **Only the pages on the list** are warmed. Blog posts, products and other pages not in a menu are
  built on their first visit, as before, unless you add them to **Also warm**.
- **Each warm-up is real work for the server**: up to 30 page builds (60 right after the combined files
  were cleared). On a small site that is a few seconds; do not raise the limit on weak hosting.
- **Server-side view counters** count the warm-up's requests as views. They identify themselves as
  `UnysonPlus-Cache-Warmer` in the user agent, so a counter can leave them out. Visitor Insights counts
  in the browser and is not affected.
- It only runs with the Cloudflare page cache on and connected: a successful clear is what starts it.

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
| *the last clear … FAILED: HTTP 401 …* | The token is wrong, or it lacks the **Cache Purge** permission ([step 1](#step-1-create-the-api-token)). Visitors may see old pages until it is fixed. |
| *the last clear … FAILED: HTTP 403 / 404 …* | The zone ID is not this domain's ([step 2](#step-2-copy-the-zone-id)), or the token was limited to a different zone. |
| *pages are marked cacheable, but the automatic clear is off…* | The token is missing, or the zone ID is not 32 letters and digits. Do not add the Cloudflare rule in this state. |

## Limits and things to know

- **A failed clear means stale pages** for up to the "Keep pages for" time. If you see FAILED, fix it, then
  press **Clear Cloudflare cache** in the optimizer to send a clear by hand.
- **Changes made outside WordPress are not seen**: a file replaced over FTP, a database edit, a deploy.
  Press **Clear Cloudflare cache** afterwards, or purge in Cloudflare.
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
| `fw_ao_edge_cache_purged` (action, `$status`) | Fires after a successful clear. The warm-up starts from it. |
| `fw_ao_warm_urls` (filter, string[]) | The addresses to warm, before they are checked (same site, no query string) and cut to the limit. |
| `fw_ao_warm_max` (filter, int) | The most pages warmed after one clear. Default 30. |
| `fw_ao_warm_request_args` (filter, `$args`, `$url`) | The `wp_remote_get` arguments of each warm-up request. |

Marked pages are sent `Cache-Control: public, max-age=0, s-maxage=<seconds>` and
`CDN-Cache-Control: max-age=<seconds>`; every other front-end page gets `Cache-Control: private, no-cache, max-age=0`.
`FW_AO_Edge_Cache::skip()` takes the mark back later in the same request, up to the moment output starts.
