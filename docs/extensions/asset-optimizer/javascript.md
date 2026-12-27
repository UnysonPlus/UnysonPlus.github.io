---
sidebar_position: 5
title: "Combining and deferring JavaScript"
sidebar_label: "JavaScript"
description: "Merge front-end scripts into one cached bundle, defer everything that can safely be deferred, and map a performance report's line number back to the script that actually caused it."
---

# JavaScript

Combining scripts is more delicate than combining stylesheets: a stylesheet that arrives in the wrong
order looks wrong, but a script that arrives in the wrong order throws an error and stops. The
defaults here are deliberately conservative as a result.

## Combine JavaScript

<img src="/img/extensions/asset-optimizer/js-tab.png" alt="The JavaScript tab — Defer, Minify and the per-script list" width="1658" />

The master switch, on by default. Scripts you have ticked are merged into one cached bundle in
dependency order.

Turning it off serves every script separately **without touching your per-file selections** on this
tab — the quickest way to rule combining in or out when something misbehaves.

## Choosing which scripts to merge

Scripts detected on the front end are listed on the **JavaScript** tab, but the selection rules are
stricter than for CSS:

- **Only first-party scripts** (the UnysonPlus plugin and your active theme) are checked by default.
  Tick a third-party script to include it as well.
- **Unsafe scripts are skipped automatically, even if you tick them.** Only local footer scripts with
  no `async`/`defer` strategy and no inline or localized data are ever merged. WordPress core,
  external and CDN scripts, and anything carrying per-request data are always left alone.

That second rule is the one that surprises people: ticking a script is permission, not an instruction.
If a script carries data that changes per request — a nonce, a cart total, a user id — baking it into
a file that is cached for a year would be a security and correctness bug, so it is refused.

## Defer combined script

Switching on **Defer** does two things, and the second is the one that usually moves a score.

The combined bundle gets `defer`, which is safe because the bundle is self-contained and already in
dependency order. But the combiner is deliberately fussy — it refuses any script carrying inline or
localized data, for the reason above. Those refused scripts used to be left entirely alone, which
produced the opposite of what the setting promises: one deferred bundle sitting among a dozen
render-blocking leftovers. On a measured page, 8 of 11 scripts were deferred before and **11 of 11**
after.

So Defer now also marks every other front-end script it can: local, in the footer, not already asking
for its own loading strategy. Core, admin and remote scripts are left alone — a third-party script may
still rely on `document.write`.

### Why this is safe

The marking is done by asking WordPress for the strategy, with
`wp_script_add_data( $handle, 'strategy', 'defer' )`, rather than by writing `defer` into the tag.
That distinction is the whole safety argument. **WordPress then decides for itself, per script,
whether deferring is actually valid** — and it refuses whenever a script carries an `after` inline
script, or when anything that depends on it is still blocking.

Tested against a three-deep dependency chain with an `after` inline script in the middle:

```
          defer off      defer on
a.js      blocking       blocking   ← held back: its dependent is blocking
b.js      blocking       blocking   ← held back: carries an `after` inline script
c.js      blocking       defer
```

Everything still ran, in order, with no errors. Writing the attribute in by hand would have broken
that chain; letting WordPress arbitrate does not.

A script you need to stay blocking can be named through the
`fw:ext:asset-optimizer:js_no_defer_handles` filter.

## Minify combined script

On by default. Strips comments and redundant whitespace from the bundle. The minifier is deliberately
conservative — it understands strings, template literals and regular expressions, and preserves line
breaks — because an aggressive JavaScript minifier that gets one edge case wrong breaks the page
silently.

Most scripts arrive already minified, so the extra saving is usually small. Turn it off only if you
hit a problem with an already-minified third-party script you have chosen to combine.

## Finding out which script a report is blaming

<img src="/img/extensions/asset-optimizer/source-map.png" alt="Record which script each line came from" width="1658" />

Combining scripts has one real cost that is easy to miss until you need it: performance reports stop
being actionable.

When a browser flags a slow function — a long task, or a layout recalculation forced from
JavaScript — it tells you the file and line. Once everything is one bundle, that line number belongs
to the combined file, which nobody wrote and which changes every time the bundle is rebuilt. There is
no way to tell whose script is at fault, which is exactly when you most need to know.

