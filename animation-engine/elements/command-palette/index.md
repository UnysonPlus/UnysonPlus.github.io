---
sidebar_position: 12.99999
title: Command Palette
slug: /command-palette
description: A quick-search window like an app's. It types a few queries by itself and shows the matching results one by one, with their keyboard keys; visitors can type into it to filter the list.
---

# Command Palette

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Command Palette in the **Animation
Engine** group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

The quick-search window that apps open with ⌘K, shown on your page as a working picture of the product. While it is
on screen it types a query by itself, the matching results appear one by one with the matched letters lit and their
keyboard keys on the right, the chosen row steps down the list, then it clears and types the next query. As soon as a
visitor clicks into it or types, it stops and becomes theirs: they can filter the list, move with the arrow keys and
open a result with Enter. Each result can link to a page, so it doubles as a "jump to" menu for your docs or features.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** [the Command Palette demo page](https://demos.unysonplus.com/animation-engine/command-palette/).

<img src="/img/animation-engine/command-palette/examples.webp" alt="Three Command Palettes. Left: a light window with inv typed in the search box and three results under the headings Pages and Actions, Invoices, New invoice and Invite a teammate, with the letters i, n and v in purple and New invoice chosen; each row has its keyboard keys on the right, and a line of key hints runs along the bottom. Middle: a dark window with deploy typed and two results, Deploy to production and Deploy preview, the word Deploy in cyan and the second row chosen. Right: a light window with the empty search box and the full list of pages and actions." width="1200" />

## Add it

Builder palette → **Animation Engine** → **Command Palette**. Put it in any column of a Flexbox or classic section. It
is centred in its column and grows to the **Width** you set.

## Results

| Option | What it does |
| --- | --- |
| **Search box text** | The grey text in the empty search box ("Search or jump to…"). It is also the box's accessible name. |
| **Results** | Up to 30. Each has a **Name**, a **Group** (the heading it sits under, such as Pages, Actions or Settings; empty for none), its **Keys** separated by spaces ("⌘ K", or "G D" for G then D), an **Icon** from a small built-in set, an optional **Link** and **Open in a new tab**. Results with the same group sit together, in the order of the group's first result. |
| **Queries it types** | One per line, typed in turn. It matches the letters in order, so "inv" finds Invoices, New invoice and Invite a teammate. Pick queries that leave two to four results each. |
| **No results text** | Shown when nothing matches what a visitor typed. |

## Motion

| Option | What it does |
| --- | --- |
| **Types by itself** | Types each query, steps the chosen row down twice, clears it and types the next, round and round while it is on screen. Off, it waits with the full list. |
| **Typing speed** | Letters per second (9 by default), with a little natural unevenness. |
| **Pause on results (s)** | How long it stays on each query's results. |
| **Visitors can type** | On (the default), visitors can click in and use it: type to filter, ↑ and ↓ to move, Enter to open the chosen result's link, Esc to clear. Off, it is a picture only and takes no keyboard focus. |

## Look

| Option | What it does |
| --- | --- |
| **Window** | **Light** or **Dark**. |
| **Width (px)** | The widest it grows to, 320 to 900. |
| **Rows shown** | The height of the list, in rows. The window keeps this height whatever the results, so the page below it never jumps; longer lists scroll inside it. |
| **Key hints at the bottom** | The "↑↓ to move, ↵ to open, esc to close" line. |
| **Accent** | The chosen row's tint, the matched letters and the caret. |

## Behaviour and limits

- **It works without the script.** The window and every result are plain HTML (results with a link are real links),
  so search engines and visitors without JavaScript see the full list.
- **Accessible.** The search box is a combobox that controls the list; the chosen result is announced as it moves.
  Typing by itself never takes focus or moves the page.
- **It stops for good** once a visitor clicks into it, types or clicks a result, so it never types over them. Off screen
  it pauses where it is.
- **Reduced motion.** When the visitor's system asks for less motion (and the Animation Engine's setting respects it),
  it does not type by itself and results appear without the slide-in; visitors can still use it.
- **Phones.** Under 480 px wide the keyboard keys and the Esc key are hidden, since phones have no such keys.
- **Matching** is by letters in order, not by meaning: "set" finds "Billing settings" but not "Preferences".

## Tips

- Name results the way your app's own palette does ("New invoice", not "Create a new invoice document"), and give the
  popular ones keys: the keys are what make it read as a real product.
- Use **Dark** on a dark section or next to a dark app screenshot, and set **Accent** to your brand colour.
- For a docs or help page, link each result to a section and turn **Types by itself** off: it becomes a quick menu.