**Record which script each line came from** writes a small companion file next to the bundle listing
which script occupies which lines:

```json
{
  "bundle": "combined-dcc54a45f7df.js",
  "sources": [
    { "handle": "theme", "source": "wp-content/themes/…/theme.js", "first_line": 1, "last_line": 94 },
    { "handle": "unysonplus-navigation", "source": "wp-content/themes/…/navigation.js",
      "first_line": 95, "last_line": 583 }
  ]
}
```

A report blaming line 354 of the bundle is then plainly `navigation.js`. The bundle itself also keeps
a comment above each script, so you can read it directly if you prefer.

This is **for diagnosis, not for everyday use.** Switching it on changes how the bundle is put
together — each script is shrunk on its own rather than all of them together — so the file is slightly
larger, and you should turn it off again when you are done. The companion file is publicly readable
and names script paths relative to your WordPress folder.

:::tip[A worked example of why this matters]
A real site's PageSpeed report flagged a *Forced reflow* and attributed 40 ms to a shared animation
scheduler. The scheduler was not the cause — it is simply the function that happens to be on the stack
when every subscribed animation runs. The actual costs were in four different modules, none of which
the report named. Without a way to map lines back to files, that is a dead end; with one, it is a
twenty-minute fix.
:::

## Delay scripts

Some scripts are not needed to show or use the page: a visitor counter, an analytics tracker, a chat
widget, an advertising tag, a social embed. Loaded with the page, they compete with it for the
processor, and a slow one keeps the page unresponsive after it looks finished. Speed reports show this
as a high *Total Blocking Time* and a long *Reduce the impact of third-party code* list.

**Delay scripts** holds the scripts you choose out of the first load. They start on the visitor's
first scroll, tap or key press, or after a set number of seconds, whichever comes first. The page
itself is not changed: only when those scripts run.

<img src="/img/extensions/asset-optimizer/delay-scripts.png" alt="The Delay scripts settings: the switch, the wait, and the list of scripts seen on the site" width="1658" />

It is on the **JavaScript** tab and is **off by default**. Nothing is delayed until you switch it on
and tick at least one script.

### The list fills itself

You do not type script addresses. As pages of the site are viewed, the Asset Optimizer notes every
script it finds in the finished page and lists it under **Scripts to delay**, in three groups:

| Group | What is in it | Typical choice |
| --- | --- | --- |
| **From other sites** | Script files loaded from another address: counters, trackers, chat, ads, embeds. | The usual candidates. |
| **Inline snippets that load from another site** | Code pasted into the page that fetches a file from elsewhere, listed by the site it calls. This is how most analytics snippets work. | Tick the tracker's entry. |
| **From this site** | The site's own scripts, including the combined file. | Leave unticked unless you know the page works without it. |

Because the list is read from the finished page, it includes scripts from **every source**: code pasted
into Theme Settings (Custom Scripts), scripts added by other plugins, the theme's own, and snippets in
a page's content. A script appears after a page that carries it has been viewed once by a visitor (not
in the editor); when a page is served from a cache, view it once after clearing the cache. The list
keeps the 150 most recent scripts.

### Options

| Option | What it does |
| --- | --- |
| **Delay scripts** | The main switch. Off: every script loads as usual, whatever is ticked. |
| **Start them after** | How long after the page has finished loading the delayed scripts start when the visitor does nothing: 2, 3, 4 (default), 5, 8 or 10 seconds, or **Only when the visitor interacts**. |
| **Scripts to delay** | Tick the scripts to hold back. The filter box, **Check all**, **Uncheck all** and **Only unchecked** work as they do for the combine lists. |
| **Also delay** | For a script that is not in the list yet. One per line: part of the script's address, or a word that appears in an inline snippet's code. Any script containing it is delayed. |

### What to delay, and what not to

Good candidates: visitor counters and analytics, heat maps and session recorders, chat widgets, ad
and remarketing tags, social share and follow embeds, and video or map embeds further down the page.

Do **not** delay:

- a cookie-consent banner (it must be there before anything else runs),
- a form's spam check, or the script of a form on the first screen,
- anything the first screen needs to look or work right: the menu, a slider at the top, the site's
  own combined script,
- a script that others on the page depend on, unless you delay those too.

### How it behaves

- Delayed scripts run **one at a time, in the order they appear in the page**, so a snippet that needs
  a file loaded before it still finds it.
- A script that waits for the page's "ready" or "loaded" event still runs, even though those events
  have already passed by the time it starts.
- Module scripts, `async` and `defer` scripts, and scripts that write into the page are handled.
- On a page loaded ahead of time by [Instant navigation](./instant-navigation.md), the wait starts
  when the visitor actually opens the page, so a counter does not record a visit that never happened.
- To keep one script out of this for good, add `data-no-delay` to its `<script>` tag.

### Limits

- **A visitor who leaves before the scripts start is not seen by them.** With a wait of a few seconds
  a visitor counter reads slightly lower, mostly for visits that last under that time. A shorter wait
  loses fewer; **Only when the visitor interacts** loses every visit with no scroll, tap or key press.
- An inline snippet with no outside address in its code is not listed. Use **Also delay** with a word
  from its code.
- Scripts already merged into the combined file are not separate any more: delaying one of them means
  unticking it under **Scripts to combine** first, then ticking it here.
- Speed tests do not scroll or tap, so with a wait longer than the test, a delayed script does not
  appear in the report at all. That is the intended effect, not a measuring trick: real visitors get
  the same quiet first seconds.

### Checking that it works

Open a page signed out, and view its source. A delayed script reads
`<script type="text/fw-ao-delayed" …>`, and a small script with the id `fw-ao-delay` sits just before
`</body>`. In the browser's Network panel the delayed file is requested only after you scroll, or once
the wait has passed. Then check the service itself (your counter's dashboard, the chat bubble) still
receives the visit.

## Keeping the first paint whole

Always on, with no setting (since Asset Optimizer 1.2.19).

Some elements print a small script in the page right where they sit, so they can set themselves up before anything is
drawn. A script like that has to wait for the stylesheet. If it sits **before the page's first headline**, the browser
has, at that moment, read the page only as far as the script, and it sometimes paints what it has: the header alone.
The headline follows a frame or more later.

Visitors see the page build up in two steps. Speed tests go further: they time the "largest" thing on screen from that
second step, so the same page scores well on one run and worse on the next. On two hero pages tested on a slowed
phone, the headline was painted late on 4 of 16 loads; a speed test put the largest element at 1.1 s on a good run and
2.6 to 2.9 s on a bad one.

When a page has that shape, the Asset Optimizer adds one line to its head:

```html
<link rel="expect" href="#fw-ao-first" blocking="render">
```

It asks the browser to hold its first paint until the headline has been read. With it, the headline was in the first
paint on 16 of 16 loads. The page looks and moves exactly as before; only the header-only first frame is gone.

**When the line is added.** All of these must be true:

- the page has an `<h1>`, and it starts within the first 64 KB of the body;
- a script that stops the browser reading comes before it: a script written into the page, or a linked script without
  `async` or `defer`. Data blocks (JSON-LD, templates), module scripts and scripts inside comments or `<noscript>` do
  not count;
- the page is not open in an editor, and its address is not in **Exclude URLs**.

Pages without such a script are left alone, which is most pages.

**What it changes in the page.** The line in the head, and an `id` on the headline when it has none
(`id="fw-ao-first"`). A headline that already has an id keeps it and the line points at that.

**Limits.**

- The hold ends as soon as the headline has been read, or the whole page has, so it cannot leave a page blank.
- It needs a browser that knows `rel="expect"` (Chrome and Edge 124 and later). Others ignore the line and behave as
  before.
- It looks at the first `<h1>` only. A first screen whose main element is a picture further down is not covered.

**Turning it off.** In a child theme or a snippet:

```php
add_filter( 'fw_ao_first_paint', '__return_false' );
```

To allow a headline further into the page, return a larger number of bytes from `fw_ao_first_paint_max_bytes`
(default `65536`).
